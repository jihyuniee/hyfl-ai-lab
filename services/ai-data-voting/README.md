# 학교 계정 공감상 투표 서버

기존 GitHub Pages 전시관은 그대로 유지한다. 이 서버만 별도의 Vercel 프로젝트로 배포한다. 브라우저 저장소로 투표 수를 계산하지 않는다. 투표 저장소는 Upstash Redis의 전용 데이터베이스를 사용한다. 연결 전에는 기존 전시관에 ‘투표 준비 중’이 표시되며 가짜 투표는 저장하지 않는다.

## 먼저 확인할 값

1. 학교 Google Workspace 도메인: 학생 계정의 `@` 뒤 주소. 유사한 도메인을 추정해서 허용하지 않는다.
2. 학교 Google Cloud 프로젝트에서 만든 **웹 애플리케이션 OAuth 클라이언트 ID**. 승인된 JavaScript 원본은 `https://jihyuniee.github.io`(경로 제외). 학교 내부 사용자용으로 동의 화면을 구성하고, 학교 관리자의 앱 접근 제한도 확인한다. 클라이언트 ID는 공개 설정값이며 비밀번호가 아니다. 이 ID 토큰 방식에는 클라이언트 비밀키가 필요하지 않다.
3. 전용 Upstash Redis REST URL·쓰기 토큰. 토큰은 Vercel 환경변수로만 등록한다. 기존 서비스 저장소를 변경하거나 재사용하지 않는다.
4. 모든 팀의 전시가 완료된 뒤 정할 투표 시작·마감 시각. 시간대 포함 ISO 문자열을 사용한다(예: 형식 `YYYY-MM-DDTHH:mm:ss+09:00`).

## 배포

학생 이름·학번·활동지 내용은 투표 서버에 필요하지 않다. 저장소 루트에서 `node scripts/package-voting-server.mjs`를 실행하면 `voting-server-package/`에 서버 코드와 프로젝트 ID만 준비된다. `title`도 ID로 대체하며 화면의 팀 이름은 기존 전시관에서 표시한다. 해당 폴더에서 별도 Vercel 프로젝트 `hyfl-ai-data-voting`에 연결하고 `vercel`로 시험 배포한다. 검증된 구성을 `vercel --prod`로 배포한다. 저장소 루트 전체나 기존 hyfl-class 프로젝트에 배포하지 않는다. Node.js는 22로 설정한다. 팀을 추가하면 패키지를 다시 생성해 재배포한다. 배포 패키지에는 비밀값을 넣지 않는다.

2026-11-05 별도 서버: https://hyfl-ai-data-voting.vercel.app (Vercel READY). `VOTING_ENABLED=false`, `PUBLISH_RESULTS=false`, 허용 원본과 운영용 해시 비밀값을 설정했다. OAuth·학교 도메인·Redis·기간은 미설정이며 전시관 공개 설정 두 값은 비워 둔다. 실제 HTTP 확인: 학교 원본 status 200/preparing(일정 null·집계 없음), POST vote 503(저장 차단), 다른 원본/원본 없음 403, 사전 요청 OPTIONS 204, 응답 no-store. 단위 테스트 16개와 사이트 빌드 통과는 실제 Google·Redis 검증과 구분한다. 실제 로그인·저장·동시 중복·변경·취소는 아직 미검증이다.

### 설정값 발급과 입력 위치

- Google Cloud Console → 학교 조직의 프로젝트 → Google Auth Platform → Branding/Audience에서 학교 내부 사용자용 구성 → Clients → Create client → Web application. Authorized JavaScript origins에는 `https://jihyuniee.github.io`만 입력한다(경로 없음). ID 토큰 콜백 방식이므로 리디렉션 URI와 클라이언트 비밀키는 필요하지 않다. 클라이언트 ID는 Vercel의 `GOOGLE_CLIENT_ID`와 나중에 전시관 `googleClientId`에 동일하게 넣는다. 학교 계정 도메인은 실제 학생 이메일의 @ 뒤 값을 확인해 `SCHOOL_DOMAINS`에 넣는다.
- Upstash Console → Redis → Create Database에서 투표 전용 DB 생성 → Connect → REST에서 REST URL과 쓰기 토큰 복사. 각각 아래 두 환경변수에 입력한다. 읽기 전용 토큰은 투표를 저장할 수 없다. 운영용과 별도로 시험 DB를 만든다.
- Vercel → hyfl-ai-data-voting → Settings → Environment Variables에서 Production 대상으로 입력한다. Redis 토큰은 Secret/Sensitive로 저장한다. 비밀값을 활동지·GitHub·공개 JSON·채팅에 붙여 넣지 않는다. 변경 후 새로 배포해야 반영된다.
- 모든 팀 등록 후 `VOTING_START`/`VOTING_END`를 `YYYY-MM-DDTHH:mm:ss+09:00`으로 입력한다. 검증 전까지 `VOTING_ENABLED=false`를 유지한다. 별도 시험 프로젝트와 Redis에서 기간을 짧게 설정해 아래 검증을 끝낸 뒤 운영 설정으로 옮긴다. 결과 공개는 운영 마감 후 `PUBLISH_RESULTS=true`로 변경하고 재배포한다.

