# Спецификация проекта блоа о промышленносте Беларуси и Китая

## Функциональные требования

Функциональные требования представлены в виде Use Case' диаграммы и сценария одного из
вариантов исопльзования.

### Use Case диаграмма

Пример функциональных требований в виде диаграммы:

Диаграмма 1: ERD на PlantUML
<details>
    <summary>Код диаграммы на языке PlantUML</summary>
    
```plantuml
@startuml
entity "Фабрика" as Factory {
  +id: int
  +name: string
  +location: string
}

entity "Продукт" as Product {
  +id: int
  +name: string
  +type: string
  +price: float
}

entity "Работник" as Employee {
  +id: int
  +name: string
  +position: string
  +salary: float
}

entity "Поставщик" as Supplier {
  +id: int
  +name: string
  +contact_info: string
}

entity "Заказ" as Order {
  +id: int
  +date: date
  +total_amount: float
}

Factory --{ Product : produces
Factory --{ Employee : employs
Supplier --{ Product : supplies
Order --{ Product : contains
Order --{ Factory : fulfilled_by
@enduml
```
</details>

![](ERDiagram/ERDiagram.png)


Диаграмма 2: ORM на PlantUML
<details>
    <summary>Код диаграммы на языке PlantUML</summary>
    
```plantuml
@startuml
class Factory {
  +id: int
  +name: string
  +location: string
}

class Product {
  +id: int
  +name: string
  +type: string
  +price: float
}

class Employee {
  +id: int
  +name: string
  +position: string
  +salary: float
}

class Supplier {
  +id: int
  +name: string
  +contact_info: string
}

class Order {
  +id: int
  +date: date
  +total_amount: float
}

Factory "1" -- "0..*" Product : produces
Factory "1" -- "0..*" Employee : employs
Supplier "1" -- "0..*" Product : supplies
Order "1" -- "0..*" Product : contains
Order "1" -- "1" Factory : fulfilled_by
@enduml
```
</details>

![](ERDiagram/ERDiagram-1.png)


### Сценарий "Добавить статью"

Фабрика (Factory): представляет производственные предприятия, включая атрибуты, такие как название и местоположение.
Продукт (Product): описывает товары, производимые фабриками, с атрибутами, такими как название, тип и цена.
Работник (Employee): представляет сотрудников, работающих на фабриках, с информацией о должности и заработной плате.
Поставщик (Supplier): включает информацию о поставщиках, которые снабжают фабрики материалами.
Заказ (Order): описывает заказы, содержащие продукты, с указанием даты и общей суммы.