## Jackson 라이브러리는 "is"를 제거함으로써 boolean 타입 필드를 변경합니다.
### 문제배경
서버에서 메뉴 정보를 응답시 Jackson 라이브러리는 객체를 json 데이터로 변환하여 클라이언트에게 응답합니다.

그런데 객체의 필드 멤버 중 "isBest"라는 boolean 타입의 멤버가 있었고 json 데이터 응답 결과는 다음과 같았습니다.

```
{
    "best" : true
}
```

제 예상 결과는 필드 멤버명인 "isBest"인줄 알았으나 결과는 "best"가 나온 것이었습니다.

### 문제원인
Jackson은 json 데이터를 변환할때 객체의 getter를 통해서 접근하여 변환을 수행합니다.

예를 들어 "getName()"과 같은 메소드가 있다면 json 데이터는 다음과 같이 응답합니다.

```
{
    "name" : "네모네모",
    ...
}
```

즉, `getName`에서 get을 제거한후 Name -> name으로 변환하여 json 데이터로 변환합니다.

따라서 "isBest"의 getter 메소드명이 "isBest()"이기 때문에 json 데이터 변환시 앞에 "is"를 제거한 "best"가 된것이었습니다.

### 해결방법
json 데이터 변환시 특정한 프로퍼티명을 명세해야 한다면 `@JsonProperty`를 사용할 수 있습니다.

```
public class MenuDto {
    ...
    @JsonProperty("isBest")
    private boolean isBest;     // 인기 상품
    ...
```

### 문제해결결과
```json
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
                **"isBest": true**
            }
         ]
    }
]
```

### References
- [Jackson renames primitive boolean field by removing 'is'](https://stackoverflow.com/questions/32270422/jackson-renames-primitive-boolean-field-by-removing-is)