공식 안내: https://developers.google.com/identity/gsi/web/guides/get-google-api-clientid · https://upstash.com/docs/redis/features/restapi

서버의 환경변수:

| 이름 | 값 |
| --- | --- |
| `GOOGLE_CLIENT_ID` | 위 웹 클라이언트 ID |
| `SCHOOL_DOMAINS` | 확인된 학교 Workspace 도메인. 여러 개인 경우 쉼표 구분 |
| `ALLOWED_ORIGINS` | `https://jihyuniee.github.io`. 개발 원본 추가는 별도로 명시 |
| `VOTER_HASH_SECRET` | 무작위 32자 이상 비밀값. 투표 기간 중 변경하지 않음 |
| `UPSTASH_REDIS_REST_URL` | 전용 Redis REST HTTPS URL |
| `UPSTASH_REDIS_REST_TOKEN` | 전용 Redis 쓰기 토큰 |
| `VOTING_START` | 확정된 시작 시각(시간대 포함) |
| `VOTING_END` | 확정된 마감 시각(시간대 포함) |
| `VOTING_ENABLED` | 검증 중 `false`, 개시 준비 완료 시 `true` |
| `PUBLISH_RESULTS` | 처음 `false`, 결과 공개 시 `true`. 마감 전에는 true여도 공개되지 않음 |

`public/exhibition-voting.json`의 `apiBaseUrl`에 배포된 서버 원본 URL, `googleClientId`에 클라이언트 ID를 기록하고 GitHub Pages를 다시 빌드한다. 서버 URL은 공개값이며 인증 토큰을 포함하지 않는다. 서버를 API 전용으로 공개해 전시관에서 호출할 수 있어야 한다. 외부 배포 보호 페이지로 리다이렉트되는 상태에서는 사용할 수 없다.

## 확인 후 개시

- `npm test --prefix services/ai-data-voting` 및 루트 `npm run build` 실행.
- 로컬 단위 테스트는 인증 결과·저장소를 주입해 수행하며 실제 Google 로그인과 Redis 통신을 대신하지 않는다.
- 별도 시험용 서버·Redis·일정으로 학교 계정 로그인 → 한 팀 투표 → 새로고침·재로그인 후 복원 → 다른 팀으로 변경 → 취소를 실제 확인한다.
- 개인 Gmail·타 학교 계정·위조/만료 토큰 거부, 두 기기에서 동일 학교 계정으로 동시 요청해도 최종 한 표만 존재함을 확인한다.
- 투표 전·중에는 집계가 API 응답과 화면에 나타나지 않는지 확인한다. 마감 후 변경·취소 거부 및 집계 공개를 확인한다. 득표수는 서버 원본에서만 계산한다.
- API 연결이 끊겼을 때 성공 메시지를 보여주지 않는지 확인한다. 모바일에서 로그인·닫기·변경이 가능한지 확인한다.
- 프로젝트 ID는 `src/data/ai-data-projects.json`에서 가져온다. 팀을 추가할 때 전시관과 투표 서버를 모두 재배포해 목록을 맞춘다.
- 시험 데이터를 운영 저장소에 남기지 않는다. 모든 팀의 등록과 검증이 끝난 뒤 운영 일정·환경변수를 설정하고 개시한다.

## 데이터와 선정

