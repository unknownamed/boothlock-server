# 부스락 · 축제 부스 QR 주문

축제 부스에서 손님이 테이블 QR로 메뉴를 주문하면, 운영자가 주문 상태와 입금을 한 화면에서 확인하는 서비스입니다. 국립창원대 W.C.C. 창업동아리에서 대학 축제처럼 짧게 여는 매장을 위해 만들었습니다.

손님이 보는 부스명·입금 정보와 직원이 사용하는 설정은 같은 서버에 저장됩니다. 아래에서는 시연용 부스의 운영자가 점포명을 바꾸고, 새로고침한 뒤에도 변경이 남는지 확인합니다.

<a href="https://cdn.jsdelivr.net/gh/unknownamed/boothlock-server@4bc96c745aae6698a2b2d9459091bfc99b501aba/docs/demo/walkthrough.mp4"><img src="docs/demo/walkthrough.gif" width="390" alt="로컬 웹 실행 화면 · 운영자 로그인 후 점포명 변경, 저장, 새로고침"></a>

[시연 영상 재생 · MP4](https://cdn.jsdelivr.net/gh/unknownamed/boothlock-server@4bc96c745aae6698a2b2d9459091bfc99b501aba/docs/demo/walkthrough.mp4) · 로컬 웹 실행 화면 · 운영자 로그인 후 점포명 변경, 저장, 새로고침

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
