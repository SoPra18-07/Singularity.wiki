Welcome to the Singularity wiki!

## Workflow
- Issue und genaue Beschreibung des Tasks wird erstellt
- Erstellt einen neuen Branch mit Referenzierung des Issues (mit #\<nr\>)
- Arbeiten auf dem Branch (sichergehen!)
- Committen und pushen auf den branch
- Spezifikation des Issues sowie der Architektur sollten soweit möglich erfüllt sein und nichts weiter kaputt sein.
- Pull-Request (mit nachricht closes #\<nr\>)
- gleichzeitig: auf Whatsapp dem Reviewer bescheidsagen dass er was tun soll
- sollte sich dieser nicht innerhalb von 30min melden, soll jemand anderes Reviewen
- Reviewer meldet sich beim Autor mit resultat
- wenn alles ok:
- Autor Committet auf SVN // davor darf niemand anderes etwas auf SVN machen, andernfalls ist der Autor dafür verantwortlich, dass die SVN-history korrekt seine arbeit beinhaltet
- Autor löscht branch

## Definition of Done
- Die Beschreibung des Issue's auf GitHub ist erfüllt.
- Die Architektur ist erfüllt soweit möglich
- Code wurde Reviewt und für gut befunden
- Merge in den Master branch durch reviewer (Travis muss es bauen können)
- Für das Item relevante Dateien sind committed auf GitHub und im SVN.
- Der Tutor hat die Erfüllung bestätigt.

## Code review
The code will be reviewed according to the assignments in the [[Reviewer Assignments|Reviewer Assignments]] page

#### .git folder
do not add this in the svn!

#### .gitignore
The `.gitignore` file is currently set for Visual Studio, C++, C#, ReSharper, Windows, and macOS.

#### .travis.yml
This is the configuration file for Travis. Do not change!