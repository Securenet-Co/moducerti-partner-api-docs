# 모두의인증 연동 API 문서

> **버전 2.0 · 2026-12-09**
> **반영 범위**: 버전 2.0은 시험 환경에 먼저 반영되며, 운영 적용일은 따로 안내합니다.
> 연동사 서비스에서 모두의인증으로 업체를 등록하고, 인증 신청을 보내고, 진행 상태를 조회하는 API 규격입니다.
> 같은 버전의 OpenAPI 파일(`openapi.yaml`)과 내용이 같습니다. 버전마다 달라진 점은 맨 아래 8절 변경 이력에 있습니다. 문서 버전과 API 주소의 버전(`/partner/v1`)은 따로 매깁니다.
>
> **버전 2.0에서 달라진 것**: 업체만 등록하고(사업자등록증 파일이 필수입니다), 인증 신청마다 신청자와 동의 값을 싣고, 신청 조회는 연동사가 정한 주문 번호(`externalOrderId`)로만 합니다. 조회 응답에 견적·발급 문서·필요 서류·샘플 보낼 곳이 더해졌고 발급 문서를 내려받을 수 있습니다.
>
> **1.2에서 옮겨 오는 곳**: 2.0은 1.2의 주소·등록 번호·신청 형식을 쓰지 않습니다. 업체를 **다시 등록**해 새 `companyId`를 받아 주세요(8절). 1.2 때 접수한 신청은 주문 번호 조회와 목록(5절)으로 계속 볼 수 있습니다.

## 1. 개요

연동사에서 모두의인증으로 보내는 것은 **API**로, 모두의인증에서 연동사로 알려 드리는 것은 **웹훅**으로 합니다.

| 순서 | 하는 일 | API (연동사 → 모두의인증) | 웹훅 (모두의인증 → 연동사) | 이 문서 |
| --- | --- | --- | --- | --- |
| 1 | 업체 등록 | 업체 등록(업체마다 **한 번**), 등록 확인 | — | 3절 |
| 2 | 인증 신청 | 인증 신청(사진·제품 정보·신청자, 등록 때 받은 `companyId`를 실음) — 업체마다 **여러 번** | — | 4절 |
| 3 | 진행 및 완료 | 신청 조회(건별·묶음·하루 1회 재대조용 목록), 발급 문서(인증서 등) 내려받기 | 상태가 바뀌면 알림(주 경로). 알림을 놓쳤을 때 조회로 맞춥니다 | 조회·내려받기는 5절. 웹훅은 준비 중(6절) |
| 4 | 정산 | 정산 내역 조회 | — | 준비 중(6절) |

- 업체 등록은 업체마다 한 번이고, 그 뒤 같은 `companyId`로 인증 신청을 여러 번 보냅니다. 실제로 신청하는 사람은 신청마다 보냅니다. 신청 1건이 모두의인증의 인증 접수 1건입니다.
- 신청 상태가 바뀌면 웹훅으로 알려 드리고, 알림을 받으면 조회 API로 최신 내용을 확인하는 방식입니다. 웹훅이 열리기 전까지 신청의 진행 상태는 조회 API(5절)로 확인해 주세요.
- 이 문서에서 **연동사**는 이 API로 모두의인증과 연결하는 곳이고, **연동 서비스**는 API 키가 묶이는 단위(연동사의 서비스 하나)입니다. **주문 번호**는 연동사가 신청마다 정하는 `externalOrderId`입니다.

## 2. 인증·공통 규칙·호출 한도

### 2-1. 인증 (API 키)

- 모든 요청에 `x-api-key` 머리글로 API 키를 보냅니다. 다른 방식(예: `Authorization: Bearer`)은 받지 않습니다. 발급 문서 내려받기에서 받은 `Location` 주소로 가는 요청은 이 API가 아니므로 **키를 싣지 않습니다**(5-7).
- API 키는 모두의인증이 발급해 드립니다(연동사마다 따로 전달). 한 키는 한 연동 서비스에 묶여 있고, 그 연동 서비스가 등록한 것만 조회할 수 있습니다.
- 업체 등록, 등록 확인, 인증 신청, 신청 조회, 발급 문서 내려받기에 같은 키를 씁니다.
- 키가 없거나 잘못됐거나 폐기된 경우에는 보통 `401`입니다. 업체 계정에서 발급한 키는, 그 업체가 승인 상태가 아닌 동안 `401` `OPEN_API_KEY_INVALID`입니다. 이때 키는 폐기되지 않으며, 업체가 다시 승인되면 같은 키가 다시 통합니다. 업체가 삭제되면 그 업체의 키는 모두 폐기되어 다시 쓸 수 없고(`401`), 새 키를 발급받아야 합니다. 업체 키가 아직 활성 상태인 경우에는 업체 승인 상태를 검사하기 전에 분당 한도를 먼저 확인하므로(초과 `429`, 한도 확인 실패 `503`), 업체 미승인 `401`보다 `429`·`503`이 먼저 올 수 있습니다. 폐기된 키는 이 순서와 무관하게 `401`입니다. 키가 없는 요청은 본문(파일)을 읽기 전에 거절하며, 인증 시도 한도를 넘으면 `429`, 한도를 확인할 수 없으면 `503`, 파트너 API가 꺼진 환경에서는 `404`가 먼저 올 수 있습니다.

### 2-2. 공통 규칙

| 항목 | 내용 |
| --- | --- |
| 경로 | 모든 요청은 `/partner/v1/` 아래입니다 |
| 주소 | 시험 환경 주소는 API 키와 함께 안내해 드립니다. 이 문서의 요청 예시는 안내받은 주소를 환경 변수 `MODUCERTI_API_BASE`에, 발급받은 키를 환경 변수 `MODUCERTI_PARTNER_KEY`에 넣어 두었다고 가정합니다(주소 모양 예: `https://partner-api.example.com` — 자리 값) |
| 응답 형식 | JSON(UTF-8). 성공 응답 본문 맨 위에 `"statusCode": 200`이 붙습니다. 발급 문서 내려받기만 본문 없는 `302`입니다(5-7) |
| 응답의 시각 | ISO 8601 UTC 문자열(예: `2026-11-19T03:15:00.000Z`) |
| 시각 입력 형식 | `YYYY-MM-DDTHH:mm:ss` + (선택) 소수초 1~3자리(밀리초까지) + **`Z` 또는 `±HH:mm`** (예: `2026-11-19T06:30:00Z`, `2026-11-19T15:30:00+09:00`). 소수초가 4자리 이상이거나 형식이 맞지 않으면 그 칸·쿼리의 `FORMAT` 오류입니다. 달력에 없는 날짜·시각과 연도 범위(1900~2200)를 검사하는지는 칸마다 다릅니다(2-4) |
| `data`의 문자열 | 앞뒤 공백(전각·폭 없는 공백 포함)은 지운 뒤 검사합니다. 필수 칸이 공백뿐이면 `REQUIRED`, NUL 문자(`\u0000`)가 있으면 `FORMAT` 오류입니다. 선택 칸은 공백뿐이거나 `null`이면 보내지 않은 것으로 봅니다. 사업자등록번호만은 이 규칙 대신 따로 정리합니다(3-2) |
| 정의되지 않은 칸 | `data` JSON 안에 우리가 정의하지 않은 칸을 보내면 오류 없이 무시합니다 |
| 칸 추가 | v1에서는 응답에 선택 칸이 추가될 수 있습니다. 모르는 칸은 무시하도록 만들어 주세요 |
| 시험용 데이터 | 시험 환경에서는 실제 고객 정보·제품 사진 대신 시험용 이름·이메일·휴대폰 번호·사업자등록번호·주소·사업자등록증·사진·제품명을 써 주세요. 시험 환경의 데이터는 예고 없이 지워질 수 있습니다 |

### 2-3. 호출 한도 (키마다, 기본값)

| 한도 | 기본값 | 넘었을 때 |
| --- | --- | --- |
| 분당 | 60회 | `429` `OPEN_API_RATE_LIMIT_EXCEEDED`, `Retry-After`(초) 머리글이 붙습니다 |
| 하루 | 10,000회 | `429` `OPEN_API_DAILY_QUOTA_EXCEEDED`. 하루는 한국 시간(KST) 0시 기준입니다 |

- 필요한 호출량이 더 크면 알려 주세요. 키별로 조정할 수 있습니다.
- 업체 등록, 등록 확인, 인증 신청, 신청 조회, 발급 문서 내려받기 호출을 합산해 셉니다.
- 요청이 오류(`400` 등)로 끝나도 호출 횟수에 들어갑니다. 키 없는 요청은 인증 시도 한도로 따로 셉니다.
- 키를 보내지 않았거나 잘못된 키로 짧은 시간에 반복 요청하면 `401` 대신 `429` `OPEN_API_AUTH_ATTEMPTS_EXCEEDED`가 나올 수 있습니다(`Retry-After` 있음).

### 2-4. 기능마다 다른 점

위 규칙은 모든 기능에 공통입니다. 아래는 기능마다 다른 부분만 모은 표이고, 자세한 규칙은 각 절에 있습니다.

| 항목 | 업체 등록 (3절) | 인증 신청 (4절) | 신청 조회·내려받기 (5절) |
| --- | --- | --- | --- |
| 요청 모양 | `multipart/form-data` — `data` + 사업자등록증 파일(필수, 1개) | `multipart/form-data` — `data` + 사진(필수, 1~5장) | GET, 쿼리 |
| 시각 입력 검사 | `agreements.agreedAt` — 형식에 더해 달력에 없는 날짜·시각과 연도(1900~2200)를 **항상** 검사합니다 | `applicant.agreedAt` — 형식에 더해 달력에 없는 날짜·시각과 연도(1900~2200)를 **항상** 검사합니다 | `updatedSince` — 문자열 형식은 묶음·목록 모두 검사하고, 실제 날짜·시각과 연도 범위(1900~2200)는 **목록에서만** 확인합니다 |
| 같은 요청을 다시 보내면 | 같은 연동 서비스 + 같은 사업자등록번호면 같은 등록입니다. 다른 칸이나 파일이 달라도 바꾸지 않고 처음 `companyId`를 돌려줍니다. `on_hold`는 다시 보내도 처리하지 않고 같은 값을 돌려줍니다. 새로 처리하는 예외(이어진 업체가 삭제된 등록, `rejected`)는 3-5에 있습니다 | 같은 연동 서비스 + 같은 `externalOrderId`면 같은 신청입니다. 같은 내용이면 처음 응답, 다른 내용이면 `409`입니다(4-4) | 읽기 전용입니다 |
| 파일 크기 초과(`413`) | 사업자등록증 파일이 10MB 초과 | 사진 한 장이 10MB 초과 | 해당 없음 |

