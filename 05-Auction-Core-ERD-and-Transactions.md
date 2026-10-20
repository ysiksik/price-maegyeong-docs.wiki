# 05. 경매 핵심 ERD와 트랜잭션 설계

- 작성일: 2026-10-20
- 상태: 출품 → 입찰 → 낙찰 → 거래 생성 구간의 1차 설계안
- 선행 문서: [경매·거래 정책](03-Auction-and-Trade-Policy), [서비스 경계와 데이터 소유권](04-Service-Boundaries-and-Data-Ownership)
- 검증 범위: 문서와 정책의 정합성 검토. DDL 적용·애플리케이션 구현·실제 MySQL 동시성 테스트는 미실행
- 후속 문서: [거래·후기·신고·제재 모델](06-Trade-Review-Report-and-Sanction-Model), [Marketplace 초기 DDL](07-Marketplace-Initial-DDL). 아래 내용은 핵심 흐름을 먼저 정리한 1차 기록으로 보존한다.

## 1. 이번 설계의 범위

이번에는 Marketplace 안에서 출품·경매 시작·입찰·낙찰·거래 생성을 연결하는 데이터와 트랜잭션을 먼저 설계한다. 회원·인증의 상세 스키마, 거래 완료·취소 요청, 후기·신고·제재 이력 전체, 알림·채팅 상세 모델과 Flyway 실행 SQL은 후속 범위다.

경매 기간 기본값·업무 금액 상한 등 남겨 둔 운영 결정을 이번 설계로 임의 확정하지 않는다. 아래 테이블·컬럼 이름과 자료형은 후속 DDL의 설계 기준이며 이미 생성된 DB 구조가 아니다.

## 2. 시나리오와 데이터 변경

| 시나리오 | 읽고 검증할 것 | 함께 반영할 것 |
|---|---|---|
| 출품 준비 | 사용자와 신규 출품 허용 여부, 상품·거래 조건 | 출품·이미지 메타데이터·준비 상태 경매 |
| 경매 시작 | 판매자 소유권, 준비 상태, 기간·금액·거래 조건 | 불변 조건 스냅샷·시작/최초 종료 시각·진행 상태·이력·Outbox |
| 입찰 | 요청 중복, 거래 기능 제한, 진행 상태, 서버 시각, 본인/최고 입찰자 여부, 최소 금액 | 입찰·최고가·연장된 종료 시각·버전·Outbox·성공 요청 결과 |
| 낙찰 | 최신 종료 시각, 유효 최고 입찰 | 낙찰 결과·거래·경매 종료 상태·이력·Outbox |
| 유찰 | 마감 여부, 유효 입찰 없음 | 유찰 상태·이력·Outbox. 낙찰·거래는 생성하지 않음 |

새 출품 한 건은 경매 한 회차에 대응하는 모델로 시작한다. 출품 준비 시 경매도 준비 상태로 생성한다. 재출품은 기존 경매를 다시 여는 것이 아니라 새 출품·경매를 생성하며, 이전 출품을 참조해 입력을 복사할 수 있다. 이는 상품 재고 관리나 동일 물건의 중복 출품 탐지를 구현했다는 뜻은 아니다.

## 3. 핵심 ERD

```mermaid
erDiagram
    LISTINGS ||--o{ LISTING_IMAGES : "출품 이미지"
    LISTINGS ||--|| AUCTIONS : "출품 회차"
    AUCTIONS ||--o| AUCTION_TERMS : "시작 조건 고정"
    AUCTIONS ||--o{ BIDS : "승인 입찰 이력"
    AUCTIONS ||--o| AUCTION_AWARDS : "낙찰 결과"
    BIDS ||--o| AUCTION_AWARDS : "낙찰 입찰"
    AUCTION_AWARDS ||--|| DEALS : "낙찰 거래"
    LISTINGS {
        string id PK
        string seller_id
        string title
        string item_condition
    }
    LISTING_IMAGES {
        string id PK
        string listing_id FK
        string storage_key
        int sort_order
    }
    AUCTIONS {
        string id PK
        string listing_id FK,UK
        string status
        bigint start_price
        bigint min_increment
        datetime ends_at
        string highest_bid_id
        bigint accepted_bid_count
        bigint version
    }
    AUCTION_TERMS {
        string auction_id PK,FK
        int schema_version
        json terms_snapshot
    }
    BIDS {
        string id PK
        string auction_id FK
        string bidder_id
        bigint amount
        bigint accepted_seq
        datetime accepted_at
        string validity
    }
    AUCTION_AWARDS {
        string id PK
        string auction_id FK,UK
        string winning_bid_id FK
        string buyer_id
        bigint final_price
        string validity
    }
    DEALS {
        string id PK
        string award_id FK,UK
        string seller_id
        string buyer_id
        string status
    }
```

