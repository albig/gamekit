# Geschenke 2: Der Nachthimmel

### @explicitHints true

## {Einführung @showdialog}

**🌙 Willkommen zurück! 🌙**

Dein Weihnachtsmann aus Teil 1 liegt schon im Arbeitsbereich.

Heute bekommt er einen dunklen Nachthimmel.

💡 _Du hast letzte Woche deinen eigenen Weihnachtsmann gemalt? Klicke einfach auf das Bild im Block und male ihn neu._


## {Schritt 1: Der Nachthimmel}

**Ein Weihnachtsspiel braucht einen dunklen Nachthimmel.**

---

- :tree: Öffne ``||scene:Szene||`` und ziehe <br/>
``||scene:setze Hintergrundfarbe auf [ ]||`` <br/>
in den ``||loops(noclick):beim Start||``-Block – am besten **ganz nach oben**.

- :mouse pointer: Klicke auf das Farbfeld und wähle ein **dunkles Blau**.

- :binoculars: Teste dein Spiel! Der Weihnachtsmann läuft jetzt vor einem Nachthimmel hin und her.

~hint Ich möchte Sterne und Schnee malen! 🎨

---

Nimm statt der Hintergrundfarbe den Block <br/>
``||scene:setze Hintergrundbild auf [ ]||`` <br/>
und klicke auf das graue Feld. Du bekommst eine große Malfläche für den ganzen Bildschirm.

Male zum Beispiel:

- den Himmel **dunkelblau**
- ein paar **weiße** Punkte als Sterne
- unten einen **weißen** Streifen als Schnee

hint~


#### ~ tutorialhint
```blocks
// @highlight
scene.setBackgroundColor(8)
```


## {Fertig}

**🌟 Teil 2 geschafft! 🌟**

Die Bühne steht: Nachthimmel und Weihnachtsmann.

**Im nächsten Teil fallen endlich Geschenke vom Himmel.**

Klicke auf **Fertig** und starte dann **Teil 3**.


```template
let weihnachtsmann = sprites.create(img`
. . . . . 2 2 2 2 2 2 . . . . .
. . . . 2 2 2 2 2 2 2 2 . . . .
. . . . 1 1 1 1 1 1 1 1 . . . .
. . . . . d d d d d d . . . . .
. . . . . d f d d f d . . . . .
. . . . . d d 4 4 d d . . . . .
. . . . . 1 1 1 1 1 1 . . . . .
. . . . . . 1 1 1 1 . . . . . .
. . . . 2 2 2 2 2 2 2 2 . . . .
. . . 2 2 2 2 2 2 2 2 2 2 . . .
. . . 2 2 2 2 2 2 2 2 2 2 . . .
. . . . f f f 5 5 f f f . . . .
. . . . 2 2 2 2 2 2 2 2 . . . .
. . . . 2 2 2 2 2 2 2 2 . . . .
. . . . f f f . . f f f . . . .
. . . . f f f . . f f f . . . .
`, SpriteKind.Player)
weihnachtsmann.setPosition(80, 108)
weihnachtsmann.setStayInScreen(true)
controller.moveSprite(weihnachtsmann, 100, 0)
```
