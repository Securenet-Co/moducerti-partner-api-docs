# 변경 이력

버전 번호는 안내서(`docs/moducerti-partner-api.md`) 맨 위·8절과 `docs/openapi.yaml`의 `info.version`과 같습니다. 문서 버전과 API 주소의 버전(`/partner/v1`)은 따로 매깁니다.

## 2.0 — 2026-12-09

OpenAPI `info.version`: `2.0`

버전 2.0은 시험 환경에 먼저 반영되며, 운영 적용일은 따로 안내합니다.

**1.2와 호환되지 않습니다.** 1.2의 주소·등록 번호·신청 형식은 쓰지 않으므로 업체를 다시 등록해 새 `companyId`를 받아 주세요.

업체 등록

- `POST /partner/v1/members` → `POST /partner/v1/companies`, `GET /partner/v1/members/{memberId}` → `GET /partner/v1/companies/{companyId}`, `memberId` → `companyId`. 옛 주소는 없는 경로(`404`)입니다.
- 업체만 등록합니다. `member` 칸이 없어졌고, 같은 등록의 기준은 연동 서비스 + 사업자등록번호입니다. 고객 계정은 찾지도 만들지도 않습니다.
- `holdReason`에서 `ACCOUNT_UNAVAILABLE`이 없어졌고, 보류 안내 문구는 "모두의인증이 회사 정보를 확인하고 있습니다"입니다.
- 1.2 때 받은 등록 번호는 등록 확인에서 `404`, 새 신청에서 `400`(`companyId` / `INVALID`)입니다.
- 오류 코드: `MEMBER_NOT_FOUND` → `COMPANY_REGISTRATION_NOT_FOUND`, `MEMBER_REVIEW_REQUIRED` → `COMPANY_REVIEW_REQUIRED`.
- 등록 확인의 `status`에는 `rejected`(반려)가 있고 이때 반려 사유 코드 `rejectionReason`이 함께 내려갑니다. 반려된 등록은 같은 사업자등록번호로 다시 보내면 새로 접수됩니다(안내서 3-4·3-5·3-7).
- 업체 등록에는 사업자등록증 파일(`businessRegistrationCertificate`)이 필수입니다. 파일이 없으면 업체를 확인하기 전에 `400` `VALIDATION_FAILED`(`businessRegistrationCertificate` / `REQUIRED`)이고, 1.2의 `certificate_required`(파일 없이 접수해 두는 보류 경로)는 없어졌습니다. 등록 응답의 `status`는 `registered`·`on_hold`, 등록 확인의 `status`는 `registered`·`on_hold`·`rejected`입니다(안내서 3-1·3-4·3-5).
- 반려 사유 `CERTIFICATE_INVALID`의 뜻은 "사업자등록증 내용을 확인할 수 없음"입니다. 이미 인증 신청이 연결된 적 있는 등록은 반려 대상에서 제외되어 반려되지 않으며, 반려 사유는 정해진 코드 1개만 내려갑니다(안내서 3-4).

인증 신청

- `memberId` 대신 `companyId`를 싣고, `applicant`(`name`, `email`, `phone`, `agreedAt`, `termsVersion`)가 필수입니다. 이름·이메일은 50자 이하입니다.
- 직원마다 처음 동의한 시각과 약관 버전을 그 직원의 모든 신청에 반복해 보냅니다(4-2).
- 재전송의 "같은 내용" 비교에 신청자·동의 값이 들어갑니다.
- 시각 입력(`agreements.agreedAt`, `applicant.agreedAt`, 조회의 `updatedSince`)은 소수초를 3자리(밀리초)까지만 받습니다. 4자리 이상은 `400` `VALIDATION_FAILED`(`FORMAT`)입니다(안내서 2-2).
- 신청자 이메일은 일반 주소와 `@` 앞에 한글을 쓴 주소를 받고, `@` 앞부분을 따옴표로 감싼 주소(`"..."@example.com` 꼴)는 `400` `VALIDATION_FAILED`(`FORMAT`)입니다(안내서 4-2).

신청 조회·내려받기

- 조회는 주문 번호(`externalOrderId`)로만 합니다. `GET /partner/v1/applications/by-order`가 새로 생겼고, `GET /partner/v1/applications/{applicationId}`는 없어졌으며, `?ids=`는 `400`으로 거절합니다. `applicationId`는 응답의 참고 번호로 남습니다. 1.2 때 접수한 신청도 주문 번호와 목록으로 조회합니다.
- 조회 응답에 `quote`(입금 계좌 안내 `depositAccount` 포함), `documents`, `requiredDocuments`, `sampleDestination`(샘플 보낼 곳), `projects`가 더해졌습니다(5-5·5-6).
- 발급 문서 내려받기 `GET /partner/v1/applications/by-order/documents/{documentId}`가 생겼습니다. `x-api-key`는 첫 요청에만 싣고 `Location` 요청에는 싣지 않습니다(5-7).
- 웹훅·정산은 계속 준비 중입니다.

## 1.2 — 2026-11-24

OpenAPI `info.version`: `1.2`

