## ERD

- 오늘의 실시간 판매량에 따른 정렬
  - -> 어제 하루 판매량에 따른 정렬
- 판매량은 어떻게 가져올 것인가
  - -> `order_log` 로그 테이블에 판매량에 필요한 데이터만 저장
- 테이블명 `order` -> `orders`
  - `order`는 이미 mysql의 예약어

### ERDCloud

![image](https://github.com/codesquad-gwanaksan/kiosk-max/assets/62871026/3206d74f-b6c1-40fe-814a-c1f4751bfb46)

- ERDCloud에서 생성한 ERD
- `AUTO_INCREMENT` 적용 전
- 테이블명 또한 대문자로 되어 있음

<br>

### DataGrip

<img width="1334" alt="스크린샷 2023-06-22 오후 1 55 32" src="https://github.com/codesquad-gwanaksan/kiosk-max/assets/62871026/e40ecf61-ffe8-4813-84c9-cf408aeb014b">

- DataGrip에서 생성한 ERD
- 각 PK에 `AUTO_INCREMENT` 적용
- 테이블은 모두 소문자로 처리