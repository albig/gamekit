# Geschenke 1: Der Weihnachtsmann

### @explicitHints true

## {Einführung @showdialog}

**🎁 Es schneit Geschenke! 🎁**

Der Weihnachtsmann steht unten am Bildschirmrand. Von oben fallen Geschenke herunter – fange so viele wie möglich!

In diesem ersten Teil baust du den Weihnachtsmann.


## {Schritt 1: Den Weihnachtsmann malen}

**Zuerst brauchen wir einen Spieler, der die Geschenke fängt.**

---

- :paper plane: Öffne ``||sprites:Sprites||`` und ziehe <br/>
``||variables(sprites):setze [mySprite] auf Sprite [ ] vom Typ [Player]||`` <br/>
in den leeren ``||loops(noclick):beim Start||``-Block.

- :mouse pointer: Klicke auf das graue Quadrat und male einen **Weihnachtsmann** (oder einfach einen Sack). Klicke dann auf **Fertig**.

- :mouse pointer: Klicke auf den Namen **mySprite** und benenne die Variable in **weihnachtsmann** um.


#### ~ tutorialhint
```blocks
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
```


## {Schritt 2: Nach unten stellen}

**Der Weihnachtsmann gehört an den unteren Bildschirmrand.**

---

- :paper plane: Ziehe ``||sprites:setze Position von [weihnachtsmann] auf x [0] y [0]||`` an das Ende von ``||loops(noclick):beim Start||``.

- :mouse pointer: Trage **x = 80** und **y = 108** ein.

~hint Was bedeuten x und y? 💡

---

Der Bildschirm ist **160** Punkte breit und **120** Punkte hoch.

- **x** zählt von links nach rechts: **80** ist genau die Mitte.
- **y** zählt von oben nach unten: **108** ist ganz unten.

hint~


#### ~ tutorialhint
```blocks
let weihnachtsmann: Sprite = null
// @highlight
weihnachtsmann.setPosition(80, 108)
```


## {Schritt 3: Laufen lernen}

**Jetzt soll sich der Weihnachtsmann bewegen – aber nur nach links und rechts.**

---

- :game: Öffne ``||controller:Controller||`` und ziehe <br/>
``||controller:bewege [weihnachtsmann] mit Knöpfen||`` <br/>
an das Ende von ``||loops(noclick):beim Start||``.

- :mouse pointer: Klicke im Block auf das **⊕** und setze **vx** auf **100** und **vy** auf **0**.

- :paper plane: Ziehe ``||sprites:setze [weihnachtsmann] bleibe auf dem Display [EIN]||`` an das Ende von ``||loops(noclick):beim Start||``. Der Block sorgt dafür, dass er nicht aus dem Bild läuft.

- :binoculars: Teste dein Spiel! Der Weihnachtsmann sollte sich mit den Pfeiltasten nach links und rechts bewegen lassen.

~hint Warum vy = 0? 💡

---

**vx** ist die Geschwindigkeit nach links und rechts, **vy** die Geschwindigkeit nach oben und unten.

Weil unser Weihnachtsmann nur am Boden hin- und herlaufen soll, setzen wir **vy** auf **0**. So kann er nicht nach oben abheben.

hint~


#### ~ tutorialhint
```blocks
let weihnachtsmann: Sprite = null
// @highlight
weihnachtsmann.setStayInScreen(true)
// @highlight
controller.moveSprite(weihnachtsmann, 100, 0)
```


## {Fertig}

**🎅 Teil 1 geschafft! 🎅**

Dein Weihnachtsmann kann hin- und herlaufen.

**Im nächsten Teil malst du den Nachthimmel.**

Klicke auf **Fertig** und starte dann **Teil 2**.


```template
//
```
