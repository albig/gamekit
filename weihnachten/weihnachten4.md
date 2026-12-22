# Geschenke 4: Geschenke fangen

### @explicitHints true

## {Einführung @showdialog}

**🎄 Weiter geht's! 🎄**

Dein Code aus den Teilen 1 bis 3 ist schon da: Weihnachtsmann, Nachthimmel und fallende Geschenke.

Heute zählen wir Punkte, wenn der Weihnachtsmann ein Geschenk fängt.


## {Schritt 1: Berührung erkennen}

**Noch passiert nichts, wenn der Weihnachtsmann ein Geschenk berührt.**

---

- :paper plane: Öffne ``||sprites:Sprites||`` und ziehe <br/>
``||sprites:wenn [sprite] vom Typ [Player] [otherSprite] vom Typ [Food] berührt||`` <br/>
in einen **freien Bereich** deines Arbeitsbereichs.

- :mouse pointer: Prüfe, dass links **Player** und rechts **Food** steht.


#### ~ tutorialhint
```blocks
// @highlight
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
	
})
```


## {Schritt 2: Das Geschenk verschwindet}

**Ein gefangenes Geschenk soll weg sein.**

---

- :paper plane: Ziehe ``||sprites:zerstöre [mySprite]||`` in den neuen Block.

- :mouse pointer: **Wichtig:** Ziehe die Variable **otherSprite** aus dem Kopf des Blocks in den Zerstören-Block hinein.

- :mouse pointer: Mit dem **⊕** kannst du noch einen Effekt wählen – zum Beispiel **confetti**.

~hint Warum otherSprite und nicht geschenk? ⚠️

---

Das ist die wichtigste Stelle im ganzen Spiel!

Die Variable **geschenk** zeigt immer auf das **zuletzt erzeugte** Geschenk – also auf das, das gerade oben erscheint.

Wenn der Weihnachtsmann unten ein älteres Geschenk fängt und du **geschenk** zerstörst, verschwindet das falsche: oben ist es plötzlich weg, und das gefangene fällt einfach weiter.

**otherSprite** ist dagegen genau das Sprite, das den Weihnachtsmann gerade berührt hat. Du ziehst es aus dem Kopf des Berührungs-Blocks heraus.

hint~


#### ~ tutorialhint
```blocks
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    // @highlight
    otherSprite.destroy(effects.confetti, 200)
})
```


## {Schritt 3: Punkte zählen}

**Für jedes gefangene Geschenk gibt es einen Punkt.**

---

- :id card: Öffne ``||info:Info||`` und ziehe <br/>
``||info:ändere Punktestand um [1]||`` <br/>
ebenfalls in den Berührungs-Block.

- :binoculars: Teste dein Spiel! Oben rechts solltest du deine Punkte sehen.

**Wie viele Geschenke fängst du in einer Minute?**


#### ~ tutorialhint
```blocks
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    otherSprite.destroy(effects.confetti, 200)
    // @highlight
    info.changeScoreBy(1)
})
```


## {Fertig}

**🏆 Teil 4 geschafft! 🏆**

Dein Spiel funktioniert: fangen, Punkte sammeln, freuen.

**Im nächsten Teil wird es mit der Zeit immer schwieriger.**

Klicke auf **Fertig** und starte dann **Teil 5**.


```template
let geschenk: Sprite = null
scene.setBackgroundColor(8)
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

game.onUpdateInterval(1000, function () {
    geschenk = sprites.create(img`
. . . 5 . . 5 . . .
. . 5 5 5 5 5 5 . .
6 6 6 6 5 5 6 6 6 6
6 6 6 6 5 5 6 6 6 6
7 7 7 7 5 5 7 7 7 7
7 7 7 7 5 5 7 7 7 7
7 7 7 7 5 5 7 7 7 7
7 7 7 7 5 5 7 7 7 7
7 7 7 7 5 5 7 7 7 7
7 7 7 7 5 5 7 7 7 7
`, SpriteKind.Food)
    geschenk.setPosition(randint(10, 150), 5)
    geschenk.vy = 50
    geschenk.setFlag(SpriteFlag.AutoDestroy, true)
})
```
