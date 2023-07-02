## 목차
- [Jackson 라이브러리는 "is"를 제거함으로써 boolean 타입 필드를 변경합니다.](#jackson-라이브러리는-is를-제거함으로써-boolean-타입-필드를-변경합니다)
- [BigInteger to Long 캐스팅 오류](#biginteger-to-long-캐스팅-오류)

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

## BigInteger to Long 캐스팅 오류
### 문제배경
데이터베이스에 메뉴를 삽입하는 쿼리를 구현중 메뉴를 삽입하고 난후 자동 증가된 PK 값을 반환받는 로직을 구현하고 있었습니다.

```
    @Override
    public Long save(final MenuDto dto) {
        KeyHolder keyHolder = new GeneratedKeyHolder();
        template.update(connection -> {
            Category category = categoryRepository.findBy(dto.getCategoryId()).orElseThrow();
            PreparedStatement ps = connection.prepareStatement(
                "INSERT INTO product(product_name, product_price, product_image, product_is_best, product_has_hot, "
                    + "product_has_ice, product_has_large, product_has_small, category_id) "
                    + "VALUES(?, ?, ?, ?, ?, ?, ?, ?, ?)", new String[]{
                    "product_id"});
            ps.setString(1, dto.getName());
            ps.setLong(2, dto.getPrice());
            ps.setString(3, dto.getImgUrl());
            ps.setBoolean(4, dto.isBest());
            ps.setBoolean(5, dto.isHasHot());
            ps.setBoolean(6, dto.isHasIce());
            ps.setBoolean(7, dto.isHasLarge());
            ps.setBoolean(8, dto.isHasSmall());
            ps.setLong(9, category.getId());
            return ps;
        }, keyHolder);
        // 에러 발생
        return keyHolder.getKeyAs(Long.class);
    }
```

위 메소드를 실행 했을 때 에러 결과 내용은 다음과 같았습니다.

```
org.springframework.dao.DataRetrievalFailureException: The generated key type is not supported. Unable to cast [java.math.BigInteger] to [java.lang.Long].
```

### 문제원인
에러의 내용은 BigInteger에서 Long 타입으로 캐스팅이 불가능하다는 내용이었습니다.

### 해결방법
BigInteger에서 Long 타입으로 변환하기 위해서 longValue() 메소드를 사용합니다.

The java.math.BigInteger.longValue() converts this BigInteger to a long value. If the value return by this function is too big to fit into long value, then it will return only the low-order 64 bits.

> java.math.BigInteger.longValue() 메소드는 BigInteger를 long 값으로 변환합니다. 만약 이 함수에 의해서 반환되는 값이 long value로 맞추기 너무 큰 경우,
> 반환되는 값은 오직 하위 64 bits만 반환됩니다.

```
Input: BigInteger1=3214558191
Output: 3214558191
Explanation: BigInteger1.longValue()=3214558191.

Input: BigInteger1=32145535361361525377
Output: -4747952786057577855
Explanation: BigInteger1.longValue()=-4747952786057577855. This BigInteger is too big for 
longValue so it is returning lower 64 bit.
```

BigInteger1의 값이 32,145,535,361,361,525,377일때 BigInteger1.longValue() 호출시 long 타입이 저장할 수 있는 최대 값은 9,223,372,036,854,775,807입니다. BigInteger1의 값이 훨씬 크기 때문에 하위 64 bit만 취한 값인 -4747952786057577855 값을 반환합니다.

### References
- [BigInteger longValue() Method in Java](https://www.geeksforgeeks.org/biginteger-longvalue-method-in-java/)

## @Scheduled 애노테이션이 작동하지 않는 이슈
### 상황
- @Scheduled 애노테이션을 적용하였음에도 지정된 시간에 수행되지 않습니다.

```
@RequiredArgsConstructor
@Service
public class OrderLogService {
    // ...

    // 매일 0시에 실행하는 메서드
    @Transactional
    @Scheduled(cron = "0 0 0 * * *", zone = "Asia/Seoul")
    public void dailyActions() {
        // 주문 상품 테이블에서 상품별 판매량을 가져와서 일간 판매량 테이블에 저장
        LocalDate date = ZonedDateTime.now().minusDays(1).toLocalDate();
        List<OrderLog> orderLogList = orderProductRepository.findByDate(date);
        orderLogRepository.saveAll(orderLogList);

        // isBest 업데이트
        List<Product> bestProducts = findHighestSalesAmountByCategory(orderLogList);
        productRepository.updateBestProducts(bestProducts);
    }
}
```

### 원인
- @Scheduled 애노테이션을 작동시키기 위해서는 @EnableScheduling을 스프링 부트 실행파일에 선언해야 합니다.

### 해결
- @SpringBootApplication이 있는 메인 클래스에 @EnableScheduling을 적용합니다.

```java
@SpringBootApplication
@EnableScheduling
public class KioskWebApplication {

    public static void main(String[] args) {
        SpringApplication.run(KioskWebApplication.class, args);
    }

}
```

### References
- [The @Scheduled Annotation in Spring](https://www.baeldung.com/spring-scheduled-tasks)