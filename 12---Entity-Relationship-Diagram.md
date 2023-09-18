# Entity Relationship Diagram

Das folgende Entity-Relationship Diagram zeigt den Aufbau von Athletes Hub auf Firebase. 

Die *Primary keys* werden immer zuerst genannt und sind mit einem Strich von den anderen Attributen getrennt.
Die *Foreign keys* werden mit einem roten Viereck gekennzeichnet.

**Allgemein:**

Diese Werte sind in allen Entitäten enthalten.

- *string id `PK` -* Primärschlüssel für die jeweilige Entität.
- *Date createdAt -* Zeitstempel wann ein Element angelegt wurde.
- *Date updatedAt -* Zeitstempel wann ein Element upgedatet wurde.

**Club Discipline:**

- *string userId `FK` -* Einzigartiger Identifier für einen User. 
- *string club -* Name des Schützenclubs.
- *Disciplines discipline -* Disziplin, die man als Schütze auswählen kann. Im Moment gibt es Luftgewehr und Pistole.

| Element     | Typ         | Einzigartig | Benötigt |
|-------------|-------------|-------------|----------|
| id `PK`     | String      | Ja          | Ja       |
| createdAt   | Date        | Ja          | Ja       |
| updatedAt   | Date        | Ja          | Ja       |
| userId `FK` | string      | Ja          | Ja       |
| club        | string      | Ja          | Ja       |
| discipline  | Disciplines | Ja          | Ja       |

**User:**

- *string displayName -* Anzeige Name des Users.
- *string email -* Email-Adresse des Users.

| Element     | Typ    | Einzigartig | Benötigt |
|-------------|--------|-------------|----------|
| id `PK`     | string | Ja          | Ja       |
| createdAt   | Date   | Ja          | Ja       |
| updatedAt   | Date   | Ja          | Ja       |
| displayName | string | Ja          | Ja       |
| email       | string | Ja          | Ja       |

**Training Entry:**

- *string userId `FK`-* Einzigartiger Identifier für einen User
- *Disciplines discipline -* Disziplin, die man als Schütze auswählen kann. Im Moment gibt es Luftgewehr und Pistole.
- *Date startDate -* Begin des Trainings.
- *Date endDate -* Ende des Trainings.
- *{String | null} notes -* Notizen zum Training: Auffälligkeiten, Probleme, Erfolge etc.
- *number[] series -* Punkteanzahl die erreicht wurde.

| Element     | Typ         | Einzigartig | Benötigt |
|-------------|-------------|-------------|----------|
| id `Pk`     | string      | Ja          | Ja       |
| createdAt   | Date        | Ja          | Ja       |
| updatedAt   | Date        | Ja          | Ja       |
| userId `Fk` | string      | Ja          | Ja       |
| discipline  | Disciplines | Ja          | Ja       |
| startDate   | Date        | Ja          | Ja       |
| endDate     | Date        | Ja          | Ja       |
| notes       | string      | Ja          | Ja       |
| series      | number[]    | Ja          | Ja       |

**Competition:**

- *number seriesCount -* Anzahl an Serien für das Schießen.
- *number shootingTimeLimitMillis -* Zeitliche Begrenzung für die Competition.
- *Disciplines discipline -* Disziplin, die man als Schütze (für die Competition) auswählen kann. Im Moment gibt es Luftgewehr und Pistole.
- *string creatorId `FK` -* Ersteller der Competition. Einzigartiger Identifier für einen Nutzer.
- *string[] participantIds `FK` -* Abgabe der Teilnehmer. Einzigartiger Identifier für einen Nutzer.
- *number startTimeMillis | null -* Startzeit für die Competition.
- *{Participant participant, number[] series}[] participantSeries -* Punkte die von den einzelnen Teilnehmern erzielt wurden.

| Element                 | Typ                                           | Einzigartig | Benötigt |
|-------------------------|-----------------------------------------------|-------------|----------|
| id `Pk`                 | string                                        | Ja          | Ja       |
| createdAt               | Date                                          | Ja          | Ja       |
| updatedAt               | Date                                          | Ja          | Ja       |
| seriesCount             | number                                        | Ja          | Ja       |
| shootingTimeLimitMillis | number                                        | Ja          | Ja       |
| discipline               | Disciplines                                    | Ja          | Ja       |
| creatorId `FK`          | string                                        | Ja          | Ja       |
| participantIds `FK`     | string[]                                      | Ja          | Ja       |
| startTimeMillis         | number                                        | Ja          | Ja       |
| participantSeries       | {Participant participant, number[] series}[] | Ja          | Ja       |

