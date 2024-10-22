# Спецификация проекта блоа о промышленносте Беларуси и Китая

## Функциональные требования

Функциональные требования представлены в виде Use Case' диаграммы и сценария одного из
вариантов исопльзования.

### Use Case диаграмма

Пример функциональных требований в виде диаграммы:

<details>
    <summary>Код диаграммы на языке PlantUML</summary>

```plantuml
@startuml
actor "blogger" as bl
left to right direction
actor "viewer" as vw

rectangle Blog {
    usecase "View Article" as UC1
    usecase "Posting Article" as UC2
    usecase "Create Article" as UC3
    usecase "Edit Article" as UC4
    usecase "Delete Article" as UC5
    usecase "Publish Article" as UC6
}
bl --> UC1
bl --> UC2

VW --> UC2

UC2 <|-- UC3
UC2 <|-- UC4
UC2 <|-- UC5
UC2 <|-- UC6
@enduml
```
</details>

![](specification/specification.png)

### Сценарий "Добавить статью"