## 입출력과 도메인 규칙
| 단계 | 도메인 규칙/제약 | 프론트에 보여줄 출력 | 백엔드가 받아야할 입력 |
| :--- | :--- | :--- | :--- |
| **잔액 확인** | 숫자만 가능, 음수 불가 | point | user_id |
| **포인트 충전** | 숫자만 가능, 음수 불가 | after_point | user_id, paying_point |
| **공연 검색** | 글자 수 제한 | [show_name] | show_name or singer |
| **공연 리스트** | | [show_info] | show_name or singer |
| **공연 세부 정보** | | show_info | show_id |
| **대기 번호** | | waiting_num | user_id, show_id, waiting_start_time |
| **예매 진행** | 필수 선택 | show_name, time, person, seat | show_id, time, person, seat |
| **예매 결제** | | after_point | user_id, show_id, price |
| **예매 리스트** | | [reservation_show_name] | user_id |
| **예매 세부 정보** | | show_info, reservation_info | user_id, reservation_id |

## API 초안
| 동작 | 메서드 / 엔드포인트 | 요청 (Header/Body) | 응답 (핵심) | 에러 |
| :--- | :--- | :--- | :--- | :--- |
| **(유저) 포인트 조회** | `GET` <br> `/users/{id}/points` | - | `id`, `user_id`, `point`<br>`updated_at`<br>`result_code`, `message` | **404** 없는 유저<br>**401** 인증 실패<br>**500** 서버 오류 |
| **(유저) 포인트 충전** | `POST` <br> `/users/{id}/points/charge` | `amount`, `pay_form` | `id`, `user_id`, `after_point`<br>`pay_form`<br>`updated_at`<br>`result_code`, `message` | **404** 없는 유저<br>**422** 충전 불가(한도 등)<br>**400** 잘못된 금액<br>**401** 인증 실패<br>**500** 서버 오류 |
| **(유저) 포인트 내역 저장** | `POST` <br> `/users/{id}/points/history` | `amount` | `id`, `user_id`, `amount`<br>`type_enum` (use/charge)<br>`show_id`, `show_name` (use인 경우)<br>`date` (사용/충전일)<br>`result_code`, `message` | **404** 없는 유저<br>**400** 잘못된 요청<br>**401** 인증 실패<br>**500** 서버 오류 |
| **(유저) 포인트 내역 조회** | `GET` <br> `/users/{id}/points/history` | - | `user_id`, `current_point`<br>`result_code`, `message`<br>**[histories]**<br>- `id`, `amount`, `type`<br>- `show_id`, `show_name`<br>- `created_at` | **404** 없는 유저<br>**401** 인증 실패<br>**500** 서버 오류 |
| **공연 리스트 조회** | `GET` <br> `/shows` | - | `count`, `result_code`, `message`<br>**[shows_list]**<br>- `id`, `show_id`, `show_image`<br>- `show_name`, `singer`<br>- `show_date`, `running_time`<br>- `reserve_date` | **500** 서버 오류 |
| **공연 세부 조회** | `GET` <br> `/shows/{show_id}` | - | `id`, `show_id`, `show_name`<br>`show_image`, `show_date`<br>`show_time`, `singer`<br>`running_time`, `reserve_date`<br>`price`, `notice`, `details`<br>`show_status`<br>`result_code`, `message` | **404** 없는 공연<br>**500** 서버 오류 |
| **공연 검색** | `GET` <br> `/shows/search?keyword=` | (Query Param) `keyword` | `result_code`, `message`<br>**[data]**<br>- `show_id`, `show_name`<br>- `singer`, `show_image` | **400** 잘못된 검색<br>**500** 서버 오류<br>**200** 검색 결과 없음 (빈 배열) |
| **대기열 입장** | `POST` <br> `/queue` | **[Header]**<br>`Authorization: Bearer {accessToken}` | `rank`<br>`left_rank`<br>`waiting_token` | **401** 토큰 누락/만료<br>**500** 서버 오류 |
| **대기 순번 조회** | `GET` <br> `/queue/rank` | **[Header]**<br>`Authorization: Bearer {waitingToken}` | `rank`<br>`left_rank`<br>`allowed` (진입 허용 여부) | **400** 토큰 누락<br>**401** 토큰 위변조/만료<br>**500** 서버 오류 |
| **예매 진행** | `POST` <br> `/reservations/{id}` | **[Header]** `{accessToken, waitingToken}`<br>**[Body]** `show_id`, `date`, `time`<br>`person`, `seat`<br>`reservation_name`, `phone_num`<br>`discount_enum`, `pay_form` | `id`, `show_id`, `show_name`<br>`reservation_id`, `reservation_name`<br>`created_at`, `updated_at`<br>`result_code`, `message` | **404** 유저/공연 없음<br>**400** 잘못된 데이터<br>**409** 좌석 중복<br>**422** 포인트 부족<br>**401** 인증 실패<br>**500** 서버 오류 |
| **(유저) 예매 포인트 사용** | `PATCH` <br> `/users/{id}/points/use` | `show_id`, `amount` | `id`, `user_id`, `show_id`<br>`after_point`<br>`result_code`, `message` | **404** 없는 유저<br>**400** 잘못된 데이터<br>**422** 포인트 부족<br>**401** 인증 실패<br>**500** 서버 오류 |
| **(유저) 예매 내용 저장** | `POST` <br> `/users/{id}/reservations` | `show_id` | `id`, `user_id`, `show_id`<br>`reservation_id`<br>`result_code`, `message` | **404** 유저/공연 없음<br>**400** 잘못된 데이터<br>**409** 좌석 중복<br>**422** 포인트 부족<br>**401** 인증 실패<br>**500** 서버 오류 |
| **예매 취소** | `DELETE` <br> `/reservations/{reservation_id}` | - | `created_at`<br>`result_code`, `message` | **404** 없는 예약<br>**403** 권한 없음(본인X)<br>**401** 인증 실패<br>**500** 서버 오류 |
| **(유저) 예매 리스트 조회** | `GET` <br> `/users/{id}/reservations` | - | `user_id`, `result_code`, `message`<br>**[reservations]**<br>- `reservation_id`, `reservation_date`<br>- `reservation_price`<br>- `show_name`, `singer`, `show_image` | **404** 없는 유저<br>**401** 인증 실패<br>**500** 서버 오류 |
| **예매 세부 조회** | `GET` <br> `/reservations/{reservation_id}` | - | `id`, `user_id`, `show_id`<br>`reservation_id`, `reserved_name`<br>`reserved_phone_num`<br>`reservation_date`, `price`<br>`reservation_status`, `pay_form`<br>`show_info` (name, singer...)<br>`result_code`, `message` | **404** 없는 예약<br>**401** 인증 실패<br>**500** 서버 오류 |
| **유저 회원가입** | `POST` <br> `/users/signup` | `user_id`, `pw`, `pw_confirm`<br>`name`, `phone_num`<br>`email`, `birthday`, `address` | `id` (PK)<br>`created_at`, `updated_at`<br>`result_code`, `message` | **400** 입력값 오류<br>**409** 이메일/번호 중복<br>**500** 서버 오류 |
| **유저 로그인** | `POST` <br> `/login` | `user_id`, `pw` (암호화) | `accessToken`<br>`created_at`, `updated_at`<br>`result_code`, `message` | **400** 입력값 오류<br>**401** ID/PW 불일치<br>**500** 서버 오류 |
| **유저 정보 조회** | `GET` <br> `/users/{id}` | - | `id`, `user_id`, `name`<br>`email`, `phone_num`<br>`point`, `birthday`, `address`<br>`user_status`<br>`result_code`, `message` | **404** 없는 유저<br>**401** 인증 실패<br>**500** 서버 오류 |