**Step Climbing Game:**

- *string creatorId `FK`-* Ersteller des Spiels. Einzigartiger Identifier für einen Nutzer.
- *string[] participantIds `FK` -* Abgabe der Teilnehmer. Einzigartiger Identifier für einen Nutzer.
- *number shootingTimeLimitMillies -* Zeitliche Begrenzung für das Spiel.
- *StepGoal[] steps -* Anzahl an Stufen die man bewältigen muss, um das Spiel zu gewinnen. Außerdem Aufgabe die pro Stufe erfüllt werden muss.
- *{Participant participant, number stepIndex}[] participantSteps -* Angabe der Stufe, die die Teilnehmenden erreicht haben.

| Element             | Typ                                           | Einzigartig | Benötigt |
|---------------------|-----------------------------------------------|-------------|----------|
| id `Pk`             | string                                        | Ja          | Ja       |
| createdAt           | Date                                          | Ja          | Ja       |
| updatedAt           | Date                                          | Ja          | Ja       |
| creatorId `FK`      | string                                        | Ja          | Ja       |
| participantIds `FK` | string[]                                      | Ja          | Ja       |
| shootingtimeMillis  | number                                        | Ja          | Ja       |
| steps               | stepGoals[]                                   | ja          | Ja       |
| participantSteps    | {Participant participant, number stepIndex}[] | Ja          | Ja       |

## Grafische Darstellung der Datenstruktur

![Entity Relationship Diagram made with PlantText](http://www.plantuml.com/plantuml/svg/lLHDJyCm3BttL_WE_Gz30qsJ025jd127RB70KZwgV4XCQ_yxRjEkQISnE8nUcZudzlFpInS-21UYLWMQGE40MoV8aFbuCC4Tu5X0_zpuu1W687d2od8Ctuk007k7_9PtOHw8bSm2vP0iUdHhMQIDvFTKAJBe0UJfeyYoT6JRPGwYaIDqx3FNOA9I3O2n0NsAcQXtwDxU0RWgCTeKnT3sKiNTIE1V-nwmFLFuKOcSxoidk0xBB1cNhfGuF0kDqm1gGMeYdzKLyegikHghDBvXU4iRpJpmQMtWUblI-4YQmXCfHVw2k_AnT5GiJoQ7MyDKmWNY8yA4jPpOgJTbMpELwwtNsn5UnfDvbbiukJ7rqypARCuikWbOBHNf7NDQ2Nrza_vHZSj3w3QsRQoiKDqzvBN_fLBTvhMH-7Kc5GUIKjsjQEgodFx64bxNPQpAsKtFZcGUpj2vwiK2ZOnQVGC0)

<!---
    Source code für das Diagram:

    @startuml
    entity TrainingEntry {
            +string  id
            --
            +Date  createdAt
            +Date  updatedAt
        -string  userId
        +Disciplines  discipline
        +Date  startDate
        +Date  endDate
        +{string | null}  notes
        +number[]  series
    }


    entity ClubDiscipline {
            +string  id
            --
            +Date  createdAt
            +Date  updatedAt
        -string  userId
        +string  club
        +Disciplines  discipline
    }


    entity User {
            +string  id
            --
            +Date  createdAt
            +Date  updatedAt
        +string  displayName
        +string  email
    }


    entity Competition {
            +string  id
            --
            +Date  createdAt
            +Date  updatedAt
        +number  seriesCount
        +number  shootingTimeLimitMillis
        +Disciplines  discipline
        -string  creatorId
        -string[]  participantIds
        +number  startTimeMillis | null
        +{ Participant participant, number[] series}[]  participantSeries
    }


    entity StepClimbingGame {
            +string  id
            --
            +Date  createdAt
            +Date  updatedAt
        -string  creatorId
        -string[]  participantIds
        +number  shootingTimeLimitMillis
            +StepGoal[]  steps
        +{ Participant participant, number stepIndex}[]  participantSteps
    }


    User }|-- TrainingEntry
    User ||-up- ClubDiscipline
    User }|-- Competition
    User }|-- StepClimbingGame
    @enduml

--->