## 3. 업체 등록

### 업체 등록 — `POST /partner/v1/companies`

업체를 모두의인증에 **한 번** 등록합니다. 응답의 `companyId`를 저장해 두셨다가 인증 신청(4절)에 실어 주세요. 업체 등록에는 사람(담당자·신청자) 칸이 없습니다. 신청자는 인증 신청마다 보냅니다(4-2).

### 3-1. 요청 모양

`Content-Type: multipart/form-data`로, 부분(part)을 두 개 보냅니다.

| 부분 이름 | 종류 | 필수 | 내용 |
| --- | --- | --- | --- |
| `data` | 글자 | 필수 | 아래 3-2 칸들을 담은 **JSON 문자열** 하나(UTF-8, 64KiB 이하) |
| `businessRegistrationCertificate` | 파일 | 필수 | 사업자등록증 파일 **1개**. PDF·JPG·PNG, **10MB(10,485,760바이트) 이하**. 형식은 파일 이름·`Content-Type`이 아니라 **파일 내용**으로 확인합니다 |

- 이 두 부분 말고 다른 부분은 보내지 마세요(있으면 `400`, 7-3).
- `data`는 **UTF-8 바이트 기준 64KiB(65,536바이트) 이하**입니다(글자 수가 아님 — 한글은 한 글자가 3바이트).
- 사업자등록증 파일은 **반드시** 실어 보내야 합니다. 파일이 없으면 업체를 확인하기 전에 `400` `VALIDATION_FAILED`(`businessRegistrationCertificate` / `REQUIRED`)이고, 등록은 만들어지지 않습니다(7-3).

### 3-2. `data` JSON 칸

| 칸 | 필수 | 규칙 |
| --- | --- | --- |
| `company.businessRegistrationNumber` | 필수 | 사업자등록번호. 하이픈·공백을 지운 뒤 **숫자 10자리**여야 합니다. **업체를 구분하는 기준**입니다 |
| `company.name` | 필수 | 업체명. 255자 이하 |
| `company.representativeName` | 필수 | 대표자명. 100자 이하 |
| `company.postalCode` | 필수 | 우편번호. 5~10자 |
| `company.address` | 필수 | 주소. 500자 이하 |
| `company.detailedAddress` | 선택 | 상세주소. 500자 이하 |
| `agreements.termsVersion` | 필수 | 업체 등록 때 연동사 화면에서 동의받은 약관 버전. 50자 이하 |
| `agreements.agreedAt` | 필수 | 동의한 시각. 2-2의 시각 입력 형식 |

`company`, `agreements`는 각각 통째로 필수인 객체입니다. 빠지면 `400`입니다.

- 길이·필수 검사는 **앞뒤 공백을 지운 뒤** 합니다. 공백뿐인 필수 칸은 `REQUIRED`입니다.
- `agreements.agreedAt`은 소수초가 4자리 이상이거나, 형식이 맞아도 달력에 없는 날짜·시각(2월 30일, 25시 등)이거나 연도가 1900~2200 밖이면 `FORMAT`입니다.
- 함께 드리는 OpenAPI 파일은 칸 이름·종류·길이·필수 여부를 담지만, 위 두 규칙과 `data`의 바이트 상한까지는 표현하지 못합니다. 최종 판단은 서버가 합니다.
- `company.businessRegistrationNumber`는 다른 칸과 다르게 정리합니다. 하이픈과 공백(전각 공백 포함)을 자리와 상관없이 지운 뒤 숫자 10자리인지 봅니다. 폭 없는 공백은 지우지 않으므로, 가장자리에 있어도 `FORMAT`으로 거절됩니다.

### 3-3. 응답 (`200`)

```json
{
  "statusCode": 200,
  "companyId": "b3a1c0de-0000-4000-8000-000000000001",
  "status": "registered",
  "registeredAt": "2026-11-19T03:15:00.000Z"
}
```

| 칸 | 뜻 |
| --- | --- |
| `companyId` | 업체 등록 번호(UUID). 저장해 두시고 등록 확인·인증 신청에 실어 주세요 |
| `status` | `registered`, `on_hold` 중 하나 (3-4) |
| `registeredAt` | 처음 등록된 시각. 반려(`rejected`)된 등록을 다시 보낸 경우는 새 등록 시각 |
| `holdReason` | `status`가 `on_hold`일 때만 있습니다. 값은 `COMPANY_UNAVAILABLE`(회사 정보 확인 중) 하나입니다 |
| `message` | `status`가 `on_hold`일 때만 있습니다. 고객에게 그대로 보여 드릴 수 있는 안내 문구 |

- `statusCode`(정수 `200`)는 모든 성공 응답에 붙는 칸입니다(2-2). OpenAPI 파일에서도 필수 칸입니다.
- `holdReason`·`message`는 `status`가 `on_hold`일 때만 있고, `registered`에는 이 두 칸이 없습니다.

`on_hold`일 때의 응답 예:

```json
{
  "statusCode": 200,
  "companyId": "b3a1c0de-0000-4000-8000-000000000003",
  "status": "on_hold",
  "registeredAt": "2026-11-21T03:15:00.000Z",
  "holdReason": "COMPANY_UNAVAILABLE",
  "message": "모두의인증이 회사 정보를 확인하고 있습니다"
}
```

### 3-4. 상태 세 가지

| `status` | 뜻 | 할 일 |
| --- | --- | --- |
| `registered` | 등록이 끝났습니다. 인증 신청 때 이어진 업체를 다시 확인하며, 그 확인을 통과하면 신청을 받습니다(통과하지 못하면 `409`, 4-5) | 없음 |
| `on_hold` ("확인 필요") | **모두의인증 담당자가 확인 중**입니다. 확인이 끝나기 전에는 인증 신청을 받을 수 없습니다(`409` `COMPANY_REVIEW_REQUIRED`) | `message`를 고객에게 보여 주세요. 같은 요청을 다시 보내도 풀리지 않습니다. 문의하실 때는 `companyId`를 알려 주세요(등록 응답에는 `traceId`가 없습니다. 오류 응답을 받았다면 그 응답의 `traceId`도 함께) |
| `rejected` (반려) | **모두의인증 담당자가 등록을 반려**했습니다. 인증 신청을 받을 수 없습니다(`409` `COMPANY_REVIEW_REQUIRED`) | `rejectionReason`(아래 표)을 확인해 주세요. 같은 사업자등록번호로 업체 등록을 다시 보내면 새로 접수됩니다(3-5) |

- `on_hold`의 `holdReason`은 `COMPANY_UNAVAILABLE` 하나이고, 고정 `message`는 "모두의인증이 회사 정보를 확인하고 있습니다"입니다.
- 모두의인증에 이미 있는 업체의 구체적인 상태는 응답에 나오지 않습니다.
- `rejected`는 등록 확인(3-7)에서만 나옵니다. 등록 응답(3-3)의 `status`는 `registered`·`on_hold` 중 하나입니다.
- `rejected`에는 `holdReason`·`message`가 없습니다. 반려 사유는 정해진 코드(`rejectionReason`) 1개만 내려갑니다.
- 담당자가 확인을 끝내면 `status`가 `registered` 또는 `rejected`로 바뀌고 `statusChangedAt`(3-7)이 그 시각이 됩니다. **등록 상태 변경 알림(웹훅)은 추후 제공 예정입니다. 그 전에는 등록 확인 조회(`GET /partner/v1/companies/{companyId}`)로 확인해 주세요.**
- `on_hold`가 풀리는 길은 담당자 확인 하나입니다.
- 모두의인증 담당자는 `on_hold` 등록을 반려할 수 있습니다. 다만 이미 인증 신청이 연결된 적 있는 등록은 반려 대상에서 제외되어 반려되지 않습니다. 반려(`rejected`)된 등록은 같은 사업자등록번호로 다시 보내면 새로 접수됩니다.

**`rejectionReason` — 반려 사유 코드**

등록 확인(3-7)의 `status`가 `rejected`일 때만 있습니다.

| `rejectionReason` | 뜻 |
| --- | --- |
| `INVALID_BUSINESS_NUMBER` | 사업자등록번호를 확인할 수 없음 |
| `BUSINESS_CLOSED` | 휴업 또는 폐업한 업체 |
| `CERTIFICATE_INVALID` | 사업자등록증 내용을 확인할 수 없음 |
| `DUPLICATE_REQUEST` | 중복된 등록 요청 |
| `OTHER` | 그 밖의 사유(모두의인증에 문의) |

### 3-5. 같은 등록을 다시 보내면

- **같은 연동 서비스 + 같은 사업자등록번호**면 같은 등록으로 봅니다. 기준은 키 값이 아니라 키가 속한 연동 서비스라서, 키를 바꿔 발급받아도 같은 등록으로 이어집니다. 사업자등록번호는 하이픈·공백을 지운 숫자로 비교합니다.
- 같은 등록이면 처음 받은 `companyId`와 지금 `status`를 그대로 돌려주고, 다른 칸이나 파일이 달라도 바꾸지 않습니다. 응답이 끊겨 결과를 모를 때는 그대로 다시 보내셔도 됩니다.
- 다시 보낸 요청도 **3-1·3-2 규칙을 모두 통과해야** 같은 등록으로 확인합니다. 규칙에 맞지 않으면 기존 등록과 상관없이 입력 오류(사업자등록증 파일이 없는 경우 포함)는 `400` `VALIDATION_FAILED`, 사업자등록증 파일 크기 초과는 `413` `FILE_TOO_LARGE`입니다.
- `on_hold`인 등록을 같은 사업자등록번호로 다시 보내면 처리하지 않고 지금 상태(`on_hold`, 같은 `holdReason`·`message`)를 그대로 돌려줍니다. 파일을 실어도 저장하지 않습니다.
- 예외는 둘입니다. 이 경우 같은 `companyId`에서, 다시 보낸 요청의 내용(필수 칸을 갖춘 `data`와 사업자등록증 파일)으로 처음부터 새로 처리하고, 결과는 `registered` 또는 `on_hold`입니다.
  1. `registered`인데 그 등록에 이어져 있던 업체가 모두의인증에서 삭제된 경우. 업체가 삭제된 것이 아니라 비활성이 된 경우에는 다시 처리하지 않습니다.
  2. 반려(`rejected`)된 등록을 다시 보낸 경우. 사업자등록증은 처음 등록처럼 **필수**입니다. `registeredAt`과 `statusChangedAt`은 새 등록 시각으로 갱신되고 이전 `rejectionReason`은 사라집니다.
