## 📚 프로젝트 설명
- 키오스크 기능을 구현하는 프로젝트
- 커피, 라떼, 티, 주스, 스파클링의 카테고리로 구성됨
- 카드 결제와 현금 결제를 지원
- 영수증 출력 가능

<br>

## 🧑🏻‍💻 팀원 소개
|                                                       프론트엔드                                                       | 프론트엔드                                                                                                           |                                                       백엔드                                                       |                                                       백엔드                                                       |                                                         백엔드                                                         |                                                               백엔드                                                               |
|:-----------------------------------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------------------------------------------------:|
| <a href="https://github.com/qkdflrgs"><img src = "https://avatars.githubusercontent.com/qkdflrgs" width="120px;"> | <a href="https://github.com/youzysu"><img src = "https://avatars.githubusercontent.com/youzysu" width="120px;"> | <a href="https://github.com/jinny-l"><img src = "https://avatars.githubusercontent.com/jinny-l" width="120px;"> | <a href="https://github.com/won4885"><img src = "https://avatars.githubusercontent.com/won4885" width="120px;"> | <a href="https://github.com/HyowonSin"><img src = "https://avatars.githubusercontent.com/HyowonSin" width="120px;"> | <a href="https://github.com/yonghwankim-dev"><img src = "https://avatars.githubusercontent.com/yonghwankim-dev" width="120px;"> |                                         |                                         |
|                                     [**litae**](https://github.com/qkdflrgs)                                      | [**조이**](https://github.com/youzysu)                                                                            |                                     [**Jinny**](https://github.com/jinny-l)                                     |                                     [**Sully**](https://github.com/won4885)                                     |                                      [**TOMMY**](https://github.com/HyowonSin)                                      |                                         [**네모네모**](https://github.com/yonghwankim-dev)                                          |

- 팀원이 보는 `litae`는?:
  - 
  - 
- 팀원이 보는 `조이`는?:
- 팀원이 보는 `Jinny`는?:
- 팀원이 보는 `Sully`는?: 작은 일이라도 배포에 도움될 수 있는 일을 해보기 
- 팀원이 보는 `TOMMY`는?:
- 팀원이 보는 `네모네모`는:


<br/>

## 🔎 프로젝트 요구사항 분석

### 메뉴

- 메뉴는 `메뉴명`, `가격`, `종류` 를 가지고 있습니다.
- 메뉴의 종류(Category)는 `커피`, `라떼`, `티`, `쥬스`, `스파클링`입니다.
- 사용자는 메뉴 선택시 `크기`, `온도`를 선택할 수 있습니다.
- 크기의 종류는 `LARGE`, `SMALL` 이 있습니다.
- LARGE 사이즈 가격은 SMALL 사이즈 +500원이다.
- 온도는 `HOT`, `ICE`가 있습니다

### 주문

- 사용자는 한 주문에 여러개의 메뉴들을 선택할 수 있습니다.
- 사용자는 한 주문 메뉴를 선택시 `크기`, `온도` , `개수`를 선택할 수 있습니다.
- 한 주문은 여러개의 주문 메뉴를 가질 수 있습니다.
- 주문은 여러개의 주문 메뉴들의 가격들의 합계인 `총가격`을 가지고 있습니다.
- 주문은 `주문 번호`, `주문 시간`를 가지고 있습니다.

### 주문메뉴

- 주문메뉴는 메뉴에 대한 `개수`를 가지고 있습니다.

### 결제

- 사용자는 결제할 때 카드 결제 또는 현금 결제를 할 수 있습니다.

<br>

## 백로그

- [구글 문서](https://docs.google.com/spreadsheets/d/14ke9cm0dNjg00RtIwptMtTaWrpjNp-m25ps_Oj45x9I/edit#gid=0)
  - 기획을 스토리 보드로 나타냈습니다.