## 간이 ER
| 엔터티 | 주요 필드 (타입 / 제약조건) | 관계 / 키 (Keys) | 인덱스 후보 (Index) |
| :--- | :--- | :--- | :--- |
| **User** | • `id` (BigInt, **PK**)<br>• `user_id` (Varchar(128), **Unique**, NN)<br>• `pw` (Varchar(256), NN)<br>• `username` (Varchar(128), NN)<br>• `phone_num` (Varchar(32), NN)<br>• `email` (Varchar(64), **Unique**, NN)<br>• `birthday` (Date, NN)<br>• `address` (Varchar(256), NN)<br>• `point` (Integer, NN)<br>• `status` (ENUM: ACTIVE, INACTIVE, DELETED)<br>• `deleted_date`, `created_at`, `updated_at` | **PK**: `id`<br>**1:N Relations**:<br>• User : Reservation<br>• User : PointHistory<br><br>**Soft Delete**: 3개월 보관 후 Hard Delete (Audit Log) | • `id`<br>• `user_id`<br>• `email` |
| **PointHistory** | • `id` (BigInt, **PK**)<br>• `user_id` (Varchar(128), **FK**, NN)<br>• `type` (ENUM: USE, CHARGE)<br>• `amount` (Integer, NN) *충전/사용액*<br>• `balance` (Integer, NN) *잔액*<br>• `status` (ENUM: USABLE, EXPIRED, UNUSABLE)<br>• `created_at` (Timestamp, NN) | **PK**: `id`<br>**FK**: `User.user_id`<br>**N:1 Relation**:<br>• PointHistory : User | • `id`<br>• `type`<br>• `created_at` |
| **Show** | • `id` (BigInt, **PK**)<br>• `show_id` (BigInt, **Unique**, NN)<br>• `name` (Varchar(256), NN)<br>• `singer` (Varchar(128), NN)<br>• `date` (Datetime, NN)<br>• `price` (Integer, NN)<br>• `place` (Varchar(256), NN)<br>• `attendance` (Integer, NN)<br>• `host` (Varchar(128), NN)<br>• `status` (ENUM: REGISTERED, ON_SALE, SUSPENDED, COMPLETED, CANCELLED)<br>• `deleted_date`, `created_at`, `updated_at` | **PK**: `id`<br>**1:N Relation**:<br>• Show : Reservation<br><br>**Soft Delete**: 3개월 보관 후 Hard Delete (Audit Log) | • `id`<br>• `show_id`<br>• `name`<br>• `singer`<br>• `date`<br>• `created_at` |
| **Reservation** | • `id` (BigInt, **PK**)<br>• `reservation_id` (BigInt, **Unique**, NN)<br>• `reserved_user_id` (Varchar(128), **FK**, NN)<br>• `reserved_show_id` (BigInt, **FK**, NN)<br>• `reserved_date` (Datetime, NN)<br>• `reserved_price` (Integer, NN)<br>• `reserved_seat` (Varchar(64), NN)<br>• `made_reservation_name` (Varchar(128), NN)<br>• `made_reservation_phone` (Varchar(32), NN)<br>• `status` (ENUM: PENDING, CONFIRMED, CANCELLED, REFUNDED...)<br>• `deleted_date`, `created_at`, `updated_at` | **PK**: `id`<br>**FK**:<br>• `reserved_user_id` = User.user_id<br>• `reserved_show_id` = Show.show_id<br>**N:1 Relations**:<br>• Reservation : User<br>• Reservation : Show<br><br>**Soft Delete**: 1년 보관 | • `id`<br>• `reserved_user_id`<br>• `reserved_show_id`<br>• `created_at`<br>• `status`<br><br>**[복합 인덱스]**<br>• (`reserved_user_id`, `show_id`) : 특정 유저의 특정 공연 예약 조회<br>• (`show_id`, `reserved_user_id`) : 공연별 예약자 조회<br>• (`reserved_show_id`, `reserved_seat`) : 좌석 중복 확인 |