- 새로 처리하는 요청이라, 연동 서비스가 지금 새 등록을 받을 수 없는 상태면 `403` `PARTNER_UNAVAILABLE`입니다(이미 처리가 끝난 등록을 그대로 다시 보낸 경우는 처음 결과를 돌려줍니다).
- `companyId`는 **연동 서비스 + 사업자등록번호마다 하나**입니다. 같은 업체의 여러 사람이 신청해도 같은 `companyId`를 쓰고, 신청마다 `applicant`만 그 사람으로 보내 주세요.

### 3-6. 업체는 이렇게 처리됩니다

- **업체**: 같은 사업자등록번호의 업체가 없으면 보내 주신 정보와 사업자등록증으로 새로 만듭니다(삭제된 업체는 없는 것으로 봅니다). 같은 사업자등록번호의 업체가 한 곳뿐이고 그 업체가 승인된 일반 업체이면 그 업체로 이어지며, 기존 업체의 정보는 바꾸지 않습니다.
- 업체가 미승인·비활성·시연이거나 같은 사업자등록번호의 업체가 여럿이면 `on_hold`(`COMPANY_UNAVAILABLE`)입니다.
- **사람**: 업체 등록과 인증 신청은 모두의인증 고객 계정을 찾지도 만들지도 않습니다. 업체 직원 가입도 생기지 않고, 업체 마스터에게 알리지도 않습니다. 새로 만든 업체에는 직원이 없습니다.
  - 신청자가 모두의인증 웹에서 접수를 보려면, 직접 가입해 그 업체에 소속을 신청해야 합니다. 그 업체의 마스터가 승인하며, 승인할 마스터가 없으면 모두의인증 담당자가 승인합니다.
  - 이미 있는 업체에 이어진 경우, 그 업체의 승인된 직원은 모두의인증 웹에서 연동으로 접수한 신청(제품·사진)을 보고, 메모를 고치거나 취소할 수 있습니다. 취소는 조회의 `status`에 반영됩니다(5-4).
- **늘 접수되는 것은 아닙니다**: 등록이 `registered`여도 인증 신청 때 이어진 업체를 다시 확인하고, 통과하지 못하면 `409` `COMPANY_REVIEW_REQUIRED`(4-5)입니다. 접수가 어느 업체에 속하는지는 등록 응답만으로 판단하지 마세요.
- **연동사가 확인해 주실 것**: 신청자가 그 업체 소속인지와 그 이메일의 주인인지는 **연동사가 확인한 뒤** 보내 주세요.

### 3-7. 등록 확인 — `GET /partner/v1/companies/{companyId}`

```json
{
  "statusCode": 200,
  "companyId": "b3a1c0de-0000-4000-8000-000000000001",
  "status": "registered",
  "registeredAt": "2026-11-19T03:15:00.000Z",
  "statusChangedAt": "2026-11-19T03:20:00.000Z"
}
```

`rejected`(반려)일 때의 응답 예:

```json
{
  "statusCode": 200,
  "companyId": "b3a1c0de-0000-4000-8000-000000000004",
  "status": "rejected",
  "registeredAt": "2026-11-21T03:15:00.000Z",
  "statusChangedAt": "2026-11-22T01:00:00.000Z",
  "rejectionReason": "CERTIFICATE_INVALID"
}
```

| 칸 | 뜻 |
| --- | --- |
| `companyId`, `registeredAt` | 3-3과 같음 |
| `status` | `registered`, `on_hold`, `rejected` 중 하나 (3-4) |
| `holdReason`, `message` | 3-3과 같음. `status`가 `on_hold`일 때만 있습니다 |
| `statusChangedAt` | 상태가 마지막으로 바뀐(또는 다시 처리된) 시각 |
| `rejectionReason` | 반려 사유 코드(3-4). `status`가 `rejected`일 때만 있습니다 |

- `on_hold`일 때의 `holdReason`·`message`는 등록 응답(3-3)과 같은 값입니다. 담당자가 확인을 끝내면 `registered` 또는 `rejected`로 바뀌고 `holdReason`·`message` 칸이 사라집니다.
- 반려된 등록은 `404`가 아니라 `200`과 `status` `rejected`로 돌려줍니다. 다시 등록을 보낸 뒤의 조회 결과는 새 등록 기준입니다(`registeredAt`·`statusChangedAt`이 새 등록 시각으로 갱신되고 이전 `rejectionReason`은 사라집니다).
- 등록한 뒤에 이어진 업체의 상태가 바뀌어도(삭제·비활성·시연 등) 이 값은 따라 바뀌지 않습니다. 그 경우 `registered`여도 인증 신청 때 다시 확인에서 막히면 `409` `COMPANY_REVIEW_REQUIRED`입니다(4-5).
- 없는 번호이거나, 다른 연동 서비스의 번호이거나, UUID 형식이 아니거나, 1.2 때 받은 번호면 `404` `COMPANY_REGISTRATION_NOT_FOUND`입니다. 업체 정보는 돌려주지 않습니다.

### 3-8. 요청 예시

```bash
curl -X POST "$MODUCERTI_API_BASE/partner/v1/companies" \
  -H "x-api-key: $MODUCERTI_PARTNER_KEY" \
  --form-string 'data={"company":{"businessRegistrationNumber":"000-00-00000","name":"시험 업체","representativeName":"시험 대표자","postalCode":"00000","address":"시험 주소","detailedAddress":"시험 상세주소"},"agreements":{"termsVersion":"2026-11-01","agreedAt":"2026-11-19T06:30:00Z"}}' \
  -F "businessRegistrationCertificate=@./certificate.pdf;type=application/pdf"
```

- `data`는 **`--form-string`** 으로 보내 주세요. curl의 `-F 'data=…'`는 값 안에 `;`가 있으면 그 뒤를 잘라 보냅니다(업체명·주소에 `;`가 들어가면 깨진 JSON이 되어 `400`이 됩니다).
- 사업자등록증 파일(`businessRegistrationCertificate`)은 빼지 말고 꼭 실어 주세요(3-1).
- 위 값은 형식에 맞는 시험용 자리 값입니다. 같은 사업자등록번호로 다시 보내면 3-5대로 같은 등록이 돌아오니, 새 등록을 시험할 때는 사업자등록번호를 바꿔 주세요.

등록 확인은 위 등록 응답에서 받은 `companyId`를 경로에 넣어 부릅니다(아래 `<companyId>` 자리).

```bash
curl "$MODUCERTI_API_BASE/partner/v1/companies/<companyId>" \
  -H "x-api-key: $MODUCERTI_PARTNER_KEY"
```

## 4. 인증 신청 — `POST /partner/v1/applications`

등록한 업체(`companyId`, 3절)의 이름으로 인증 신청 1건을 **신청자 정보·사진과 함께** 보냅니다. 접수한 신청은 보내신 주문 번호(`externalOrderId`)로 조회합니다(5절).

### 4-1. 요청 모양

`Content-Type: multipart/form-data`로 보냅니다. 부분(part)은 글자 부분 하나와 사진 부분 1~5개입니다.

| 부분 이름 | 종류 | 필수 | 내용 |
| --- | --- | --- | --- |
| `data` | 글자 | 필수 | 아래 4-2 칸들을 담은 **JSON 문자열** 하나(UTF-8, 64KiB 이하) |
| `photos` | 파일 | 필수 | 제품 사진 **1~5장**. 같은 이름 `photos`로 장수만큼 반복해 보냅니다. JPG·PNG, **장당 10MB(10,485,760바이트) 이하**. 형식은 파일 이름·`Content-Type`이 아니라 **파일 내용**으로 확인합니다 |

- 이 두 이름 말고 다른 부분은 보내지 마세요(있으면 `400`, 7-3).
- `data`는 **UTF-8 바이트 기준 64KiB(65,536바이트) 이하**입니다(글자 수가 아님 — 한글은 한 글자가 3바이트).
- 사진은 **보낸 순서대로** 저장하고, **첫 번째 사진이 대표 사진**이 됩니다.
- 한 요청의 전체 크기는 최대 약 50MB(사진 5장 × 10MB)입니다. 사진 주소(URL)를 보내는 방식이나 사진만 따로 올리는 경로는 없습니다.
- `Content-Type: application/json` 본문은 받지 않습니다(`400`, 7-3).

### 4-2. `data` JSON 칸

| 칸 | 필수 | 규칙 |
| --- | --- | --- |
| `externalOrderId` | 필수 | 연동사가 정하는 주문 번호. 100자 이하, **쉼표(`,`)는 쓸 수 없습니다**. 같은 신청을 다시 보낼 때의 기준(4-4)이자 조회 열쇠(5절)입니다 |
| `companyId` | 필수 | 업체 등록 응답의 번호. 앞뒤 공백을 지운 뒤 1~100자입니다. 새 신청을 처리할 때 UUID 형식과 같은 연동 서비스의 등록인지 확인합니다 |
| `workspaceId` | 선택 | 연동사 쪽 워크스페이스 구분값. 100자 이하 |
| `applicant.name` | 필수 | 신청자(이 신청을 실제로 내는 사람) 이름. **50자 이하** |
| `applicant.email` | 필수 | 신청자 이메일. 이메일 형식, **50자 이하**. 앞뒤 공백을 지우고 소문자로 바꿔 저장합니다. **같은 사람을 가르는 기준**입니다 |
| `applicant.phone` | 필수 | 신청자 한국 휴대폰 번호. `01012345678`, `010-1234-5678`, `+821012345678` 모두 받습니다(30자 이하) |
| `applicant.agreedAt` | 필수 | 이 신청자가 **처음 동의한** 시각. 2-2의 시각 입력 형식 |
| `applicant.termsVersion` | 필수 | 그때 동의한 약관 버전. 50자 이하 |
| `product.name` | 필수 | 제품명. 100자 이하 |
| `product.modelName` | 선택 | 모델명. 100자 이하 |
| `product.linkUrl` | 선택 | 제품 링크. `http://` 또는 `https://`로 시작하고 공백이 없는 주소, 500자 이하 |
| `product.note` | 선택 | 담당자에게 전할 메모. 1,000자 이하 |

`applicant`, `product`는 각각 통째로 필수인 객체입니다. 빠지면 `400`입니다.

