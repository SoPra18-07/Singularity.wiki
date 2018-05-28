Welcome to the Singularity wiki!

## Workflow / Definition of Done
- Issue und genaue Beschreibung des Tasks wird erstellt
- Erstellt einen neuen Branch mit Referenzierung des Issues (mit #\<nr\>)
- Arbeiten auf dem Branch (sichergehen!)
- Committen und pushen auf den branch
- Sollten dinge an der Architektur geändert werden / anders implementiert werden als spezifiziert, [fkarg](https://github.com/fkarg) bescheidsagen, damit die Architektur möglichst das darstellt was wirklich der Fall ist.
- Spezifikation des Issues sowie der Architektur sollten soweit möglich erfüllt sein und nichts weiter kaputt sein.
- Pull-Request (mit nachricht closes #\<nr\>)
- gleichzeitig: auf Whatsapp dem Reviewer bescheidsagen dass er was tun soll
- sollte sich dieser nicht innerhalb von 30min melden, soll jemand anderes Reviewen
- Reviewer meldet sich beim Autor mit resultat
- wenn alles ok:
  * Autor mergt in Master
  * Autor Committet auf SVN
  * Autor löscht branch
- wenn nicht:
  * Fragen beantworten, geforderte Änderungen übernehmen, weitere Reviews erfragen (geht dort weiter)

## Code review
The code will be reviewed according to the assignments in the [[Reviewer Assignments|Reviewer Assignments]] page

#### .git folder
do not add this in the svn!

#### .gitignore
The `.gitignore` file is currently set for Visual Studio, C++, C#, ReSharper, Windows, and macOS.

#### .travis.yml
This is the configuration file for Travis. Do not change!