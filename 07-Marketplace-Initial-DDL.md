# 07. Marketplace 초기 DDL

- 작성일: 2026-10-20
- 대상: MySQL 8.4 / InnoDB, 비어 있는 Marketplace 전용 스키마
- 상태: 최초 적용 전 초안. SQL 정적 검사 통과, 실제 MySQL·Flyway 실행 검증 전
- 상세 모델: [거래·후기·신고·제재](06-Trade-Review-Report-and-Sanction-Model), [핵심 경매 ERD](05-Auction-Core-ERD-and-Transactions)

## 1. 적용 범위와 주의

아래 SQL은 Marketplace의 Flyway 초기 마이그레이션 `V1__create_marketplace_schema.sql` 초안이다. 출품부터 거래·후기·신고·점수·거래 기능 제한까지 29개 테이블을 포함한다. 회원·인증과 알림의 독립 스키마, MongoDB·Redis·스키마 및 계정 생성은 포함하지 않는다.

로컬 원본은 블로그 저장소의 `assets/project/price-maegyeong/database/marketplace/db/migration/`에 두었다. 애플리케이션 저장소가 만들어지면 Marketplace의 `src/main/resources/db/migration/`로 옮긴다. 블로그 글과 SQL은 아직 커밋·배포하지 않았다.

DB와 애플리케이션의 UTC 세션·엄격한 SQL 모드는 환경에서 구성한다. DATETIME(6) 자체가 UTC 변환을 보장하지 않는다. 기존·공유·운영 DB에 바로 적용하지 않는다. 비어 있는 격리된 로컬 테스트 스키마에만 적용한 뒤 Flyway info/validate/migrate, 재실행, 제약 위반·다중 연결 테스트를 진행한다.