- 길이·필수 검사는 **앞뒤 공백을 지운 뒤** 합니다. 공백뿐인 필수 칸은 `REQUIRED`입니다.
- `applicant.name`·`applicant.email`이 50자를 넘으면 `400` `VALIDATION_FAILED`(`MAX_LENGTH`)입니다. 이메일은 소문자로 바꾼 값도 50자 이하여야 합니다. 이메일 형식이 아니면 `FORMAT`입니다. 일반 주소와 `@` 앞에 한글을 쓴 주소는 받지만, `@` 앞부분을 따옴표로 감싼 주소(`"..."@example.com` 꼴)는 받지 않습니다(`FORMAT`).
- `applicant.agreedAt`은 소수초가 4자리 이상이거나, 형식이 맞아도 달력에 없는 날짜·시각이거나 연도가 1900~2200 밖이면 `FORMAT`입니다.
- 신청자 정보와 동의 값은 조회 응답에 싣지 않습니다. 접수 뒤의 연락은 모두의인증 담당자가 직접 합니다. 접수한 신청의 신청자를 바꾸는 API는 없습니다. 바꿔야 하면 모두의인증에 문의해 주세요.
- 제품명·모델명·링크·메모는 모두의인증 담당자가 상담·견적 때 참고하는 정보입니다.
- 함께 드리는 OpenAPI 파일은 칸 이름·종류·길이·필수 여부를 담지만, 공백 처리와 `data`의 바이트 상한까지는 표현하지 못합니다. 최종 판단은 서버가 합니다.

**신청자 동의 약속**

- 직원 한 명에게 동의를 **한 번** 받아 주세요. 같은 사람인지는 이메일(앞뒤 공백을 지우고 소문자로 바꾼 값)로 가릅니다.
- 그 **처음 동의한 시각**(`applicant.agreedAt`)과 **그때의 약관 버전**(`applicant.termsVersion`)을 그 직원의 모든 신청에 똑같이 실어 주세요.
- 모두의인증은 신청끼리 대조하지 않고 받은 값을 그대로 저장합니다.

### 4-3. 응답 (`200`)

```json
{
  "statusCode": 200,
  "applicationId": "c4b2d1ef-0000-4000-8000-000000000002",
  "externalOrderId": "ORDER-0001",
  "status": "received",
  "receivedAt": "2026-11-19T03:15:00.300Z"
}
```

| 칸 | 뜻 |
| --- | --- |
| `applicationId` | 모두의인증의 신청 번호(UUID). **참고 번호**이며 조회에는 쓰지 않습니다 |
| `externalOrderId` | 보내 주신 주문 번호 |
| `status` | 접수 응답에서는 항상 `received`입니다. 지금 상태는 신청 조회(5절)로 확인해 주세요 |
| `receivedAt` | 접수된 시각 |

### 4-4. 같은 `externalOrderId`로 다시 보내면

- **같은 연동 서비스 + 같은 `externalOrderId`** 면 같은 신청으로 봅니다. 기준은 키 값이 아니라 키가 속한 연동 서비스라서, 키를 바꿔 발급받아도 같은 신청으로 이어집니다.
- 그래서 `externalOrderId`는 **연동 서비스 전체에서 유일**해야 합니다. 워크스페이스 안에서만 유일한 번호를 쓰면 안 됩니다. `workspaceId`가 달라도 `externalOrderId`가 같으면 같은 신청으로 보고, `workspaceId`도 `data`의 칸이라 값이 다르면 다른 내용(`409`)이 됩니다.
- **같은 내용**이면 처음 받은 응답(같은 `applicationId`·같은 `receivedAt`, `status`는 `received`)을 그대로 돌려주고, 사진을 다시 저장하지 않습니다. 응답이 끊겨 결과를 모를 때는 **같은 내용 그대로** 다시 보내셔도 중복 접수가 생기지 않습니다.
- **다른 내용**이면 `409` `EXTERNAL_ORDER_CONFLICT`이고, 처음 접수한 신청은 바뀌지 않습니다. 내용을 바꾸려면 새 `externalOrderId`로 보내 주세요.
- "같은 내용"은 **`data`의 칸 값(정리한 값)** 과 **사진 파일의 내용·보낸 순서**로 판단합니다. **`applicant`의 다섯 칸(신청자와 동의 값)도 비교합니다.** 신청자나 동의 값만 달라도 `409`입니다.
  - 문자열은 앞뒤 공백을 지우고 비교합니다. `companyId`와 `applicant.email`은 대소문자를 구분하지 않고, `applicant.phone`은 숫자로 정리한 값(`+82` 표기도 `0`으로 시작하는 번호)으로, `applicant.agreedAt`은 같은 순간이면 표기(시간대)가 달라도 같게 봅니다.
  - 사진 한 장의 내용이 다르거나, 순서나 장수가 다르면 다른 내용입니다. 사진 파일 이름과 `Content-Type`은 보지 않습니다.
  - 사진을 다시 압축하거나 크기를 바꿔 파일 내용이 달라지면, 바꾼 요청이 입력·사진 규칙을 통과했을 때 `409`가 됩니다. 재전송에는 **처음 보낸 파일 그대로** 써 주세요.
- 재전송도 요청 모양, 사진 규칙, `data`의 필수 칸·종류·길이·문자·형식 규칙을 먼저 검사합니다. 여기서 입력 오류는 `400 VALIDATION_FAILED`, 사진 크기 초과는 `413 FILE_TOO_LARGE`입니다. 검사를 통과하면 기존 신청의 내용을 대조합니다. `companyId`의 UUID 형식과 등록 소유는 새 신청에서만 확인합니다.
- 이미 접수된 신청을 같은 내용으로 다시 보낸 경우는, 그 뒤 사정이 바뀌었더라도(예: 연동 서비스가 새 신청을 받을 수 없는 상태) 처음 응답을 돌려줍니다.
- 1.2 때 접수한 주문 번호를 2.0 형식으로 다시 보내면 `409` `EXTERNAL_ORDER_CONFLICT`입니다. 처음 신청은 바뀌지 않고 중복 접수도 생기지 않습니다.

### 4-5. 신청을 접수하지 못하는 경우

입력이 규칙에 맞아도 아래 경우에는 신청을 만들지 않습니다(사진도 저장하지 않습니다).

| 응답 | 언제 | 할 일 |
| --- | --- | --- |
| `400` `VALIDATION_FAILED` (`companyId` / `INVALID`) | 새 신청에서 `companyId`가 UUID 형식이 아니거나, 없는 등록이거나, 다른 연동 서비스의 등록이거나, 1.2 때 받은 번호 | 2.0 업체 등록 응답의 `companyId`인지 확인해 주세요 |
| `409` `COMPANY_REVIEW_REQUIRED` | 이 `companyId`의 등록으로는 지금 신청을 접수할 수 없습니다. 등록 상태가 `on_hold`·`rejected`인 경우, 그리고 `registered`여도 신청 때 다시 확인에서 이어진 업체를 받을 수 없는 경우(삭제·비활성·미승인·시연 등)입니다 | 아래 설명대로 `GET`으로 등록 `status`를 확인해 주세요. 문의하실 때는 `companyId`와 **이 `409` 응답의 `traceId`**를 함께 보내 주세요 |
| `409` `EXTERNAL_ORDER_CONFLICT` | 같은 `externalOrderId`로 다른 내용이 이미 접수되어 있음(4-4) | 새 `externalOrderId`로 보내거나, 처음 보낸 내용 그대로 다시 보내 주세요 |
| `403` `PARTNER_UNAVAILABLE` | 이 연동 서비스로 지금 새 신청을 받을 수 없음 | 모두의인증에 문의해 주세요 |

- `409` `COMPANY_REVIEW_REQUIRED`는 같은 요청을 자동으로 다시 보내도 풀리지 않습니다. 자동으로 다시 시도하지 마세요.
- 먼저 `GET /partner/v1/companies/{companyId}`(3-7)로 등록 `status`를 확인해 주세요.
  - `on_hold`이면 `message`를 고객에게 보여 주세요. 담당자 확인이 끝나기 전에는 신청을 받을 수 없습니다.
  - `rejected`(반려)이면 같은 사업자등록번호로 업체 등록을 다시 보낸 뒤, 등록이 `registered`가 되면 신청해 주세요.
  - `registered`인데 `409`가 이어지면, 이어졌던 업체가 삭제된 경우에 한해 같은 등록을 사업자등록증 파일과 함께 다시 보내면 새로 처리됩니다(3-5). 비활성이 된 경우는 다시 보내도 처음 값 그대로입니다.
- 그래도 같으면 `companyId`와 이 `409` 응답의 `traceId`를 함께 보내 문의해 주세요.

### 4-6. 요청 예시

```bash
curl -X POST "$MODUCERTI_API_BASE/partner/v1/applications" \
  -H "x-api-key: $MODUCERTI_PARTNER_KEY" \
  --form-string 'data={"externalOrderId":"ORDER-0001","companyId":"<companyId>","workspaceId":"ws-test-01","applicant":{"name":"시험 신청자","email":"applicant@example.com","phone":"010-0000-0000","agreedAt":"2026-11-18T06:30:00Z","termsVersion":"2026-11-01"},"product":{"name":"시험 제품(무선 충전기)","modelName":"TEST-WC-100","linkUrl":"https://example.com/items/test-0001","note":"시험 신청입니다."}}' \
  -F "photos=@./photo-1.jpg;type=image/jpeg" \
  -F "photos=@./photo-2.png;type=image/png"
```

- `<companyId>`에는 업체 등록 응답에서 받은 번호를 넣어 주세요. 새 신청에는 아직 사용하지 않은 `externalOrderId`를 쓰세요.
- `data`는 **`--form-string`** 으로 보내 주세요. curl의 `-F 'data=…'`는 값 안에 `;`가 있으면 그 뒤를 잘라 보냅니다(메모나 링크에 `;`가 들어가면 깨진 JSON이 되어 `400`이 됩니다).
- 사진은 `-F "photos=@파일"`을 장수만큼 반복합니다. 순서대로 저장되고 첫 장이 대표 사진입니다.
- 같은 `externalOrderId`에 처음과 같은 `data` 값과 사진 파일을 같은 순서로 보내면 처음 접수 응답을 받습니다. 유효한 요청이지만 내용이 다르면 `409 EXTERNAL_ORDER_CONFLICT`입니다(4-4).

## 5. 신청 조회

조회는 읽기 전용이고, 같은 연동 서비스로 보낸 신청만 보입니다. 응답 칸은 세 조회가 같습니다.

**조회 열쇠는 주문 번호(`externalOrderId`)뿐입니다.** 응답의 `applicationId`는 참고 번호이며, 이 번호로는 조회할 수 없습니다.

조회 범위는 연동 서비스 전체입니다. `workspaceId`로 나눠 보여 주지 않으므로, 워크스페이스별 접근 제어는 연동사가 합니다.

