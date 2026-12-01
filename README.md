# 부스락 · 축제 부스 QR 주문

손님은 테이블의 QR 코드로 주문하고, 부스 운영자는 들어온 주문과 입금을 대조합니다. 국립창원대학교 **W.C.C. 창업동아리**에서 만든 축제 부스용 주문 서비스입니다.

## 부스 계좌를 바꾸면 어떤 기록이 남을까요?

축제 중 계좌가 바뀌면 손님에게 보이는 정보와 운영자의 변경 기록이 일치해야 합니다. 황대겸은 계정·부스 도메인과 부스 설정 API를 구현하며 다음 경우를 다뤘습니다.

| 요청 | 처리 |
| --- | --- |
| 관리자가 새 계좌를 저장합니다. | 부스 설정과 계좌 변경 이력을 한 트랜잭션에서 기록합니다. |
| 직원이 계좌 변경을 요청합니다. | 역할을 확인해 변경을 거부합니다. |
| 같은 값이나 빈 요청이 들어옵니다. | 실제로 바뀐 값과 유효한 요청인지 검사합니다. |

[설정 변경 코드](backend/src/main/java/com/boothlock/boothlock_server/booth/service/BoothSettingsService.java) · [권한과 요청을 확인하는 API 테스트](backend/src/test/java/com/boothlock/boothlock_server/booth/controller/BoothSettingsApiTests.java)

[계정·부스 도메인 PR #1](https://github.com/hong0527/boothlock-server/pull/1) · [부스 설정 API PR #6](https://github.com/hong0527/boothlock-server/pull/6)

[팀 원본 저장소](https://github.com/hong0527/boothlock-server) · [기존 팀 README](https://github.com/unknownamed/boothlock-server/blob/0fb8d64af6457125ed3a65eb0670b9b24298125e/README.md)
