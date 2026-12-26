# Appcanto MCP 서버

[English](README.md) | 한국어

**Appcanto(앱칸토)**는 인디 개발자와 소규모 앱 스튜디오를 위한 앱 수익·정산·순위(ASO) 통합 운영 대시보드입니다. 공식 **Appcanto MCP 서버**(`https://api.appcanto.com/mcp`)를 연결하면 **App Store Connect**, **Google Play**, **AdMob**, **AdSense**, **Google Analytics 4(GA4)** 데이터를 로컬 서버 설치 없이 **Claude Code**, **Claude Desktop**, **Cursor**, **Windsurf**, **VS Code** 같은 AI 클라이언트에서 바로 물어보고 분석할 수 있습니다.

- **서버 버전:** `1.4.0`
- **원격 엔드포인트:** `https://api.appcanto.com/mcp`
- **전송 방식:** Streamable HTTP (세션 없는 JSON-RPC 2.0 `POST`)
- **지원 MCP 프로토콜 버전:** `2025-06-18`, `2025-03-26`, `2024-11-05`
- **읽기 전용 REST API:** `https://api.appcanto.com/v1/{endpoint}`
- **인증 방식:** 고정된 개인 Bearer 키 (`Authorization: Bearer act_...`). OAuth 2.1은 아직 지원하지 않습니다.

---

## 빠른 시작

### 1. Appcanto API 키 발급