## ERD
```mermaid
erDiagram
  %% Concert/Catalog
  CONCERT {
    string concert_id PK
    string title
    string description
    datetime created_at
    datetime updated_at
  }
  CONCERT_SCHEDULE {
    string schedule_id PK
    string concert_id FK
    datetime show_at
    int base_price
    datetime created_at
    datetime updated_at
  }
  SEAT {
    string seat_id PK
    string schedule_id FK
    int seat_number "1-50"
    enum status "AVAILABLE|SOLD"
    long price
    datetime created_at
    datetime updated_at
  }

  %% User/Queue
  USER {
    string user_id PK
    string email
    long balance
  }

  %% Reservation/Payment
  RESERVATION {
    string reservation_id PK
    string user_id FK
    string schedule_id FK
    int seat_number
    enum status "HELD|CONFIRMED|CANCELED|EXPIRED"
    datetime expired_at "hold expires at"
    long amount
    int version "optimistic"
    datetime created_at
    datetime updated_at
  }
  PAYMENT {
    string payment_id PK
    string user_id FK
    string reservation_id FK
    enum status "SUCCESS|FAILED|CANCEL"
    long amount
    string idempotency_key
    datetime created_at
  }
  PAYMENT_HISTORY {
    long payment_history_id PK
    string payment_id FK
    string user_id FK
    enum status "SUCCESS|FAILED|REFUNDED|CANCELED"
    long amount
    datetime created_at
  }

  %% Relationships
  CONCERT ||--o{ CONCERT_SCHEDULE : has
  CONCERT_SCHEDULE ||--o{ SEAT : contains
  CONCERT_SCHEDULE ||--o{ RESERVATION : scheduled_for
  USER ||--o{ RESERVATION : makes
  RESERVATION ||--|| PAYMENT : paid_by
  PAYMENT ||--o{ PAYMENT_HISTORY : tracks
  SEAT ||--o{ RESERVATION : history_by_seat_number

```

