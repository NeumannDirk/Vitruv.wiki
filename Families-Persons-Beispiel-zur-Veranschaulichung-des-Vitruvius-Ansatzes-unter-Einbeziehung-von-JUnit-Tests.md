UNDER CONSTRUCTION / IRRELEVANT


Das Families-Persons-Beispiel besteht aus 2 separaten Metamodellen. Diese sind Abbildung X dargestellt. Sämtliche Mitglieder der verschiedenen Familien sollen im Personenregister vorhanden sein und jeder Person im Personenregister auch einer Familie zugeordnet sein. Um ein Modell zu ändern ohne sich um Konsistenzhaltung sorgen zu müssen, verwenden wir das VSUM. Wie dieses genau aussieht ist für den Nutzer irrelevant und wird daher hier nicht weiter erläutert. Um die Mechanismen der Konsistenzerhaltung jedoch überprüfen zu können wurden Testfälle eingeführt um möglichst jede valide Operation auf einem Modell in eine ebenfalls valide Operation auf dem anderen Modell zu übersetzen.
<br><br>
Schauen wir den einfacheren Fall - das Family-Metamodell zuerst an:
Hier gibt es folgende Operationen:
* Familienregister erstellen
* Familienregister löschen
<br><br>
* Familie erstellen
* Familie umbenennen
* Familie löschen
<br><br>
* Familienmitglied in eine Familie einfügen
* Familienmitglied in einer Familie umbennen
* Familienmitglied aus einer Familie löschen
* Vater in einer Familie ersetzen
* Mutter in einer Familie ersetzen
<br>![](file:///C:/Users/DirkNeumann/Desktop/TestTest.png)
wobei "Familienmitglied" Vater, Mutter, Sohn oder Tochter sein kann und das Ersetzen nur für Elternteile relevant ist, da diese pro Familie nur einmal existieren dürfen.

Diese Fälle sind [hier](https://github.com/NeumannDirk/Vitruv/blob/master/tests/applications/tools.vitruv.applications.demo.familiespersons.tests/src/tools/vitruv/applications/demo/familiespersons/tests/families2Persons/FamiliesPersonsTest.xtend) in Form von JUnit-Xtend-Tests realisiert. Dabei wird für jeden Testfall aufs Neue ein VSUM erstellt und dann von einer Seite gefüllt. Die [Reactions](https://google.com), die zur Konsistenzerhaltung genutzt werden sind [hier](https://google.com) implementiert. Je nachdem welche trigger/reaction ausgelöst, wird die entsprechende routine aufgerufen und das Personen-Modell gefüllt. Was der jeweils einzelne Test/Reaction/Routine macht ist den Kommentaren im Quellcode zu entnehmen


Das Personenmodell ist ein etwas schwierigerer Fall...
