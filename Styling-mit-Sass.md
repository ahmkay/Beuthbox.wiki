Für das Styling des User-Frontends wird der Preprozessor Sass benutzt.

## Setup und Installation
Zur Integration in das React-Projekt wird das _node-sass_ Modul benutzt.  
Das Modul sollte sich bei `npm install` mitinstallieren. Falls das nicht der Fall ist, kann es mit `npm install node-sass` manuell installiert werden.  
Mit diesem Modul werden die Sass-Datein automatisch beim Speichern kompiliert und importiert. Damit die Datein erkannt werden, muss mindestens eine Datei in eine React-Komponente Importiert werden (in diesem Fall in App.js).

## Konventionen
**Dateinamen**  
Dateinamen werden klein und im Kebab Case geschrieben (Bsp: `_video-thumbail.sass`)  

### Styling nach BEM  
In diesem Projekt benutzen wir die Konventionen von _BEM_ (Block Element Modifier) zum Benennen der Klassen und der Strukturierung des CSS. Dabei gehen wir allerdings nicht ausschließlich nach BEM vor, sondern benutzen es lediglich als Teilkonzept.
Die Regeln zur Benennung der Klassen und die die grundlegende Beschreibung des allgemeinen Konzepts sind hier zu finden: [BEM](http://getbem.com/introduction/)  
Eine Anleitung mit mehr spezifischen Beispielen kann [hier](https://css-tricks.com/bem-101/) oder [hier](https://www.smashingmagazine.com/2012/04/a-new-front-end-methodology-bem/) gefunden werden.

## Ordnerstruktur
Es gibt nur eine Main-Datei. Alle anderen Dateien sind Partials und werden in die Main-Datei importiert. Dabei gibt es pro Ordner eine Datei, die alle anderen Partials aus dem selben Ordner importiert. Diese Datei wird wiederum von der Import-Datei aus dem darüber liegenden Ordner importiert. Es gibt keine Datei die Importe und Style-Anweisungen gleichzeitig enthält!  
Die Partials befinden sich immer im selben Ordner, wie die dazugehörige Komponente.

### Beispielvisualisierung
`├── App  `
`│  └── src  `
`|    ├── README.md  `
`│    ├── components  `
`│    │  ├── App.js  `
`│    │  ├── styles.sass // importiert alle Import-Files  `
`│    │  ├── _colors.sass // enthält Variablen für alle benutzen Farben  `
`│    │  ├── _fonts.sass // enthält Variablen für alle benutzen Schriften  `
`│    │  ├── reusables  `
`│    │  │  ├── _reusables.sass // Import-File: importiert alle sass-Files aus diesem Ordner  `
`│    │  │  ├── _button.sass  `
`│    │  │  ├── _navbar.sass  `
`│    │  │  ├── _footer.sass  `
`│    │  │  ├── Button.js  `
`│    │  │  ├── Navbar.js  `
`│    │  │  └── Footer.js  `
