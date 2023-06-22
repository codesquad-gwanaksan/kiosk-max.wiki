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

<br>

## 쿼리

### 스키마 `CREATE` 쿼리

```sql
CREATE TABLE `category`
(
    `category_id`   BIGINT      NOT NULL AUTO_INCREMENT,
    `category_name` VARCHAR(50) NOT NULL,
    PRIMARY KEY (`category_id`)
);

CREATE TABLE `product`
(
    `product_id`        BIGINT       NOT NULL AUTO_INCREMENT,
    `category_id`       BIGINT       NOT NULL,
    `product_name`      VARCHAR(50)  NOT NULL,
    `product_price`     BIGINT       NOT NULL,
    `product_image`     VARCHAR(200) NOT NULL,
    `product_is_best`   BOOL NULL,
    `product_has_hot`   BOOL NULL,
    `product_has_ice`   BOOL NULL,
    `product_has_large` BOOL NULL,
    `product_has_small` BOOL NULL,
    PRIMARY KEY (`product_id`, `category_id`),
    FOREIGN KEY (`category_id`) REFERENCES `category` (`category_id`)
);

CREATE TABLE `orders`
(
    `order_id`              BIGINT      NOT NULL AUTO_INCREMENT,
    `order_time`            DATETIME    NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `order_total_amount`    BIGINT      NOT NULL,
    `order_received_amount` BIGINT      NOT NULL,
    `order_change`          BIGINT NULL,
    `order_method`          VARCHAR(10) NOT NULL,
    PRIMARY KEY (`order_id`)
);

CREATE TABLE `order_product`
(
    `order_product_id`          BIGINT      NOT NULL AUTO_INCREMENT,
    `order_id`                  BIGINT      NOT NULL,
    `product_id`                BIGINT      NOT NULL,
    `order_product_cnt`         BIGINT      NOT NULL,
    `order_product_size`        VARCHAR(50) NOT NULL,
    `order_product_temperature` VARCHAR(10) NOT NULL,
    PRIMARY KEY (`order_product_id`, `order_id`, `product_id`),
    FOREIGN KEY (`order_id`) REFERENCES `orders` (`order_id`),
    FOREIGN KEY (`product_id`) REFERENCES `product` (`product_id`)
);

CREATE TABLE `order_log`
(
    `product_id` BIGINT   NOT NULL,
    `sales_cnt`  BIGINT   NOT NULL,
    `sales_date` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

- `AUTO_INCREMENT`를 위해 기존 쿼리를 재구성하였음

<br>

### 데이터 `INSERT` 쿼리

```sql
INSERT INTO category (category_name) VALUES ('COFFEE');
INSERT INTO category (category_name) VALUES ('LATTE');
INSERT INTO category (category_name) VALUES ('TEA');
INSERT INTO category (category_name) VALUES ('JUICE');
INSERT INTO category (category_name) VALUES ('SPARKLING');

INSERT INTO product (category_id, product_name, product_price, product_image, product_is_best, product_has_hot,
                     product_has_ice, product_has_large, product_has_small)
VALUES (1, '아메리카노', 4900, 'https://codesquad-project.s3.ap-northeast-2.amazonaws.com/public/img/COFFE/Americano.jpg', 1, 0, 1, 0, 1);
INSERT INTO product (category_id, product_name, product_price, product_image, product_is_best, product_has_hot,
                     product_has_ice, product_has_large, product_has_small)
VALUES (1, '카라멜 마키아또', 5100, 'https://codesquad-project.s3.ap-northeast-2.amazonaws.com/public/img/COFFE/CaramelMacchiato.jpg', 0, 1, 1, 1, 1);
INSERT INTO product (category_id, product_name, product_price, product_image, product_is_best, product_has_hot,
                     product_has_ice, product_has_large, product_has_small)
VALUES (1, '롱블랙', 5300, 'https://codesquad-project.s3.ap-northeast-2.amazonaws.com/public/img/COFFE/LongBack.jpg', 0, 0, 1, 0, 1);
INSERT INTO product (category_id, product_name, product_price, product_image, product_is_best, product_has_hot,
                     product_has_ice, product_has_large, product_has_small)
