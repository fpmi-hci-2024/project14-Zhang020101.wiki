
# Спецификация проекта блоа о промышленносте Беларуси и Китая

## Функциональные требования

Функциональные требования представлены в виде Use Case' диаграммы и сценария одного из
вариантов исопльзования.

### Use Case диаграмма

Пример функциональных требований в виде диаграммы:

Brain Storming and The Plot

<details>
    <summary>Код диаграммы на языке PlantUML</summary>

```plantuml
@startuml
!include_once https://raw.githubusercontent.com/chilit-nl/plantuml-event-modeling/main/event-modeling-lib.iuml

$enableAutoAlias()
$enableAutoSpacing()

$event(Trade Agreement Signed)
$event(Industrial Investment Initiated)
$event(Manufacturing Partnership Formed)
$event(Export Goods Shipped)
$event(Import Goods Received)
$event(Technology Transfer Agreement)

$renderEventModelingDiagram()
@enduml

```
</details>

![](Exercise3/task3.png)


The Story Board
<details>
    <summary>Код диаграммы на языке PlantUML</summary>

```plantuml
@startuml
!include_once https://raw.githubusercontent.com/chilit-nl/plantuml-event-modeling/main/event-modeling-lib.iuml

$enableAutoAlias()
$enableAutoSpacing()

+   $wireframe(Trade Agreement Screen)
$event(Trade Agreement Signed)

+   $wireframe(Investment Proposal Screen)
$event(Industrial Investment Initiated)

+   $wireframe(Manufacturing Partnership Screen)
$event(Manufacturing Partnership Formed)

+   $wireframe(Shipping Details Screen)
$event(Export Goods Shipped)

$event(Import Goods Received)
+   $wireframe(Import Details Screen)

$event(Technology Transfer Agreement)
+   $wireframe(Technology Transfer Screen)

$renderEventModelingDiagram()
@enduml

```
</details>

![](Exercise3/task3-1.png)

Identify inputs
<details>
    <summary>Код диаграммы на языке PlantUML</summary>

```plantuml
@startuml
!include_once https://raw.githubusercontent.com/chilit-nl/plantuml-event-modeling/main/event-modeling-lib.iuml

$enableAutoAlias()
$enableAutoSpacing()

$wireframe(Trade Agreement Screen)
+   $command(Sign Trade Agreement)
$event(Trade Agreement Signed)

$wireframe(Investment Proposal Screen)
+   $command(Submit Investment Proposal)
$event(Industrial Investment Initiated)

$wireframe(Manufacturing Partnership Screen)
+   $command(Form Partnership)
$event(Manufacturing Partnership Formed)

$wireframe(Shipping Details Screen)
+   $command(Ship Goods)
$event(Export Goods Shipped)

+   $command(Receive Goods)
$event(Import Goods Received)

$wireframe(Technology Transfer Screen)
+   $command(Establish Technology Transfer)
$event(Technology Transfer Agreement)

$renderEventModelingDiagram()
@enduml

```
</details>

![](Exercise3/task3-2.png)



Organize into swimlanes
<details>
    <summary>Код диаграммы на языке PlantUML</summary>

```plantuml

@startuml
!include_once https://raw.githubusercontent.com/chilit-nl/plantuml-event-modeling/main/event-modeling-lib.iuml

$enableAutoAlias()
$enableAutoSpacing()

+   $configureWireframeLane(Belarus)
+   $configureWireframeLane(China)
+   $configureEventLane(Trade)
+   $configureEventLane(Investment)
+   $configureEventLane(Manufacturing)
+   $configureEventLane(Technology)

!   $wireframe(Trade Agreement Screen, Belarus)
$command(Sign Trade Agreement)
!   $event(Trade Agreement Signed, Trade)

!   $wireframe(Investment Proposal Screen, China)
$command(Submit Investment Proposal)
!   $event(Industrial Investment Initiated, Investment)

!   $wireframe(Manufacturing Partnership Screen, Belarus)
$command(Form Partnership)
!   $event(Manufacturing Partnership Formed, Manufacturing)

!   $wireframe(Shipping Details Screen, China)
$command(Ship Goods)
!   $event(Export Goods Shipped, Trade)

!   $command(Receive Goods)
!   $event(Import Goods Received, Trade)

!   $wireframe(Technology Transfer Screen, China)
$command(Establish Technology Transfer)
!   $event(Technology Transfer Agreement, Technology)

$renderEventModelingDiagram()
@enduml

```
</details>

![](Exercise3/task3-3.png)