그림의 관계는 후속 DDL에서 구체화한다. 모든 테이블은 Marketplace가 소유하며 `seller_id`·`bidder_id`·`buyer_id`는 회원 서비스의 식별자 값이다. 회원 스키마로 외래 키나 JOIN을 만들지 않는다.

요청 중복 방지·Outbox·상태 이력·거래 기능 제한 보조 행은 아래 명세에 별도로 정의한다. 여러 Aggregate를 참조하는 보조 테이블을 ERD의 가짜 물리 외래 키로 연결하지 않는다.

## 4. 식별자·금액·시각의 공통 기준

| 항목 | 설계 기준 |
|---|---|
| 업무 PK | 애플리케이션에서 UUID 발급, 초기 물리형은 정규화된 UUID 문자열 `CHAR(36)` 방향. 생성 방식·인덱스 비용은 구현 검증 |
| 금액 | KRW 원 단위 정수 `BIGINT`. 실수형 사용 금지. 업무 금액 상한은 별도 결정 |
| 시각 | UTC 기준 `DATETIME(6)`. DB 세션·애플리케이션 변환을 UTC로 맞추고 사용자 화면에서 변환 |
| 상태 | 문자열 코드와 애플리케이션 상태 전이 규칙. 경매는 준비·진행·낙찰·유찰·취소 |
| 경매 내 입찰 순서 | `accepted_seq`. UUID나 동일할 수 있는 시각만으로 순위를 정하지 않음 |
| 변경 버전 | 경매 원본 변경 시 `version` 증가. 이력·이벤트에도 해당 버전 기록 |

`BIGINT`를 선택한 것이 그 최대값까지 거래를 허용한다는 정책은 아니다. 범위를 벗어나는 입력과 최고가+입찰 단위의 덧셈 오버플로는 거절해야 한다. ID·금액의 API 직렬화와 문자열 길이·콜레이션은 API 계약 및 최종 DDL에서 함께 검증한다.

## 5. 테이블별 핵심 명세

| 테이블 | 핵심 컬럼 | 소유 모듈·제약 |
|---|---|---|
| `listings` | `id`, `seller_id`, `title`, `description`, `item_condition`, `delivery_methods`, `shipping_fee`, `shipping_fee_payer`, `created_at`, `updated_at` | 상품·출품. 출품의 현재 입력 정보 |
| `listing_images` | `id`, `listing_id`, `storage_key`, `sort_order` | 상품·출품. 출품 FK, `(listing_id, sort_order)` 유일성 |
| `auctions` | `id`, `listing_id`, `seller_id`, `status`, `start_price`, `min_increment`, `started_at`, `initial_ends_at`, `ends_at`, `highest_bid_id`, `highest_bidder_id`, `highest_amount`, `accepted_bid_count`, `version`, `closed_at` | 경매. `listing_id` 유일성, 최고가 원본 집계의 잠금 기준 행 |
| `auction_terms` | `auction_id`, `schema_version`, `terms_snapshot`, `frozen_at` | 경매·출품 협력. 경매당 시작 조건 스냅샷 한 건 |
| `bids` | `id`, `auction_id`, `bidder_id`, `amount`, `accepted_seq`, `accepted_at`, `validity`, `invalidated_at`, `invalidation_reason` | 경매. 승인된 입찰만 생성, 이후 무효도 삭제하지 않음. `(auction_id, accepted_seq)` 유일성 |
| `auction_awards` | `id`, `auction_id`, `winning_bid_id`, `seller_id`, `buyer_id`, `final_price`, `awarded_at`, `validity`, `voided_at`, `void_reason` | 경매. `auction_id` 유일성. 낙찰 무효 시 결과와 사유 보존 |
| `deals` | `id`, `award_id`, `seller_id`, `buyer_id`, `status`, `created_at`, `updated_at` | 거래. `award_id` 유일성. 최초 상태는 거래 진행 |
| `command_receipts` | `id`, `actor_id`, `operation`, `request_key`, `request_hash`, `result_snapshot`, `created_at` | 명령 처리. `(actor_id, operation, request_key)` 유일성 |
| `outbox_events` | `event_id`, `aggregate_type`, `aggregate_id`, `aggregate_version`, `event_type`, `dedup_key`, `payload`, `occurred_at`, `published_at`, `attempts`, `next_attempt_at` | 업무 변경 서비스. `event_id` PK와 `dedup_key` 유일성 |
| `state_transition_history` | `id`, `aggregate_type`, `aggregate_id`, `aggregate_version`, `from_status`, `to_status`, `actor_id`, `reason`, `occurred_at` | 상태 변경 소유 모듈. 원본 상태와 같은 트랜잭션으로 기록 |
| `trading_actor_gate` | `member_id`, `listing_restricted`, `bidding_restricted`, `version`, `updated_at` | 신고·제재의 현재 기능 제한 보조 행. `member_id` PK, 회원 DB 외래 키 없음 |