1. [Appcanto iOS 앱](https://apps.apple.com/app/id6839913002) 또는 [웹 콘솔](https://console.appcanto.com)에 로그인합니다.
2. **설정 › 통합** 메뉴로 이동합니다.
3. **새 API 키 만들기**를 눌러 권한을 선택합니다:
   - **재무 권한 (읽기 전용, 권장):** 수익, 다운로드, 정산 일정, 차트 순위, 검색 키워드 순위, 리뷰, 구독 지표, GA4 사용량, 알림, 오늘의 제안을 읽기만 합니다.
   - **관리자 권한 (읽기 + 관리):** 재무 권한 기능에 더해 앱 생성·이름 변경, 플로우 연결·해제, 추적 키워드 추가·삭제, 플랫폼 연결 링크 생성을 지원합니다.
4. 발급된 키(`act_...`)를 복사합니다. 계정당 최대 10개까지 만들 수 있으며, **설정 › 통합**에서 언제든 즉시 삭제할 수 있습니다.

---

### 2. AI 클라이언트 연결

아래 예제에서 `YOUR_API_KEY`를 발급받은 `act_...` 키로 바꿔 넣으세요.

#### Claude Code

```bash
claude mcp add --transport http appcanto https://api.appcanto.com/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

#### Cursor / Windsurf / VS Code

`~/.cursor/mcp.json`(Cursor) 또는 사용 중인 에디터의 MCP 설정 파일에 추가합니다:

```json
{
  "mcpServers": {
    "appcanto": {
      "type": "http",
      "url": "https://api.appcanto.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

#### Claude Desktop

Claude Desktop 설정 파일은 로컬 stdio 서버만 실행하므로, [`mcp-remote`](https://www.npmjs.com/package/mcp-remote)(Node.js 필요)를 브리지로 사용해 `claude_desktop_config.json`에 추가한 뒤 앱을 완전히 종료했다가 다시 엽니다:

```json
{
  "mcpServers": {
    "appcanto": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://api.appcanto.com/mcp",
        "--header",
        "Authorization: Bearer YOUR_API_KEY"
      ]
    }
  }
}
```

#### ChatGPT, 커스텀 GPT Actions 및 스크립트 (REST API)

ChatGPT / claude.ai 웹 커스텀 커넥터는 OAuth 또는 무인증만 지원해 정적 `Authorization: Bearer` 헤더를 보낼 수 없습니다. 커스텀 GPT Actions, 단축어, 자동화 스크립트 등에서는 동일한 읽기 전용 12개 도구를 REST `GET` API로 바로 호출할 수 있습니다:

```bash
curl -H "Authorization: Bearer YOUR_API_KEY" \
  "https://api.appcanto.com/v1/apps"

curl -H "Authorization: Bearer YOUR_API_KEY" \
  "https://api.appcanto.com/v1/metrics?metric=revenue&group_by=platform&from=2026-12-01&to=2026-12-20"
```

지원하는 읽기 전용 REST 경로: `/v1/apps`, `/v1/metrics`, `/v1/ranks`, `/v1/alerts`, `/v1/reviews`, `/v1/payouts`, `/v1/insights`, `/v1/flows`, `/v1/keywords`, `/v1/keyword`, `/v1/keyword-advice`, `/v1/subscriptions`

---

## 제공 도구 목록

MCP와 REST의 금액은 앱에서 고른 표시 통화와 관계없이 항상 스토어 수수료 차감 후 **원화(KRW)**입니다. 다른 통화는 보고 날짜마다 그날 환율로 바꿉니다. 조회 기간은 **한국 표준시(KST, UTC+9)**, `data_as_of`는 UTC 기준입니다. 공유받은 앱 중 금액이 숨겨진 앱은 금액 필드가 `null`로 반환됩니다.

### 읽기 전용 도구 (12개, 재무 권한 · 관리자 권한 공통)

| 도구 이름 | 설명 | 주요 파라미터 |
| --- | --- | --- |
| `list_apps` | 내가 볼 수 있는 앱(공유 앱 포함) 목록과 이번 달·지난달 같은 기간 수익, 다운로드, 연결된 플랫폼, GA4 연결 여부, 지켜보는 차트 순위 요약. | *(없음)* |
| `get_metrics` | 기간별 수익·다운로드·GA4 지표를 일·월·앱·플랫폼·합계별로 집계(기본 30일, 최대 400일, 무료 요금제는 최근 90일). | `metric` (`revenue`, `sales`, `ad_revenue`, `installs`, `active_users`, `new_users`, `sessions`, `engagement_seconds`), `from`, `to`, `app`, `group_by` (`day`, `month`, `app`, `platform`, `total`) |
| `get_ranks` | App Store(175개국)·Google Play(171개국) 무료·유료·매출 1~100위 차트 순위, 전일 대비 등락(`before`, `change`), 요약 및 알림 켠 차트 조회. | `app`, `store` (`app_store`, `play`), `country` (2글자 국가 코드), `chart` (`free`, `paid`, `grossing`), `limit` (1~300, 기본 50) |
| `list_alerts` | 순위 변동·정산·연결 오류 등 최근 알림을 최신순으로 조회. | `limit` (1~50, 기본 20) |
| `list_reviews` | App Store·Google Play 최근 리뷰(별점·제목·내용·국가·버전)와 국가별 평점 조회 *(프로·맥스 요금제)*. | `app`, `store` (`app_store`, `play`), `country`, `limit` (1~50, 기본 20) |
| `get_payouts` | 플랫폼별 예상 정산일(App Store: 2개월 뒤 4일, Google Play: 다음 달 15일, AdMob·AdSense: 다음 달 21일)과 예상 금액 조회. | `app` |
| `get_insights` | 매일 아침 생성되는 오늘의 제안(급증·급락·광고 효율·새 시장) 조회 *(스타터 하루 1개, 프로·맥스 최대 3개)*. | *(없음)* |
| `list_flows` | 수익 플로우(App Store 앱·Play 앱·AdMob 앱·AdSense 사이트)와 GA4 스트림 목록 조회. 기본값은 앱에 묶이지 않은 항목만. | `unassigned_only` (boolean, 기본 `true`) |
| `list_keywords` | 추적 중인 App Store 검색 키워드별 현재 순위(1~200위, `201`=200위 밖), 전일 대비 변동, 상위 3개 앱 및 워크스페이스 자리 현황 조회 *(스타터 10 / 프로 50 / 맥스 200자리)*. | `app`, `country` |
| `get_keyword` | 키워드 하나의 일별 순위 추이(`7`·`30`·`90`일)와 현재 상위 5개 경쟁 앱 조회. | `id` 또는 `app` + `term` (+ `country`), `days` (`7`, `30`, `90`) |
| `get_keyword_advice` | Appcanto 앱에서 마지막으로 받은 AI ASO 키워드 추천(추천 키워드, 제거 후보, 100자 키워드 필드 초안) 조회 *(프로·맥스 요금제)*. | `app` *(필수)*, `country` |
| `get_subscriptions` | App Store·Google Play 구독 지표 요약: 현재 유료 구독자, 무료 체험, 결제 문제, 체험→유료 전환율, 갱신, 자발/비자발 해지, 해지 사유, 환불, 구독 수익, 일별 추이. | `app`, `from`, `to` |

### 기준 시각·금액 성격 필드 (v1.4.0)

`list_apps`, `get_metrics`, `get_payouts`, `get_subscriptions` 응답에는 숫자가 언제 기준인지, 금액을 어떻게 계산했는지 알려 주는 필드가 함께 들어 있습니다. v1.3.0 필드의 이름과 모양은 그대로입니다.

| 필드 | 뜻 |
| --- | --- |
| `data_as_of` | Appcanto가 데이터를 마지막으로 가져온 시각(ISO 8601, UTC). 요청한 시각이 아닙니다. 연결이 여러 개면 가장 오래된 시각이고, 하나라도 모르면 `null`입니다. `list_apps`는 앱마다도 줍니다. |
| `latest_finalized_report_date` | 플랫폼의 보고 기간이 마감됐다고 보는 마지막 날. 플랫폼별 보고 일정으로 계산한 값이며, 플랫폼이 보내 준 확정 통보가 아닙니다. 이 뒤 날짜의 숫자는 바뀔 수 있습니다. 연결이 여러 개면 가장 이른 날이고, 하나라도 모르면 `null`입니다. `list_apps`는 앱마다도 줍니다. |
| `sources[]` | 같은 정보를 플랫폼별로 나눈 목록: `provider`, `data_as_of`, `latest_report_date`(보고서 데이터가 있는 마지막 날), `latest_finalized_report_date`. |
| `amount_basis` | `estimated`(추정) 또는 `settled`(정산 확정). 아직 정산 보고서를 가져오지 않아 **지금은 항상 `estimated`**입니다. 금액이 아닌 지표에는 없습니다. `get_payouts`는 정산 건마다도 줍니다. |
| `fx_as_of` | 원화로 바꿀 때 쓴 가장 최근 환율 기준일. 바꾼 금액이 없거나 확인하지 못하면 `null`입니다. 날짜마다 그날 환율을 쓰며, 기간과 방식은 `fx` 객체에 있습니다. 금액이 아닌 지표에는 없습니다. |
| `comparison` | `list_apps`에만 있습니다. 비교한 이번 달(`current`)과 지난달 같은 기간(`previous`)의 `from`, `to`, `days`. 시간대는 `Asia/Seoul`입니다. |

- `latest_finalized_report_date` 이전 날짜라도 금액이 실제 입금액과 같다는 뜻은 아닙니다. 금액의 성격은 `amount_basis`로 확인하세요.
- `get_payouts`의 `settled`는 번 달이 마감됐는지를 달력 규칙으로 표시한 값이며, 금액이 확정됐다는 뜻이 아닙니다.

### 관리 도구 (9개, 관리자 권한 키 전용)

관리 도구는 **관리자 권한** API 키와 워크스페이스 편집/소유자 권한이 필요합니다. 서버 지침에 따라 AI는 변경 도구를 호출하기 전에 사용자에게 먼저 확인을 요청합니다.

| 도구 이름 | 설명 | 주요 파라미터 |
| --- | --- | --- |
| `create_app` | 새 앱을 만들고 선택적으로 수익/GA4 플로우를 바로 묶음(요금제 앱 수 한도 적용). | `name` *(필수)*, `flows[]`, `workspace` |
| `rename_app` | 기존 앱의 이름 변경. | `app` *(필수)*, `name` *(필수)* |
| `attach_flow` | 같은 워크스페이스 내 수익 플로우 또는 GA4 스트림을 앱에 연결. | `flow` *(필수)*, `app` *(필수)* |
| `detach_flow` | 과거 데이터 삭제 없이 플로우를 앱에서 분리. | `flow` *(필수)* |
| `add_keywords` | App Store 검색 키워드를 국가별로 추가(요금제 자리 한도 적용). | `app` *(필수)*, `keywords[]` *(필수)*, `countries[]` *(필수)* |
| `remove_keyword` | 추적 중인 키워드를 삭제해 자리를 비움. | `id` 또는 `app` + `term` (+ `country`) |
| `create_connect_link` | 키를 AI 대화에 붙여 넣지 않고 안전하게 플랫폼을 연결할 수 있는 임시 링크 생성(App Store 30분, Google OAuth 10분 유효, *권장 · 소유자 전용*). | `provider` (`asc`, `play`, `admob`, `adsense`, `ga4`), `bucket`, `fee_rate`, `workspace` |
| `connect_app_store` | App Store Connect API 키로 직접 연결(Apple 검증 후 서버 암호화 저장, 소유자 전용). | `issuer_id`, `key_id`, `private_key`, `vendor_number`, `workspace` |
| `connect_google_play` | Google Play 서비스 계정 JSON과 보고서 버킷으로 직접 연결(검증 후 서버 암호화 저장, 소유자 전용). | `service_account`, `bucket`, `fee_rate`, `workspace` |

---

## 실전 질문 예시

연결 후 AI에게 이렇게 물어보세요:

1. **이번 달 수익 요약:** *"내 모든 앱의 이번 달 수익을 지난달 같은 기간과 비교해서 표로 정리해 줘."*
2. **플랫폼별 매출 비교:** *"최근 30일 동안 App Store, Google Play, AdMob 수익 비중이 각각 어떻게 돼?"*
3. **다가오는 정산일:** *"앞으로 들어올 애플, 구글 플레이, 애드몹 정산 날짜랑 예상 입금액 알려 줘."*
4. **차트 순위 급변 확인:** *"오늘 App Store랑 Google Play에서 순위가 가장 크게 오르거나 떨어진 나라가 어디야?"*
5. **검색 키워드(ASO) 분석:** *"미국이랑 한국에서 추적 중인 검색 키워드 중 지난 30일간 순위가 오른 키워드랑 상위 5개 경쟁 앱 알려 줘."*
6. **구독 전환·해지 진단:** *"[앱 이름] 최근 30일 무료 체험→유료 전환율, 갱신 수, 해지 사유 비중 분석해 줘."*
7. **최근 리뷰 요약:** *"[앱 이름] 최근 1~2점 리뷰에서 반복되는 버그나 불만 사항을 묶어서 정리해 줘."*
8. **아침 운영 브리핑:** *"오늘의 Appcanto 제안이랑 최근 알림을 가져와서 오늘 가장 먼저 확인해야 할 일을 알려 줘."*

---

## 보안 및 권한 모델

- **기본 읽기 전용:** 조회만 원한다면 **재무 권한** API 키를 선택하세요. 쓰기 도구는 목록에 노출되지도 않습니다.
- **삭제 불가 설계:** 어떤 API 키로도 앱 삭제, 플랫폼 연결 삭제, 수익 데이터 삭제, 수동 동기화 요청은 불가능합니다.
- **DB 행 수준 보안(RLS):** 모든 요청은 키 소유자의 PostgreSQL RLS 권한으로 실행되며, 공유 시 금액이 숨겨진 앱은 금액이 노출되지 않습니다.
- **토큰 해시 저장:** API 키는 서버에 SHA-256 해시로만 저장되며, **설정 › 통합**에서 언제든 즉시 폐기할 수 있습니다.
- **도구 호출 기록:** 도구를 부를 때마다 키의 내부 ID(`credential_id`), 계정 ID, 도구 이름, 결과, 걸린 시간을 서버 로그에 남깁니다. 이 기록에 `act_...` 키 자체, 인자, 오류 문장은 넣지 않으며 `credential_id`는 도구 응답에 들어 있지 않습니다.
- **스토어 읽기 전용 연결:** Google Play, AdMob, AdSense, GA4는 읽기 전용 스코프로 연결하고, App Store Connect는 Finance 역할 팀 키를 권장합니다. 모든 연결 키는 개별 암호화해 서버에만 보관합니다.
- 자세한 보안 구조는 [Appcanto 보안 페이지](https://appcanto.com/security)에서 확인할 수 있습니다.

---

## 요금제 요약

MCP 서버는 **무료 요금제를 포함한 모든 요금제**에서 사용할 수 있습니다(조회 기간, 키워드 자리, 리뷰, 오늘의 제안 등은 워크스페이스 요금제를 따릅니다):

| 요금제 | 월 가격(원) | 앱 수 | 계정 연결 | 과거 기록 | 키워드 자리 | 주요 기능 |
| --- | --- | --- | --- | --- | --- | --- |
| **무료** | ₩0 | 1개 | 2개 | 최근 90일 | 0개 | 하루 1회 갱신, 함께 보기 1명 |
| **스타터** | ₩4,900 | 3개 | 4개 | 전체 | 10개 | 3시간마다 갱신, 순위·정산 알림, 제안 1개/일, CSV |
| **프로** *(7일 무료 체험)* | ₩9,900 | 10개 | 8개 | 전체 | 50개 | 1시간마다 갱신, 리뷰, AI 키워드 추천, 제안 3개/일 |
| **맥스** | ₩29,000 | 30개 | 20개 | 전체 | 200개 | 함께 보기 무제한, 편집자 초대, 알림 나라 무제한 |

연간 결제 시 할인이 적용됩니다. 자세한 내용: [appcanto.com/pricing](https://appcanto.com/pricing)

---

## 링크

- **공식 홈페이지:** [appcanto.com](https://appcanto.com) ([English](https://appcanto.com/en))
- **웹 콘솔:** [console.appcanto.com](https://console.appcanto.com)
- **iOS 앱 (App Store):** [App Store에서 Appcanto 보기](https://apps.apple.com/app/id6839913002)
- **Android 사전 등록:** [appcanto.com/#waitlist](https://appcanto.com/#waitlist)
- **보안 안내:** [appcanto.com/security](https://appcanto.com/security)
- **2026-2027 정산 캘린더:** [appcanto.com/payout-calendar](https://appcanto.com/payout-calendar)
- **요금제:** [appcanto.com/pricing](https://appcanto.com/pricing)
- **문의:** `support@appcanto.com`

## 라이선스

이 리포지토리의 문서 및 설정 예제는 [MIT 라이선스](LICENSE)를 따릅니다.
