# Geschenke 5: Immer schneller!

### @explicitHints true

## {Einführung @showdialog}

**⏩ Ein gutes Spiel wird mit der Zeit schwieriger. ⏩**

Dein Code aus den Teilen 1 bis 4 ist schon da.

Heute merken wir uns die Fallgeschwindigkeit in einer **Variablen** und erhöhen sie alle 10 Sekunden.


## {Schritt 1: Die Variable tempo}

**Eine Variable ist ein Kästchen, in dem sich das Spiel eine Zahl merkt.**

---

- :variables: Öffne ``||variables:Variablen||``, klicke auf **Variable erstellen** und nenne sie **tempo**.

- :variables: Ziehe ``||variables:setze [tempo] auf [0]||`` in den ``||loops(noclick):beim Start||``-Block und trage **50** ein.


#### ~ tutorialhint
```blocks
// @highlight
let tempo = 50
```


## {Schritt 2: Tempo einbauen}

**Jetzt sollen die Geschenke nicht mehr mit der festen 50 fallen, sondern mit dem Tempo aus der Variablen.**

---

- :mouse pointer: Öffne ``||variables:Variablen||`` und ziehe die Variable **tempo** in deinen Block ``||sprites:setze [geschenk] [vy] auf [50]||``.

- :mouse pointer: Die **50** wird dabei durch **tempo** ersetzt.

- :binoculars: Teste dein Spiel! Es sollte sich genau wie vorher anfühlen – denn tempo ist ja 50.


#### ~ tutorialhint
```blocks
let geschenk: Sprite = null
let tempo = 50
game.onUpdateInterval(1000, function () {
    // @highlight
    geschenk.vy = tempo
})
```


## {Schritt 3: Alle 10 Sekunden schneller}

**Und jetzt der Trick: Wir erhöhen das Tempo während des Spiels.**

---

- :circle: Ziehe aus ``||game:Spiel||`` einen **zweiten** <br/>
``||game:wenn Spiel aktualisiert alle [500] ms||``-Block <br/>
in einen freien Bereich und trage **10000** ein (das sind 10 Sekunden).

- :variables: Ziehe ``||variables:ändere [tempo] um [1]||`` hinein und trage **20** ein.

- :binoculars: Teste dein Spiel! Nach ein paar Sekunden fallen die Geschenke deutlich schneller.

~hint Zu schwer? Zu leicht? 💡

---

Du kannst alle Zahlen anpassen:

- **tempo** am Anfang kleiner (**30**) macht den Start leichter
- **ändere tempo um 10** statt 20 lässt das Spiel langsamer schwieriger werden
- **alle 5000 ms** statt 10000 macht es viel hektischer – probier ruhig aus, was dir gefällt!

hint~


#### ~ tutorialhint
```blocks
let tempo = 50
// @highlight
game.onUpdateInterval(10000, function () {
    tempo += 20
})
```


## {Fertig}

**🚀 Teil 5 geschafft! 🚀**

Dein Spiel wird immer schneller – jetzt braucht es richtig schnelle Finger.

**Im letzten Teil kommt die Kohle dazu: für alle, die es wirklich schwer mögen.**

Klicke auf **Fertig** und starte dann **Teil 6**.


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

sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    otherSprite.destroy(effects.confetti, 200)
    info.changeScoreBy(1)
})
```