| 칸 | 뜻 |
| --- | --- |
| `applicationId` | 모두의인증의 신청 번호(참고 번호) |
| `externalOrderId` | 연동사가 보낸 주문 번호 |
| `status` | 지금 상태(5-4). 프로젝트가 여럿이면 합쳐서 계산합니다(5-6) |
| `statusChangedAt` | 이 상태가 된 시각. 상태 기록을 바탕으로 계산하며, 기록이 부족하면 그 신청이 마지막으로 수정된 시각(그것도 없으면 접수 시각)을 대신 씁니다. 상태 값은 정확하지만 이 시각은 실제보다 늦을 수 있습니다. 접수 직후에는 `receivedAt`보다 조금 이를 수 있습니다(아래 예시처럼). 프로젝트가 여럿이면 그중 가장 늦은 시각입니다 |
| `receivedAt` | 접수 시각 |
| `quote` | 견적과 입금 안내. 없으면 `null`(5-5) |
| `documents` | 발급 문서 목록. 없으면 빈 목록(5-5) |
| `requiredDocuments` | 필요 서류 목록. 인증이 지정되기 전에는 빈 목록(5-5) |
| `sampleDestination` | 샘플을 보낼 모두의인증 주소. 안내 주소가 설정되지 않았거나 비어 있으면 `null`(5-5) |
| `projects` | 이 신청의 프로젝트 목록. 하나 이상입니다(5-6) |

### 5-1. 건별 — `GET /partner/v1/applications/by-order?externalOrderId=…`

| 쿼리 | 필수 | 뜻 |
| --- | --- | --- |
| `externalOrderId` | 필수 | 접수 때 보낸 주문 번호. 앞뒤 공백을 지운 뒤 100자 이하이고 쉼표는 쓸 수 없습니다. 주문 번호에 `/`·`?`·`#`·`&` 등이 있으면 **URL 인코딩**해 보내 주세요 |

```json
{
  "statusCode": 200,
  "applicationId": "c4b2d1ef-0000-4000-8000-000000000002",
  "externalOrderId": "ORDER-0001",
  "status": "in_progress",
  "statusChangedAt": "2026-11-20T02:00:00.000Z",
  "receivedAt": "2026-11-19T03:15:00.300Z",
  "quote": {
    "totalAmount": 1100000,
    "currency": "KRW",
    "updatedAt": "2026-11-20T05:00:00.000Z",
    "depositAccount": "시험은행 000-000000-00-000 (예금주 시험)"
  },
  "documents": [
    {
      "documentId": 101,
      "label": "시험 성적서",
      "fileName": "test-report.pdf",
      "issuedAt": "2026-11-27T01:00:00.000Z"
    }
  ],
  "requiredDocuments": [
    { "name": "제품 설명서", "description": "제품 사양을 확인할 수 있는 자료" }
  ],
  "sampleDestination": "서울특별시 예시구 예시로 123 4층 (예시 주소)",
  "projects": [
    {
      "projectNo": "P-0000-0001",
      "kind": "new",
      "status": "in_progress",
      "quote": {
        "totalAmount": 1100000,
        "currency": "KRW",
        "updatedAt": "2026-11-20T05:00:00.000Z",
        "depositAccount": "시험은행 000-000000-00-000 (예금주 시험)"
      },
      "documents": [
        {
          "documentId": 101,
          "label": "시험 성적서",
          "fileName": "test-report.pdf",
          "issuedAt": "2026-11-27T01:00:00.000Z"
        }
      ],
      "requiredDocuments": [
        { "name": "제품 설명서", "description": "제품 사양을 확인할 수 있는 자료" }
      ]
    }
  ]
}
```

- 없는 주문 번호이거나 다른 연동 서비스의 번호면 같은 `404` `APPLICATION_NOT_FOUND`입니다.
- `externalOrderId`가 없거나 공백뿐이면 `400` `VALIDATION_FAILED`(`externalOrderId` / `REQUIRED`), 100자를 넘으면 `MAX_LENGTH`, 쉼표·NUL 문자가 있거나 같은 쿼리를 두 번 보내면 `FORMAT`입니다.

### 5-2. 묶음 — `GET /partner/v1/applications?externalOrderIds=…`

- `externalOrderIds`(주문 번호)를 쉼표로 이어 보냅니다.
- 한 번에 **최대 50건**(중복을 뺀 개수)입니다. 넘으면 `400` `TOO_MANY_IDS`입니다.
- 쉼표로 나눈 각 항목의 앞뒤 공백은 지웁니다. `externalOrderIds` 전체는 6,000자 이하여야 합니다. 주문 번호에 `&`·`#` 등이 있으면 URL 인코딩해 보내 주세요.
- 모두의인증 신청 번호로 묶어 조회하는 방식은 없습니다. `ids` 쿼리를 보내면(`ids[]` 같은 모양 포함) `400` `VALIDATION_FAILED`(`ids` / `INVALID`)입니다. 다른 쿼리도 규칙에 어긋나면 그 오류가 먼저 올 수 있으며, 어느 경우에도 신청 정보는 돌려주지 않습니다.
- **묶음 조회에는 `after`·`limit`·`state`·`updatedSince`를 생략해 주세요.** 함께 보내면 `after`의 길이·NUL 문자, `limit`의 숫자 형식, `state`의 허용값, `updatedSince`의 문자열 형식을 검사합니다. 위반하면 묶음도 `400 VALIDATION_FAILED`입니다. 이 검사를 통과하면 묶음에서는 네 값을 무시합니다. 실제 달력 날짜와 `after`가 유효한 커서인지는 목록에서만 확인합니다.

```json
{
  "statusCode": 200,
  "items": [
    {
      "applicationId": "c4b2d1ef-0000-4000-8000-000000000002",
      "externalOrderId": "ORDER-0001",
      "status": "received",
      "statusChangedAt": "2026-11-19T03:15:00.100Z",
      "receivedAt": "2026-11-19T03:15:00.300Z",
      "quote": null,
      "documents": [],
      "requiredDocuments": [],
      "sampleDestination": "서울특별시 예시구 예시로 123 4층 (예시 주소)",
      "projects": [
        {
          "projectNo": "P-0000-0001",
          "kind": "new",
          "status": "received",
          "quote": null,
          "documents": [],
          "requiredDocuments": []
        }
      ]
    }
  ],
  "notFound": ["ORDER-0002"]
}
```

- `notFound`에는 찾지 못한 주문 번호가 담깁니다.
- `items`는 요청한 순서입니다(똑같은 값을 반복해 보내면 한 번만 담깁니다).
- 없는 번호와 다른 연동 서비스의 번호는 오류 없이 `notFound`에 각 항목의 앞뒤 공백을 지운 값으로 담깁니다. 이유는 구분해 알려 드리지 않습니다.

### 5-3. 전체 재대조 목록 — `GET /partner/v1/applications`

`externalOrderIds` 없이 부르면 같은 연동 서비스로 보낸 신청 전체를 쪽 단위로 돌려줍니다. 연동사 쪽 목록과 모두의인증 쪽 목록을 맞춰 볼 때 씁니다.

| 쿼리 | 필수 | 뜻 |
| --- | --- | --- |
| `limit` | 선택 | 한 쪽의 개수. 숫자만, 최대 6자리. 기본 50, 1~200 범위로 맞춰집니다(200 초과는 200) |
| `after` | 선택 | 이전 응답의 `nextAfter` 값을 **그대로** 넣습니다(값의 안쪽 구조는 해석하지 마세요). 빈 문자열은 `after`를 보내지 않은 것과 같습니다. 200자를 넘으면 `400` `VALIDATION_FAILED`(`after` / `MAX_LENGTH`), NUL 문자가 있으면 `400` `VALIDATION_FAILED`(`after` / `FORMAT`), 이 검사를 통과했는데 읽을 수 없는 값이면 `400` `INVALID_CURSOR`입니다 |
| `state` | 선택 | `open`만 가능합니다. 아직 끝나지 않은 신청(`received`, `in_progress`)만 돌려줍니다. 다른 값은 `400` `VALIDATION_FAILED`(`state` / `ONE_OF`) |
| `updatedSince` | 선택 | 2-2의 시각 입력 형식(소수초는 3자리까지, 4자리 이상은 `400` `VALIDATION_FAILED`(`updatedSince` / `FORMAT`)). 그 시각 **이후(같은 시각 포함)에 접수되었거나, 상태 기록이 생겼거나, 프로젝트가 더해지거나 빠진** 신청만 돌려줍니다. 겉으로 보이는 `status`가 같아도 포함될 수 있습니다. **견적·발급 문서·필요 서류만 바뀐 것은 이 기준에 들지 않습니다.** |

```json
{
  "statusCode": 200,
  "items": [
    {
      "applicationId": "c4b2d1ef-0000-4000-8000-000000000002",
      "externalOrderId": "ORDER-0001",
      "status": "received",
      "statusChangedAt": "2026-11-19T03:15:00.100Z",
      "receivedAt": "2026-11-19T03:15:00.300Z",
      "quote": null,
      "documents": [],
      "requiredDocuments": [],
      "sampleDestination": null,
      "projects": [
        {
          "projectNo": "P-0000-0001",
          "kind": "new",
          "status": "received",
          "quote": null,
          "documents": [],
          "requiredDocuments": []
        }
      ]
    }
  ],
  "nextAfter": null
}
```

- 위 예시의 `"sampleDestination": null`은 안내 주소가 아직 설정되지 않은 경우입니다(5-5).
- `nextAfter`는 다음 쪽이 있으면 서버가 만든 문자열이고, 마지막 쪽이면 위처럼 `null`입니다. 다음 쪽을 부를 때는 **서버에서 받은 값을 그대로** `after`에 넣어 주세요(직접 만든 값은 `400 INVALID_CURSOR`입니다).

**쪽 넘기는 방법**

1. 첫 쪽은 `after` 없이 부릅니다(필요하면 `limit`, `state`, `updatedSince` 지정).
2. 응답의 `nextAfter`가 `null`이 아니면, 같은 쿼리에 `after=<nextAfter>`를 넣어 다음 쪽을 부릅니다.
3. `nextAfter`가 `null`이면 끝입니다.

- 정렬은 접수 시각이 이른 것부터이고(같으면 `applicationId` 순), 신청의 상태가 중간에 바뀌어도 순서는 변하지 않습니다.
- **빠지지 않는다는 보장은 `state`·`updatedSince` 없이 읽는 "필터 없는 전체 읽기"에만 해당합니다.** 필터 없이 끝까지 읽으면, 읽는 도중 상태가 바뀐 신청도 빠지지 않습니다. 다만 읽는 도중 새로 접수된 신청은 이번 회차에 안 보일 수 있으니 다음 회차에서 확인해 주세요.
- **필터를 켠 목록은 쪽마다 그 시점의 상태로 다시 거릅니다.** 예를 들어 `state=open`으로 첫 쪽을 받은 뒤 다음 쪽을 받기 전에 다음 쪽 대상 신청이 합격·취소 등으로 바뀌면, 그 신청은 이번 `state=open` 읽기에서 빠집니다. 신청을 빠짐없이 맞춰 보는 용도로는 필터를 쓰지 마세요.
- **권장**: 정확한 전체 대조는 필터 없이 전체 읽기를 하고(하루 1회 정도), 자주 돌리는 가벼운 점검은 건별·묶음 조회(최대 50건)나 `updatedSince`로 합니다. `updatedSince`를 쓸 때는 이전 회차를 시작한 시각보다 여유를 두고 앞당겨 겹쳐 읽어 주세요.
- 쪽을 넘기는 동안 같은 `limit`, `state`, `updatedSince`를 유지해 주세요.
- 신청이 많아질수록 한 번의 전체 읽기에 필요한 쪽 수와 시간이 늘어납니다. 호출 한도를 고려해 주기를 정해 주세요.

