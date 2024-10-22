# Спецификация проекта блоа о промышленносте Беларуси и Китая

## Функциональные требования

Функциональные требования представлены в виде Use Case' диаграммы и сценария одного из
вариантов исопльзования.

### Use Case диаграмма

Пример функциональных требований в виде диаграммы:

Диаграмма 1: Диаграмма компонентов для машиностроения
<details>
    <summary>Код диаграммы на языке PlantUML</summary>
    
```plantuml
@startuml
package "Belarus Industry" {
    [Tractor Factory] --> [Production Lines]
    [Production Lines] --> [Equipment]
    [Equipment] --> [Labor Force]
}

package "China Industry" {
    [Car Factory] --> [Production Lines]
    [Production Lines] --> [Equipment]
    [Equipment] --> [Labor Force]
}

[Tractor Factory] -[hidden]-> [Car Factory]
@enduml

```
</details>

![](ComponentDiagram/ComponentDiagram.png)


Диаграмма 2: Диаграмма компонентов для электроники
<details>
    <summary>Код диаграммы на языке PlantUML</summary>
    
```plantuml
@startuml
package "Belarus Electronics Industry" {
    [Electronics Factory] --> [Assembly Lines]
    [Assembly Lines] --> [Components]
    [Components] --> [Testing]
}

package "China Electronics Industry" {
    [Microchip Factory] --> [Assembly Lines]
    [Assembly Lines] --> [Components]
    [Components] --> [Testing]
}

[Electronics Factory] -[hidden]-> [Microchip Factory]
@enduml

```
</details>

![](ComponentDiagram/ComponentDiagram-1.png)


Диаграмма 3: Диаграмма компонентов для химической промышленности
<details>
    <summary>Код диаграммы на языке PlantUML</summary>
    
```plantuml
@startuml
package "Belarus Chemical Industry" {
    [Fertilizer Plant] --> [Raw Materials]
    [Raw Materials] --> [Production Process]
    [Production Process] --> [Finished Products]
}

package "China Chemical Industry" {
    [Plastics Plant] --> [Raw Materials]
    [Raw Materials] --> [Production Process]
    [Production Process] --> [Finished Products]
}

[Fertilizer Plant] -[hidden]-> [Plastics Plant]
@enduml

```
</details>

![](ComponentDiagram/ComponentDiagram-2.png)


### Сценарий "Добавить статью"