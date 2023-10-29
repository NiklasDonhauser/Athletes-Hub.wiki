# Requirement Document

Im folgenden Abschnitt werden alle Anforderungen an Athletes Hub erläutert. Diese Anforderungen wurden im MIT GSL erarbeitet und stammen aus Nutzerumfragen, sowie Nutzerinterviews und Fragebögen. Die Priorität kann Niedrig, Mittel oder Hoch sein und stellt die Wichtigkeit der Funktion dar. Die Quelle gibt an, woher dieses Feature stammt. In den meisten Fällen sind diese Informationen aus Nutzerumfragen, Fragebögen, Interviews und aus dem internen Team-Meeting.

## 1 Allgemeine Anforderungen

| Nummer | Anforderung | Priorität | Quelle | Kommentar |
|--------|-------------|-----------|--------|-----------|
| 1      |  Datenbank           | Hoch          | Team-Meeting        | Datenbank um die Daten aller Nutzenden zu speichern. Daten sollen nicht lokal gespeichert werden -> Firebase / Firestore als Datenbank          |
| 2      |  Performance / Leistung           | Niedrig          | Team-Meeting       | Die Anwendung sollte kaum Wartezeiten haben und Informationen sollten schnell geladen werden.          |
| 3      | Anmeldung / Account            | Hoch          | Team-Meeting       | Da die Daten online gespeichert werden, müssen Nutzende einen Account haben.          |
| 4      | Webanwendung            | Hoch          | Team-Meeting       | Die Anwendung soll von mobilen Endgeräten aus erreichbar sein und für viele Betriebssysteme funktionieren (Android, IOS, etc)          |
| 5      | MVP            | Hoch          | Vorlesung / Projekt-Meeting       | Die Anwendung sollte alle Grundbedürfnisse abbilden und nicht nur ein Klick-Prototyp sein. Es sollten einige Features implementiert werden. Die gesamte Anwendung muss aber nicht vollständig implementiert werden. Es reichen einige Kern-Features und Funktionen          | 

## 2 Usability

| Nummer | Anforderung | Priorität | Quelle | Kommentar |
|--------|-------------|-----------|--------|-----------|
| 1      |  Responsive Design           |  Mittel         | Team-Meeting       | Die Anwendung soll auf verschiedenen mobilen Endgeräten (Smartphone, Tablet) bedienbar sein und gut aussehen.          |
| 2      | Effizienzoptimierung            | Hoch          | Fragebogen       | User wollen nicht viel Zeit verwenden, um Spiele zu planen. Daher soll die Anwendung diesen Vorgang vereinfachen.          |
| 3      | Kollaborative Spielvernetzung            | Mittel          | Fragebögen       | In Bezug auf Schießspiele sollte die Einladung von Mitspieler:innen unkompliziert sein.           |
| 4      | Benutzeroberfläche            | Mittel          | Fragebögen       | Mobile Anwendung, daher sollten Buttons und andere Felder möglichst groß sein, um eine einfache Benutzung zu gewährleisten.          |
| 5      |  Sidebar            | Mittel          | Team-Meeting       | Die Anwendung sollte durch ein zentrales Element strukturiert werden. Daher wird ein Menü benötigt, was User von jedem Screen aus aufrufen können.           |
| 6      | Home Button            | Mittel          | Team-Meeting       | Die Anwendung sollte einen Home-Button besitzen. Dadurch können User schnell und einfach zu ihrem Home-Screen zurückkommen.          |


## 3 Spiele

| Nummer | Anforderung | Priorität | Quelle | Kommentar |
|--------|-------------|-----------|--------|-----------|
| 1      | Spiele mit und gegen einander            |  Hoch         | Fragebogen       | Sportschütz:innen können sich beim Training alleine fühlen. Durch Athletes Hub sollen Sportschütz:innen eine Möglichkeit haben remote miteinander zu trainieren.           |
| 2      |  Auswahl: Disziplin           | Mittel          | Team-Meeting       | Man soll seine Disziplin beim Erstellen eines Spiels angeben. Dadurch soll gewährleistet werden, dass die gleichen Voraussetzungen für die Spielenden gelten.          |
| 3      | Einladungen             | Mittel          | Team-Meeting        | Das Einladen von Leuten soll möglichst unkompliziert sein. Durch das Verwenden von QR-Codes, können Spielende schnell eingeladen werden. Ein Beitritt soll auch über herkömmliche Links funktionieren.          |
| 4      |  Optionen           | Niedrig          |  Umfrage / Team-Meeting      | Bei dem Spiel Treppensteigen, sollen die User selbst auswählen, wie viele Stufen bewältigt werden sollen. Dadurch kann das Spiel individuell angepasst werden. (Andere Optionen / Features können später hinzugefügt werden.)          |
| 5      | direktes Feedback            | Hoch          | Team-Meeting       | User sollen möglichst zeitnah vom Punktestand anderer Nutzenden informiert werden. Die Anwendung soll ein Spiel simulieren, das möglichst realitätsnah ist.          |
| 6      |  Einfache Angabe der Daten           |  Hoch         |  Team-Meeting      | Die Daten sollen möglichst einfach eingetragen werden. User sollen nicht lange mit der App interagieren um Punkte einzutragen.          |

## 4 Organisation und Auswertung

| Nummer | Anforderung | Priorität | Quelle | Kommentar |
|--------|-------------|-----------|--------|-----------|
| 1      |  Dokumentation           | Hoch           |  Fragebogen      | Probanden gaben an, dass das Training dokumentiert wird. Athletes Hub soll diesen Aufwand verringern, indem eine Dokumentation innerhalb der App möglich ist.          |
| 2      | Struktur der Trainingsdaten            | Hoch          | Team-Meeting       | Die Dokumentation von Trainingsdaten soll alle wichtigen Daten erfassen. Dazu zählt die Serie, das Datum, die Uhrzeit, die Disziplin und Notizen.          |
| 3      | Daten auswerten            | Hoch          | Team-Meeting / Fragebögen       | User sollen die eigenen Trainingsdaten ansehen können. Dadurch kann das eigene Training dokumentiert werden und Informationen können so zentral aufgeschrieben werden.           |
| 4      | Daten sortieren            |  Mittel         | Team-Meeting       | Die Daten sollen nach bestimmten Parametern sortiert werden. Dadurch kann man sich bestimmte Daten genauer anschauen und so besser Zeiträume vergleichen.          |
| 5      | Daten visualisieren            | Mittel           | Team-Meeting       | Die Daten sollen visuell präsentiert werden. Somit kann der eigene Trainingserfolg direkt abgebildet werden bzw. Schwachstellen oder Misserfolge können so gezielt erkannt werden.          |