규격(경로·칸·응답·오류)은 그대로이고 동작 설명만 바뀌었습니다.

- 연동 등록으로는 모두의인증 업체 직원 가입 요청이 생기지 않습니다(3-6). 버전 1.1의 '승인 대기 직원' 설명은 더 이상 맞지 않습니다. 새 업체를 만들어도 신청자가 첫 마스터가 되지 않고(직원 없는 업체), 같은 사업자등록번호의 업체가 한 곳뿐이고 그 업체가 승인된 일반 업체일 때 신청만 그 업체로 이어집니다(신청 때 업체 상태를 다시 확인해 통과하지 못하면 409). 웹 자료 열람은 고객이 직접 소속을 신청해 그 업체 마스터가 승인하며, 마스터가 없으면 모두의인증 담당자가 승인합니다.

## 1.1.1 — 2026-11-23

OpenAPI `info.version`: `1.1.1`

규격(경로·칸·응답)은 그대로이고 설명만 고쳤습니다.

- 업체 계정에서 발급한 키는 그 업체가 승인 상태가 아닌 동안 `401` `OPEN_API_KEY_INVALID`입니다. 키는 폐기되지 않고, 업체가 다시 승인되면 같은 키가 다시 통합니다. 업체가 삭제되면 그 업체의 키는 모두 폐기되어 다시 쓸 수 없고 새로 발급받아야 합니다. 업체 키가 아직 활성 상태인 경우에는 업체 승인 상태를 검사하기 전에 분당 한도를 먼저 확인하므로(초과 `429`, 한도 확인 실패 `503`), 업체 미승인 `401`보다 `429`·`503`이 먼저 올 수 있습니다. 폐기된 키는 이 순서와 무관하게 `401`입니다(안내서 2-1·7-2).
- 안내서 3-6의 회원 상태 설명에서, 모두의인증에 없는 "가입 대기" 상태를 뺐습니다(on_hold가 되는 회원 상태는 비활성·정지).

## 1.1 — 2026-11-21

- 등록 `status`가 `registered`·`certificate_required`·`on_hold` 세 가지가 되었습니다(안내서 3-3·3-4). **버전 1.0의 `review_required`는 `certificate_required`로 이름이 바뀌었습니다**(뜻은 같습니다). 버전 1.0 기준으로 만드신 곳은 `status` 값 비교를 고쳐 주세요.
- 새 상태 `on_hold`("확인 필요")가 추가되었습니다. `on_hold`일 때만 `holdReason`(`COMPANY_UNAVAILABLE`·`ACCOUNT_UNAVAILABLE`)과 고정 `message`가 응답에 실립니다. 같은 요청을 다시 보내도 처리하지 않고 같은 값을 돌려줍니다(3-5). 등록 확인(3-7)도 같은 값입니다.
- 성공 응답에 `statusCode`(정수 200)가 있음을 OpenAPI의 필수 칸으로 명시했고, 등록·확인 응답 스키마를 상태별 두 모양(`additionalProperties: false`)으로 나눴습니다.
- 승인 대기 직원 가입 요청: 사업자등록증을 실어 보낸 등록이 기존 승인 업체에 이어져 `registered`로 끝날 때, 또는 담당자가 `on_hold`를 풀면서 기존 업체에 이어 줄 때, 그 업체에 신청자의 직원 정보가 없으면 "승인 대기" 직원으로 가입 요청됩니다(이미 직원이면 그대로). `certificate_required`는 업체를 이어 붙이지 않습니다. 업체 마스터가 승인하기 전에는 업체 권한이 없습니다(3-6)(1.2에서 바뀜).
- 인증 신청: `registered`여도 신청 때 이어진 회원·업체를 다시 확인해 통과하지 못하면 `409`이고, `certificate_required`·`on_hold` 등록으로 신청하면 `409` `MEMBER_REVIEW_REQUIRED`입니다(4-5).
- 가입 상태 변경 알림(웹훅)은 추후 제공 예정이며, 그 전에는 등록 확인(`GET /partner/v1/members/{memberId}`)으로 확인합니다. 등록 문의는 `memberId`로, 오류 응답(신청 `409` 등)을 받았다면 그 응답의 `traceId`도 함께 보내 주세요(등록·확인 성공 응답에는 `traceId`가 없습니다).

## 1.0.1 — 2026-11-19

규격(경로·칸·응답)은 그대로이고 설명만 보탰습니다.

- `memberId`는 (회원 이메일, 업체 사업자등록번호) 한 쌍마다 하나입니다(안내서 3-5).
- `externalOrderId`는 연동 서비스 전체에서 유일해야 합니다(안내서 4-4).
- `409 MEMBER_REVIEW_REQUIRED`를 받았을 때 할 일(안내서 4-5).
- 조회 범위는 연동 서비스 전체이고, 워크스페이스별 접근 제어는 연동사가 합니다(안내서 5절).

## 1.0 — 2026-11-19

- 첫 버전. 회원·업체 등록, 등록 확인, 인증 신청, 신청 조회(건별·묶음·전체 재대조 목록) 규격을 실었습니다.
- 발급 문서 내려받기·웹훅·정산은 준비 중입니다.
