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
name | название поставщика | VARCHAR(255)
phone | контактный номер телефона поставщика | VARCHAR(255)
email | электронная почта поставщика | VARCHAR(255)
address | адрес поставщика | VARCHAR(255)
country | Страна поставщика (Беларусь/Китай) | VARCHAR(255)
Заказ | orders | id | уникальный идентификатор заказа | INTEGER
customer | идентификатор клиента | INTEGER
state | идентификатор состояния заказа | INTEGER
delivery | идентификатор доставки | INTEGER
sum | сумма заказа | DOUBLE PRECISION
date | дата заказа | DATE
country | Страна заказчика (Беларусь/Китай) | VARCHAR(255)
Доставка | delivery | id | уникальный идентификатор доставки | INTEGER
date | дата доставки | DATE
address | адрес доставки | TEXT
price | стоимость доставки | DOUBLE PRECISION
shipping_company | Компания по доставке | VARCHAR(255)
Продукция в заказе | order_product | id | уникальный идентификатор товара в заказе | INTEGER
order | идентификатор заказа | INTEGER
product | идентификатор товара | INTEGER
quantity | количество товаров в заказе | INTEGER
Статус заказа | order_states | id | уникальный идентификатор состояния заказа | INTEGER
name | название состояния заказа | VARCHAR(255)
Клиент | customer | id | уникальный идентификатор покупателя | INTEGER
name | имя покупателя | VARCHAR(255)
email | электронная почта покупателя | VARCHAR(255)
phone | контактный номер телефона покупателя | VARCHAR(255)
country | Страна покупателя (Беларусь/Китай) | VARCHAR(255)
Статус клиента | customer_states | id | уникальный идентификатор статуса покупателя | INTEGER
name | название статуса покупателя | VARCHAR(255)
Системный пользователь | users | id | уникальный идентификатор пользователя | INTEGER
login | логин пользователя | VARCHAR(255)
password | пароль пользователя | VARCHAR(255)
role | роль пользователя | VARCHAR(255)
JWT | jwts | id | уникальный идентификатор JWT | INTEGER
published | дата и время публикации JWT | TIMESTAMP
token | токен JWT | TEXT
sysuser | идентификатор системного пользователя | INTEGER

