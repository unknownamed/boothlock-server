# 부스락 · 축제 부스 QR 주문

축제 부스에서 손님이 테이블 QR로 메뉴를 주문하면, 운영자가 주문 상태와 입금을 한 화면에서 확인하는 서비스입니다. 사업자등록이나 전용 단말 없이 손님 휴대폰과 운영자 노트북만으로 짧게 여는 대학 축제 부스를 위해 만들었습니다.

<img src="docs/demo/customer-order.gif" width="345" alt="테이블 인원 선택, 메뉴 담기, 자릿세가 합산된 장바구니, 접수된 주문 내역">

손님이 테이블 QR로 들어와 인원을 고르고 떡볶이·모둠 튀김·콜라를 주문하는 화면입니다. 메뉴 9,500원에 두 명의 자릿세 6,000원이 더해져 총 15,500원이 되고, 주문 내역에는 메뉴와 자릿세가 따로 표시됩니다. [주문 시연 영상](https://cdn.jsdelivr.net/gh/unknownamed/boothlock-server@f381c48415f2115b5f5133ca9dd13b914ba565d3/docs/demo/customer-order.mp4)

<img src="docs/demo/walkthrough.gif" width="345" alt="운영자가 설정에서 점포명을 바꾸고 손님 화면의 부스 목록에서 새 이름을 확인하는 화면">

운영자가 설정에서 점포명을 **달빛 축제 부스**로 바꾸면 손님 화면의 부스 목록에도 같은 이름이 나타납니다.

`Java 21` · `Spring Boot` · `JPA` · `MySQL` · `React` · `TypeScript`

| 항목 | 내용 |
| --- | --- |
| 기간 | 2026년 8월 ~ 9월 |
| 형태 | 국립창원대 W.C.C. 창업동아리 팀 프로젝트(멋쟁이사자처럼 국립창원대 팀) |
| 맡은 부분 | 백엔드: 운영진 로그인, 부스 정보 조회·설정 변경, 계좌 변경 이력 |

## 주요 기능

| 대상 | 기능 |
| --- | --- |
| 손님 | QR로 메뉴 확인, 장바구니·주문, 입금 안내, 주문 현황 확인, 직원 호출 |
| 운영자 | 주문 승인과 입금 확인, 테이블 관리와 QR 발급, 메뉴 등록·품절 처리, 부스 설정, 정산 엑셀 다운로드 |

주문을 접수했는지와 입금을 확인했는지를 따로 다룹니다. 미입금 주문이 남은 테이블은 퇴실 처리 시 서버가 충돌 응답을 돌려줍니다.

## 내가 한 일

부스와 운영진 계정을 다루는 백엔드(`booth` 도메인)를 맡았습니다.

| PR | 내용 |
| --- | --- |
| [#1](https://github.com/hong0527/boothlock-server/pull/1) | 부스·직원 계정·계좌 변경 이력 엔티티와 저장소 |
| [#3](https://github.com/hong0527/boothlock-server/pull/3) | 운영진 로그인 API. BCrypt 검증, 12시간 JWT 발급, 5회 실패 시 계정 잠금 |
| [#4](https://github.com/hong0527/boothlock-server/pull/4) | 부스 정보 조회 API. 토큰에 담긴 부스만 조회 |
| [#6](https://github.com/hong0527/boothlock-server/pull/6) | 부스 설정 변경 API. 계좌 변경은 관리자만 가능하고, 실제로 바뀐 경우에만 변경 이력을 같은 트랜잭션에서 저장하며 변경 알림 웹훅은 저장 후 전송 |
| [#36](https://github.com/hong0527/boothlock-server/pull/36) | 부스 테스트의 임시 테이블 생성 코드 제거 |
| [#37](https://github.com/hong0527/boothlock-server/pull/37) | 계좌 변경 웹훅 실패 로그 추가 (계좌번호·웹훅 주소는 기록하지 않음) |

코드: [부스 설정 서비스](backend/src/main/java/com/boothlock/boothlock_server/booth/service/BoothSettingsService.java) · [API 테스트](backend/src/test/java/com/boothlock/boothlock_server/booth/controller/BoothSettingsApiTests.java)

## 실행 방법

Java 21이 필요합니다. 아래 명령은 부스 설정 API 테스트 25개를 실행하며, Windows에서 실행해 모두 통과했습니다.

```sh
cd backend
./gradlew test --tests '*BoothSettingsApiTests'
```

화면까지 실행하려면 저장소의 설정 파일 기준으로 `backend`에서 `./gradlew bootRun`을 시작하고, `frontend`에서 `npm ci`와 `npm run dev`를 실행합니다.

## 구조

```text
backend/            Spring Boot API
├─ booth/           부스·운영진 계정 (내가 맡은 부분)
├─ order/ menu/     주문, 메뉴
├─ tableqr/         테이블과 QR
├─ settle/          정산
└─ dashboard/       운영 대시보드
frontend/           React + Vite 화면
docs/demo/          시연 영상
```

## 참고

- 팀 원본 저장소: [hong0527/boothlock-server](https://github.com/hong0527/boothlock-server)
- 기존 팀 README: [보기](https://github.com/unknownamed/boothlock-server/blob/0fb8d64af6457125ed3a65eb0670b9b24298125e/README.md)
