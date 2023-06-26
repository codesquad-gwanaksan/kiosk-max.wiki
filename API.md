## 목차
- [Postman을 이용한 API 명세서 작성](#postman을-이용한-api-명세서-작성)
## Postman을 이용한 API 명세서 작성
Postman은 API 개발, 테스트, 문서화할 수 있게 도와주는 플랫폼입니다. Postman을 이용하여 Kiosk 프로젝트의 API 일부를 만들고 목서버를 생성하여 목 데이터를 테스트해봅니다. 그리고 마지막으로 다른 사람들과 공유하기 위해서 문서화하여 배포하는 것까지 실습합니다.

### 다운로드 및 설치
1. [다운로드 페이지](https://www.postman.com/downloads/)로 이동하여 포스트맨을 설치합니다.
![image](https://github.com/codesquad-gwanaksan/kiosk-max/assets/33227831/3eb95e1c-b08b-4442-9c63-0797ab591f3d)

### 컬렉션 생성 및 API 생성
1. Collection 선택 -> Create new collection 버튼 클릭 -> kiosk 컬렉션 생성

![image](https://github.com/codesquad-gwanaksan/kiosk-max/assets/33227831/7c70e2f8-be04-40b1-b2f3-f9225340f03e)

![image](https://github.com/codesquad-gwanaksan/kiosk-max/assets/33227831/9c55349d-67a7-4d81-bc75-2ece3842c9e0)

2. API 명세서를 작성하기 위해서 Request를 추가합니다. 

![image](https://github.com/codesquad-gwanaksan/kiosk-max/assets/33227831/7373c3a4-b41c-4f96-ac02-597c78d14b13)

3. 추가한 Request의 제목과 URL을 작성합니다.

![image](https://github.com/codesquad-gwanaksan/kiosk-max/assets/33227831/0655b56d-a58e-46ed-be97-b08537ebc823)

### Mock Server 생성
Postman enables you to create mock servers to assist with API development and testing. A mock server simulates the behavior of a real API server by accepting requests and returning responses. By adding a mock server to your [collection](https://learning.postman.com/docs/sending-requests/intro-to-collections/) and adding [examples](https://learning.postman.com/docs/sending-requests/examples/) to your requests, you can simulate the behavior of a real API.

> 포스트맨을 사용하면 API 개발 및 테스트를 지원하는 모의 서버를 만들 수 있습니다.
> 모의 서버는 요청을 수락하고 응답을 반환하여 실제 API 서버의 동작을 시뮬레이션합니다.
> 컬렉션에 모의 서버를 추가하고 Request에 예제를 추가하면 실제 API의 동작을 시뮬레이션할 수 있습니다.

1. 워크스페이스 사이드바 설정에 들어가서 Mock Server를 표시하도록 합니다.

![image](https://github.com/codesquad-gwanaksan/kiosk-max/assets/33227831/0f39c0e9-5c7e-4111-a0cd-b22f2c0351cd)

![image](https://github.com/codesquad-gwanaksan/kiosk-max/assets/33227831/f291620c-8a17-4511-bfc7-50d47e9cb35c)

2. Mock Server 생성 버튼을 클릭합니다.

![image](https://github.com/codesquad-gwanaksan/kiosk-max/assets/33227831/19920c68-577f-405a-a390-fca59243d8c3)

3. Mock Server 생성 정보에서 기존 컬렉션으로 만들어둔 kiosk 컬렉션을 선택하여 생성합니다. 

![image](https://github.com/codesquad-gwanaksan/kiosk-max/assets/33227831/d1ec39b1-bc8f-4987-b5dd-56e36fd8ab02)

4. Mock Server 이름을 입력하고 생성합니다.

![image](https://github.com/codesquad-gwanaksan/kiosk-max/assets/33227831/c67db30f-cff9-41d2-9c84-932526b79ae3)

### Request 예제 추가
Request의 예제를 추가하고 Mock Server와 이용하여 Request 예제를 추가합니다.

1. 예제를 추가할 Request 선택하고 요청의 예제를 생성합니다.
![image](https://github.com/codesquad-gwanaksan/kiosk-max/assets/33227831/49e97d7b-1edb-4f16-a3d2-310dcb2fe768)

2. Mock Server의 URL을 복사합니다.
![image](https://github.com/codesquad-gwanaksan/kiosk-max/assets/33227831/5da25695-5b36-4ce5-b9ae-d50bddf7b875)

3. 예제의 URL에 다음과 같이 붙여넣고 끝에 "/products"를 추가하여 URL을 완성합니다.
![image](https://github.com/codesquad-gwanaksan/kiosk-max/assets/33227831/43edc160-feed-4946-a932-4a5cbc891ef7)

4. 하단의 Body에 예상되는 결과를 넣습니다.
```
[
    {
        "categoryName": "COFFEE",
        "categoryId": 1,
        "menus": [
            {
                "menuId": 1,
                "name": "아메리카노",
                "price": 4900,
                "imgUrl": "https://codesquad-project.s3.ap-northeast-2.amazonaws.com/public/img/COFFE/Americano.jpg",
                "hasHot": false,
                "hasIce": true,
                "hasLarge": false,
                "hasSmall": true,
                "categoryId": 1,
                "isBest": true
            },
            {
                "menuId": 2,
                "name": "카라멜 마키아또",
                "price": 5100,
                "imgUrl": "https://codesquad-project.s3.ap-northeast-2.amazonaws.com/public/img/COFFE/CaramelMacchiato.jpg",
                "hasHot": true,
                "hasIce": true,
                "hasLarge": true,
                "hasSmall": true,
                "categoryId": 1,
                "isBest": false
            },
            {
                "menuId": 3,
                "name": "롱블랙",
                "price": 5300,
                "imgUrl": "https://codesquad-project.s3.ap-northeast-2.amazonaws.com/public/img/COFFE/LongBack.jpg",
                "hasHot": false,
                "hasIce": true,
                "hasLarge": false,
                "hasSmall": true,
                "categoryId": 1,
                "isBest": false
            },
            {
                "menuId": 4,
                "name": "프렌치 아메리카노",
                "price": 5500,
                "imgUrl": "https://codesquad-project.s3.ap-northeast-2.amazonaws.com/public/img/COFFE/FrenchAmericano.jpg",
                "hasHot": false,
                "hasIce": true,
                "hasLarge": false,
                "hasSmall": true,
                "categoryId": 1,
                "isBest": false
            },
            {
                "menuId": 5,
                "name": "콜드브루",
                "price": 5700,
                "imgUrl": "https://codesquad-project.s3.ap-northeast-2.amazonaws.com/public/img/COFFE/ColdBrew.jpg",
                "hasHot": false,
                "hasIce": true,
                "hasLarge": true,
                "hasSmall": false,
                "categoryId": 1,
                "isBest": false
            }
        ]
    },
    ...
]
```

![image](https://github.com/codesquad-gwanaksan/kiosk-max/assets/33227831/de85e1bf-9dc0-4763-9aa5-f95fb268d3f8)

### API 문서화
컬렉션에 생성한 API를 문서화하는 실습을 수행합니다.

1. 컬렉션 선택 -> View documentation 선택

![image](https://github.com/codesquad-gwanaksan/kiosk-max/assets/33227831/745e1792-17a3-4604-9c84-539bc9806b7a)

2. 오른쪽에 publish를 클릭하여 배포합니다.

![image](https://github.com/codesquad-gwanaksan/kiosk-max/assets/33227831/1f406f95-af42-491c-9853-b05ff9d7b4c0)

3. 배포 성공을 확인합니다.

![image](https://github.com/codesquad-gwanaksan/kiosk-max/assets/33227831/59f9ece7-5e6c-4efc-b461-09d86139fa36)