서명·발급대상·만료는 Google 공식 라이브러리가 검증하며 Workspace `hd` 및 이메일 확인 상태는 서버가 검사한다. 단순 이메일 끝자리나 브라우저의 주장을 신뢰하지 않는다. 인증 토큰은 브라우저 메모리에만 유지한다.

Redis 해시 한 필드가 한 계정의 선택을 나타낸다. Lua 스크립트가 변경·취소를 원자적으로 처리하며 Redis 시각으로 기간을 재확인한다. 학교 계정이 여러 개인 사람을 동일인으로 합치는 기능은 없다. 집계에는 계정 식별값을 반환하지 않는다. 투표 기록은 마감 30일 후 삭제되므로 집계 공개 기간도 그 안으로 잡는다. 장기 보존이 필요하면 개인별 기록 없이 최종 팀별 합계만 별도로 남긴다.

투표는 공감상에만 사용한다. 동점은 공동 공감상, 유효 투표가 없으면 선정하지 않는다. 대상은 `internal/teacher/ai-data-evaluation.md`의 별도 근거 평가를 적용한다.

참고: https://developers.google.com/identity/gsi/web/guides/verify-google-id-token · https://upstash.com/docs/redis/features/restapi

## Google 계정 좋아요·댓글 (2026-11-11)

`/api/ai-data/community`는 공감상 투표와 독립된 작품 감상 기능이다. 조회는 로그인 없이 가능하고, 새 좋아요와 댓글은 Google 계정 인증 후에만 저장된다. 학교 Workspace 계정과 개인 Google 계정 모두 허용한다.

### 로그인 연결

서버에 아래 값을 등록한 뒤 API를 다시 배포한다. 클라이언트 ID를 프런트엔드에 별도로 복사할 필요는 없다. 공개 세션 API가 준비 상태와 공개 클라이언트 ID만 내려준다.

| 환경변수 | 값 |
| --- | --- |
| `GOOGLE_CLIENT_ID` | 학교 Google Cloud 프로젝트의 웹 애플리케이션 OAuth 클라이언트 ID |
| `COMMUNITY_LOGIN_MODE` | 기본 `google`: 학교·일반 Google 허용. 학교만 허용하려면 `school` |
| `SCHOOL_DOMAINS` | 학교 전용 모드와 공감상 투표에서만 필요한 Workspace 도메인 |
| `COMMUNITY_ADMIN_EMAILS` | 댓글 관리 권한을 줄 교사의 정확한 학교 계정 이메일, 쉼표로 구분 |
| `VOTER_HASH_SECRET` | 기존 값을 유지. 변경하면 기존 반응의 본인 확인이 달라짐 |
| `ALLOWED_ORIGINS` | 기존 `https://jihyuniee.github.io` 유지 |
| `BLOB_READ_WRITE_TOKEN` 또는 `BLOB_STORE_ID` | 기존 전용 private Blob 유지 |

Google Cloud OAuth 웹 클라이언트의 승인된 JavaScript 원본에 `https://jihyuniee.github.io`를 등록한다. 경로 `/hyfl-ai-lab`은 넣지 않는다. 일반 Google 계정도 참여할 수 있도록 외부 사용자용으로 구성하고 테스트 사용자·게시 상태를 확인한다. 학교 관리자의 앱 접근 제한도 확인한다. 이 방식에는 클라이언트 비밀키가 필요하지 않다.

`GET /api/ai-data/community?session=true`에서 `auth.ready`를 확인한다. 설정이 없으면 참여 UI에 준비 안내가 표시되고 익명 쓰기를 허용하지 않는다. `ready=true`는 설정 유무만 나타내며, 실제 학교 로그인 성공을 뜻하지 않는다. 실제 학교 계정과 개인 Google 계정으로 Google 서명·발급대상·만료·이메일 확인을 검증해야 한다. `school` 모드에서만 Workspace `hd`를 제한한다.

### 표시와 저장

