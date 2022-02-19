Um das Projekt manuell zu bauen, muss [npm](https://www.npmjs.com/) verwendet werden. Der vollständige Ablauf hierzu ist:

- Öffnen Sie den Root-Ordner (mit der `package.json`) des Projektes in einem Terminal
- Installieren Sie alle notwendigen Dependencies mit `npm i`
- Erzeugen Sie eine lauffähige Variante des Trainer mit `npm run build`
  - Daraufhin wird ein Ordner namens `build` erzeugt, welcher nicht automatisch auf GitHub hochgeladen wird

Dieser resultierende Ordner kann nun auf einem Server ihrer Wahl hochgeladen werden. 

Eine beispielhafte Installation auf Ilias finden Sie unter [[Ilias und Moodle]]