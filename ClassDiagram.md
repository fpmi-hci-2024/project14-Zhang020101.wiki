# Спецификация проекта блоа о промышленносте Беларуси и Китая

## Функциональные требования

Функциональные требования представлены в виде Use Case' диаграммы и сценария одного из
вариантов исопльзования.

### Use Case диаграмма

Пример функциональных требований в виде диаграммы:

Диаграмма 1. Диаграмма классов для автомобильной промышленности
<details>
    <summary>Код диаграммы на языке PlantUML</summary>
    
```plantuml
@startuml
class Automobile {
    +String brand
    +String model
    +int year
    +startProduction()
    +endProduction()
}

class Factory {
    +String name
    +String location
    +int capacity
    +produceAutomobile(Automobile automobile)
}

class Supplier {
    +String name
    +String contactInfo
}

Automobile --> Factory : produced by
Factory --> Supplier : receives parts from
@enduml

```
</details>

![](ClassDiagram/ClassDiagram.png)


Диаграмма 2. Диаграмма классов для текстильной промышленности
<details>
    <summary>Код диаграммы на языке PlantUML</summary>
    
```plantuml
@startuml
class Textile {
    +String type
    +double pricePerMeter
    +String color
}

class TextileFactory {
    +String name
    +String location
    +int productionCapacity
    +produceTextile(Textile textile)
}

class Retailer {
    +String name
    +String contactInfo
    +sellTextile(Textile textile)
}

Textile --> TextileFactory : produced by
TextileFactory --> Retailer : supplies to
@enduml

```
</details>

![](ClassDiagram/ClassDiagram-1.png)


Диаграмма 3. Диаграмма классов для машиностроения
<details>
    <summary>Код диаграммы на языке PlantUML</summary>
    
```plantuml
@startuml
class Machine {
    +String model
    +double weight
    +double price
    +operate()
}

class MachineFactory {
    +String name
    +String location
    +int productionRate
    +produceMachine(Machine machine)
}

class Client {
    +String name
    +String contactInfo
    +purchaseMachine(Machine machine)
}

Machine --> MachineFactory : produced by
MachineFactory --> Client : sold to
@enduml

```
</details>

![](ClassDiagram/ClassDiagram-2.png)

Диаграмма 4. Диаграмма классов для пищевой промышленности
<details>
    <summary>Код диаграммы на языке PlantUML</summary>
    
```plantuml
@startuml
class FoodProduct {
    +String name
    +double price
    +String expirationDate
}

class FoodFactory {
    +String name
    +String location
    +int productionVolume
    +produceFood(FoodProduct foodProduct)
}

class Distributor {
    +String name
    +String region
    +distributeFood(FoodProduct foodProduct)
}

FoodProduct --> FoodFactory : produced by
FoodFactory --> Distributor : distributes to
@enduml

```
</details>

![](ClassDiagram/ClassDiagram-3.png)

Диаграмма 5. Диаграмма классов для электроники
<details>
    <summary>Код диаграммы на языке PlantUML</summary>
    
```plantuml
@startuml
class ElectronicDevice {
    +String brand
    +String model
    +double price
    +turnOn()
    +turnOff()
}

class ElectronicsFactory {
    +String name
    +String location
    +int productionCapacity
    +produceDevice(ElectronicDevice device)
}

class Customer {
    +String name
    +String email
    +purchaseDevice(ElectronicDevice device)
}

ElectronicDevice --> ElectronicsFactory : produced by
ElectronicsFactory --> Customer : sold to
@enduml

```
</details>

![](ClassDiagram/ClassDiagram-4.png)

### Сценарий "Добавить статью"