### 5-4. 상태 5종

| `status` | 뜻 |
| --- | --- |
| `received` | 신청이 접수된 단계입니다 |
| `in_progress` | 진행 중입니다. 상담, 견적, 시험 준비, 시험 중, **시험이 끝났지만 합격·불합격이 확정되기 전**, **취소를 요청했지만 아직 승인되지 않은** 경우가 모두 여기에 들어갑니다 |
| `passed` | 합격 |
| `failed` | 불합격 |
| `unable` | 취소되었거나 더 이상 진행할 수 없게 처리된 신청 |

- **상태는 되돌아갈 수 있습니다.** 예: 합격과 불합격이 정정되는 경우, 취소 요청이 거절되어 `in_progress`로 돌아오는 경우, 취소가 되돌려지는 경우. `passed`·`failed`·`unable`도 최종값으로 굳히지 말고, 이후 조회에서 값이 바뀔 수 있다고 보고 만들어 주세요.
- 상태 값의 종류(위 5개)는 v1에서 바뀌지 않습니다.
- 모두의인증 쪽의 세부 진행 단계 이름은 전달하지 않고 위 5개로만 보여 드립니다.

### 5-5. 진행 정보 — 견적·발급 문서·필요 서류·샘플 보낼 곳

세 조회의 응답에 함께 담깁니다. 값은 모두의인증에서 처리가 진행되면서 생기고 바뀔 수 있습니다. 필요할 때 건별·묶음 조회로 다시 읽어 주세요.

**`quote` — 견적과 입금 안내**

| 칸 | 뜻 |
| --- | --- |
| `quote.totalAmount` | 총 견적가(원, 부가세 포함, 정수) |
| `quote.currency` | `KRW` |
| `quote.updatedAt` | 견적이 마지막으로 바뀐 시각 |
| `quote.depositAccount` | 그 견적의 입금 계좌 안내 문구. 비어 있으면 `null`. 글 그대로 보여 주세요 |

- 최종 견적이 없으면 `quote`가 `null`이고, 이때는 입금 안내도 없습니다. 견적이 저장되면 진행 상태와 상관없이 바로 보입니다.

**`documents` — 발급 문서**

| 칸 | 뜻 |
| --- | --- |
| `documentId` | 문서 번호(**정수**). 내려받기(5-7)에 씁니다 |
| `label` | 문서 이름표. 없으면 `null` |
| `fileName` | 파일 이름 |
| `issuedAt` | 문서가 올라온 시각 |

- 파일 주소는 응답에 담지 않습니다. 5-7의 내려받기로 받아 주세요.
- 문서는 나중에 빠지거나 새로 올라올 수 있습니다.

**`requiredDocuments` — 필요 서류**

| 칸 | 뜻 |
| --- | --- |
| `name` | 서류 이름 |
| `description` | 설명. 없으면 `null` |

- 그 프로젝트의 인증 유형에서 기본으로 필요한 서류 목록입니다. 제출 여부를 나타내지 않으며, 이 API로 서류를 보내는 기능은 없습니다.
- **인증이 지정되기 전에는 빈 목록**입니다. 접수 직후의 신청은 보통 빈 목록입니다.
- 모두의인증에서 고객에게 보여 주지 않거나 삭제한 프로젝트는 `quote`가 `null`이고 `documents`·`requiredDocuments`가 빈 목록입니다.

**`sampleDestination` — 샘플 보낼 곳**

| 칸 | 뜻 |
| --- | --- |
| `sampleDestination` | 샘플을 보낼 모두의인증 주소(문자열 또는 `null`). 글 그대로 보여 주세요 |

- 접수 직후부터 프로젝트 상태와 상관없이 내려갑니다.
- 안내 주소가 설정되지 않았거나 비어 있으면 `null`입니다.
- `projects[]` 안이 아니라 신청마다 맨 위에 **한 번만** 있습니다. 모든 프로젝트에 공통입니다.

### 5-6. 프로젝트가 여럿일 때

신청 1건은 접수할 때 프로젝트 하나로 시작합니다. 이후 모델 추가·재시험 등으로 같은 신청에 프로젝트가 더해질 수 있습니다. `projects`에는 프로젝트마다 한 항목이 있고, **처음 접수한 프로젝트가 맨 앞**입니다.

| `projects[]`의 칸 | 뜻 |
| --- | --- |
| `projectNo` | 모두의인증의 접수 번호(문자열). 형식은 해석하지 마세요 |
| `kind` | `new`(새 접수), `model_add`(모델 추가), `retest`(재시험), `separate_issue`(별도 건) |
| `status` | 그 프로젝트의 상태(5-4) |
| `quote`, `documents`, `requiredDocuments` | 그 프로젝트의 값(5-5) |

- 응답 맨 위의 `quote`·`documents`·`requiredDocuments`는 **맨 앞(처음 접수한) 프로젝트의 값**입니다. 여러 프로젝트를 합치지 않습니다. 다른 프로젝트의 견적·문서는 `projects[]`에서 읽어 주세요.
- `sampleDestination`은 프로젝트별 값이 아니라서 맨 위에만 있습니다(5-5).
- 맨 위 `statusChangedAt`은 프로젝트들의 상태 변경 시각 중 가장 늦은 값입니다.
- 맨 위 `status`는 다음 규칙으로 계산합니다.
  1. 프로젝트가 하나면 그 상태 그대로입니다.
  2. 둘 이상이면 `unable`인 프로젝트는 빼고 계산합니다. 모두 `unable`이면 `unable`입니다.
  3. 남은 것 중 하나라도 `in_progress`면 `in_progress`입니다.
  4. 남은 것에 `received`가 있으면, 모두 `received`일 때는 `received`이고 `passed`·`failed`와 섞이면 `in_progress`입니다.
  5. 남은 것이 모두 끝났으면, `failed`가 하나라도 있으면 `failed`, 모두 `passed`면 `passed`입니다.

| 프로젝트 상태 | 맨 위 `status` |
| --- | --- |
| 하나뿐이고 `unable` | `unable` |
| `passed` + `in_progress` (일부 진행 중) | `in_progress` |
| `unable` + `in_progress` (일부 취소, 나머지 진행 중) | `in_progress` |
| `unable` + `passed` | `passed` |
| `unable` + `unable` (모두 취소) | `unable` |
| `received` + `passed` | `in_progress` |
| `passed` + `failed` | `failed` |

### 5-7. 발급 문서 내려받기 — `GET /partner/v1/applications/by-order/documents/{documentId}?externalOrderId=…`

| 값 | 위치 | 뜻 |
| --- | --- | --- |
| `documentId` | 경로 | 조회 응답의 `documents[].documentId`(정수). 맨 위 목록과 `projects[].documents`의 문서를 모두 받을 수 있습니다 |
| `externalOrderId` | 쿼리 | 그 문서가 속한 신청의 주문 번호(5-1과 같은 규칙) |

받는 과정은 **요청 두 번**입니다.

1. 모두의인증에 `x-api-key`를 실어 요청하면 `302`가 옵니다. 본문은 없고 `Location` 머리글에 **5분 뒤 만료되는 저장소 주소**가 있습니다(`Cache-Control: no-store`).
2. 그 `Location` 주소에 **`x-api-key` 없이** 새 `GET` 요청을 보내 파일을 받습니다.

> **`x-api-key`는 모두의인증으로 보내는 첫 요청에만 실어 주세요. `Location` 요청에는 절대 싣지 마세요.** `Location`은 모두의인증이 아닌 저장소 주소입니다. HTTP 클라이언트의 **리다이렉트 자동 따라가기**를 켜 두면 `x-api-key` 머리글이 저장소까지 따라갈 수 있습니다(도구마다 다릅니다). 자동 따라가기를 끄고, `Location`을 읽어 머리글 없이 새로 요청해 주세요.

```bash
# 1단계: 키를 싣고 요청합니다. 리다이렉트는 따라가지 않고 상태 코드와 Location 주소를 받습니다
body=$(mktemp)
result=$(curl -q -sS -o "$body" -w '%{http_code} %{redirect_url}' -G \
  "$MODUCERTI_API_BASE/partner/v1/applications/by-order/documents/101" \
  --data-urlencode "externalOrderId=ORDER-0001" \
  -H "x-api-key: $MODUCERTI_PARTNER_KEY")
http_code=${result%% *}
location=${result#* }
if [ "$http_code" != "302" ]; then
  echo "내려받기 실패: HTTP $http_code"
  cat "$body"   # 오류 본문의 errorCode를 확인합니다
  location=""
fi
rm -f "$body"
```

```bash
# 2단계: 받은 주소로 새로 요청합니다. x-api-key를 싣지 않습니다
[ -n "$location" ] && curl -q -sS -o test-report.pdf "$location"
```

- 두 명령의 `-q`는 빼지 말고 **첫 번째 인자**로 두세요. curl 사용자 설정 파일(`.curlrc`)을 읽지 않게 합니다. 그 파일에 리다이렉트 따라가기가 켜져 있으면, `-q` 없이는 API 키가 저장소 주소로 함께 전달될 수 있습니다.
- 1단계가 `302`가 아니면 예시는 상태 코드와 오류 본문을 출력하고 2단계 요청을 보내지 않습니다. 본문의 `errorCode`를 확인해 주세요.
- `Location` 주소는 저장하거나 로그에 남기지 마세요. 만료되면 1단계부터 다시 요청해 주세요.
- 파일 이름은 조회 응답의 `fileName`을 써 주세요.
- `404` `APPLICATION_NOT_FOUND`: 없는 주문 번호이거나 다른 연동 서비스의 번호입니다.
- `404` `DOCUMENT_NOT_FOUND`: 그 신청에서 지금 받을 수 있는 문서가 아닙니다(없는 번호, 숫자가 아닌 값, 다른 신청의 문서, 빠진 문서 등).
- `externalOrderId`가 규칙에 맞지 않으면 `400` `VALIDATION_FAILED`입니다(5-1).
- 2단계의 응답은 저장소가 보내는 것이라 이 문서의 오류 모양(7-1)이 아닙니다.

