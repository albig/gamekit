# Fange die Geschenke!

### @explicitHints true

## Einführung @showdialog

**🎁 Es schneit Geschenke! 🎁**

Der Weihnachtsmann steht unten am Bildschirmrand. Von oben fallen Geschenke herunter – fange so viele wie möglich!

Später fällt auch Kohle vom Himmel. Die solltest du besser ausweichen.

In 6 Schritten baust du das ganze Spiel. Los geht's!


## {Schritt 1: Der Weihnachtsmann}

**Zuerst brauchen wir einen Spieler, der die Geschenke fängt.**

---

- :paper plane: Öffne ``||sprites:Sprites||`` und ziehe <br/>
``||variables(sprites):setze [mySprite] auf Sprite [ ] vom Typ [Player]||`` <br/>
in den leeren ``||loops(noclick):beim Start||``-Block.

- :mouse pointer: Klicke auf das graue Quadrat und male einen **Weihnachtsmann** (oder einfach einen Sack). Klicke dann auf **Fertig**.

- :mouse pointer: Klicke auf den Namen **mySprite** und benenne die Variable in **weihnachtsmann** um.

---

**Jetzt stellen wir ihn nach unten und lassen ihn laufen.**

- :paper plane: Ziehe ``||sprites:setze Position von [weihnachtsmann] auf x [0] y [0]||`` an das Ende von ``||loops(noclick):beim Start||`` und trage **x = 80** und **y = 108** ein.

- :game: Öffne ``||controller:Controller||`` und ziehe <br/>
``||controller:bewege [weihnachtsmann] mit Knöpfen||`` <br/>
ebenfalls an das Ende.

- :mouse pointer: Klicke im Block auf das **⊕** und setze **vx** auf **100** und **vy** auf **0**.

~hint Warum vy = 0? 💡

---

**vx** ist die Geschwindigkeit nach links und rechts, **vy** die Geschwindigkeit nach oben und unten.

Weil unser Weihnachtsmann nur am Boden hin- und herlaufen soll, setzen wir **vy** auf **0**. So kann er nicht nach oben abheben.

- :paper plane: Ziehe ``||sprites:setze [weihnachtsmann] bleibe auf dem Display [EIN]||`` an das Ende von ``||loops(noclick):beim Start||``. Der Block sorgt dafür, dass er nicht aus dem Bild läuft.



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
weihnachtsmann.setPosition(80, 108)
weihnachtsmann.setStayInScreen(true)
controller.moveSprite(weihnachtsmann, 100, 0)
```


## {Schritt 2: Der Nachthimmel}

**Ein Weihnachtsspiel braucht einen dunklen Nachthimmel.**

---

- :tree: Öffne ``||scene:Szene||`` und ziehe <br/>
``||scene:setze Hintergrundfarbe auf [ ]||`` <br/>
in den ``||loops(noclick):beim Start||``-Block – am besten **ganz nach oben**.

- :mouse pointer: Klicke auf das Farbfeld und wähle ein **dunkles Blau**.

- :binoculars: Teste dein Spiel! Der Weihnachtsmann sollte sich mit den Pfeiltasten nach links und rechts bewegen lassen.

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
scene.setBackgroundColor(8)
```


## {Schritt 3: Geschenke fallen lassen}

**Jetzt soll jede Sekunde ein Geschenk vom Himmel fallen.**

---

- :circle: Öffne ``||game:Spiel||`` und ziehe <br/>
``||game:wenn Spiel aktualisiert alle [500] ms||`` <br/>
in einen **freien Bereich** deines Arbeitsbereichs. Ändere die Zahl in **1000**.

~hint Was bedeutet das? 🤷🏽

---

**1000 ms** sind 1000 Millisekunden – also genau **eine Sekunde**.

Alles, was in diesem Block steht, wird ab jetzt jede Sekunde einmal ausgeführt.

hint~

---

**In diesen Block kommen vier Dinge:**

- :paper plane: ``||variables(sprites):setze [geschenk] auf Sprite [ ] vom Typ [Player]||`` – male ein **Geschenk** und ändere den Typ von ``Player`` zu **``Food``**.

- :paper plane: ``||sprites:setze Position von [geschenk] auf x [0] y [0]||`` <br/>
Für **x** ziehst du aus ``||math:Mathe||`` den Block ``||math:wähle zufällige Zahl von [0] bis [10]||`` hinein und trägst **10** bis **150** ein. Für **y** trägst du **5** ein.

- :paper plane: ``||sprites:setze [geschenk] [vy] auf [50]||`` – damit fällt das Geschenk nach unten.