VALUES (1, '프렌치 아메리카노', 5500, 'https://codesquad-project.s3.ap-northeast-2.amazonaws.com/public/img/COFFE/FrenchAmericano.jpg', 0, 0, 1, 0, 1);
INSERT INTO product (category_id, product_name, product_price, product_image, product_is_best, product_has_hot,
                     product_has_ice, product_has_large, product_has_small)
VALUES (1, '콜드브루', 5700, 'https://codesquad-project.s3.ap-northeast-2.amazonaws.com/public/img/COFFE/ColdBrew.jpg', 0, 0, 1, 1, 0);

INSERT INTO product (category_id, product_name, product_price, product_image, product_is_best, product_has_hot,
                     product_has_ice, product_has_large, product_has_small)
VALUES (2, '카페 라떼', 4500, 'https://codesquad-project.s3.ap-northeast-2.amazonaws.com/public/img/LATTE/CafeLatte.jpg', 1, 0, 1, 0, 1);
INSERT INTO product (category_id, product_name, product_price, product_image, product_is_best, product_has_hot,
                     product_has_ice, product_has_large, product_has_small)
VALUES (2, '초콜릿 라떼', 5000, 'https://codesquad-project.s3.ap-northeast-2.amazonaws.com/public/img/LATTE/ChocolateLatte.jpg', 0, 0, 1, 1, 0);
INSERT INTO product (category_id, product_name, product_price, product_image, product_is_best, product_has_hot,
                     product_has_ice, product_has_large, product_has_small)
VALUES (2, '더 그린 쑥 크림 라떼', 5000, 'https://codesquad-project.s3.ap-northeast-2.amazonaws.com/public/img/LATTE/TheGreenMugwortCreamLatte.jpg', 0, 1, 1, 1, 1);
INSERT INTO product (category_id, product_name, product_price, product_image, product_is_best, product_has_hot,
                     product_has_ice, product_has_large, product_has_small)
VALUES (2, '라벤더 카페 브레베', 5000, 'https://codesquad-project.s3.ap-northeast-2.amazonaws.com/public/img/LATTE/LavenderCafeBrevet.png', 0, 1, 0, 1, 1);
INSERT INTO product (category_id, product_name, product_price, product_image, product_is_best, product_has_hot,
                     product_has_ice, product_has_large, product_has_small)
VALUES (2, '바닐라 빈 라떼', 5000, 'https://codesquad-project.s3.ap-northeast-2.amazonaws.com/public/img/LATTE/VanillaBeanLatte.jpg', 0, 1, 1, 1, 1);

INSERT INTO product (category_id, product_name, product_price, product_image, product_is_best, product_has_hot,
                     product_has_ice, product_has_large, product_has_small)
VALUES (3, '민트 블렌드 티', 3500, 'https://codesquad-project.s3.ap-northeast-2.amazonaws.com/public/img/TEA/MintBlendTea.jpg', 1, 1, 1, 1, 1);
INSERT INTO product (category_id, product_name, product_price, product_image, product_is_best, product_has_hot,
                     product_has_ice, product_has_large, product_has_small)
VALUES (3, '블루밍 프루트 유스베리 티', 3500, 'https://codesquad-project.s3.ap-northeast-2.amazonaws.com/public/img/TEA/BloomingFruitYouthberryTea.jpg', 0, 1, 1, 1, 1);
INSERT INTO product (category_id, product_name, product_price, product_image, product_is_best, product_has_hot,
                     product_has_ice, product_has_large, product_has_small)
VALUES (3, '아이스 민트 블렌드 티', 3500, 'https://codesquad-project.s3.ap-northeast-2.amazonaws.com/public/img/TEA/IceMintBlendTea.jpg', 0, 0, 1, 1, 1);
INSERT INTO product (category_id, product_name, product_price, product_image, product_is_best, product_has_hot,
                     product_has_ice, product_has_large, product_has_small)
VALUES (3, '아이스 얼 그레이 티', 3500, 'https://codesquad-project.s3.ap-northeast-2.amazonaws.com/public/img/TEA/IceEarlGrayTea.jpg', 0, 0, 1, 1, 1);
INSERT INTO product (category_id, product_name, product_price, product_image, product_is_best, product_has_hot,
                     product_has_ice, product_has_large, product_has_small)