`trading_actor_gate`는 신규 입찰·출품 제한의 현재 상태를 검증하기 위한 최소 설계다. 제재·해제·정정의 근거 이력을 대체하지 않는다. 해당 이력 전체와 초기 행 생성 경로는 신고·제재 모델 및 DDL 단계에서 완성한다. 조회 결과가 없다고 무조건 허용하지 않으며, 기존 제한을 덮어쓰지 않는 초기화가 필요하다.

### 시작 시점의 조건을 보존한다

`auction_terms.terms_snapshot`에는 시작 시점의 상품 상태·제목·설명·하자·구성품, 전달 방식·배송비·부담 주체, 이미지 키와 순서 등을 버전과 함께 보관한다. 입찰 단위·시작가·시각 같은 판단 필드는 `auctions`의 정형 컬럼을 사용한다.

상품 원본이나 이미지 목록이 나중에 변경돼도 이미 시작한 경매의 조건을 덮어쓰지 않는다. 이미지 키 역시 같은 파일 내용에 대응하도록 관리하며 보관 기간은 별도 운영 정책으로 정한다. 시작 이후 정정·예외 처리의 승인 절차는 별도 작업이다.

### 중복 낙찰과 중복 거래를 막는다

`auction_awards.auction_id`와 `deals.award_id`의 유일성으로 경매 한 건의 낙찰 결과와 낙찰 거래가 중복 생성되지 않게 한다. 유찰·취소 경매에는 낙찰 결과와 거래를 만들지 않는다.

`winning_bid_id`가 같은 경매의 유효 입찰을 가리키는지는 트랜잭션에서 검증한다. 최종 DDL에서는 `(auction_id, winning_bid_id)`가 해당 경매의 입찰을 참조하도록 하는 복합 외래 키도 검토한다. 현재 최고 입찰 포인터의 순환 참조는 물리 FK로 무리하게 묶지 않고 소유 모듈에서 일관되게 갱신한다.

시작가·입찰 단위 최소값, 입찰 단위의 100원 배수와 양수 금액은 DB CHECK와 애플리케이션 양쪽에서 검증하는 방향으로 설계한다. 다른 행과 비교하는 입찰 유효성이나 상태 전이는 CHECK 하나로 보장한다고 보지 않는다.

## 6. 주요 조회와 인덱스 후보

| 조회 | 인덱스 후보 |
|---|---|
| 경매 목록·종료 후보 | `auctions(status, ends_at, id)` |
| 판매자의 경매 | `auctions(seller_id, created_at, id)` |
| 경매별 입찰 이력 | `bids(auction_id, accepted_seq)` |
| 무효 처리 후 유효 최고가 재계산 | `bids(auction_id, validity, amount, accepted_seq)` |
| 구매자의 입찰 | `bids(bidder_id, accepted_at, id)` |
| 판매자·구매자의 거래 | `deals(seller_id, created_at, id)`, `deals(buyer_id, created_at, id)` |
| Outbox 재시도 후보 | `outbox_events(published_at, next_attempt_at, event_id)` |
| 상태 변경 이력 | `state_transition_history(aggregate_type, aggregate_id, occurred_at, id)` |

