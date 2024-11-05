Сущность | Таблица БД | Поле | Смысл поля | Тип данных
-- | -- | -- | -- | --
Продукция | product | id | Уникальный идентификатор товара | INTEGER
|   |   |name | название товара | VARCHAR(255)
|   |   |provider | уникальный идентификатор поставщика | INTEGER
|   |   |price | цена товара | 
|   |   |quantity | количество товара на складе | INTEGER
|   |   |country | Страна производства (Беларусь/Китай) | VARCHAR(255)
|   |   |industry_type | Тип промышленности (машиностроение, электроника и т.д.) | VARCHAR(255)
Производитель | provider | id | уникальный идентификатор поставщика | INTEGER
|   |   |name | название поставщика | VARCHAR(255)
|   |   |phone | контактный номер телефона поставщика | VARCHAR(255)
|   |   |email | электронная почта поставщика | VARCHAR(255)
|   |   |address | адрес поставщика | VARCHAR(255)
|   |   |country | Страна поставщика (Беларусь/Китай) | VARCHAR(255)
Заказ | orders | id | уникальный идентификатор заказа | INTEGER
|   |   |customer | идентификатор клиента | INTEGER
|   |   |state | идентификатор состояния заказа | INTEGER
|   |   |delivery | идентификатор доставки | INTEGER
|   |   |sum | сумма заказа | DOUBLE PRECISION
|   |   |date | дата заказа | DATE
|   |   |country | Страна заказчика (Беларусь/Китай) | VARCHAR(255)
Доставка | delivery | id | уникальный идентификатор доставки | INTEGER
|   |   |date | дата доставки | DATE
|   |   |address | адрес доставки | TEXT
|   |   |price | стоимость доставки | DOUBLE PRECISION
|   |   |shipping_company | Компания по доставке | VARCHAR(255)
Продукция в заказе | order_product | id | уникальный идентификатор товара в заказе | INTEGER
|   |   |order | идентификатор заказа | INTEGER
|   |   |product | идентификатор товара | INTEGER
|   |   |quantity | количество товаров в заказе | INTEGER
Статус заказа | order_states | id | уникальный идентификатор состояния заказа | INTEGER
|   |   |name | название состояния заказа | VARCHAR(255)
Клиент | customer | id | уникальный идентификатор покупателя | INTEGER
|   |   |name | имя покупателя | VARCHAR(255)
|   |   |email | электронная почта покупателя | VARCHAR(255)
|   |   |phone | контактный номер телефона покупателя | VARCHAR(255)
|   |   |country | Страна покупателя (Беларусь/Китай) | VARCHAR(255)
Статус клиента | customer_states | id | уникальный идентификатор статуса покупателя | INTEGER
|   |   |name | название статуса покупателя | VARCHAR(255)
Системный пользователь | users | id | уникальный идентификатор пользователя | INTEGER
|   |   |login | логин пользователя | VARCHAR(255)
|   |   |password | пароль пользователя | VARCHAR(255)
|   |   |role | роль пользователя | VARCHAR(255)
JWT | jwts | id | уникальный идентификатор JWT | INTEGER
|   |   |published | дата и время публикации JWT | TIMESTAMP
|   |   |token | токен JWT | TEXT
|   |   |sysuser | идентификатор системного пользователя | INTEGER



<details>
    <summary>Код диаграммы на SQL</summary>
    
```sql
CREATE TABLE `order_states`(
    `id` INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    `name` VARCHAR(255) NOT NULL
);
CREATE TABLE `order_product`(
    `id` INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    `order` INT NOT NULL,
    `product` INT NOT NULL,
    `quantity` INT NOT NULL
);
CREATE TABLE `delivery`(
    `id` INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    `date` DATE NOT NULL,
    `address` TEXT NOT NULL,
    `price` DOUBLE NOT NULL,
    `shipping_company` VARCHAR(255) NOT NULL
);
CREATE TABLE `orders`(
    `id` INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    `customer` INT NOT NULL,
    `state` INT NOT NULL,
    `delivery` INT NOT NULL,
    `sum` DOUBLE NOT NULL,
    `date` DATE NOT NULL,
    `country` VARCHAR(255) NOT NULL
);
CREATE TABLE `users`(
    `id` INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    `login` VARCHAR(255) NOT NULL,
    `password` VARCHAR(255) NOT NULL,
    `role` VARCHAR(255) NOT NULL
);
CREATE TABLE `customer`(
    `id` INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    `name` VARCHAR(255) NOT NULL,
    `email` VARCHAR(255) NOT NULL,
    `phone` VARCHAR(255) NOT NULL,
    `country` VARCHAR(255) NOT NULL
);
CREATE TABLE `customer_states`(
    `id` INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    `name` VARCHAR(255) NOT NULL
);
CREATE TABLE `JWT`(
    `id` INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    `published` TIMESTAMP NOT NULL,
    `token` TEXT NOT NULL,
    `sysuser` INT NOT NULL
);
CREATE TABLE `product`(
    `id` INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    `name` VARCHAR(255) NOT NULL,
    `provider` INT NOT NULL,
    `price` DOUBLE NOT NULL,
    `quantity` VARCHAR(255) NOT NULL,
    `country` VARCHAR(255) NOT NULL,
    `industry_type` VARCHAR(255) NOT NULL
);
CREATE TABLE `provider`(
    `id` INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    `name` VARCHAR(255) NOT NULL,
    `phone` VARCHAR(255) NOT NULL,
    `email` VARCHAR(255) NOT NULL,
    `address` VARCHAR(255) NOT NULL,
    `address` VARCHAR(255) NOT NULL
);
ALTER TABLE
    `JWT` ADD CONSTRAINT `jwt_sysuser_foreign` FOREIGN KEY(`sysuser`) REFERENCES `users`(`id`);
ALTER TABLE
    `customer` ADD CONSTRAINT `customer_country_foreign` FOREIGN KEY(`country`) REFERENCES `users`(`id`);
ALTER TABLE
    `customer` ADD CONSTRAINT `customer_phone_foreign` FOREIGN KEY(`phone`) REFERENCES `customer_states`(`id`);
ALTER TABLE
    `product` ADD CONSTRAINT `product_provider_foreign` FOREIGN KEY(`provider`) REFERENCES `provider`(`id`);
ALTER TABLE
    `orders` ADD CONSTRAINT `orders_customer_foreign` FOREIGN KEY(`customer`) REFERENCES `customer`(`id`);
ALTER TABLE
    `order_product` ADD CONSTRAINT `order_product_order_foreign` FOREIGN KEY(`order`) REFERENCES `orders`(`id`);
ALTER TABLE
    `order_product` ADD CONSTRAINT `order_product_product_foreign` FOREIGN KEY(`product`) REFERENCES `product`(`id`);
ALTER TABLE
    `orders` ADD CONSTRAINT `orders_delivery_foreign` FOREIGN KEY(`delivery`) REFERENCES `delivery`(`id`);
ALTER TABLE
    `orders` ADD CONSTRAINT `orders_state_foreign` FOREIGN KEY(`state`) REFERENCES `order_states`(`id`);
```
</details>

![](drawSQL-image-export-2024-11-05.png)