- 로그인 전 이름·프로필 공개 안내를 확인한다. 좋아요와 댓글의 작성자 이름·프로필 이미지는 공개되고, 이메일은 일반 응답에 포함하지 않는다.
- Google 공식 라이브러리로 검증한 토큰의 `sub`를 `community-google-v1` 문맥으로 HMAC 처리해 Google 계정당 작품별 좋아요 한 번을 저장한다. 다른 기기에서도 같은 계정의 좋아요와 본인 댓글을 확인할 수 있다. 토큰은 브라우저 메모리에만 유지하고 저장소·로그에 기록하지 않는다.
- 이름과 Google 프로필 이미지 주소만 공개 프로필로 저장한다. 이미지 주소는 HTTPS Google 이미지 도메인만 허용한다. 새 댓글에는 교사용 작성자 확인을 위해 이메일을 private Blob에 함께 저장하되, 지정 교사의 관리 요청에만 반환한다.
- 기존 `community/likes/`·`community/comments/` 객체는 재작성·삭제·신원 연결하지 않는다. 기존 익명 좋아요는 총수에 포함하고 작성자 목록에는 익명임을 안내한다. 기존 익명 댓글은 관람객으로 표시하고, 작성 브라우저의 기존 UUID로 자기 댓글을 삭제할 수 있다. UUID로 새 좋아요·댓글을 저장하는 요청은 거절한다.
- 댓글은 300자, 계정별 작품당 분당 한 번이다. 최근 20개부터 이전 댓글을 이어서 불러오며, 좋아요한 사람은 50명씩 이어서 조회한다. 본문과 이름은 `textContent`로 렌더링한다.
- 선생님은 로그인 후 댓글 창의 ‘댓글 관리’에서 작성자를 확인하고 숨김·복원할 수 있다. 숨김은 별도 `community/moderation/` 객체로 기록하며 원본을 보존한다. 일반 조회와 댓글 수에서는 숨긴 댓글을 제외한다. 관리자 목록은 브라우저가 아닌 서버 환경변수로 결정한다.
- 좋아요는 여러 작품에 남길 수 있으며 공감상 투표·시상 집계와 분리한다. 기존 투표 설정과 기록은 변경하지 않는다.

### 배포와 확인

`node scripts/package-exhibition-api.mjs /저장소밖/새폴더`로 API 전용 패키지를 만든 뒤 기존 `hyfl-ai-data-voting` 프로젝트에 배포한다. 서버 코드와 ID-only 작품 목록만 포함하며 학생 소개·교과서는 배포하지 않는다. 작품 추가 시 API도 다시 배포한다.

`npm test --prefix services/ai-data-voting`과 `npm run build`를 실행한다. 단위 테스트는 검증 결과와 저장소를 주입하므로 실제 Google 계정 인증이나 운영 Blob 쓰기 검증을 대신하지 않는다. 운영 연결 후 학교 계정 로그인 → 공개 안내 확인 → 좋아요·취소 → 다른 브라우저에서 동일 계정 복원 → 댓글 작성·본인 삭제 → 교사 숨김·복원을 확인한다. 개인 Gmail·학교 계정 허용, 만료/위조 토큰·익명 UUID 쓰기 거절, `school` 모드에서 다른 학교 계정 거절과 일반 응답의 이메일 비공개도 확인한다.

### 저장소 사용량과 정지 상태

2026-11-11 운영 점검에서 기존 private Blob 저장소의 `status=limits-exceeded-suspended`, `billingState=suspended`, `usageQuotaExceeded=true`를 확인했다. 별도 진단 경로의 작은 JSON 저장도 `This store has been suspended`로 실패했고 진단 경로 정리를 완료했다. 로그인 이름이 표시되거나 빈 목록이 조회되는 것만으로 저장 성공을 판단하지 않는다. 정지된 항목의 재시도를 유도하지 않도록 API는 `503`과 `COMMUNITY_STORAGE_SUSPENDED`를 반환하고, 토큰·이메일·댓글 본문 없이 오류 분류와 HTTP 메서드만 로그에 남긴다.

작품 전체 조회는 좋아요·댓글·숨김 기록을 종류별로 한 번씩 모아서 계산한다. 18개 작품 및 목록당 1페이지일 때 목록 호출을 54회에서 3회로 줄인다. 목록이 1,000개를 넘으면 기존처럼 페이지를 이어 조회한다. 개별 작품의 기록 경로, 익명 기록, 프로필 공개 범위와 숨김 처리는 유지한다. 프로필 본문 읽기와 쓰기도 사용량을 소비하므로 실제 전시 규모에 맞춰 Usage를 확인한다.

