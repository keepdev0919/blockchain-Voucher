# 프론트엔드 (조익준)

레퍼런스: `../../ttocket/frontend/`

## 할 일 순서

1. TTocket `frontend/` 폴더 구조 복사해서 시작
2. 페이지 이름/텍스트 바우처용으로 변경
3. 좌석 선택 화면 제거
4. 가맹점 QR 스캔 화면 수정
5. 기관 관리 화면 추가

## TTocket 페이지 → 바우처 페이지 매핑

| TTocket | 바우처 | 작업 |
|---------|--------|------|
| LoginMain | 로그인 | 거의 그대로 |
| PerformList | 바우처 프로그램 목록 | 텍스트 변경 |
| Reserve | 바우처 신청 | 좌석 선택 제거 |
| TicketHome | 내 바우처 목록 | 거의 그대로 |
| TicketDetailQR | 바우처 QR | 거의 그대로 |
| QRReader | 가맹점 스캔 | 금액 입력 추가 |
| Box | 보관함 | 거의 그대로 |
| Sponsor | 기관 관리 | 수정 필요 |

## 스펙 문서

`../docs/04-API명세.md` 참고