### 5-8. 요청 예시

건별 조회:

```bash
curl -G "$MODUCERTI_API_BASE/partner/v1/applications/by-order" \
  --data-urlencode "externalOrderId=ORDER-0001" \
  -H "x-api-key: $MODUCERTI_PARTNER_KEY"
```

묶음 조회:

```bash
curl "$MODUCERTI_API_BASE/partner/v1/applications?externalOrderIds=ORDER-0001,ORDER-0002" \
  -H "x-api-key: $MODUCERTI_PARTNER_KEY"
```

전체 재대조 목록(첫 쪽, 그리고 응답의 `nextAfter`로 다음 쪽):

```bash
curl "$MODUCERTI_API_BASE/partner/v1/applications?limit=1" \
  -H "x-api-key: $MODUCERTI_PARTNER_KEY"

curl "$MODUCERTI_API_BASE/partner/v1/applications?limit=1&after=<nextAfter>" \
  -H "x-api-key: $MODUCERTI_PARTNER_KEY"
```

## 6. 준비 중인 기능

아래 기능은 준비 중입니다. 규격은 열리는 대로 이 문서와 OpenAPI 파일의 다음 버전에 이어 붙입니다.

| 기능 | 내용 | 상태 |
| --- | --- | --- |
| 웹훅 | 상태가 바뀌면 알려 드립니다. 알림을 받으면 조회 API로 최신 내용을 확인합니다 | 준비 중 |
| 정산 | 정산 내역 조회 | 준비 중 |

## 7. 오류

### 7-1. 오류 모양

모든 오류는 같은 모양입니다. 응답 머리글 `X-Trace-Id`에도 같은 `traceId`가 붙습니다. 문의하실 때 `traceId`를 알려 주시면 빨리 찾을 수 있습니다.

입력 오류(`400`)의 예:

```json
{
  "statusCode": 400,
  "errorCode": "VALIDATION_FAILED",
  "message": "요청 형식이 올바르지 않습니다.",
  "fieldErrors": [ { "field": "company.businessRegistrationNumber", "code": "FORMAT" } ],
  "traceId": "7f0c2b6e-1d2a-4f61-9a3e-2b9d8c4e5a10"
}
```

그 밖의 오류의 예:

```json
{
  "statusCode": 409,
  "errorCode": "EXTERNAL_ORDER_CONFLICT",
  "message": "같은 신청 번호로 다른 내용이 이미 접수되어 있습니다.",
  "fieldErrors": [],
  "traceId": "7f0c2b6e-1d2a-4f61-9a3e-2b9d8c4e5a10"
}
```

- 분기에는 `errorCode`를 쓰세요. `message`는 한국어 문장이며 바뀔 수 있습니다.
- `fieldErrors`는 입력 오류(`400`)일 때만 채워집니다. `field`는 `applicant.email`·`product.name`처럼 점으로 잇고, 여러 부분 요청 자체의 문제면 부분 이름(`data`, `businessRegistrationCertificate`, `photos`)입니다. 보내 주신 값은 응답에 담지 않습니다.
- 이 API가 처리하기 전 단계에서 걸러지는 요청은 위 모양이 아닐 수 있습니다(`traceId`·`X-Trace-Id`가 없을 수 있음). 예: 이 문서에 **없는 경로**로 보낸 요청, `Content-Type: application/json`인데 깨진 본문. 이런 응답은 HTTP 상태 코드로만 판단해 주세요. 업체 등록과 등록 확인 두 경로는 `multipart/form-data`(등록)·GET(확인)으로 부르시면 해당 없습니다.
- `fieldErrors[].code`: `REQUIRED`(비었거나 없음), `FORMAT`(형식이 맞지 않음), `MAX_LENGTH`(너무 김), `TYPE`(종류가 다름), `ONE_OF`(허용된 값이 아님), `INVALID`(그 밖의 맞지 않음).

### 7-2. 오류 코드

| HTTP | `errorCode` | 나오는 곳 | 언제 |
| --- | --- | --- | --- |
| 400 | `VALIDATION_FAILED` | 등록·신청·조회·내려받기 | 칸·쿼리 규칙 위반(`ids` 쿼리를 보낸 경우 포함). 아래 7-3 |
| 400 | `TOO_MANY_IDS` | 조회(묶음) | 묶음에서 중복을 뺀 번호가 50개 초과. `fieldErrors`는 `externalOrderIds / INVALID`입니다 |
| 400 | `INVALID_CURSOR` | 조회(목록) | 목록에서 길이·NUL 검사를 통과한 `after`를 해석할 수 없음. `fieldErrors`는 `after / INVALID`입니다 |
| 401 | `OPEN_API_KEY_REQUIRED` | 공통 | `x-api-key` 머리글이 없거나 비어 있음 |
| 401 | `OPEN_API_KEY_INVALID` | 공통 | 키가 유효하지 않거나 폐기됨. 업체 계정에서 발급한 키는 그 업체가 승인 상태가 아닌 동안에도 나옵니다(키는 폐기되지 않음). 업체가 삭제되면 키가 폐기됩니다(2-1) |
| 403 | `PARTNER_UNAVAILABLE` | 등록·신청 | 이 연동 서비스로 지금 새 등록 또는 새 신청을 받을 수 없음 |
| 404 | `COMPANY_REGISTRATION_NOT_FOUND` | 등록 확인 | 번호가 UUID 형식이 아니거나, 없거나, 다른 연동 서비스의 번호이거나, 1.2 때 받은 번호 |
| 404 | `APPLICATION_NOT_FOUND` | 조회(건별)·내려받기 | 없는 주문 번호이거나 다른 연동 서비스의 번호 |
| 404 | `DOCUMENT_NOT_FOUND` | 내려받기 | 그 신청에서 지금 받을 수 있는 문서가 아님(5-7) |
| 404 | `PARTNER_API_DISABLED` | 공통 | 파트너 API가 꺼진 환경 |
| 404 | (모양이 다를 수 있음) | 공통 | 이 문서에 없는 경로 — 7-1의 셋째 항목처럼 HTTP 상태로 판단 |
| 409 | `EXTERNAL_ORDER_CONFLICT` | 신청 | 같은 `externalOrderId`로 다른 내용이 이미 접수되어 있음(4-4) |
| 409 | `COMPANY_REVIEW_REQUIRED` | 신청 | 이 `companyId`의 등록으로는 지금 신청을 접수할 수 없음. 등록 상태를 확인해 주세요(4-5) |
| 413 | `FILE_TOO_LARGE` | 등록·신청 | 등록은 사업자등록증 파일이 10MB 초과, 신청은 사진 한 장이 10MB 초과 |
| 429 | `OPEN_API_RATE_LIMIT_EXCEEDED` | 공통 | 분당 한도 초과(`Retry-After` 있음) |
| 429 | `OPEN_API_DAILY_QUOTA_EXCEEDED` | 공통 | 하루 한도 초과 |
| 429 | `OPEN_API_AUTH_ATTEMPTS_EXCEEDED` | 공통 | 키 없는·잘못된 키 요청 반복(`Retry-After` 있음) |
| 500 | `INTERNAL_SERVER_ERROR` | 공통 | 서버 내부 오류. 업체 등록은 같은 요청을 다시 보내셔도 되고(3-5), 인증 신청은 같은 내용 그대로 다시 보내셔도 됩니다(4-4) |
| 503 | `OPEN_API_RATE_LIMIT_UNAVAILABLE`, `SERVICE_UNAVAILABLE` | 공통 | 일시적으로 처리할 수 없음. 잠시 뒤 다시 시도해 주세요 |

- **다시 시도해도 되는 오류**: `429`, `500`, `503`, 그리고 네트워크 오류·시간 초과. 인증 신청은 같은 `externalOrderId`·같은 내용으로 다시 보내면 중복 접수가 생기지 않습니다(4-4). 업체 등록은 응답이 끊겨 결과를 모를 때 그대로 다시 보내셔도 됩니다(3-5).

### 7-3. 입력 오류(`400 VALIDATION_FAILED`)의 `fieldErrors`

**업체 등록**

| 경우 | `field` / `code` |
| --- | --- |
| `multipart/form-data`가 아닌 요청 | `data` / `REQUIRED` |
| `data` 부분이 없거나 비어 있음 | `data` / `REQUIRED` |
| `data`가 JSON 객체가 아님(깨진 JSON 포함) | `data` / `FORMAT` |
| `data`가 65,536바이트(UTF-8) 초과 | `data` / `MAX_LENGTH` |
| 글자 부분이 2개 이상(이름과 상관없이) | `data` / `INVALID` |
| 사업자등록증 파일이 없음(업체 확인보다 먼저 검사) | `businessRegistrationCertificate` / `REQUIRED` |
| 파일 부분이 2개 이상(이름과 상관없이) | `businessRegistrationCertificate` / `INVALID` |
| 개수는 맞는데 이름이 다른 부분(글자 1개 또는 파일 1개) | 그 부분 이름(앞 100자) / `INVALID` |
| 사업자등록증 내용이 PDF·JPG·PNG가 아님 | `businessRegistrationCertificate` / `FORMAT` |
| 칸이 없음·비었음 | 그 칸 / `REQUIRED` |
| 칸이 문자열·객체가 아님 | 그 칸 / `TYPE` |
| 길이 초과 | 그 칸 / `MAX_LENGTH` |
| 사업자등록번호·시각 형식이 맞지 않음 | 그 칸 / `FORMAT` |
| 우편번호가 5자 미만 | `company.postalCode` / `INVALID` |

**인증 신청**

