# Environment Variables

이 문서는 RinAgent 프로젝트의 각 레포지토리에서 사용하는 환경변수와 그 **타입**을 정리합니다.

레포 구성
- 부모(`RinAgent`): docker-compose 와 빌드 스크립트만 포함. 루트 `.env` 가 컨테이너로 전달됨.
- 서브모듈 `rin_agent` (Rust 백엔드): `rin_agent/.env`
- 서브모듈 `rin_agent_front` (프론트엔드): `rin_agent_front/.env`

> 표의 "Type" 열은 변수의 **의미상의 타입**입니다. `.env` 파일에서는 모든 값이 문자열로 저장되며, 컨슈머가 파싱합니다.

---

## 1. 부모 레포 (`./.env`)

`docker-compose.yml` 가 참조하는 변수입니다. 스키마: [`.env.schema.json`](../.env.schema.json), 예시: [`.env.example`](../.env.example).

| Variable            | Type                | Required | Default | 설명 |
|---------------------|---------------------|----------|---------|------|
| `VALKEY_PASSWORD`   | `string`            | yes      | —       | Valkey/Redis 패스워드. `REDIS_URL` 구성에 사용. |
| `POSTGRES_USER`     | `string` (ident)    | yes      | —       | Postgres 슈퍼유저. |
| `POSTGRES_PASSWORD` | `string`            | yes      | —       | Postgres 비밀번호. |
| `POSTGRES_DB`       | `string` (ident)    | yes      | —       | 초기 생성될 데이터베이스 이름. |
| `POSTGRES_PORT`     | `u16` (1–65535)     | yes      | `5432`  | 호스트→컨테이너(5432) 포트 매핑. |
| `DISCORD_TOKEN`     | `string` (secret)   | yes      | —       | Discord 봇 토큰. |
| `DISCORD_CLIENT_ID` | `string` (snowflake)| yes      | —       | Discord 애플리케이션 ID. |
| `GEMINI_API_KEY`    | `string` (secret)   | yes      | —       | Google Gemini API 키. |
| `MANAGER_ID`        | `string` (snowflake)| yes      | `0`     | 봇 관리자의 Discord 사용자 ID. |
| `RUST_LOG`          | `string` (filter)   | no       | `info`  | `env_logger` 형식 로그 필터. |

`docker-compose.yml` 안에서 다음 합성 변수가 만들어져 백엔드 컨테이너에 주입됩니다.

| Variable        | Type                | Composition |
|-----------------|---------------------|-------------|
| `DATABASE_URL`  | `string` (URL)      | `postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@rin_postgres:5432/${POSTGRES_DB}` |
| `REDIS_URL`     | `string` (URL)      | `redis://:${VALKEY_PASSWORD}@rin_valkey:6379` |

---

## 2. 백엔드 (`rin_agent/.env`)

서브모듈 `rin_agent` (Rust workspace) 의 `.env.sample` 기준. 컨슈머는 `contract::config::RinAgentConfig` 등 (`rin_agent/contract/src/config.rs`).

| Variable                 | Type                       | Required | Default                  | 설명 |
|--------------------------|----------------------------|----------|--------------------------|------|
| `DATABASE_URL`           | `string` (Postgres URL)    | yes      | —                        | SeaORM 연결 문자열. |
| `REDIS_URL`              | `string` (Redis URL)       | no       | `redis://127.0.0.1:6379` | r2d2 풀 / fred 클라이언트. |
| `DISCORD_TOKEN`          | `string` (secret)          | yes      | —                        | serenity 게이트웨이. |
| `DISCORD_CLIENT_ID`      | `string` (snowflake)       | yes      | —                        | 슬래시 커맨드 등록. |
| `GEMINI_API_KEY`         | `string` (secret)          | yes      | —                        | Gemini REST 호출. |
| `GEMINI_THINKING_BUDGET` | `u32` (tokens)             | no       | —                        | Gemini thinking 토큰 예산. |
| `MANAGER_ID`             | `string` (snowflake)       | no       | —                        | 관리자 사용자 ID. |
| `GOOGLE_SEARCH_TOKEN`    | `string` (secret)          | no*      | —                        | Google Custom Search API 키. |
| `GOOGLE_SEARCH_CX`       | `string`                   | no*      | —                        | Google CSE 검색엔진 ID. |
| `MQTT_HOST`              | `string` (host)            | no       | `localhost`              | manager↔agent MQTT 브로커. |
| `MQTT_PORT`              | `u16` (1–65535)            | no       | `1883`                   | MQTT 포트. |
| `MQTT_CLIENT_ID`         | `string`                   | no       | `rin_manager`            | MQTT 클라이언트 ID (manager). |
| `LOG_BATCH_SIZE`         | `usize`                    | no       | `100`                    | manager 로그 배치 크기. |
| `LOG_FLUSH_INTERVAL_SECS`| `u64` (seconds)            | no       | `5`                      | manager 로그 flush 간격. |
| `HEALTH_CHECK_INTERVAL_SECS` | `u64` (seconds)        | no       | `30`                     | 헬스체크 간격. |
| `MONITORED_PROCESS_NAME` | `string`                   | no       | —                        | manager 가 감시할 프로세스명. |
| `ROCKET_LOG_LEVEL`       | `enum` (`off`/`critical`/`normal`/`debug`) | no | `normal` | Rocket 로그 레벨. |
| `ROCKET_TEMP_DIR`        | `string` (path)            | no       | `/tmp/rocket`            | Rocket 임시 디렉터리. |
| `ROCKET_PORT`            | `u16` (1–65535)            | no       | `8000`                   | Rocket 바인드 포트. |
| `RUST_BACKTRACE`         | `enum` (`0`/`1`/`full`)    | no       | —                        | Rust 패닉 백트레이스. |
| `RUST_LOG`               | `string` (filter)          | no       | `info`                   | `env_logger` 필터. |

