<details>
    <summary>Код диаграммы на языке PlantUML</summary>
    
```plantuml
@startuml
!define EventStorming https://plantuml-libs.github.io/plantuml-libs/eventstorming

package "Управление проектами" {
    [Инициация проекта] --> [Сбор требований]
    [Сбор требований] --> [Определение сроков]
    [Определение сроков] --> [Утверждение бюджета]
}

@enduml

```
</details>

![](SoftwareDesign\SoftwareDesign.png)