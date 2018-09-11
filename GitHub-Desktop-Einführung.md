# GitHub Desktop Einführung
## Herunterladen
Einfach herunterladen, Installieren, Einloggen
## Unseren Code herunterladen
Dann File, Clone Repository, URL, und dann URL: https://github.com/TheWh1teRose/FGB-Robo-AG-Rescue-2019.git
## Neue Branch erstellen
Wenn du eine neue Branch erstellen willst, weil du z.B. mit der Entwicklung eines neuen Features beginst. Klickst du oben auf "Current Branch". Dann auf "New Branch", und dann kannst du ein aussagekräftigen Titel vergeben.
## Änderungen Commiten
Wenn du Änderungen vorgenommen hast und diese Commiten willst, schreibe unten Rechts bei Summary kurz was du geändert hast und wenn du willst bei Description noch etwas ausführlicher was du geändert hast. Klicke dann auf "Commit to ...".
## Push die Änderungen
Bei dem Commit werden die Änderungen nur auf deinen PC gespeichert. Um die Änderungen auch auf GitHub zu bringen klickst du oben den dritten großen Button, "Push to Origin". Du solltets auch ab und zu wenn möglich auf "Fetch origin" (bzw. wenn möglich auf Pull Origin) klicken
## Branchen zusammen führen
Wenn du mit der Entwicklung eines Features fertig bist, musst du es in die Master-Branch packen. Dafür klickst du oben den Tab "Branch", dann auf "create pull request". Dann gelangst du auf die GitHub Webseite. Dort kannst du die Pull Request bearbeiten. Wenn du ordentlich beschrieben hast was du geändert hast kannst du auf "Create pull request" klicken. Danach müsstest du eine Timeline mit deiner Request sehen. Klick dort auf "Merge pull request" und dann auf "confirm merge". Fertig.
## Wie umgehen mit Kolflikten
Es kann vorkommen das eine Pull request nicht funktioniert weil es Konflikte gibt. Z.B. wenn jetzt Tom in seiner Branch den Fahralgoritmus von Eric bearbeitet und z.B. die Geschwindigkeit erhöht. Gleichzeitig ändert Zeno auch die Geschwindigkeit in seiner Branch. Als erstes erstellt Tom eine Pull request und seine Änderungen werden übernommen. Dann will Zeno aber auch seine Änderungen in eine Pull Request packen. GitHub sagt dann schon auf der Homepage das es ein konflikt gibt. Als erstes müsste dann Zeno die Pull request erstellen. Dann siehst du die Pull request in der Timeline. Dort kann man allerdings auf "Resolve Conlict" klicken. Dann kommt man in einen Editor. GitHub zeigt links auch Rot den Konflikt an. Das sieht dann so aus:

![Conflict](https://sites.google.com/site/danielhsjava/_/rsrc/1456983709770/trouble/resolving-conflicts-with-git-and-netbeans/Conflict%20markers.PNG)

Du musst dann entscheiden ob du das über denn "=======" nimmst (also deines) oder das untere (Nicht deins). Danach löschst du "<<<<<< ..." und das ">>>>> ..." und auch die "======".
Danach klickst du auf "Mark as resolved" und dann auf "Commit merge".
FERTIG!!!

