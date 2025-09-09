# Open-Wallet-API-Multichain-USDT
Productionizable multichain wallet API (EVM/Solana/TRON/Bitcoin) with USDT support, OpenAPI, Docker, CI, and EIP-2612 permit  USDT 지원 멀티체인 지갑 API 스타터(오픈API·도커·CI·Permit 포함)


## 📁 Project Structure

```text
wallet-api/
├─ src/
│  ├─ server.ts                 # Fastify 부트스트랩 (env 로드, 플러그인 등록, 리스닝)
│  ├─ routes.ts                 # 모든 REST 라우트 묶음 (EVM/SOL/TRON/BTC, USDT, Permit)
│  ├─ config.ts                 # zod로 .env 스키마 검증
│  ├─ utils/
│  │   └─ safety.ts             # SAFE_MODE= true 시 메인넷 가드
│  ├─ adapters/
│  │   ├─ evm.ts                # EVM 네이티브 잔액/송금 (ethers v6)
│  │   ├─ evmToken.ts           # ERC-20 (USDT) 잔액/전송
│  │   ├─ evmPermit.ts          # EIP-2612 permit 서명/TypedData
│  │   ├─ sol.ts                # Solana 네이티브 송금
│  │   ├─ solToken.ts           # SPL(USDT) 잔액/전송 + ATA 자동 생성
│  │   ├─ tron.ts               # TRC-20(USDT) 잔액/전송 (tronweb)
│  │   └─ btc.ts                # Bitcoin raw tx 샘플(UTXO 입력 필요)
│  ├─ crypto/
│  │   └─ keystore.ts           # (DEMO) BIP39/HD 파생 — prod는 KMS 대체
│  ├─ plugins/
│  │   └─ idempotency.ts        # 멱등키 플러그인(중복 송금 방지) — prod: Redis 권장
│  ├─ locks/
│  │   └─ nonceLock.ts          # EVM Nonce 직렬화 락
│  └─ types/
│      └─ api.d.ts              # (옵션) openapi-typescript로 생성된 타입
│
├─ docs/
│  ├─ architecture.png          # 아키텍처 다이어그램(README에서 사용)
│  ├─ architecture.mmd          # (옵션) Mermaid 원본
│  └─ postman-sample.png        # Postman 호출 스샷(README에서 사용)
│
├─ test/                        # (옵션) 모킹 테스트 자리
│  ├─ evm.test.ts
│  ├─ sol.test.ts
│  └─ tron.test.ts
│
├─ .github/
│  ├─ workflows/
│  │   └─ ci.yml                # CI: install → lint → test
│  └─ ISSUE_TEMPLATE/
│      ├─ bug_report.md
│      └─ feature_request.md
│
├─ .env.example                 # 샘플 환경변수(SAFE_MODE=true, 테스트넷 RPC 권장)
├─ openapi.yaml                 # OpenAPI 스키마(문서/SDK 생성용)
├─ postman_collection.json      # Postman 컬렉션
├─ docker-compose.yml           # api + redis(멱등/락 캐시용) 예시
├─ Dockerfile                   # 멀티스테이지(런타임 tsx)
├─ package.json                 # 스크립트(dev/lint/test) & 의존성
├─ tsconfig.json
├─ .eslintrc.json               # (옵션) 린트 설정
├─ .prettierrc                  # (옵션) 포매터
├─ .editorconfig                # 에디터 통일
├─ .gitignore                   # .env 등 민감파일 제외
├─ README.md                    # 배지/스크린샷/퀵스타트/FAQ 포함
├─ SECURITY.md                  # 취약점 제보 가이드
├─ CONTRIBUTING.md              # 컨트리뷰션 가이드
├─ CODE_OF_CONDUCT.md           # 행동강령
├─ LICENSE                      # MIT(또는 선택 라이선스)
├─ NOTICE                       # 3rd-party 라이선스 고지
└─ CHANGELOG.md                 # 버전 이력(semantic-release 쓰면 자동화 가능)