`auctions.created_at`과 각 테이블의 공통 생성 시각은 물리 명세에 포함한다. 인덱스는 조회 계약과 정렬 방향을 확정한 뒤 `EXPLAIN`·실제 데이터로 검증한다. 위 후보 전체를 검증 없이 추가하거나 성능 개선이 확인됐다고 표현하지 않는다.

## 7. 동시성 제어의 1차 선택

첫 구현은 경매 PK 행을 트랜잭션 안에서 `SELECT ... FOR UPDATE`로 잠그는 방식을 기준으로 한다. 입찰·종료·경매 취소·운영자 입찰 무효 처리도 같은 경매 행을 잠근 뒤 상태를 다시 판단한다. 낙관적 조건부 갱신 방식은 비교 실험의 후속 대안으로 둔다.

MySQL 공식 문서는 `FOR UPDATE`가 읽은 인덱스 레코드를 잠그며 잠금은 커밋·롤백 때 해제된다고 설명한다. 이 프로젝트에서는 그 동작을 경매별 변경 순서를 정하는 데 적용한다. [MySQL Locking Reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html)

거래 기능 제한도 경쟁 조건을 고려한다. 입찰·출품 명령은 해당 `trading_actor_gate` 행을 공유 잠금으로 확인하고, 제재·해제는 같은 행에 배타 잠금을 얻어 변경하는 방향으로 설계한다. 여러 행이 필요하면 회원 ID 순으로 잠그며 다음 순서를 지킨다.

```text
요청 중복 키 확보
→ 거래 기능 제한 보조 행
→ 경매 PK 행
→ 출품·입찰 등 하위 데이터
→ 낙찰·거래·이력·Outbox
```

경매 종료는 신규 입찰이 아니므로 낙찰자의 거래 기능 제한 행을 추가로 잠가 기존 입찰을 자동 무효화하지 않는다. 기존 입찰에 대한 제재 영향은 아직 별도 결정 사항이다. 보조 행의 초기화·제재 변경도 같은 잠금 규약을 따라야 하며, 이 규약은 아직 실제 테스트로 검증하지 않았다.

