# Спецификация проекта блоа о культуре Беларуси и Китая

## Функциональные требования

Функциональные требования представлены в виде Use Case' диаграммы и сценария одного из
вариантов исопльзования.

### Use Case диаграмма

Пример функциональных требований в виде диаграммы:

Диаграмма деятельности описывает процесс входа и регистрации пользователя в системе. Она иллюстрирует различные сценарии взаимодействия, включая успешный вход и обработку ошибок. Эта диаграмма помогает команде разработки понять потоки действий и возможные ветвления в логике приложения.
<details>
    <summary>Код диаграммы на языке PlantUML</summary>

```plantuml
@startuml
actor User
rectangle System {
  (login)
  (logout)
  (register)
  (manageAccount)
  (resetPassword)
}

User --> (login)
User --> (logout)
User --> (register)
System --> (manageAccount)
System --> (resetPassword)
@enduml

```
</details>

![](D:\4s\out\ПЧМИ\lab3\project14-Zhang020101.wiki\ActivityDiagram\ActivityDiagram.png)

### Сценарий "Добавить статью"