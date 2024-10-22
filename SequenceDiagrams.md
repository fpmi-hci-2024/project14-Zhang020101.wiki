# Спецификация проекта блоа о промышленносте Беларуси и Китая

## Функциональные требования

Функциональные требования представлены в виде Use Case' диаграммы и сценария одного из
вариантов исопльзования.

### Use Case диаграмма

Пример функциональных требований в виде диаграммы:

Диаграмма 1. Диаграмма последовательности для производства автомобиля
<details>
    <summary>Код диаграммы на языке PlantUML</summary>
    
```plantuml
@startuml
participant Supplier
participant Factory
participant Automobile

Supplier -> Factory: Supply parts
Factory -> Automobile: Start production
Automobile -> Factory: Notify production started
Factory -> Automobile: Finish production
Automobile -> Factory: Notify production finished
Factory -> Supplier: Confirm receipt of parts
@enduml

```
</details>

![](SequenceDiagrams/SequenceDiagrams.png)


Диаграмма 2. Диаграмма последовательности для заказа текстиля
<details>
    <summary>Код диаграммы на языке PlantUML</summary>
    
```plantuml
@startuml
participant Retailer
participant TextileFactory
participant Distributor

Retailer -> TextileFactory: Place order for textiles
TextileFactory -> Distributor: Notify order details
Distributor -> TextileFactory: Confirm order
TextileFactory -> Retailer: Ship textiles
Retailer -> Distributor: Confirm receipt
@enduml

```
</details>

![](SequenceDiagrams/SequenceDiagrams-1.png)


Диаграмма 3. Диаграмма последовательности для покупки машины
<details>
    <summary>Код диаграммы на языке PlantUML</summary>
    
```plantuml
@startuml
participant Client
participant MachineFactory
participant Bank

Client -> MachineFactory: Request quotation for machine
MachineFactory -> Client: Send quotation
Client -> Bank: Request loan
Bank -> Client: Approve loan
Client -> MachineFactory: Confirm order
MachineFactory -> Client: Deliver machine
@enduml

```
</details>

![](SequenceDiagrams/SequenceDiagrams-2.png)


Диаграмма 4. Диаграмма последовательности для производства пищевой продукции
<details>
    <summary>Код диаграммы на языке PlantUML</summary>
    
```plantuml
@startuml
participant Supplier
participant FoodFactory
participant Distributor

Supplier -> FoodFactory: Supply raw materials
FoodFactory -> Distributor: Produce food product
Distributor -> FoodFactory: Confirm production
FoodFactory -> Distributor: Deliver food product
Distributor -> Retailer: Supply food product
@enduml

```
</details>

![](SequenceDiagrams/SequenceDiagrams-3.png)


Диаграмма 5. Диаграмма последовательности для разработки электронного устройства
<details>
    <summary>Код диаграммы на языке PlantUML</summary>
    
```plantuml
@startuml
participant DevelopmentTeam
participant ElectronicsFactory
participant Customer

DevelopmentTeam -> ElectronicsFactory: Design prototype
ElectronicsFactory -> DevelopmentTeam: Feedback on prototype
DevelopmentTeam -> ElectronicsFactory: Finalize design
ElectronicsFactory -> Customer: Produce final device
Customer -> ElectronicsFactory: Confirm delivery
@enduml

```
</details>

![](SequenceDiagrams/SequenceDiagrams-4.png)

### Сценарий "Добавить статью"