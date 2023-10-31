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
- *string club -* Name des Schützenvereins.
- *Disciplines discipline -* Disziplin, die man als Schütze auswählen kann. Im Moment gibt es Luftgewehr und Luftpistole.

| Element     | Typ         | Einzigartig | Benötigt |
|-------------|-------------|-------------|----------|
| id `PK`     | String      | Ja          | Ja       |
| createdAt   | Date        | Nein        | Ja       |
| updatedAt   | Date        | Nein        | Ja       |
| userId `FK` | string      | Nein        | Ja       |
| club        | string      | Nein        | Ja       |
| discipline  | Disciplines | Nein        | Ja       |

**User:**

- *string displayName -* Anzeige Name des Users.
- *string email -* Email-Adresse des Users.

| Element     | Typ    | Einzigartig | Benötigt |
|-------------|--------|-------------|----------|
| id `PK`     | string | Ja          | Ja       |
| createdAt   | Date   | Nein        | Ja       |
| updatedAt   | Date   | Nein        | Ja       |
| displayName | string | Nein        | Ja       |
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
| createdAt   | Date        | Nein        | Ja       |
| updatedAt   | Date        | Nein        | Ja       |
| userId `Fk` | string      | Nein        | Ja       |
| discipline  | Disciplines | Nein        | Ja       |
| startDate   | Date        | Nein        | Ja       |
| endDate     | Date        | Nein        | Ja       |
| notes       | string      | Nein        | Nein     |
| series      | number[]    | Nein        | Ja       |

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
| createdAt               | Date                                          | Nein        | Ja       |
| updatedAt               | Date                                          | Nein        | Ja       |
| seriesCount             | number                                        | Nein        | Ja       |
| shootingTimeLimitMillis | number                                        | Nein        | Ja       |
| discipline               | Disciplines                                    | Nein        | Ja       |
| creatorId `FK`          | string                                        | Nein        | Ja       |
| participantIds `FK`     | string[]                                      | Nein        | Ja       |
| startTimeMillis         | number                                        | Nein        | Nein     |
| participantSeries       | {Participant participant, number[] series}[]  | Nein        | Ja       |

**Step Climbing Game:**

- *string creatorId `FK`-* Ersteller des Spiels. Einzigartiger Identifier für einen Nutzer.
- *string[] participantIds `FK` -* Abgabe der Teilnehmer. Einzigartiger Identifier für einen Nutzer.
- *number shootingTimeLimitMillies -* Zeitliche Begrenzung für das Spiel.
- *StepGoal[] steps -* Anzahl an Stufen die man bewältigen muss, um das Spiel zu gewinnen. Außerdem Aufgabe die pro Stufe erfüllt werden muss.
- *{Participant participant, number stepIndex}[] participantSteps -* Angabe der Stufe, die die Teilnehmenden erreicht haben.

| Element             | Typ                                           | Einzigartig | Benötigt |
|---------------------|-----------------------------------------------|-------------|----------|
| id `Pk`             | string                                        | Ja          | Ja       |
| createdAt           | Date                                          | Nein        | Ja       |
| updatedAt           | Date                                          | Nein        | Ja       |
| creatorId `FK`      | string                                        | Nein        | Ja       |
| participantIds `FK` | string[]                                      | Nein        | Ja       |
| discipline           | Disciplines                                    | Nein        | Ja       |
| shootingtimeMillis  | number                                        | Nein        | Ja       |
| startTimeMillis     | number                                        | Nein        | Nein     |
| steps               | stepGoals[]                                   | Nein        | Ja       |
| participantSteps    | {Participant participant, number stepIndex}[] | Nein        | Ja       |

## Grafische Darstellung der Datenstruktur

![Entity Relationship Diagram made with PlantText](http://www.plantuml.com/plantuml/svg/pLHDJyCm3BttL_WE_Gz30qsJ025jd127RB70KZwgn96OrlvtqjAIDXjIkGnsQPONEyz-Vbbu5ew3LWKQ9Zx0rWaoPDxk3Bi370iO_QuykmW1a9pib-NqsArW1DWxZ5zvm-V0KCaCB8VamQDRoo85aDzJfSYW1v3VVueiOrT8kym1D7AwVUnlgi44fHe0OnbzmatGEtGlhm2H2VL8KnJTjs_JKeLT8lOl-ZJixoErMTtBQtgE2IzOIKeUQLLA71w5nbCGjI1rLWAhAumhikPYhDDu3CEnjC6S0z-jvSXXInhlIHC_a5BaP-YIozpHir7f76e7j1AEAOOAmsjvCiAzALeENzVt8p-o0Zob3EDirp2ueA-poQxR_6YD3MErLAHtaUDAwBynn_okpTTalhfp-z-TRVkria9r3qvS-r_8qmMiZSIF4tqYC9MditTJb-NqZKzONPUXAhEdBGiTcIv3SjcB1HePjFe4)

<hr>

### Quellen

**Abbildungen**

Abbildung 18: Entity Relationship Diagram (eigene Darstellung)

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
        +Disciplines  discipline
        +number  shootingTimeLimitMillis
        +number  startTimeMillis | null
            +StepGoal[]  steps
        +{ Participant participant, number stepIndex}[]  participantSteps
    }


    User }|-- TrainingEntry
    User ||-up- ClubDiscipline
    User }|-- Competition
    User }|-- StepClimbingGame
@enduml

--->