- :paper plane: ``||sprites:setze [geschenk] [auto destroy] [AN]||`` – damit räumt das Spiel Geschenke auf, die unten aus dem Bild gefallen sind.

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
    geschenk.setPosition(randint(10, 150), 5)
    geschenk.vy = 50
    geschenk.setFlag(SpriteFlag.AutoDestroy, true)
})
```


## {Schritt 4: Geschenke fangen}

**Noch passiert nichts, wenn der Weihnachtsmann ein Geschenk berührt. Das ändern wir jetzt.**

---

- :paper plane: Öffne ``||sprites:Sprites||`` und ziehe <br/>
``||sprites:wenn [sprite] vom Typ [Player] [otherSprite] vom Typ [Food] berührt||`` <br/>
in einen **freien Bereich** deines Arbeitsbereichs.

- :paper plane: Ziehe ``||sprites:zerstöre [mySprite]||`` in den neuen Block. Ziehe die Variable `otherSprite` auf den Block. Dann verschwindet das gefangene Geschenk. Du kannst mit **⊕** auch Effekte auswählen.

- :id card: Öffne ``||info:Info||`` und ziehe <br/>
``||info:ändere Punktestand um [1]||`` <br/>
ebenfalls in den Block.

- :binoculars: Teste dein Spiel! Für jedes gefangene Geschenk gibt es jetzt einen Punkt oben rechts.

💡 _Klicke im Lösch-Block auf das **⊕**, dann kannst du einen Effekt wählen – zum Beispiel **confetti**._


#### ~ tutorialhint
```blocks
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    otherSprite.destroy(effects.confetti, 200)
    info.changeScoreBy(1)
})
```


## {Schritt 5: Immer schneller!}

**Ein gutes Spiel wird mit der Zeit schwieriger.**

Dafür merken wir uns die Fallgeschwindigkeit in einer **Variablen** und erhöhen sie alle 10 Sekunden.

---

- :variables: Öffne ``||variables:Variablen||``, klicke auf **Variable erstellen** und nenne sie **tempo**.

- :variables: Ziehe ``||variables:setze [tempo] auf [0]||`` in den ``||loops(noclick):beim Start||``-Block und trage **50** ein.

- :mouse pointer: Ziehe die Variable **tempo** in deinen Block ``||sprites:setze [geschenk] [vy] auf [50]||`` – sie ersetzt dort die **50**.

---

- :circle: Ziehe aus ``||game:Spiel||`` einen zweiten <br/>
``||game:wenn Spiel aktualisiert alle [500] ms||``-Block <br/>
in einen freien Bereich und trage **10000** ein (das sind 10 Sekunden).

- :variables: Ziehe ``||variables:ändere [tempo] um [1]||`` hinein und trage **20** ein.

- :binoculars: Teste dein Spiel! Nach ein paar Sekunden fallen die Geschenke deutlich schneller.

~hint Zu schwer? Zu leicht? 💡

---

Du kannst alle Zahlen anpassen:

- **tempo** am Anfang kleiner (**30**) macht den Start leichter
- **ändere tempo um 10** statt 20 lässt das Spiel langsamer schwieriger werden
- **alle 1000 ms** statt 10000 wäre viel zu hektisch – probier ruhig aus, was dir gefällt!

hint~


#### ~ tutorialhint
```blocks
let geschenk: Sprite = null
let tempo = 50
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
    // @highlight
    geschenk.vy = tempo
    geschenk.setFlag(SpriteFlag.AutoDestroy, true)
})
// @highlight
game.onUpdateInterval(10000, function () {
    tempo += 20
})
```


## {Schritt 6: Vorsicht, Kohle!}

**🔥 Für Profis: Wer nicht brav war, bekommt Kohle.**

Kohlestücke fallen genauso herunter wie die Geschenke – aber wer sie fängt, verliert ein Leben.

---

- :id card: Ziehe aus ``||info:Info||`` den Block <br/>
``||info:setze Anzahl Leben auf [3]||`` <br/>
in den ``||loops(noclick):beim Start||``-Block.

- :circle: Ziehe einen dritten ``||game:wenn Spiel aktualisiert alle [500] ms||``-Block in einen freien Bereich und trage **1500** ein.

- :paper plane: Baue darin **genau dasselbe** wie bei den Geschenken – nur:
    - male ein **Kohlestück** (schwarz-grau)
    - nenne die Variable **kohle**
    - wähle den Typ **``Enemy``** statt ``Food``

---

- :paper plane: Ziehe einen zweiten <br/>
``||sprites:wenn [sprite] vom Typ [Player] [otherSprite] vom Typ [Enemy] berührt||``-Block <br/>
in einen freien Bereich.

- :paper plane: Ziehe ``||sprites:zerstöre [otherSprite]||`` hinein.

- :id card: Ziehe ``||info:ändere Leben um [-1]||`` hinein und trage **-1** ein.

- :binoculars: Teste dein Spiel! Oben links siehst du jetzt deine Leben. Sind alle drei weg, ist das Spiel vorbei.


#### ~ tutorialhint
```blocks
let kohle: Sprite = null
let tempo = 50
info.setLife(3)
game.onUpdateInterval(1500, function () {
    kohle = sprites.create(img`
. . f f f . . .
. f f f f f . .
f f b b f f f .
f f b f f f f f
f f f f f f f f
. f f f f f f .
. . f f f f . .
. . . f f . . .
`, SpriteKind.Enemy)
    kohle.setPosition(randint(10, 150), 5)
    kohle.vy = tempo
    kohle.setFlag(SpriteFlag.AutoDestroy, true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    otherSprite.destroy(effects.fire, 200)
    info.changeLifeBy(-1)
})
```


## {Fertig}

**🎄 Super gemacht! 🎄**

Du hast ein komplettes Weihnachtsspiel gebaut: mit Spieler, fallenden Geschenken, Punkten, steigender Schwierigkeit und gefährlicher Kohle.

**Wie viele Punkte schaffst du, bevor deine drei Leben weg sind?**

---

**Noch nicht genug? Probier diese Ideen aus:**

- :headphones: **Sound:** Ziehe aus ``||music:Musik||`` einen Ton in den Fang-Block – und einen anderen in den Kohle-Block.

- :id card: **Zeitlimit:** ``||info:starte Countdown [30] (s)||`` im ``||loops(noclick):beim Start||``-Block macht daraus ein Wettrennen gegen die Uhr.

- :paper plane: **Goldenes Geschenk:** Lass ab und zu ein besonderes Geschenk fallen, das **5 Punkte** bringt.

- :game: **Zweiter Fall-Modus:** Gib den Geschenken auch eine seitliche Geschwindigkeit (``vx``), dann fallen sie schräg.

- :tree: **Schneeflocken:** Lass im Hintergrund kleine weiße Sprites herunterrieseln – ganz ohne Punkte, nur als Deko.
