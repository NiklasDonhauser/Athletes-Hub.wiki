# MIT Global Startup Lab

_Da dieses Projekt im MIT Global Startup Lab entwickelt wurde, möchten wir einen kurzen Überblick über die Fortschritte im Kurs geben. Im GSL wurden die einzelnen Schritte nach Bill Aulet [15] vorgestellt und erarbeitet._

## Phase 1 - Who is your customer?

### Idee & Total Adressable Market

Die Idee für Athletes Hub entstand ursprünglich im Gespräch mit Athlet:innen und Trainer:innen des Schießsports. Bei Trainingslagern wird immer wieder zur Auflockerung ein Schießspiel gespielt, welches sich oft an Brettspielen oder Regeln anderer Sportarten orientiert. Zum Beispiel gibt es das sogenannte Stufenschießen, in dem eine Zeitbegrenzung vorgegeben wird und die teilnehmenden Athlet:innen Stufen erklimmen. Eine Stufe könnte zum Beispiel sein: "Schieße fünf Schüsse, die eine 10 sind". Für dieses und viele andere Schießspiele braucht es meist eine dritte Person, die den aktuellen Spielstand überprüft, aktualisiert und ansagt. Diese dritte Person kann dann ihre eigentliche Tätigkeit (selbst trainieren oder andere coachen) nicht ausführen. Weiterhin müssen sich Athlet:innen an einem Ort versammeln. Somit entstand die Idee einer App für eine digitalisierte und remote ausführbare Trainingsmöglichkeit von Schießspielen. (Mehr Infos zum Sportschießen siehe [Einführung in das Sportschießen](Sportschießen))

Mit Brainstorming-Sessions konnte diese Idee mit folgenden möglichen Features ausgebaut werden:
- allgemeine Challenges (User gegen User, individuelle Zeitbegrenzung, Wettkampfmodus nach (inter-)nationalen Regeln)
- Trainingsdokumenation (Datum, Schussanzahl, Kommentare)
- Statistiken (Win-Lose-Percentage, Durchschnittsergebnise, Trainingsergebnisse, Überblick der abgegebenen Schüsse)

Somit soll Athletes Hub eine App für Schütz:innen werden, die es ermöglicht, Schießspiele zu spielen, sich mit anderen Schütz:innen zu messen und zu vernetzen und die Ergebnisse zu dokumentieren.

Athletes Hub sieht als Beachhead Market die 260.000 junge Schütz:innen des Deutschen Schützenbundes (unter 26 Jahre). Mit der Annahme einer App, für dessen Funktionen ein monatliches Abonnement von 5 $ ausgegeben wird, wird der TAM auf 1,56 Millionen $ berechnet. 