VALUES (3, '아이스 유스베리 티', 3500, 'https://codesquad-project.s3.ap-northeast-2.amazonaws.com/public/img/TEA/IceYouthVerity.jpg', 0, 0, 1, 1, 1);

INSERT INTO product (category_id, product_name, product_price, product_image, product_is_best, product_has_hot,
                     product_has_ice, product_has_large, product_has_small)
VALUES (4, '딸기 주스', 5500, 'https://codesquad-project.s3.ap-northeast-2.amazonaws.com/public/img/JUICE/StrawberryJuice.jpg', 1, 0, 1, 0, 1);
INSERT INTO product (category_id, product_name, product_price, product_image, product_is_best, product_has_hot,
                     product_has_ice, product_has_large, product_has_small)
VALUES (4, '필 더 그린', 5500, 'https://codesquad-project.s3.ap-northeast-2.amazonaws.com/public/img/JUICE/FeelTheGreen.jpg', 0, 0, 1, 0, 1);
INSERT INTO product (category_id, product_name, product_price, product_image, product_is_best, product_has_hot,
                     product_has_ice, product_has_large, product_has_small)
VALUES (4, '필 더 레드', 5500, 'https://codesquad-project.s3.ap-northeast-2.amazonaws.com/public/img/JUICE/FeelTheRed.jpg', 0, 0, 1, 0, 1);
INSERT INTO product (category_id, product_name, product_price, product_image, product_is_best, product_has_hot,
                     product_has_ice, product_has_large, product_has_small)
VALUES (4, '필 더 옐로우', 5500, 'https://codesquad-project.s3.ap-northeast-2.amazonaws.com/public/img/JUICE/FeelTheYellow.jpg', 0, 0, 1, 0, 1);
INSERT INTO product (category_id, product_name, product_price, product_image, product_is_best, product_has_hot,
                     product_has_ice, product_has_large, product_has_small)
VALUES (4, '망고 주스', 5500, 'https://codesquad-project.s3.ap-northeast-2.amazonaws.com/public/img/JUICE/MangoJuice.jpg', 0, 0, 1, 0, 1);

INSERT INTO product (category_id, product_name, product_price, product_image, product_is_best, product_has_hot,
                     product_has_ice, product_has_large, product_has_small)
VALUES (5, '사과 스파클링', 3900, 'https://codesquad-project.s3.ap-northeast-2.amazonaws.com/public/img/SPARKLING/AppleSparkling.jpg', 1, 0, 1, 1, 1);
INSERT INTO product (category_id, product_name, product_price, product_image, product_is_best, product_has_hot,
                     product_has_ice, product_has_large, product_has_small)
VALUES (5, '오렌지 스파클링', 3900, 'https://codesquad-project.s3.ap-northeast-2.amazonaws.com/public/img/SPARKLING/OrangeSparkling.jpg', 0, 0, 1, 1, 1);
INSERT INTO product (category_id, product_name, product_price, product_image, product_is_best, product_has_hot,
                     product_has_ice, product_has_large, product_has_small)
VALUES (5, '선셋 스파클링', 3900, 'https://codesquad-project.s3.ap-northeast-2.amazonaws.com/public/img/SPARKLING/SunsetSparkling.jpg', 0, 0, 1, 1, 1);
INSERT INTO product (category_id, product_name, product_price, product_image, product_is_best, product_has_hot,
                     product_has_ice, product_has_large, product_has_small)
VALUES (5, '피치 스파클링', 3900, 'https://codesquad-project.s3.ap-northeast-2.amazonaws.com/public/img/SPARKLING/PeachSparkling.jpg', 0, 0, 1, 1, 1);
INSERT INTO product (category_id, product_name, product_price, product_image, product_is_best, product_has_hot,
                     product_has_ice, product_has_large, product_has_small)
VALUES (5, '레몬 스파클링', 3900, 'https://codesquad-project.s3.ap-northeast-2.amazonaws.com/public/img/SPARKLING/LemonSparkling.jpg', 0, 0, 1, 1, 1);
```

- 각각의 카테고리를 수정하고, 그 카테고리에 맞는 메뉴를 삽입
- 데이터를 한 번만 넣고 메뉴와 카테고리를 수정하지 않으면 더 쓸 일이 없는 쿼리