DB 잠금을 잡은 동안 Kafka 발행, 채팅·알림 호출, 파일 업로드나 외부 API 응답을 기다리지 않는다. 데드락·잠금 시간 초과는 명시적으로 롤백한 뒤 제한된 횟수로 전체 트랜잭션을 재시도하고, 동일 요청 키와 새 판정 시각으로 검증한다. 잠금 순서를 맞추더라도 데드락이 절대 없다고 보장하지 않는다. [MySQL Deadlock Handling](https://dev.mysql.com/doc/refman/8.4/en/innodb-deadlocks-handling.html)

## 8. 마감 시각은 잠금을 얻은 뒤 읽는다

경매·권한에 필요한 잠금을 얻은 뒤 별도 SQL 문장에서 `UTC_TIMESTAMP(6)`를 조회해 이번 판단에 사용할 시각을 정한다. UTC로 저장한 `ends_at`과 같은 기준으로 비교한다.

MySQL의 현재 시각 함수는 한 문장 실행 시작 시 평가된다. 잠금을 기다리는 `SELECT ... FOR UPDATE`와 같은 문장에 시각 함수를 넣으면 그 값을 잠금 획득 뒤 시각으로 취급할 수 없다. 따라서 잠금 획득 후 새 문장에서 조회한다. [MySQL Date and Time Functions](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html)

- 입찰 허용: `판정 시각 < 최신 ends_at`
- 입찰 거절: `판정 시각 >= 최신 ends_at`
- 종료 가능: 경매가 진행 중이고 `판정 시각 >= 최신 ends_at`
- 자동 연장: 유효 입찰이며 `0 < ends_at - 판정 시각 <= 1분`이면 `ends_at = 판정 시각 + 1분`

판정 시각은 커밋 시각이나 응답 시각과 다르다. 판정 후 커밋이 마감보다 늦어질 수 있어도, 같은 경매의 종료 작업은 잠금 해제 후 최신 상태를 다시 확인한다. 롤백되면 입찰·연장 모두 반영되지 않는다. DB 시계 동기화와 시간 정밀도는 실제 환경에서 확인해야 한다.

## 9. 트랜잭션 경계

| 트랜잭션 | 하나로 묶을 변경 | 커밋 이후 |
|---|---|---|
| 출품 준비 | 출품·이미지 메타데이터·준비 상태 경매 | 파일 업로드의 실패 정리는 별도 처리 |
| 경매 시작 | 조건 스냅샷·시각·진행 상태·버전·이력·Outbox | Publisher의 이벤트 전달 |
| 입찰 승인 | 입찰·최고가 포인터와 금액·누적 승인 수·연장 시각·버전·Outbox·요청 성공 결과 | 사용자 응답, 이벤트 전달 |
| 낙찰 확정 | 경매 낙찰 상태·낙찰 결과·거래·이력·Outbox | 채팅방 준비·알림 |
| 유찰 확정 | 경매 유찰 상태·이력·Outbox | 알림. 낙찰·거래 없음 |

### 입찰 승인 흐름

```mermaid
flowchart TD
    A["입찰 명령과 요청 키"] --> B{"동일 사용자의 기존 성공 요청인가"}
    B -->|"같은 내용"| R["저장된 원요청 결과 반환"]
    B -->|"같은 키에 다른 내용"| X["충돌 거절"]
    B -->|"새 요청"| C["요청 키 확보와 기능 제한 검증"]
    C --> D["경매 행 잠금 획득"]
    D --> E["별도 SQL로 DB 시각 조회"]
    E --> F{"상태·시각·입찰자·최소 금액 유효"}
    F -->|"아니오"| Y["업무 변경 없이 롤백·거절"]
    F -->|"예"| G["입찰·최고가·연장·Outbox·요청 결과 저장"]
    G --> H["커밋"]
```

승인 순서는 잠금 안에서 `accepted_bid_count + 1`로 배정한다. 승인 수는 이후 무효가 생겨도 감소시키지 않아 첫 승인 입찰이 있었다는 이력을 보존한다. 유효 최고가와 첫 입찰 최소 금액은 남은 유효 입찰을 기준으로 판단한다. 유효 입찰이 없을 때 `highest_bid_id`·`highest_bidder_id`·`highest_amount`는 비어 있는 상태로 관리한다.

현재 최고 입찰자의 새 요청은 거절하지만, 이미 성공한 같은 요청의 재전송은 먼저 결과를 재현한다. 요청 키는 사용자·명령 종류와 함께 유일하게 관리하고 경매 ID·금액 등을 정규화한 요청 해시로 내용 일치를 확인한다. 비밀 정보나 인증 토큰은 결과 스냅샷에 저장하지 않는다.

동일 요청 키가 동시에 들어오면 유일성 제약과 키 확보 절차로 새 업무 처리를 한 번만 수행한다. 키 충돌·잠금 실패 이후의 ORM 트랜잭션 상태까지 구현 테스트에서 확인한다. 성공 결과에는 입찰 식별자와 당시 판단 결과를 남기며 현재 최신 경매 상태는 별도 조회한다. 거절 응답의 재현·키 보관 기간은 API 계약과 운영 준비에서 결정한다.

종료 후보 조회는 작업 대상을 찾기 위한 힌트다. 작업자가 경매를 잠근 뒤 이미 낙찰·유찰·취소됐는지와 연장된 종료 시각을 다시 검사한다. 여러 종료 작업자가 같은 경매를 처리해도 원본 상태와 유일성 제약을 통해 중복 낙찰·거래·Outbox 생성이 일어나지 않아야 한다.

## 10. 무효 처리와 Outbox 일관성

진행 중 최고 입찰이 무효가 되면 같은 경매 잠금 안에서 입찰 무효 이력·유효 최고가 재계산·`max(기존 ends_at, 판정 시각 + 10분)`·버전·이력·Outbox를 함께 반영한다. 이미 종료된 상태라면 다시 열지 않고 기존 정책에 따라 낙찰 무효와 거래 취소를 별도로 기록한다.

최고가 포인터를 무효 입찰에 남겨 두거나 승인 누적 수를 감소시켜 판매자의 임의 취소를 다시 허용하지 않는다. 예외 처리의 관리자 권한·사유와 상태 이력을 보존한다.

Outbox에는 원본 변경 트랜잭션에서 이벤트를 기록한다. `dedup_key`는 `BidAccepted:입찰ID`, `DealCreated:거래ID`, `AuctionClosed:경매ID` 등 업무 사건을 식별하는 값으로 설계한다. 재발행할 때는 같은 `event_id`를 유지한다. 구체적인 이벤트명·토픽·파티션·Consumer 계약은 후속 작업에서 확정한다.

Publisher가 발행한 뒤 성공 기록 전에 중단되면 이벤트가 다시 전달될 수 있다. 이 중복을 없다고 가정하지 않는다. 채팅·알림 Consumer가 자기 저장소에서 업무 생성과 처리 이력을 멱등하게 반영하도록 설계하고 이후 장애 실험에서 검증한다.

## 11. 구현 전 검증 시나리오

아래는 실행 결과가 아니라 반드시 구현하고 실행할 테스트 목록이다.

| 시나리오 | 기대 결과 |
|---|---|
| 동일 금액의 동시 입찰 | 먼저 유효하게 처리된 한 건만 승인 |
| 서로 다른 금액의 동시 입찰 | 잠금 획득 후 최신 최고가로 각각 판단 |
| 같은 요청 키·같은 내용 동시 전송 | 입찰 한 건, 동일한 원요청 성공 결과 |
| 같은 요청 키·다른 경매/금액 | 충돌 거절, 기존 성공 결과를 바꾸지 않음 |
| 판매자 본인·현재 최고 입찰자의 새 요청 | 거절. 기존 성공 요청 재전송과 구분 |
| 잠금 대기 중 마감 | 획득 뒤 시각이 종료 시각과 같거나 늦으면 거절 |
| 정확히 마감 시각 | 입찰 거절, 종료 가능 |
| 마감 직전 입찰과 종료 작업 경쟁 | 먼저 획득한 잠금과 최신 시각·연장 결과를 기준으로 일관되게 판단 |
| 잠금 획득 후 출품/입찰 제한 적용 경쟁 | 먼저 유효하게 검증·확정한 명령 순서에 맞게 처리. 제한 후 새 입찰 허용 금지 |
| 여러 종료 작업자의 중복 실행 | 낙찰 결과·거래·종료 사건 Outbox 각 한 건 |
| 낙찰 처리 중 거래/Outbox 저장 실패 | 전체 롤백, 부분 낙찰 없음 |
| 유효 입찰 전부 무효 | 최고가 포인터 비움, 승인 이력은 유지, 종료 시 유찰 |
| 상품 원본이나 이미지 목록 수정 | 시작 시점 스냅샷은 변하지 않음 |
| 커밋 후 응답 유실·데드락 재시도 | 중복 입찰 없이 결과 재현 또는 전체 재검증 |
| Kafka/Consumer 중단·이벤트 중복 | 낙찰 원본 유지, 재전달 후 채팅·알림 중복 생성 방지 |

## 12. 후속 작업과 완료 상태

이번에 작성한 것은 핵심 흐름의 ERD·명세·제약·트랜잭션 및 테스트 시나리오다. 프로젝트의 '초기 ERD와 Flyway 마이그레이션 설계' 업무 전체를 완료한 것은 아니다.

- 이번 범위: 출품·조건 스냅샷·경매·입찰·낙찰·거래 생성·Outbox·중복 요청과 동시성 설계안
- 다음 범위: 회원·인증, 거래 요청·완료 근거, 후기·신고·귀책·신뢰도·제재 이력의 상세 모델
- 이어서 할 일: 최종 자료형·키·제약·콜레이션·인덱스 확정, 서비스별 Flyway 초기 DDL 작성
- 실제 검증: 빈 DB 마이그레이션·제약 위반 테스트·복수 연결 동시성 테스트·재시도 및 장애 테스트

실제 DB를 띄우거나 SQL을 적용하지 않았으며 아직 성능이나 정합성이 실측으로 보장됐다고 주장하지 않는다.