![Abbildung: Market Size](https://drive.google.com/uc?export=view&id=1PjfbSLump0whyai1nRmDI6pVFXGjvx2R) 


### Zielgruppe & Persona

Um aktuelle und spezifische Einblicke in die Bedürfnisse und Ziele unserer Zielgruppe zu erhalten, wurde Primary Market Research betrieben. Hierbei haben wir Interviews und Online-Fragebögen verwendet, welche Fragen über die Demographie, das Trainingsverhalten, Hilfsmittel/Tools im/für das Sportschießen und das Kaufverhalten beinhalteten. 

Da diese Inhalte mit dem MIT-GSL-Kurs verbunden waren, musste der Fragebogen in wenigen Tagen erstellt, verteilt und ausgewertet werden. In dieser kurzen Zeit konnten wir sieben Personen aus dem Schießsport erreichen und befragen. Nachfolgend haben wir vier Personen detaillierter interviewt und Sie spezifisch zu unserer Idee befragt. Hierfür wurde eine High Level Product Specification erstellt. Die Ergebnisse wurden anschließend in Customer Forms zusammengefasst. Siehe: [Customer Forms und High Level Product Specification](https://github.com/ValdrDarmir/Athletes-Hub/wiki/Umfragen-und-Interviews#pmr---feedback-umfrage)

Aus diesen Erkenntnissen konnten wir einen typischen User für unsere App erstellen:

Cindy Schmidt ist 20 Jahre alt, studiert in Regensburg Psychologie und ist Mitglied der Bayernkaders. Ihre Motivation zieht sie aus dem Wunsch an einem Finale mit dem Luftgewehr teilzunehmen und einen höheren Kader-Status zu erreichen. Sie möchte effizienter trainieren, ein Training mit Wettkampf-Feeling durchführen, ihren Fortschritt speichern und einsehen, sowie allgemein eine gute Life-Sport-Balance zu haben. 
Für mehr Informationen zu dieser Persona siehe: [Persona Cindy Schmidt](Personas)


## Phase 2 - What can you do for your customer?

### Value Proposition

Die höchste Priorität unserer Zielgruppe ist es, das Training effizienter zu gestalten. Es konnten drei Hauptkomponenten identifiziert werden, in denen Athletes Hub dieses Ziel unterstützen kann:
1. Finden eines Trainingspartners:
        - Athlet:innen müssen nicht mehr zwingend an einem Ort sein für eine gemeinsames Training
2. Vorbereitung und Durchführung des Trainings
        - Athlet:innen benötigen keinen Trainer mehr, der das Schießspiel überwacht und unterstützt
3. Trainingsdokumentation
        - Athlet:innen können ihre Trainingsdokumentation digitalisieren und somit besser einsehen und analysieren


![Abbildung: Value Proposition](https://drive.google.com/uc?export=view&id=1fF8Ro3O3XHVuOQ5Ib1_Y5l20mWhEEHVF)

### Life Cycle Use Case

Folgende sechs Schritte konnten für den Life Cycle Use Case identifiziert werden:

1. Customer Acquisition: Werbung bei Wettbewerben (z.B. Deutsche Meisterschaft), Empfehlung von Trainer:innen und Athlet:innen
2. App-Aktivierung: Athletes Hub im Web finden (oder per QR-Code) und Account erstellen
3. Test-Phase: Kostenlose Features testen, Challenges durchführen und Ergebnisse dokumentieren
4. Premium-Phase: Ausführliche Features nutzen (z.B. detailliertere Statistik-Auswertung) 
5. Athletes-Hub-Tournaments: Teilnahme an offiziellen Athletes-Hub-Competitions
6. Empfehlung: Empfehlung von Athletes Hub an andere Schütz:innen

### Competitive Position

Um die Markposition von Athletes Hub zu untersuchen, wurde eine Konkurrenzanalyse durchgeführt. Folgende Konkurrenten konnten identifiziert werden:
1. Trainingsbuddy: Buch mit Schießspielen, die für ein abwechslungsreiches Training sorgen sollen
2. Shoot report: App zur Dokumentation von Trainings- und Wettkampfergebnissen
3. IDA: Web-App zur Dokumentation von Trainings- und Wettkampfergebnissen, die mit zuständigen Trainer:innen geteilt werden; Zugang beschränkt auf Landes- und Bundeskaderathlet:innen
4. Analoge Schießspiele: z.B. Stufenschießen, Tennis, Mensch Ärgere Dich nicht, etc.

Zwei Features von Athletes Hub sind die Gamification des Trainings und die Dokumentation der Schießspiele und Ergebnisse. Die genannten Konkurrenzprodukte bieten jeweils nur eines dieser Features. Somit kann Athletes Hub eine einzigartige Position im Markt einnehmen.

![Abbildung: Competitive positioning](https://drive.google.com/uc?export=view&id=1l9V6BbHs6KrBkdeBfrnNnH9AVNK76dVm) 

## Phase 3 - How does your customer acquire your product?

Die Decision-Making-Unit (DMU) für Athletes Hub besteht aus den folgenden Rollen:

![Abbildung: Decision Making Unit](https://drive.google.com/uc?export=view&id=1qd18oEf8X_Koy2LROEZmkRUhxt1s3ZA4) 

Eine genauere Beschreibung der Rollen ist in folgender Tabelle zu sehen:

![Abbildung: Determine DMU](https://drive.google.com/uc?export=view&id=14wu8SsTRNv7PQO1zeV5QmsNZzdj-256o)

## Phase 4 - How do you make money off your product?

### Business Model

Die Marktstrategie für Athletes Hub wird in zwei Phasen unterteilt:
In der ersten Phase werden Field Sales und Product Led Growth (PLG) verwendet. Athletes Hub wird zu Beginn auf Wettbewerben und Trainingslagern beworben, um eine erste Kundenbasis zu schaffen. In der späteren Phase wird die Marktstrategie auf Product Led Growth umgestellt.  

Athlet:innen können sich immer kostenlos auf der Plattform registrieren und einzelne Features nutzen, wobei Werbung auf der Web-App angezeigt werden könnte. Für die Nutzung aller Features ohne Werbung wird ein monatliches Abonnement von 5 $ fällig. Eine weitere Einnahmequelle sind die Athletes-Hub-Tournaments, die von Athletes Hub organisiert werden, wobei eine Teilnahmegebühr erhoben wird. Somit sind die Business Models für Athletes Hub folgende:

![Abbildung: Business Model](https://drive.google.com/uc?export=view&id=1_ezhjHPq3it46-32TuqtSfkjrzyXfTHj) 

### Revenue

![Abbildung: Revenue](https://drive.google.com/uc?export=view&id=1TtHddMIy_uWYPKZ24ttRQQFLWLP6k1Iw) 

In unserer Revenue-Berechnung beziehen wir uns auf die beiden Business-Models Freemium und Advertisments. Demnach sind bis zu 784.723 $ Umsatz möglich. 
Die Berechnung dazu sieht folgender Maßen aus - es werden je die Useranzahl der beiden Modelle angezeigt. Die User des Freemium-Models zeigt diejenigen an, die für die Premium-Features ein Abonnement von 5 $ pro Monat zahlen. Die Advertisment-Einnahmen werden auf 0.18 $ pro 1000 User berechnet. Unsere Churn-Rate ( = User, die wir pro Quartal verlieren) beträgt 3 %. 

| Source | Y1 - Q1 | Y1 - Q2 | Y1 - Q3 | Y1 - Q4 | Y2 - Q1 | Y2 - Q2 | Y2 - Q3 | Y2- Q4 | Y3 - Q1 | Y3 - Q2 | Y3 - Q3 | Y3 - Q4 | Y4 - Q1 | Y4 - Q2 | Y4 - Q3 | Y4 - Q4  |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Advertisment-Model | 100 | 1.000 | 5.000 | 10.000 | 15.000 | 20.000 | 25.000 | 30.000 | 35.000 | 40.000 | 45.000 | 50.000 | 60.000 | 80.000 | 100.000 | 130.000  |
| Freemium/Premium-Model | 10 | 100 | 500 | 1.000 | 1.500 | 2.000 | 2.500 | 3.000 | 3.500 | 4.000 | 4.500 | 5.000 | 6.000 | 8.000 | 10.000 | 13.000 |

Weiterhin beträgt das Lifetime Value 425 $ für jeden zahlenden User (gerechnet auf 7 Jahre). Die Kosten für die Akquirierung von 1000 zahlenden Usern (Cost of Customer Acquisition) beträgt 15 $.

## Phase 5 - How do you design & build your product?

Ein erstes Design wurde in Figma erstellt:

![Abbildung: Erster Figma Prototyp](https://drive.google.com/uc?export=view&id=14RCPvILNN8BhppgX8HXNHF8Kn_ZWBu4R) 


## Phase 6 - How do you scale your business?

Der direkte Follow-On Market zu unserem Beachhead Market ist zunächst der gesamte Deutsche Schützenbund mit 1,3 Millionen Mitgliedern. Mit der Annahme, dass 10% der Personen die Premiumversion von Athletes Hub nutzen, ergibt sich ein TAM des Follow-On Marktes von 7,8 Millionen $. Weitere Märkte, die in Frage kommen, sind zunächst die Sportschütz:innen der DACH-Region, in Europa und weltweit. Athletes Hub könnte jedoch auch für andere Sportarten angepasst werden, wie zum Beispiel Darts, Leichtathletik, etc.

<hr>

### Quellen

[15] Bill, A. (2017). Disciplined Entrepreneurship-24 Steps to a Successful Startup.

**Abbildungen**

Abbildung 6: GSL: Market Size (in Anlehnung an die Folien aus dem MIT GSL)

Abbildung 7:  GSL: Value Proposition (in Anlehnung an die Folien aus dem MIT GSL)

Abbildung 8:  GSL: Competitive positioning (in Anlehnung an die Folien aus dem MIT GSL)

Abbildung 10:  GSL: Determining the Decision Making Unit (DMU) (in Anlehnung an die Folien aus dem MIT GSL)

Abbildung 11:  GSL: Business Model (in Anlehnung an die Folien aus dem MIT GSL)

Abbildung 12:  GSL: Revenue (in Anlehnung an die Folien aus dem MIT GSL)

Abbildung 13:  GSL: Figma Prototyp (Design) (eigene Darstellung)

