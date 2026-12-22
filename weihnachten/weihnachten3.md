# Geschenke 3: Geschenke fallen lassen

### @explicitHints true

## {Einführung @showdialog}

**🎁 Es wird ernst! 🎁**

Dein Weihnachtsmann und der Nachthimmel aus den Teilen 1 und 2 sind schon da.

Jetzt soll jede Sekunde ein Geschenk vom Himmel fallen.


## {Schritt 1: Jede Sekunde etwas tun}

**Wir brauchen einen Takt für das Spiel.**

---

- :circle: Öffne ``||game:Spiel||`` und ziehe <br/>
``||game:wenn Spiel aktualisiert alle [500] ms||`` <br/>
in einen **freien Bereich** deines Arbeitsbereichs.

- :mouse pointer: Ändere die Zahl in **1000**.

~hint Was bedeutet das? 🤷🏽

---

**1000 ms** sind 1000 Millisekunden – also genau **eine Sekunde**.

Alles, was in diesem Block steht, wird ab jetzt jede Sekunde einmal ausgeführt.

hint~


#### ~ tutorialhint
```blocks
// @highlight
game.onUpdateInterval(1000, function () {
	
})
```


## {Schritt 2: Das Geschenk malen}

**Jede Sekunde soll ein neues Geschenk entstehen.**

---

- :paper plane: Öffne ``||sprites:Sprites||`` und ziehe <br/>
``||variables(sprites):setze [mySprite] auf Sprite [ ] vom Typ [Player]||`` <br/>
**in** den Block ``||game(noclick):wenn Spiel aktualisiert alle [1000] ms||``.

- :mouse pointer: Klicke auf das graue Quadrat und male ein **Geschenk**. Klicke dann auf **Fertig**.

- :mouse pointer: Benenne die Variable in **geschenk** um und ändere den Typ von ``Player`` zu **``Food``**.

~hint Warum Food? 💡

---

Jedes Sprite hat eine **Art**. Die Art ist wie ein Etikett: Spieler, Gegner, Essen …

Später sagen wir dem Spiel: „Wenn der **Player** etwas vom Typ **Food** berührt, gibt es einen Punkt."

Deshalb muss das Geschenk die Art **Food** bekommen.

hint~


#### ~ tutorialhint
```blocks
let geschenk: Sprite = null
game.onUpdateInterval(1000, function () {
    // @highlight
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
})
```


## {Schritt 3: Fallen lassen}

**Noch klebt das Geschenk in der Mitte. Jetzt soll es oben starten und herunterfallen.**

---

- :paper plane: Ziehe ``||sprites:setze Position von [geschenk] auf x [0] y [0]||`` unter den Mal-Block – **in** den Block ``||game(noclick):wenn Spiel aktualisiert alle [1000] ms||``.

- :math: Ziehe aus ``||math:Mathe||`` den Block ``||math:wähle zufällige Zahl von [0] bis [10]||`` in das Feld für **x** und trage **10** bis **150** ein. Für **y** trägst du **5** ein.

- :paper plane: Ziehe ``||sprites:setze [geschenk] [vy] auf [50]||`` darunter. Damit fällt das Geschenk nach unten.

- :paper plane: Ziehe ``||sprites:setze [geschenk] [auto destroy] [AN]||`` darunter. Damit räumt das Spiel Geschenke auf, die unten aus dem Bild gefallen sind.

- :binoculars: Teste dein Spiel! Es sollte jede Sekunde ein Geschenk an einer zufälligen Stelle herunterfallen.


#### ~ tutorialhint
```blocks
let geschenk: Sprite = null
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
    // @highlight
    geschenk.setPosition(randint(10, 150), 5)
    // @highlight
    geschenk.vy = 50
    // @highlight
    geschenk.setFlag(SpriteFlag.AutoDestroy, true)
})
```


## {Fertig}

**🎉 Teil 3 geschafft! 🎉**

Es regnet Geschenke! Nur fangen kann der Weihnachtsmann sie noch nicht – sie fallen einfach durch ihn hindurch.

**Das reparieren wir im nächsten Teil.**

Klicke auf **Fertig** und starte dann **Teil 4**.


```template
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
```