여러 MySQL DDL 문장을 파일 전체 트랜잭션으로 롤백할 수 있다고 가정하지 않는다. 중간 실패 시 이미 생성된 구조를 확인하고 테스트 스키마의 복구·재생성을 판단한다. 공유 DB 삭제나 무조건적인 repair는 수행하지 않는다. [MySQL implicit commit 문서](https://dev.mysql.com/doc/refman/8.4/en/implicit-commit.html)

처음 영속 환경에 적용한 뒤에는 V1을 고치지 않고 V2 이상을 추가한다. 이 미적용 초안은 실제 실행 검증 과정에서 수정할 수 있다. [Flyway versioned migrations](https://documentation.red-gate.com/fd/versioned-migrations-273973333.html)

## 2. 제약과 업무 검증의 경계

- 회원 ID는 값으로 참조하며 회원 DB의 FK/JOIN을 만들지 않는다.
- 복합 FK는 같은 Marketplace의 명시적 유일 키를 참조한다. 삭제 CASCADE는 없다.
- 활성 슬롯은 진행 중 1 / 해결 이력 NULL이며 유일성·상태 CHECK를 함께 쓴다.
- 권한·실제 당사자·상태 전이·30일/90일 집계·후기 기한은 소유 모듈에서도 검증한다.
- 업무 금액 상한, 90일 기준 시각, 늦은 신고 정정, 평가 항목, 보관 기간은 임의의 자동 정책으로 고정하지 않는다.
- 판정·점수·후기 수정·상태 이력의 불변성은 애플리케이션 쓰기 경로·권한도 필요하다.

CHECK는 다른 행 조회나 현재 시각 기반 업무 규칙을 대신하지 않는다. [MySQL CHECK](https://dev.mysql.com/doc/refman/8.4/en/create-table-check-constraints.html), [MySQL Foreign Keys](https://dev.mysql.com/doc/refman/8.4/en/create-table-foreign-keys.html)

## 3. 마이그레이션 전문

```sql
-- Target: MySQL 8.4, InnoDB. Initial, unapplied Marketplace migration.
-- Provision an empty service-owned schema and UTC sessions outside this migration.
-- No auth-schema foreign keys, destructive statements, users, or credentials.
-- Keep this unapplied draft editable; after first application, add V2+ instead.

CREATE TABLE categories (
    id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    parent_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NULL,
    name VARCHAR(100) NOT NULL,
    enabled BOOLEAN NOT NULL DEFAULT TRUE,
    PRIMARY KEY (id),
    KEY ix_categories_parent (parent_id),
    CONSTRAINT fk_categories_parent FOREIGN KEY (parent_id) REFERENCES categories (id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE trading_actor_gate (
    member_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    listing_restricted BOOLEAN NOT NULL DEFAULT FALSE,
    bidding_restricted BOOLEAN NOT NULL DEFAULT FALSE,
    version BIGINT NOT NULL DEFAULT 0,
    initialized_at DATETIME(6) NOT NULL,
    updated_at DATETIME(6) NOT NULL,
    PRIMARY KEY (member_id),
    CONSTRAINT ck_actor_gate_flags CHECK (listing_restricted IN (0, 1) AND bidding_restricted IN (0, 1)),
    CONSTRAINT ck_actor_gate_version CHECK (version >= 0)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE listings (
    id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    seller_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    category_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    title VARCHAR(200) NOT NULL,
    description TEXT NOT NULL,
    item_condition VARCHAR(16) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    delivery_methods JSON NOT NULL,
    shipping_fee BIGINT NULL,
    shipping_fee_payer VARCHAR(16) CHARACTER SET ascii COLLATE ascii_bin NULL,
    previous_listing_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NULL,
    created_at DATETIME(6) NOT NULL,
    updated_at DATETIME(6) NOT NULL,
    PRIMARY KEY (id),
    KEY ix_listings_seller (seller_id, created_at, id),
    KEY ix_listings_category (category_id, created_at, id),
    CONSTRAINT fk_listings_category FOREIGN KEY (category_id) REFERENCES categories (id),
    CONSTRAINT fk_listings_previous FOREIGN KEY (previous_listing_id) REFERENCES listings (id),
    CONSTRAINT ck_listings_condition CHECK (item_condition IN ('NEW', 'USED')),
    CONSTRAINT ck_listings_shipping CHECK (shipping_fee IS NULL OR shipping_fee >= 0),
    CONSTRAINT ck_listings_payer CHECK (shipping_fee_payer IS NULL OR shipping_fee_payer IN ('SELLER', 'BUYER'))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE listing_images (
    id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    listing_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    storage_key VARCHAR(512) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    sort_order INT NOT NULL,
    created_at DATETIME(6) NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_listing_image_order (listing_id, sort_order),
    CONSTRAINT fk_listing_images_listing FOREIGN KEY (listing_id) REFERENCES listings (id),
    CONSTRAINT ck_listing_images_order CHECK (sort_order >= 0)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE auctions (
    id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    listing_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    seller_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    status VARCHAR(16) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    start_price BIGINT NOT NULL,
    min_increment BIGINT NOT NULL,
    started_at DATETIME(6) NULL,
    initial_ends_at DATETIME(6) NULL,
    ends_at DATETIME(6) NULL,
    highest_bid_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NULL,
    highest_bidder_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NULL,
    highest_amount BIGINT NULL,
    accepted_bid_count BIGINT NOT NULL DEFAULT 0,
    version BIGINT NOT NULL DEFAULT 0,
    closed_at DATETIME(6) NULL,
    created_at DATETIME(6) NOT NULL,
    updated_at DATETIME(6) NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_auctions_listing (listing_id),
    KEY ix_auctions_due (status, ends_at, id),
    KEY ix_auctions_seller (seller_id, created_at, id),
    CONSTRAINT fk_auctions_listing FOREIGN KEY (listing_id) REFERENCES listings (id),
    CONSTRAINT ck_auctions_status CHECK (status IN ('DRAFT', 'OPEN', 'AWARDED', 'UNSOLD', 'CANCELED')),
    CONSTRAINT ck_auctions_price CHECK (start_price >= 100 AND min_increment >= 100 AND MOD(min_increment, 100) = 0),
    CONSTRAINT ck_auctions_counters CHECK (accepted_bid_count >= 0 AND version >= 0),
    CONSTRAINT ck_auctions_highest CHECK (
        (highest_bid_id IS NULL AND highest_bidder_id IS NULL AND highest_amount IS NULL)
        OR (highest_bid_id IS NOT NULL AND highest_bidder_id IS NOT NULL AND highest_amount IS NOT NULL AND highest_amount > 0)
    ),
    CONSTRAINT ck_auctions_initial_period CHECK (
        (started_at IS NULL AND initial_ends_at IS NULL AND ends_at IS NULL)
        OR (started_at IS NOT NULL AND initial_ends_at IS NOT NULL AND ends_at IS NOT NULL
            AND initial_ends_at >= started_at + INTERVAL 1 HOUR
            AND initial_ends_at <= started_at + INTERVAL 7 DAY AND ends_at >= initial_ends_at)
    ),
    CONSTRAINT ck_auctions_started CHECK (status IN ('DRAFT', 'CANCELED') OR started_at IS NOT NULL),
    CONSTRAINT ck_auctions_closed CHECK (
        (status IN ('DRAFT', 'OPEN') AND closed_at IS NULL)
        OR (status IN ('AWARDED', 'UNSOLD', 'CANCELED') AND closed_at IS NOT NULL)
    )
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE auction_terms (
    auction_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    schema_version INT NOT NULL,
    terms_snapshot JSON NOT NULL,
    frozen_at DATETIME(6) NOT NULL,
    PRIMARY KEY (auction_id),
    CONSTRAINT fk_auction_terms_auction FOREIGN KEY (auction_id) REFERENCES auctions (id),
    CONSTRAINT ck_auction_terms_version CHECK (schema_version > 0)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE bids (
    id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    auction_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    bidder_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    amount BIGINT NOT NULL,
    accepted_seq BIGINT NOT NULL,
    accepted_at DATETIME(6) NOT NULL,
    validity VARCHAR(16) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    invalidated_at DATETIME(6) NULL,
    invalidated_by CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NULL,
    invalidation_reason TEXT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_bids_sequence (auction_id, accepted_seq),
    UNIQUE KEY uq_bids_auction_id (auction_id, id),
    KEY ix_bids_valid_price (auction_id, validity, amount DESC, accepted_seq),
    KEY ix_bids_bidder (bidder_id, accepted_at, id),
    CONSTRAINT fk_bids_auction FOREIGN KEY (auction_id) REFERENCES auctions (id),
    CONSTRAINT ck_bids_amount CHECK (amount > 0 AND accepted_seq > 0),
    CONSTRAINT ck_bids_validity CHECK (
        (validity = 'VALID' AND invalidated_at IS NULL AND invalidated_by IS NULL AND invalidation_reason IS NULL)
        OR (validity = 'INVALID' AND invalidated_at IS NOT NULL AND invalidated_by IS NOT NULL AND invalidation_reason IS NOT NULL)
    )
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE auction_awards (
    id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    auction_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    winning_bid_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    seller_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    buyer_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    final_price BIGINT NOT NULL,
    awarded_at DATETIME(6) NOT NULL,
    validity VARCHAR(16) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    voided_at DATETIME(6) NULL,
    voided_by CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NULL,
    void_reason TEXT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_awards_auction (auction_id),
    CONSTRAINT fk_awards_winning_bid FOREIGN KEY (auction_id, winning_bid_id) REFERENCES bids (auction_id, id),
    CONSTRAINT ck_awards_parties CHECK (seller_id <> buyer_id AND final_price > 0),
    CONSTRAINT ck_awards_validity CHECK (
        (validity = 'VALID' AND voided_at IS NULL AND voided_by IS NULL AND void_reason IS NULL)
        OR (validity = 'VOID' AND voided_at IS NOT NULL AND voided_by IS NOT NULL AND void_reason IS NOT NULL)
    )
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE deals (
    id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    award_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    seller_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    buyer_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    status VARCHAR(24) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    completion_basis VARCHAR(24) CHARACTER SET ascii COLLATE ascii_bin NULL,
    completed_at DATETIME(6) NULL,
    review_deadline_at DATETIME(6) NULL,
    cancellation_basis VARCHAR(24) CHARACTER SET ascii COLLATE ascii_bin NULL,
    canceled_at DATETIME(6) NULL,
    first_contact_reminded_at DATETIME(6) NULL,
    version BIGINT NOT NULL DEFAULT 0,
    created_at DATETIME(6) NOT NULL,
    updated_at DATETIME(6) NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_deals_award (award_id),
    KEY ix_deals_seller (seller_id, created_at, id),
    KEY ix_deals_buyer (buyer_id, created_at, id),
    KEY ix_deals_review_due (status, review_deadline_at, id),
    CONSTRAINT fk_deals_award FOREIGN KEY (award_id) REFERENCES auction_awards (id),
    CONSTRAINT ck_deals_parties CHECK (seller_id <> buyer_id AND version >= 0),
    CONSTRAINT ck_deals_status CHECK (status IN ('IN_PROGRESS', 'COMPLETION_PENDING', 'CANCELLATION_PENDING', 'IN_REVIEW', 'COMPLETED', 'CANCELED')),
    CONSTRAINT ck_deals_completion CHECK (
        (status = 'COMPLETED' AND completion_basis IS NOT NULL AND completion_basis IN ('MUTUAL', 'NO_OBJECTION', 'OPERATOR')
            AND completed_at IS NOT NULL AND review_deadline_at IS NOT NULL
            AND review_deadline_at = completed_at + INTERVAL 14 DAY)
        OR (status <> 'COMPLETED' AND completion_basis IS NULL AND completed_at IS NULL AND review_deadline_at IS NULL)
    ),
    CONSTRAINT ck_deals_cancellation CHECK (
        (status = 'CANCELED' AND cancellation_basis IS NOT NULL AND cancellation_basis IN ('MUTUAL', 'OPERATOR', 'AWARD_VOID') AND canceled_at IS NOT NULL)
        OR (status <> 'CANCELED' AND cancellation_basis IS NULL AND canceled_at IS NULL)
    )
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE deal_requests (
    id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    deal_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    request_type VARCHAR(16) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    requester_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    recipient_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    reason TEXT NOT NULL,
    status VARCHAR(24) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    active_slot TINYINT NULL,
    requested_at DATETIME(6) NOT NULL,
    auto_due_at DATETIME(6) NULL,
    responded_at DATETIME(6) NULL,
    resolved_at DATETIME(6) NULL,
    resolution_reason TEXT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_deal_requests_active (deal_id, active_slot),
    KEY ix_deal_requests_due (status, auto_due_at, id),
    CONSTRAINT fk_deal_requests_deal FOREIGN KEY (deal_id) REFERENCES deals (id),
    CONSTRAINT ck_deal_requests_parties CHECK (requester_id <> recipient_id),
    CONSTRAINT ck_deal_requests_type CHECK (request_type IN ('COMPLETE', 'CANCEL')),
    CONSTRAINT ck_deal_requests_status CHECK (status IN ('PENDING', 'ACCEPTED', 'DECLINED', 'SUPERSEDED', 'REVIEW', 'AUTO_APPLIED')),
    CONSTRAINT ck_deal_requests_active CHECK (
        (status = 'PENDING' AND active_slot IS NOT NULL AND active_slot = 1 AND resolved_at IS NULL)
        OR (status <> 'PENDING' AND active_slot IS NULL AND resolved_at IS NOT NULL)
    ),
    CONSTRAINT ck_deal_requests_due CHECK (
        (request_type = 'COMPLETE' AND auto_due_at IS NOT NULL AND auto_due_at = requested_at + INTERVAL 7 DAY)
        OR (request_type = 'CANCEL' AND auto_due_at IS NULL)
    ),
    CONSTRAINT ck_deal_requests_auto CHECK (status <> 'AUTO_APPLIED' OR request_type = 'COMPLETE')
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE response_requests (
    id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    deal_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    requester_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    recipient_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    status VARCHAR(24) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    active_slot TINYINT NULL,
    requested_at DATETIME(6) NOT NULL,
    remind_due_at DATETIME(6) NOT NULL,
    review_due_at DATETIME(6) NOT NULL,
    reminded_at DATETIME(6) NULL,
    response_type VARCHAR(16) CHARACTER SET ascii COLLATE ascii_bin NULL,
    response_body TEXT NULL,
    responded_at DATETIME(6) NULL,
    closed_at DATETIME(6) NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_response_requests_active (deal_id, active_slot),
    KEY ix_response_requests_due (status, review_due_at, id),
    CONSTRAINT fk_response_requests_deal FOREIGN KEY (deal_id) REFERENCES deals (id),
    CONSTRAINT ck_response_requests_parties CHECK (requester_id <> recipient_id),
    CONSTRAINT ck_response_requests_status CHECK (status IN ('PENDING', 'REVIEW_REQUIRED', 'RESPONDED', 'CLOSED')),
    CONSTRAINT ck_response_requests_active CHECK (
        (status IN ('PENDING', 'REVIEW_REQUIRED') AND active_slot IS NOT NULL AND active_slot = 1 AND closed_at IS NULL)
        OR (status IN ('RESPONDED', 'CLOSED') AND active_slot IS NULL AND closed_at IS NOT NULL)
    ),
    CONSTRAINT ck_response_requests_times CHECK (remind_due_at = requested_at + INTERVAL 24 HOUR AND review_due_at = requested_at + INTERVAL 48 HOUR),
    CONSTRAINT ck_response_requests_answer CHECK (
        (responded_at IS NULL AND response_type IS NULL AND response_body IS NULL)
        OR (responded_at IS NOT NULL AND response_type IS NOT NULL AND response_type IN ('CONTINUE', 'CANCEL', 'DISPUTE') AND response_body IS NOT NULL)
    )
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE dispute_cases (
    id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    deal_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    status VARCHAR(16) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    active_slot TINYINT NULL,
    case_phase VARCHAR(16) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    opened_at DATETIME(6) NOT NULL,
    closed_at DATETIME(6) NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_disputes_active (deal_id, active_slot),
    UNIQUE KEY uq_disputes_deal_id (deal_id, id),
    KEY ix_disputes_queue (status, opened_at, id),
    CONSTRAINT fk_disputes_deal FOREIGN KEY (deal_id) REFERENCES deals (id),
    CONSTRAINT ck_disputes_phase CHECK (case_phase IN ('ONGOING', 'POST_CLOSE')),
    CONSTRAINT ck_disputes_status CHECK (
        (status = 'OPEN' AND active_slot IS NOT NULL AND active_slot = 1 AND closed_at IS NULL)
        OR (status = 'CLOSED' AND active_slot IS NULL AND closed_at IS NOT NULL)
    )
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE dispute_decisions (
    id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    case_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    revision INT NOT NULL,
    outcome VARCHAR(24) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    operator_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    reason TEXT NOT NULL,
    evidence_summary JSON NOT NULL,
    decided_at DATETIME(6) NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_dispute_decisions_revision (case_id, revision),
    CONSTRAINT fk_dispute_decisions_case FOREIGN KEY (case_id) REFERENCES dispute_cases (id),
    CONSTRAINT ck_dispute_decisions_revision CHECK (revision > 0),
    CONSTRAINT ck_dispute_decisions_outcome CHECK (outcome IN ('RESUME', 'COMPLETE', 'CANCEL', 'NO_CHANGE'))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE reviews (
    id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    deal_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    reviewer_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    reviewee_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    body TEXT NOT NULL,
    evaluation_schema_version INT NOT NULL,
    evaluation JSON NOT NULL,
    revision INT NOT NULL,
    visibility VARCHAR(16) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    submitted_at DATETIME(6) NOT NULL,
    updated_at DATETIME(6) NOT NULL,
    published_at DATETIME(6) NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_reviews_author (deal_id, reviewer_id),
    UNIQUE KEY uq_reviews_deal_id (deal_id, id),
    KEY ix_reviews_public (reviewee_id, visibility, published_at, id),
    CONSTRAINT fk_reviews_deal FOREIGN KEY (deal_id) REFERENCES deals (id),
    CONSTRAINT ck_reviews_parties CHECK (reviewer_id <> reviewee_id),
    CONSTRAINT ck_reviews_version CHECK (revision > 0 AND evaluation_schema_version > 0),
    CONSTRAINT ck_reviews_visibility CHECK (visibility IN ('HELD', 'PUBLIC', 'HIDDEN')),
    CONSTRAINT ck_reviews_published CHECK (
        (visibility = 'HELD' AND published_at IS NULL)
        OR (visibility = 'PUBLIC' AND published_at IS NOT NULL)
        OR visibility = 'HIDDEN'
    )
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE review_revisions (
    id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    review_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    revision INT NOT NULL,
    body TEXT NOT NULL,
    evaluation_schema_version INT NOT NULL,
    evaluation JSON NOT NULL,
    actor_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    reason TEXT NOT NULL,
    occurred_at DATETIME(6) NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_review_revisions (review_id, revision),
    CONSTRAINT fk_review_revisions_review FOREIGN KEY (review_id) REFERENCES reviews (id),
    CONSTRAINT ck_review_revisions_version CHECK (revision > 0 AND evaluation_schema_version > 0)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE reports (
    id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    reporter_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    target_type VARCHAR(16) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    listing_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NULL,
    deal_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NULL,
    review_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NULL,
    case_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NULL,
    reason_code VARCHAR(48) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    statement TEXT NOT NULL,
    status VARCHAR(16) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    submitted_at DATETIME(6) NOT NULL,
    resolved_at DATETIME(6) NULL,
    resolution_reason TEXT NULL,
    PRIMARY KEY (id),
    KEY ix_reports_queue (status, submitted_at, id),
    KEY ix_reports_case (case_id, submitted_at, id),
    CONSTRAINT fk_reports_listing FOREIGN KEY (listing_id) REFERENCES listings (id),
    CONSTRAINT fk_reports_deal FOREIGN KEY (deal_id) REFERENCES deals (id),
    CONSTRAINT fk_reports_review FOREIGN KEY (deal_id, review_id) REFERENCES reviews (deal_id, id),
    CONSTRAINT fk_reports_case FOREIGN KEY (deal_id, case_id) REFERENCES dispute_cases (deal_id, id),
    CONSTRAINT ck_reports_target CHECK (
        (target_type = 'LISTING' AND listing_id IS NOT NULL AND deal_id IS NULL AND review_id IS NULL AND case_id IS NULL)
        OR (target_type = 'DEAL' AND listing_id IS NULL AND deal_id IS NOT NULL AND review_id IS NULL)
        OR (target_type = 'REVIEW' AND listing_id IS NULL AND deal_id IS NOT NULL AND review_id IS NOT NULL)
    ),
    CONSTRAINT ck_reports_status CHECK (
        (status IN ('RECEIVED', 'IN_REVIEW') AND resolved_at IS NULL)
        OR (status IN ('RESOLVED', 'DISMISSED') AND resolved_at IS NOT NULL AND resolution_reason IS NOT NULL)
    )
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE report_evidence (
    id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    report_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    evidence_type VARCHAR(16) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    storage_key VARCHAR(512) CHARACTER SET ascii COLLATE ascii_bin NULL,
    chat_message_id VARCHAR(128) CHARACTER SET ascii COLLATE ascii_bin NULL,
    content_sha256 CHAR(64) CHARACTER SET ascii COLLATE ascii_bin NULL,
    submitted_by CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    submitted_at DATETIME(6) NOT NULL,
    PRIMARY KEY (id),
    KEY ix_evidence_report (report_id, submitted_at, id),
    CONSTRAINT fk_evidence_report FOREIGN KEY (report_id) REFERENCES reports (id),
    CONSTRAINT ck_evidence_type CHECK (
        (evidence_type = 'FILE' AND storage_key IS NOT NULL AND content_sha256 IS NOT NULL AND chat_message_id IS NULL)
        OR (evidence_type = 'CHAT_REFERENCE' AND storage_key IS NULL AND chat_message_id IS NOT NULL)
    )
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE failure_findings (
    id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    deal_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    member_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    status VARCHAR(16) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    revision INT NOT NULL,
    first_confirmed_at DATETIME(6) NULL,
    count_basis_at DATETIME(6) NULL,
    updated_at DATETIME(6) NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_failure_findings_party (deal_id, member_id),
    UNIQUE KEY uq_failure_findings_member_id (member_id, id),
    KEY ix_failure_findings_count (member_id, status, count_basis_at, id),
    CONSTRAINT fk_failure_findings_deal FOREIGN KEY (deal_id) REFERENCES deals (id),
    CONSTRAINT ck_failure_findings_status CHECK (status IN ('CONFIRMED', 'REVERSED', 'UNDETERMINED')),
    CONSTRAINT ck_failure_findings_revision CHECK (revision > 0),
    CONSTRAINT ck_failure_findings_dates CHECK (
        (first_confirmed_at IS NULL AND count_basis_at IS NULL AND status = 'UNDETERMINED')
        OR (first_confirmed_at IS NOT NULL AND count_basis_at IS NOT NULL)
    )
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE failure_decisions (
    id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    finding_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    case_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    revision INT NOT NULL,
    outcome VARCHAR(16) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    operator_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    reason TEXT NOT NULL,
    policy_version VARCHAR(48) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    decided_at DATETIME(6) NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_failure_decisions_revision (finding_id, revision),
    CONSTRAINT fk_failure_decisions_finding FOREIGN KEY (finding_id) REFERENCES failure_findings (id),
    CONSTRAINT fk_failure_decisions_case FOREIGN KEY (case_id) REFERENCES dispute_cases (id),
    CONSTRAINT ck_failure_decisions_revision CHECK (revision > 0),
    CONSTRAINT ck_failure_decisions_outcome CHECK (outcome IN ('CONFIRMED', 'REVERSED', 'UNDETERMINED'))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE trust_accounts (
    member_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    score INT NOT NULL DEFAULT 50,
    last_event_seq BIGINT NOT NULL DEFAULT 0,
    version BIGINT NOT NULL DEFAULT 0,
    initialized_at DATETIME(6) NOT NULL,
    updated_at DATETIME(6) NOT NULL,
    PRIMARY KEY (member_id),
    CONSTRAINT ck_trust_accounts_score CHECK (score BETWEEN 0 AND 100),
    CONSTRAINT ck_trust_accounts_version CHECK (last_event_seq >= 0 AND version >= 0)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE trust_pair_gates (
    member_low_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    member_high_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    last_credited_at DATETIME(6) NULL,
    last_credited_deal_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NULL,
    version BIGINT NOT NULL DEFAULT 0,
    PRIMARY KEY (member_low_id, member_high_id),
    CONSTRAINT fk_trust_pair_deal FOREIGN KEY (last_credited_deal_id) REFERENCES deals (id),
    CONSTRAINT ck_trust_pair_order CHECK (member_low_id < member_high_id AND version >= 0),
    CONSTRAINT ck_trust_pair_credit CHECK (
        (last_credited_at IS NULL AND last_credited_deal_id IS NULL)
        OR (last_credited_at IS NOT NULL AND last_credited_deal_id IS NOT NULL)
    )
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE trust_score_events (
    id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    member_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    member_seq BIGINT NOT NULL,
    source_key VARCHAR(160) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    event_type VARCHAR(24) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    raw_delta INT NOT NULL,
    deal_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    failure_decision_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NULL,
    reverses_event_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NULL,
    occurred_at DATETIME(6) NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_trust_events_sequence (member_id, member_seq),
    UNIQUE KEY uq_trust_events_source (member_id, source_key),
    UNIQUE KEY uq_trust_events_reversal (reverses_event_id),
    UNIQUE KEY uq_trust_events_member_id (member_id, id),
    CONSTRAINT fk_trust_events_account FOREIGN KEY (member_id) REFERENCES trust_accounts (member_id),
    CONSTRAINT fk_trust_events_deal FOREIGN KEY (deal_id) REFERENCES deals (id),
    CONSTRAINT fk_trust_events_decision FOREIGN KEY (failure_decision_id) REFERENCES failure_decisions (id),
    CONSTRAINT fk_trust_events_reversed FOREIGN KEY (member_id, reverses_event_id) REFERENCES trust_score_events (member_id, id),
    CONSTRAINT ck_trust_events_sequence CHECK (member_seq > 0),
    CONSTRAINT ck_trust_events_type CHECK (
        (event_type = 'MUTUAL_COMPLETION' AND raw_delta = 1 AND failure_decision_id IS NULL AND reverses_event_id IS NULL)
        OR (event_type = 'CONFIRMED_FAILURE' AND raw_delta = -5 AND failure_decision_id IS NOT NULL AND reverses_event_id IS NULL)
        OR (event_type = 'REVOKE' AND raw_delta = 0 AND reverses_event_id IS NOT NULL)
    )
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE enforcement_decisions (
    id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    member_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    failure_decision_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    outcome VARCHAR(24) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    confirmed_count INT NOT NULL,
    basis_snapshot JSON NOT NULL,
    policy_version VARCHAR(48) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    decided_at DATETIME(6) NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_enforcement_source (member_id, failure_decision_id),
    UNIQUE KEY uq_enforcement_member_id (member_id, id),
    CONSTRAINT fk_enforcement_decision FOREIGN KEY (failure_decision_id) REFERENCES failure_decisions (id),
    CONSTRAINT ck_enforcement_outcome CHECK (outcome IN ('WARNING', 'FINAL_WARNING', 'RESTRICT', 'REVIEW_RESTRICTION', 'NO_CHANGE')),
    CONSTRAINT ck_enforcement_count CHECK (confirmed_count >= 0)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE trading_restrictions (
    id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    member_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    enforcement_decision_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    status VARCHAR(16) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    active_slot TINYINT NULL,
    imposed_at DATETIME(6) NOT NULL,
    released_at DATETIME(6) NULL,
    released_by CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NULL,
    release_reason TEXT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_restrictions_active (member_id, active_slot),
    UNIQUE KEY uq_restrictions_source (enforcement_decision_id),
    KEY ix_restrictions_member (member_id, imposed_at, id),
    CONSTRAINT fk_restrictions_gate FOREIGN KEY (member_id) REFERENCES trading_actor_gate (member_id),
    CONSTRAINT fk_restrictions_basis FOREIGN KEY (member_id, enforcement_decision_id) REFERENCES enforcement_decisions (member_id, id),
    CONSTRAINT ck_restrictions_active CHECK (
        (status = 'ACTIVE' AND active_slot IS NOT NULL AND active_slot = 1 AND released_at IS NULL AND released_by IS NULL AND release_reason IS NULL)
        OR (status = 'RELEASED' AND active_slot IS NULL AND released_at IS NOT NULL AND released_by IS NOT NULL AND release_reason IS NOT NULL)
    )
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE restriction_release_requests (
    id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    restriction_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    requester_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    request_kind VARCHAR(16) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    explanation TEXT NOT NULL,
    dispute_progress TEXT NOT NULL,
    prevention_plan TEXT NOT NULL,
    status VARCHAR(16) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    active_slot TINYINT NULL,
    requested_at DATETIME(6) NOT NULL,
    decided_at DATETIME(6) NULL,
    decided_by CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NULL,
    decision_reason TEXT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_release_requests_active (restriction_id, active_slot),
    KEY ix_release_requests_queue (status, requested_at, id),
    CONSTRAINT fk_release_requests_restriction FOREIGN KEY (restriction_id) REFERENCES trading_restrictions (id),
    CONSTRAINT ck_release_requests_kind CHECK (request_kind IN ('APPEAL', 'READMISSION')),
    CONSTRAINT ck_release_requests_status CHECK (
        (status = 'PENDING' AND active_slot IS NOT NULL AND active_slot = 1 AND decided_at IS NULL AND decided_by IS NULL AND decision_reason IS NULL)
        OR (status IN ('APPROVED', 'REJECTED') AND active_slot IS NULL AND decided_at IS NOT NULL AND decided_by IS NOT NULL AND decision_reason IS NOT NULL)
    )
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE command_receipts (
    id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    actor_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    operation VARCHAR(64) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    request_key VARCHAR(128) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    request_hash CHAR(64) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    result_snapshot JSON NOT NULL,
    created_at DATETIME(6) NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_command_receipts_key (actor_id, operation, request_key)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE outbox_events (
    event_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    aggregate_type VARCHAR(48) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    aggregate_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    aggregate_version BIGINT NOT NULL,
    event_type VARCHAR(64) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    dedup_key VARCHAR(191) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    payload JSON NOT NULL,
    occurred_at DATETIME(6) NOT NULL,
    published_at DATETIME(6) NULL,
    attempts INT NOT NULL DEFAULT 0,
    next_attempt_at DATETIME(6) NOT NULL,
    PRIMARY KEY (event_id),
    UNIQUE KEY uq_outbox_dedup (dedup_key),
    KEY ix_outbox_pending (published_at, next_attempt_at, event_id),
    CONSTRAINT ck_outbox_counters CHECK (aggregate_version >= 0 AND attempts >= 0)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE inbox_events (
    consumer_name VARCHAR(64) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    event_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    payload_sha256 CHAR(64) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    processed_at DATETIME(6) NOT NULL,
    PRIMARY KEY (consumer_name, event_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE state_transition_history (
    id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    aggregate_type VARCHAR(48) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    aggregate_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    aggregate_version BIGINT NOT NULL,
    from_status VARCHAR(32) CHARACTER SET ascii COLLATE ascii_bin NULL,
    to_status VARCHAR(32) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    actor_type VARCHAR(16) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    actor_id CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NULL,
    reason TEXT NOT NULL,
    occurred_at DATETIME(6) NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_state_history_version (aggregate_type, aggregate_id, aggregate_version),
    KEY ix_state_history_time (aggregate_type, aggregate_id, occurred_at, id),
    CONSTRAINT ck_state_history_actor CHECK (
        (actor_type = 'SYSTEM' AND actor_id IS NULL)
        OR (actor_type IN ('MEMBER', 'OPERATOR') AND actor_id IS NOT NULL)
    ),
    CONSTRAINT ck_state_history_version CHECK (aggregate_version >= 0)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

## 4. 검증 기록

- 정적 실행: node-sql-parser 5.4.0의 MySQL 문법 파싱과 AST 기반 테이블·컬럼·선행 생성 순서·FK 자료형/콜레이션·유일 참조 키·핵심 멱등 키 검사.
- 결과: CREATE TABLE 29개, FK 32개, CHECK 64개, UNIQUE KEY 29개. PK는 별도.
- 미실행: 실제 MySQL 8.4의 DDL 수용·CHECK·NULL 유일성·복합 FK·Flyway 마이그레이션과 다중 연결 동시성 테스트.
- 현재 환경에서 Docker·MySQL·Flyway 실행 환경은 확인되지 않았다. 파서 통과를 DB 실행 성공으로 표현하지 않는다.

전체 ERD/Flyway 업무는 회원·인증 상세 모델·초기 DDL과 실제 마이그레이션 검증이 남아 있어 진행 중이다.

