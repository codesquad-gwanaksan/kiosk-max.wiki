```sql
USE kiosk;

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
    `product_img_url`   VARCHAR(200) NOT NULL,
    `product_is_best`   BOOL         NULL,
    `product_has_hot`   BOOL         NULL,
    `product_has_ice`   BOOL         NULL,
    `product_has_large` BOOL         NULL,
    `product_has_small` BOOL         NULL,
    PRIMARY KEY (`product_id`, `category_id`),
    FOREIGN KEY (`category_id`) REFERENCES `category` (`category_id`)
);

CREATE TABLE `orders`
(
    `order_id`       BIGINT   NOT NULL AUTO_INCREMENT,
    `order_number`   BIGINT   NULL,
    `order_datetime` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (`order_id`)
);

CREATE TABLE `payment`
(
    `payment_id`             BIGINT      NOT NULL AUTO_INCREMENT,
    `order_id`               BIGINT      NOT NULL,
    `payment_method`         VARCHAR(10) NOT NULL,
    `payment_total_price`    BIGINT      NOT NULL,
    `payment_received_price` BIGINT      NOT NULL,
    `payment_remained_price` BIGINT      NULL,
    PRIMARY KEY (`payment_id`),
    FOREIGN KEY (`order_id`) REFERENCES `orders` (`order_id`)
);

CREATE TABLE `order_product`
(
    `order_product_id`          BIGINT      NOT NULL AUTO_INCREMENT,
    `order_id`                  BIGINT      NOT NULL,
    `product_id`                BIGINT      NOT NULL,
    `order_product_name`        VARCHAR(50) NOT NULL,
    `order_product_size`        VARCHAR(50) NOT NULL,
    `order_product_temperature` VARCHAR(10) NOT NULL,
    `order_product_amount`      BIGINT      NOT NULL,
    PRIMARY KEY (`order_product_id`, `order_id`, `product_id`),
    FOREIGN KEY (`order_id`) REFERENCES `orders` (`order_id`),
    FOREIGN KEY (`product_id`) REFERENCES `product` (`product_id`)
);

CREATE TABLE `order_log`
(
    `product_id` BIGINT   NOT NULL,
		`category_id`       BIGINT       NOT NULL,
    `sales_amount`  BIGINT   NOT NULL,
    `sales_date` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```