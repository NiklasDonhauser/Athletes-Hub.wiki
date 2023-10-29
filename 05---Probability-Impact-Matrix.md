# Probability-Impact-Matrix

Bei einer Probability-Risk-Matrix handelt es sich um eine Technik um Risiken zu analysieren. Hierbei wird in einem Diagram, die Wahrscheinlichkeit (*Probability*) eines Risikos und die Auswirkung (*Impact*) des Risikos dargestellt. Dadurch lassen sich Risiken und deren Auswirkungen besser einschätzen [1,2].

|                  |  1 Insignificant            | 2 Minor                    | 3 Significant                 | 4 Major               | 5 Severe           |
|------------------|-----------------------------|----------------------------|-------------------------------|-----------------------|--------------------|
| 5 Almost Certain | Falsche Nutzereingabe       | Unschönes Design           | Keine Teilnehenden für die Evaluation               | Coding Fehler         | Deadlines |
| 4 Likely         | Abbruch eines Spiels        |    | | User mögen das Produkt nicht | Ransomware         |
| 3 Moderate       | Update von Libraries        | Neue Browser Versionen     | Krankheit von Teammitgliedern | DDoS \| Hacker        | Löschung von Files |
| 2 Unlikely       |  | Unschönes Design  | Änderung der Softwarekosten  | Fehlerhafte Anmeldung | User mögen das Produkt nicht | Firebase shutdown  |
| 1 Rare           |  | Änderung der Anforderungen | Verlust eines Teammitgliedes |  | GitHub shutdown \| Deadlines   |

## Definition der einzelnen Punkte

[Probability|Impact] Name: Erklärung

[1|2] **Änderung der Anforderungen:** Die Anforderungen der Nutzer können sich im Laufe der Zeit ändern. Besonders im Schießsport, werden regelmäßig Regeln geändert, diese müssen ebenfalls in Athletes Hub übertragen werden.

[1|3] **Verlust eines Teammitgliedes:** Es kann einen permanenten Ausfall von Teammitgliedern geben, wenn zum Beispiel das Studium gewechselt wird. Daher sollten wichtige Aufgaben so vergeben werden, das alle Mitglieder im Team diese bewältigen können. Ebenso sollte eine stetige Kommunikation im Team stattfinden, um nicht plötzlich vor größeren Problemen zu stehen.

[1|5] **GitHub shutdown:** Der gesamte Code liegt auf GitHub vor, deshalb wäre es katastrophal wenn diese Seite nicht mehr verfügbar wäre. Dieser Fall ist jedoch sehr unwahrscheinlich.

[2|3] **Änderung der Softwarekosten:** Es kann eine preisliche Umgestaltung bei Firebase oder anderen Dienstleistungen wie GitHub geben. Dadurch könnten die Preise für die Anwendung immens steigen. Zum Beispiel könnte Firebase auch bereits ab einigen Anfragen einen Preis festlegen und keinen kostenlosen Bereich mehr abdecken.

[2|4] **Fehlerhafte Anmeldung:** Es kann theoretisch zu fehlerhaften Anmeldungen kommen, bzw. Nutzende können trotz richtigen Namen und Passwort, nicht auf die Anwendung zugreifen. Daher sollte ein Support eingerichtet werden. Außerdem sollte der Anmeldeprozess besonders gut umgesetzt werden, da dies den Einstieg in unsere Anwendung darstellt.

[2|5] **Firebase shutdown:** Firebase dient als unser Datenspeicherort. Bei einem Shutdown, würde dies katastrophale Auswirkungen auf unser System haben. Somit würde ein kompletter Dateiverlust entstehen. Da Firebase eine größere Anwendung ist, ist dieser Fall eher unwahrscheinlich.


[3|1] **Update von Libraries:** Im Laufe der Entwicklungszeit, können sich verwendete Libraries ändern, was bei der Entwicklung bedacht werden muss. Besonders für systemkritische Libraries sollte daher immer nach Updates gesucht werden, da so auch Sicherheitslücken geschlossen werden.

[3|2] **Neue Browser Versionen:** Ebenso wie Libraries, können sich Browser updaten. Daher sollte unsere Anwendungen auf der neuesten Browser-Version funktioniert, um so alle Nutzende zu erreichen.

[3|3] **Krankheit von Teammitgliedern:** Teammitglieder können Erkranken, dies muss in der Planung bedacht werden. Somit kann auch gewährleistet werden, dass eine Person die Anwendung betreut oder Deadlines eingehalten werden.

[3|4] **DDoS | Hacker:** Mit steigenden Nutzerzahlen, steigt auch die Wahrscheinlichkeit, dass die Anwendung Opfer von Hackerangriffen wird. Daher sollte bereits bei der Planung auf Cybersecurity geachtet werden.

[3|5] **Löschung von Files:** Nutzer könnten unbeabsichtigt ihre Einträge löschen. Hier kann über eine Speicherung der Daten für einen gewissen Zeitraum nach dem löschen nachgedacht werden.


[4|1] **Abbruch eines Spiels:** Sollten Nutzende ein Spiel abbrechen, muss die Anwendung fehlerfrei funktionieren, ebenfalls sollten keine unvollständigen Daten in die Statistik übernommen werden.

[4|3] **User mögen das Produkt nicht:** Es kann passieren, dass das fertige Produkt bei der tatsächlichen Zielgruppe nicht angenommen wird. Daher ist es wichtig möglichst schnell den Grund herauszufinden und bereits im Vorfeld Nutzerstudien durchzuführen.

[4|5] **Ransomware:** Ähnlich wie bei Hackerangriffen, wird hier versucht von außen auf das System zuzugreifen. Daher sollte die Cybersecurity immer beachtet werden.


[5|1] **Falsche Nutzereingabe:** Nutzende können schnell falsche oder ungewollte Eingaben machen, daher sollte bei bestimmten Punkten, kontrolliert werden ob die Eingabe richtig war und gegebenenfalls müssen die Nutzenden ihre Eingaben per Hand überprüfen (Änderung Passwort durch doppelte Eingabe).

[2|2] **Unschönes Design:** Da sich die Anwendung noch im Aufbau befindet, kann es leicht passieren das bestimmte Aspekte, wie das Design vernachlässigt wird. Daher sollte auf ein einheitliches Design bereits in frühen Phasen geachtet werden.

[5|3] **Keine Teilnehenden für die Evaluation:** Da unsere initiale Nutzergruppe sehr wenig Zeit hat könnte es zu Problemen kommen Proband:innen zu finden.

[5|4] **Coding Fehler:** Programmierfehler passieren sehr häufig, daher sollte Code in regelmäßigen Abständen, von anderen Teammitgliedern bewertet/kontrolliert werden (Code Reviews). Dadurch können Fehler schneller beseitigt werden und die Qualität des Codes wird verbessert. 

[1|5] **Deadlines:** Nicht einhalten von Deadlines, kann schnell eintreten. Daher ist es besonders wichtig, bereits in der Planung alles gut zu strukturieren. Ebenso sollte bei möglichen Problemen, früh mit Stakeholdern gesprochen werden. 