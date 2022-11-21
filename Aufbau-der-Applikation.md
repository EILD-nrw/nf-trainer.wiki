## Grundlagen

Bei dem Trainer handelt es sich um eine *Single-Page-Application*, welche mit `React` erzeugt wurde.

Als Programmiersprache wurde `TypeScript` verwendet. 

Für das Styling der Applikation wurde `TailwindCSS` und für Code-Quality `ESLint` benutzt.

## Ordnerstruktur

Die Ordnerstruktur wurde grob NextJS nachempfunden. 

Es gibt einen `Components`-Ordner, in welchem alle Komponenten abgelegt wurden. 

Diese Komponenten unterteilen sich in die konkreten Seiten des Trainers (`Pages`-Ordner) visuelle Elemente (`UI`-Ordner), sowie den Router der die einzelnen Routen des Trainers verwaltet.

Wichtig ist außerdem der `\Public\Tasks`-Ordner, da dort alle Aufgaben in einzelnen Dateien abgespeichert sind. Um neue Aufgaben anzulegen gibt es ein vorgefertigtes Template innerhalb des Ordners welches lediglich kopiert werden muss. Sobald eine Aufgabe vorbereitet ist, muss der Name der neuen Aufgabendatei in der Datei `taskSettings.json` im übergeordneten `Public`-Ordner eingetragen werden. Eine nähere Beschreibung der Struktur der Aufgabendatei findet sich in [[Struktur der Aufgaben]].