저장소 정지 해제는 운영 계정에서 Vercel의 사용량·제한 상태를 확인해 처리해야 한다. 기존 저장소와 기록을 보존하며, 정지가 해제된 뒤 실제 학교·개인 계정으로 저장→조회→취소/삭제를 다시 검증한다. 코드를 배포한 것만으로 운영 저장이 복구됐다고 표시하지 않는다.

공식 사용량 안내: https://vercel.com/docs/vercel-blob/usage-and-pricing

## Neon Postgres로 좋아요·댓글 연결

Vercel의 기존 `hyfl-ai-data-voting` 프로젝트에 연결된 `DATABASE_URL`이 있으면 좋아요·댓글은 Postgres를 사용한다. 없으면 기존 Blob 구현을 사용한다. 마이그레이션은 `DATABASE_URL_UNPOOLED`의 직접 연결로 수행하고, 운영 요청과 배포 검증은 `DATABASE_URL`의 풀링 연결로 수행한다. 직접 연결 변수가 없거나 풀링 호스트를 가리키면 배포를 중단한다. DB 요청이 실패했을 때 다른 저장소로 쓰기를 전환하지 않는다. Google ID 토큰 검증, 계정 해시의 비밀값, 학교·개인 계정 허용 방식, 공감상 투표는 그대로 유지한다. Neon Auth 설정과 별도로 기존 Google 로그인을 사용한다.

`hyfl_community` 전용 스키마에 `likes`, `comments`, `moderation`, `migrations` 테이블을 만든다. 브라우저에는 DB 연결 정보가 전달되지 않으며 `PUBLIC`의 스키마·테이블 권한을 제거한다. 공개 응답에는 이름·프로필과 감상만 포함하고, 이메일은 지정 교사의 관리 요청에만 반환한다. 기존 Neon Auth 테이블은 변경하지 않는다.

- 좋아요는 작품·계정 복합 기본키로 중복 저장을 막고, 댓글은 기존 분당 식별키와 제한을 유지한다.
- 전체 작품의 반응 수와 최대 4개의 프로필을 SQL 한 번으로 집계한다. 댓글은 20개, 좋아요한 사람은 50개씩 커서로 이어 조회한다.
- 댓글 숨김은 별도 기록이며 본문은 보존한다. 본인 삭제 시 해당 댓글의 숨김 기록도 함께 정리한다.

### 배포 시 생성·이전·실제 DB 점검

API 전용 패키지를 만들면 배포 빌드에서 `scripts/prepare-community-db.mjs`를 실행한다. 연결된 DB에 전용 테이블을 생성하고 기존 Blob 기록을 최초 한 번 읽어 복사한다. 원본 Blob을 수정·삭제하지 않으며, 이미 있는 DB 기록을 덮어쓰지 않는다. 기존 계정 해시·댓글 ID·작성 시각·익명 기록·숨김 상태를 보존한다. 원본 기록을 읽을 수 없으면 이전 완료로 표시하지 않고 배포를 실패시킨다. 이전 완료 표식이 있으면 이후 빌드에서 Blob을 다시 조회하지 않는다.

테이블 준비와 이전 후에는 공개 전시관에 등록되지 않은 임시 작품 ID로 실제 DB의 좋아요 중복 처리, 댓글 저장·조회, 다른 작성자의 삭제 거부, 교사 숨김·복원, 본인 삭제와 좋아요 취소를 확인한다. 임시 행은 해당 ID 범위에서만 정리하고, 하나라도 실패하면 배포를 중단한다. 빌드 로그에는 준비·이전 건수·검증 결과만 남기며 연결 문자열·비밀번호·계정·댓글 본문을 출력하지 않는다. 이 점검은 Google 계정 로그인 자체를 대신하지 않는다.

`GET /api/ai-data/community?session=true`의 `storage`가 `postgres`인지 확인하고, 운영 전시관에서 실제 Google 계정으로 댓글 저장과 본인 삭제를 확인한다. Preview 검증에는 별도 DB 브랜치를 연결해 운영 기록과 분리한다. 기존 Blob과 설정은 이전 검증 후에도 보존한다.

추가 검증: PGlite의 실제 PostgreSQL 엔진으로 SQL 제약, 동시 저장, 개인정보 비공개, 페이지 이동, 숨김·복원과 원본 이전을 테스트한다. 단위 테스트 통과와 운영 저장 검증은 구분해서 기록한다.
