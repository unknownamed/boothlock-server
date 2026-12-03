# 부스락 · 축제 부스 QR 주문

축제 부스에서 손님이 테이블 QR로 메뉴를 주문하면, 운영자가 주문 상태와 입금을 한 화면에서 확인하는 서비스입니다. 국립창원대 W.C.C. 창업동아리에서 대학 축제처럼 짧게 여는 매장을 위해 만들었습니다.

## 손님이 떡볶이 한 접시를 주문하면

<img src="docs/demo/customer-order.gif" width="345" alt="테이블 인원 선택, 축제 떡볶이 메뉴, 떡볶이 4,000원과 두 명의 자릿세 6,000원을 합산한 장바구니, 접수된 주문 내역">

로컬 서버가 발급한 테이블 QR을 읽고 손님 화면을 열었습니다. 두 명을 선택하고 떡볶이 한 접시를 담으면 메뉴 4,000원과 자릿세 6,000원이 합쳐져 총 10,000원이 됩니다. 주문하면 서버가 새 주문을 만들고(201), 주문 내역에는 메뉴와 자릿세가 따로 표시됩니다. 아래에서 운영진이 주문 승인과 입금 확인을 따로 처리하는 이유를 볼 수 있습니다. [주문 시연 재생](https://cdn.jsdelivr.net/gh/unknownamed/boothlock-server@7ed0ced37b287eda37c555a2546f978d1c5820a1/docs/demo/customer-order.mp4)

## 한 테이블의 주문과 결제를 어떻게 구분하나요?

손님 둘이 같은 테이블에서 음식을 추가 주문하면 주방은 새 주문을 받아야 하고, 운영자는 그 테이블에서 아직 확인할 입금이 얼마인지 알아야 합니다. 부스락은 주문을 접수했는지와 입금을 확인했는지를 따로 다룹니다. 주문을 승인한 것만으로 입금까지 처리하면 실제로 돈이 들어왔는지 확인할 기회를 잃기 때문입니다.

| 축제 현장의 장면 | 운영 화면에서 일어나는 변화 |
| --- | --- |
| 손님이 QR로 주문하고 직원이 승인한다 | 승인 대기 주문이 접수 상태로 넘어갑니다. |
| 운영자가 해당 테이블의 입금을 확인한다 | 활성 이용 세션에서 접수됐고 아직 미입금인 주문을 골라 입금 처리합니다. |
| 정산 확인을 요구하는 퇴실 처리를 한다 | 미입금 주문이 남아 있으면 서버가 충돌 응답을 보내고 퇴실 처리를 되돌립니다. |

황대겸이 맡은 **계정·부스 설정**은 이 흐름에서 손님이 어느 계좌를 보고 송금하는지 결정합니다. 관리자가 계좌를 바꾸면 변경 이력을 함께 저장하고, 변경 알림은 저장이 확정된 뒤 전송하도록 등록합니다. 점포명 수정과 계좌 변경은 권한과 남겨야 할 이력이 달라 별도로 처리합니다. [주문·입금·퇴실 요청](frontend/src/lib/orderActions.ts) · [부스 설정과 계좌 변경 이력](backend/src/main/java/com/boothlock/boothlock_server/booth/service/BoothSettingsService.java)

### 부스 이름을 바꾸면 손님에게 어떻게 보일까요?

운영자가 설정에서 **축제 시연 부스**를 **달빛 축제 부스**로 바꿉니다. 저장한 뒤 페이지를 새로 열어 이름을 확인하고, 손님 화면에서 행사장 약도와 부스 목록에 같은 이름이 표시되는지 봅니다.

![운영자가 축제 시연 부스를 달빛 축제 부스로 바꾸고 손님이 부스 목록에서 새 이름을 확인하는 화면](docs/demo/walkthrough.gif)

## 부스 계좌를 바꾸면 어떤 기록이 남을까요?

축제 중 계좌가 바뀌면 손님에게 보이는 정보와 운영자의 변경 기록이 일치해야 합니다. 황대겸은 계정·부스 도메인과 부스 설정 API를 구현하며 다음 경우를 다뤘습니다.

| 요청 | 처리 |
| --- | --- |
| 관리자가 새 계좌를 저장합니다. | 부스 설정과 계좌 변경 이력을 한 트랜잭션에서 기록합니다. |
| 직원이 계좌 변경을 요청합니다. | 역할을 확인해 변경을 거부합니다. |
| 같은 값이나 빈 요청이 들어옵니다. | 실제로 바뀐 값과 유효한 요청인지 검사합니다. |

[설정 변경 코드](backend/src/main/java/com/boothlock/boothlock_server/booth/service/BoothSettingsService.java) · [권한과 요청을 확인하는 API 테스트](backend/src/test/java/com/boothlock/boothlock_server/booth/controller/BoothSettingsApiTests.java)

[계정·부스 도메인 PR #1](https://github.com/hong0527/boothlock-server/pull/1) · [부스 설정 API PR #6](https://github.com/hong0527/boothlock-server/pull/6)

## 같은 기능을 검증하려면

Java 21과 저장소의 Gradle Wrapper를 사용합니다. 아래 명령은 독립 테스트 DB에서 관리자 변경, 직원의 권한 제한, 빈 요청 등을 포함한 **25개 API 테스트**를 실행합니다. Windows에서는 `./gradlew`를 `./gradlew.bat`로 바꿉니다.

```sh
cd backend
./gradlew test --tests '*BoothSettingsApiTests'
```

전체 화면을 실행할 때는 `backend`에서 `./gradlew bootRun`을 시작하고, 별도 터미널의 `frontend`에서 `npm ci`와 `npm run dev`를 실행합니다. 운영자 화면에는 로컬 부스와 계정이 필요합니다. 영상에서는 임시 H2 DB에 시연용 부스를 생성했습니다.

[팀 원본 저장소](https://github.com/hong0527/boothlock-server) · [기존 팀 README](https://github.com/unknownamed/boothlock-server/blob/0fb8d64af6457125ed3a65eb0670b9b24298125e/README.md)
