# Спецификация проекта блоа о промышленносте Беларуси и Китая

## Функциональные требования

Функциональные требования представлены в виде Use Case' диаграммы и сценария одного из
вариантов исопльзования.

### Use Case диаграмма

Пример функциональных требований в виде диаграммы:

Диаграмма 1: Диаграмма пакетов для машиностроения
<details>
    <summary>Код диаграммы на языке PlantUML</summary>
    
```plantuml
@startuml
package "Belarus" {
    [Tractor Manufacturing] 
    [Automobile Manufacturing]
    [Agricultural Equipment]
}

package "China" {
    [Automobiles] 
    [Microchips] 
    [Industrial Equipment]
}

[Tractor Manufacturing] --> [Automobile Manufacturing]
[Automobile Manufacturing] --> [Agricultural Equipment]
[Automobiles] --> [Microchips]
[Microchips] --> [Industrial Equipment]
@enduml

```
</details>

![](PackageDiagram/PackageDiagram.png)


Диаграмма 2: Диаграмма пакетов для электроники
<details>
    <summary>Код диаграммы на языке PlantUML</summary>
    
```plantuml
@startuml
package "Belarus" {
    [Electronics]
    [Instrument Engineering]
    [Assembly Lines]
}

package "China" {
    [Electronic Components]
    [Semiconductors]
    [Assembly Lines]
}

[Electronics] --> [Instrument Engineering]
[Instrument Engineering] --> [Assembly Lines]
[Electronic Components] --> [Semiconductors]
[Semiconductors] --> [Assembly Lines]
@enduml

```
</details>

![](PackageDiagram/PackageDiagram-1.png)


Диаграмма 3: Диаграмма пакетов для химической промышленности
<details>
    <summary>Код диаграммы на языке PlantUML</summary>
    
```plantuml
@startuml
package "Belarus" {
    [Chemical Fertilizers] 
    [Pesticides] 
    [Industrial Chemicals]
}

package "China" {
    [Plastics] 
    [Synthetic Fibers] 
    [Specialty Chemicals]
}

[Chemical Fertilizers] --> [Pesticides]
[Pesticides] --> [Industrial Chemicals]
[Plastics] --> [Synthetic Fibers]
[Synthetic Fibers] --> [Specialty Chemicals]
@enduml

```
</details>

![](PackageDiagram/PackageDiagram-2.png)


### Сценарий "Добавить статью"