`*` Google Search 도구를 사용하지 않으면 생략 가능.

### 컨슈머 매핑

`rin_agent/contract/src/config.rs` 에 정의된 구조체:

```rust
pub struct CommonConfig {
    pub redis_url: String,     // REDIS_URL
    pub database_url: String,  // DATABASE_URL
    pub mqtt_host: String,     // MQTT_HOST
    pub mqtt_port: u16,        // MQTT_PORT
}

pub struct RinAgentConfig {
    pub common: CommonConfig,
    pub discord_token: String,     // DISCORD_TOKEN
    pub discord_client_id: String, // DISCORD_CLIENT_ID
    pub gemini_api_key: String,    // GEMINI_API_KEY
    pub manager_id: Option<String>,// MANAGER_ID
}

pub struct ManagerConfig {
    pub common: CommonConfig,
    pub mqtt_client_id: String,            // MQTT_CLIENT_ID
    pub log_batch_size: usize,             // LOG_BATCH_SIZE
    pub log_flush_interval_secs: u64,      // LOG_FLUSH_INTERVAL_SECS
    pub health_check_interval_secs: u64,   // HEALTH_CHECK_INTERVAL_SECS
    pub monitored_process_name: Option<String>, // MONITORED_PROCESS_NAME
}
```

`GEMINI_THINKING_BUDGET`, `GOOGLE_SEARCH_*`, `ROCKET_*`, `RUST_*` 는 위 구조체에 없으며 호출 지점에서 직접 `std::env::var` 로 읽힙니다.

---

## 3. 프론트엔드 (`rin_agent_front/.env`)

이 서브모듈은 현재 부모 작업 트리에 체크아웃되어 있지 않아, 정확한 변수 목록은 프론트 레포 측에서 확정해야 합니다. 빌드는 `npm install && npm run build` (Dockerfile) / `npm run deploy:unix` (server_start.sh) 으로 호출됩니다.

서브모듈에서 추가/유지해야 하는 권장 항목:

| Variable        | Type             | 설명 |
|-----------------|------------------|------|
| `VITE_API_BASE` 또는 `PUBLIC_API_BASE` | `string` (URL) | 백엔드(Rocket) API 기본 URL. 빌드 타임에 번들에 포함. |

> 프론트 레포에는 별도의 `.env.example` 와, 사용 중인 빌드 도구(Vite/Next/SvelteKit 등)에 맞는 타입 선언 (`vite-env.d.ts` 등) 을 두는 것을 권장합니다. 본 부모 레포에서는 직접 수정할 수 없습니다.

---

## 4. 변수 ↔ 컨테이너 흐름 요약

```
.env (root)
  │
  ├─ VALKEY_PASSWORD ───────┐
  │                         ▼
  │                    rin_valkey  (REDIS)
  │                         ▲
  ├─ POSTGRES_*  ──► rin_postgres (PostgreSQL)
  │                         ▲
  └─ DISCORD_*, GEMINI_*, MANAGER_ID, RUST_LOG
        │
        ▼
   rin_agent  (composes DATABASE_URL/REDIS_URL internally)
```