## Verification
| 엔터티 | 유효성 (Validation) | 권한/인증 (Auth) | 상태 전이 (State Transition) | 페이지네이션 / 정렬 | 에러 응답 포맷 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **User** | • `user_id`, `name`<br>• `pw_hash`: bcrypt 해시(60자)<br>• `phone_num`: 핸드폰 형식<br>• `email`: 이메일 형식<br>• `birthday`: 미래 날짜 불가<br>• `point`: 0 이상<br>• `deleted_date`: 활성시 NULL | • **로그인 필수**<br>• 조회/수정: 본인만<br>• 관리자: 모든 유저 조회 가능 | **[흐름]**<br>• **ACTIVE** → **INACTIVE** (휴면)<br>• **ACTIVE** → **DELETED** (탈퇴)<br>• **INACTIVE** → **ACTIVE** (재활성화)<br><br>**[롤백]**<br>• **DELETED**는 복구 불가 | - | `error_code`<br>`message`<br>`timestamp`<br>`path`<br>`details` {<br>&nbsp;&nbsp;`field`, `reason`<br>} |
| **Point History** | • `amount`: 0 이상 (충전/사용)<br>• `balance`: 0 이상 (잔액)<br>• `created_at`: 생성 시점 | • **로그인 필수**<br>• 조회: 본인만<br>• 수정: **불가** (Immutable)<br>• 관리자: 전 유저 내역 조회 | **[흐름]**<br>• **USABLE** → **EXPIRED** (만료)<br>• **USABLE** → **UNUSABLE** (사용불가)<br><br>**[롤백]**<br>• 수정/삭제 원천 불가 | `page=1`, `size=20`<br>`sort=created_at DESC` | (위와 동일) |
| **Show** | • `price`: 0 이상<br>• `date`: 공연 날짜<br>• `deleted_date`: 활성시 NULL | • **로그인 불필요** (조회)<br>• 수정/등록: **관리자만** | **[흐름]**<br>• **REGISTERED** → **SALE_PENDING**<br>• **SALE_PENDING** → **ON_SALE**<br>• **ON_SALE** → **SUSPENDED** / **COMPLETED**<br>• (전 단계) → **CANCELLED**<br><br>**[롤백]**<br>• **COMPLETED**, **CANCELLED**는 복구 불가 | `page=1`, `size=20`<br>`sort=created_at DESC` | (위와 동일) |
| **Reservation** | • `phone`: 핸드폰 형식<br>• `reserved_seat`: 좌석 정보<br>• `deleted_date`: 활성시 NULL | • **로그인 필수**<br>• 생성/조회/취소: 본인만<br>• 관리자: 모든 예약 조회 | **[흐름]**<br>• **PENDING** → **CONFIRMED** (확정)<br>• **PENDING** → **PAYMENT_FAILED** (실패)<br>• **PENDING**/**FAILED** → **EXPIRED** (시간초과)<br>• **CONFIRMED** → **CANCEL_REQUESTED**<br>• **CANCEL_REQUESTED** → **REFUNDED**<br><br>**[롤백]**<br>• **EXPIRED**, **REFUNDED** 등은 종료 상태 | `page=1`, `size=10`<br>`sort=created_at DESC` | (위와 동일) |