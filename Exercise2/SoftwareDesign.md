@startuml
!define EventStorming https://plantuml-libs.github.io/plantuml-libs/eventstorming

package "Управление проектами" {
    [Инициация проекта] --> [Сбор требований]
    [Сбор требований] --> [Определение сроков]
    [Определение сроков] --> [Утверждение бюджета]
}

@enduml
