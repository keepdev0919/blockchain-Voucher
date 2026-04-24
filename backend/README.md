# 백엔드 (정재현)

레퍼런스: `../../ttocket/back/`

## 할 일 순서

1. TTocket `back/` 폴더 구조 복사해서 시작
2. 도메인 이름 변경: Performance → VoucherProgram, Seat 제거
3. 가맹점(Merchant) 관련 도메인/API 신규 추가
4. API 명세 문서 보고 엔드포인트 구현

## 스펙 문서

`../docs/04-API명세.md` 참고

## DB 테이블 (설계 필요)

- `user`: 사용자 (wallet_address, nickname)
- `voucher_program`: 바우처 프로그램
- `use_log`: 사용 기록
- `merchant`: 가맹점