| 경우 | `field` / `code` |
| --- | --- |
| `multipart/form-data`가 아닌 요청(JSON 본문 포함) | `data` / `REQUIRED` |
| `data` 부분이 없거나 비어 있음 | `data` / `REQUIRED` |
| `data`가 JSON 객체가 아님(깨진 JSON 포함) | `data` / `FORMAT` |
| `data`가 65,536바이트(UTF-8) 초과 | `data` / `MAX_LENGTH` |
| 글자 부분이 2개 이상(이름과 상관없이) | `data` / `INVALID` |
| 사진이 한 장도 없음 | `photos` / `REQUIRED` |
| 파일 부분이 6개 이상(이름과 상관없이) | `photos` / `INVALID` |
| 개수는 맞는데 이름이 다른 부분(글자 1개, 또는 파일) | 그 부분 이름(앞 100자) / `INVALID` |
| 사진 내용이 JPG·PNG가 아님(PDF·GIF 등) | `photos` / `FORMAT` |
| 칸이 없음·비었음(`applicant`와 그 다섯 칸 포함) | 그 칸 / `REQUIRED` |
| 칸이 문자열·객체가 아님 | 그 칸 / `TYPE` |
| 길이 초과(`applicant.name`·`applicant.email`은 50자) | 그 칸 / `MAX_LENGTH` |
| `externalOrderId`에 쉼표가 있음 | `externalOrderId` / `FORMAT` |
| `applicant.email`이 이메일 형식이 아니거나 `@` 앞부분을 따옴표로 감쌈 | `applicant.email` / `FORMAT` |
| `applicant.phone`이 한국 휴대폰 번호가 아님 | `applicant.phone` / `FORMAT` |
| `applicant.agreedAt`의 형식이 다르거나, 소수초가 4자리 이상이거나, 없는 날짜·시각이거나, 연도가 범위 밖 | `applicant.agreedAt` / `FORMAT` |
| `product.linkUrl`이 `http://`·`https://` 주소가 아님 | `product.linkUrl` / `FORMAT` |
| 칸에 NUL 문자가 있음 | 그 칸 / `FORMAT` |
| 새 신청에서 `companyId`가 UUID 형식이 아니거나, 없는 등록이거나, 다른 연동 서비스의 등록이거나, 1.2 때 받은 번호 | `companyId` / `INVALID` |

**신청 조회·내려받기**

| 경우 | `field` / `code` |
| --- | --- |
| 건별·내려받기에서 `externalOrderId`가 없거나 공백뿐 | `externalOrderId` / `REQUIRED` |
| 건별·내려받기에서 `externalOrderId`가 100자 초과 | `externalOrderId` / `MAX_LENGTH` |
| 건별·내려받기에서 `externalOrderId`에 쉼표·NUL 문자가 있거나 두 번 보냄 | `externalOrderId` / `FORMAT` |
| 묶음·목록에 `ids` 쿼리를 보냄 | `ids` / `INVALID` |
| `externalOrderIds`가 6,000자 초과, `after`가 200자 초과 | 그 쿼리 / `MAX_LENGTH` |
| `externalOrderIds`·`after`에 NUL 문자가 있음 | 그 쿼리 / `FORMAT` |
| `limit`이 숫자 1~6자리가 아님 | `limit` / `FORMAT` |
| `state`가 `open`이 아님 | `state` / `ONE_OF` |
| 묶음·목록에서 `updatedSince` 문자열이 2-2에 적힌 형식과 다름(소수초 4자리 이상 포함) | `updatedSince` / `FORMAT` |
| 목록에서만 `updatedSince`의 연도가 범위를 벗어나거나 실제로 없는 날짜·시각임 | `updatedSince` / `FORMAT` |

### 7-4. 오류가 겹칠 때 어느 것이 먼저인가 (인증 신청)

아래는 현재 처리 단계입니다. 한 단계에서 여러 조건을 어기면 그중 어떤 오류를 먼저 받을지는 보장하지 않습니다.

1. 본문을 읽기 전에 키·호출 한도와 API 사용 가능 여부를 확인합니다. `401`, `429`, 한도 확인 장애의 `503`, API가 꺼진 환경의 `404`가 이때 나올 수 있습니다.
2. 요청 모양, 사진 장수·크기·형식, `data`의 필수 칸·종류·길이·문자·형식 규칙(`applicant` 포함)을 검사합니다. `companyId`도 이때 빈 값·길이·NUL을 검사합니다. 입력 오류는 `400`, 사진 크기 초과는 `413`입니다.
3. 같은 `externalOrderId`의 신청이 이미 있는지 확인 → 있으면 여기서 끝납니다. 같은 내용이면 처음 응답(`200`), 다른 내용이면 `409 EXTERNAL_ORDER_CONFLICT`.
4. 연동 서비스가 새 신청을 받을 수 있는지 → `403 PARTNER_UNAVAILABLE`.
5. 새 신청의 `companyId`가 UUID이고 같은 연동 서비스에 등록된 번호인지 확인합니다. 맞지 않으면 `400`(`companyId` / `INVALID`), 그 등록으로 지금 접수할 수 없으면 `409 COMPANY_REVIEW_REQUIRED`입니다.
6. 사진 저장과 접수 → `200`.

- 예를 들어 이미 접수한 번호로 다시 보낼 때 `companyId`가 비면 `400 REQUIRED`, 100자를 넘으면 `400 MAX_LENGTH`입니다(둘 다 `VALIDATION_FAILED`의 칸별 오류). 반면 다른 짧은 문자열을 넣고 2번을 통과하면, UUID 형식을 확인하기 전에 내용 차이로 `409 EXTERNAL_ORDER_CONFLICT`가 나옵니다.

## 8. 변경 이력

| 버전 | 날짜 | 달라진 점 |
| --- | --- | --- |
| 1.0 | 2026-11-19 | 첫 버전. 회원·업체 등록, 등록 확인, 인증 신청, 신청 조회(건별·묶음·전체 재대조 목록) 규격을 실었습니다. 발급 문서 내려받기·웹훅·정산은 준비 중입니다 |
| 1.0.1 | 2026-11-19 | 규격은 그대로이고 설명을 보탰습니다. `memberId`는 (이메일, 사업자등록번호) 한 쌍마다 하나(3-5), `externalOrderId`는 연동 서비스 전체에서 유일(4-4), `409 MEMBER_REVIEW_REQUIRED`를 받았을 때 할 일(4-5), 조회 범위와 워크스페이스(5절) |
| 1.1 | 2026-11-21 | 등록 `status`가 세 가지가 되었습니다(3-3·3-4). **버전 1.0의 `review_required`는 `certificate_required`로 이름이 바뀌었습니다**(뜻은 같음). 새 상태 `on_hold`("확인 필요")가 추가되었고, `on_hold`일 때만 `holdReason`(`COMPANY_UNAVAILABLE`·`ACCOUNT_UNAVAILABLE`)과 고정 `message`가 응답에 실립니다. 같은 요청을 다시 보내도 처리하지 않고 같은 값을 돌려주며, 등록 확인(3-7)도 같은 값입니다. 성공 응답에 `statusCode`(정수 200)가 있음을 OpenAPI 필수 칸으로 명시했습니다. 사업자등록증을 실어 보낸 등록이 기존 승인 업체에 이어져 `registered`로 끝날 때, 또는 담당자가 `on_hold`를 풀면서 기존 업체에 이어 줄 때, 그 업체에 신청자의 직원 정보가 없으면 승인 대기 직원으로 가입 요청됩니다(`certificate_required`는 업체를 이어 붙이지 않음, 3-6)(1.2에서 바뀜). 인증 신청은 `registered`여도 신청 때 다시 확인에서 막히면 `409`이고, `certificate_required`·`on_hold` 등록으로 신청하면 `409` `MEMBER_REVIEW_REQUIRED`입니다(4-5). 가입 상태 변경 알림(웹훅)은 추후 제공 예정이며 그 전에는 등록 확인으로 확인합니다. 등록 문의는 `memberId`로, 오류 응답(신청 `409` 등)을 받았다면 그 응답의 `traceId`도 함께 보내 주세요 |
| 1.1.1 | 2026-11-23 | 규격은 그대로이고 설명만 고쳤습니다. 업체 계정에서 발급한 키는 그 업체가 승인 상태가 아닌 동안 `401` `OPEN_API_KEY_INVALID`이고 업체가 다시 승인되면 같은 키가 통하며, 업체가 삭제되면 키가 폐기되어 새로 발급받아야 합니다(2-1·7-2). 3-6의 회원 상태 설명에서 모두의인증에 없는 "가입 대기"를 뺐습니다 |
| 1.2 | 2026-11-24 | 규격은 그대로이고 동작 설명만 바뀌었습니다. 연동 등록으로는 모두의인증 업체 직원 가입 요청이 생기지 않습니다(3-6). 버전 1.1의 '승인 대기 직원' 설명은 더 이상 맞지 않습니다. 새 업체를 만들어도 신청하신 분이 첫 마스터가 되지 않고(직원 없는 업체), 같은 사업자등록번호의 업체가 한 곳뿐이고 그 업체가 승인된 일반 업체일 때 신청만 그 업체로 이어집니다(신청 때 업체 상태를 다시 확인해 통과하지 못하면 `409`). 고객이 모두의인증 웹에서 직접 소속을 신청하면 그 업체의 마스터가 승인하고, 마스터가 없으면 모두의인증 담당자가 승인합니다 |
| 2.0 | 2026-12-09 | **1.2와 호환되지 않습니다. 업체를 다시 등록해 주세요.** 업체만 등록합니다: `/partner/v1/members` → `/partner/v1/companies`, `memberId` → `companyId`(연동 서비스 + 사업자등록번호마다 하나), 등록의 `member` 칸 삭제, `holdReason`의 `ACCOUNT_UNAVAILABLE` 삭제, 보류 안내 문구 변경. 1.2 등록 번호는 등록 확인에서 `404`, 새 신청에서 `400`입니다. 인증 신청에 `applicant`(이름·이메일·휴대폰·동의 시각·약관 버전)가 필수가 되었고 이름·이메일은 50자 이하입니다(3절·4절). 오류 코드 `MEMBER_NOT_FOUND` → `COMPANY_REGISTRATION_NOT_FOUND`, `MEMBER_REVIEW_REQUIRED` → `COMPANY_REVIEW_REQUIRED`. 조회는 주문 번호로만 합니다: 건별 `/partner/v1/applications/by-order` 추가, `/partner/v1/applications/{applicationId}` 삭제, `?ids=` 거절. 조회 응답에 견적(입금 계좌 안내 포함)·발급 문서·필요 서류·샘플 보낼 곳·프로젝트별 값이 더해졌고 발급 문서 내려받기가 생겼습니다(5절). 등록 확인의 `status`에는 `rejected`(반려)가 있고 이때 반려 사유 코드 `rejectionReason`이 함께 내려갑니다. 반려된 등록은 같은 사업자등록번호로 다시 보내면 새로 접수됩니다(3-4·3-5·3-7). **업체 등록에는 사업자등록증 파일이 필수입니다**(없으면 `400` `VALIDATION_FAILED`). 1.2의 `certificate_required`(파일 없이 접수해 두는 보류 경로)는 없어져서 등록 `status`는 `registered`·`on_hold`(등록 확인에서는 `rejected` 포함)입니다. 시각 입력(`agreedAt`·`updatedSince`)의 소수초는 3자리(밀리초)까지만 받고, 신청자 이메일의 따옴표 앞부분(`"..."@...`)은 `FORMAT`으로 거절합니다(2-2·4-2). 버전 2.0은 시험 환경에 먼저 반영되며, 운영 적용일은 따로 안내합니다 |
