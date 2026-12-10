# lunar-calendar-data

바른음력 앱의 공휴일 원격 데이터입니다. 앱이 하루 한 번 받아 가서, 임시공휴일 같은 정부 발표를 앱 업데이트 없이 반영합니다.

- `v1/holidays.json`: 공휴일·국경일·기념일 (한국천문연구원 특일 정보 기준, 날짜는 한국 표준시)
- `v1/holidays.json.sha256`: 위 파일의 SHA-256
- `privacy/`: 바른음력 개인정보처리방침 (https://byeongrok.github.io/lunar-calendar-data/privacy/)

이 파일들은 앱 저장소의 `tools/build-holidays.ts`, `tools/publish-holidays.ts`, `tools/publish-privacy.ts`가 만듭니다. 손으로 고치지 않습니다.
