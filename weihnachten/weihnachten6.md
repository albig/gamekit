# Geschenke 6: Vorsicht, Kohle!

### @explicitHints true

## {Einführung @showdialog}

**🔥 Wer nicht brav war, bekommt Kohle. 🔥**

Dein Code aus den Teilen 1 bis 5 ist schon da.

Heute fallen auch Kohlestücke vom Himmel – wer die fängt, verliert ein Leben.


## {Schritt 1: Drei Leben}

**Ohne Leben kann man nichts verlieren.**

---

- :id card: Öffne ``||info:Info||`` und ziehe <br/>
``||info:setze Anzahl Leben auf [3]||`` <br/>
in den ``||loops(noclick):beim Start||``-Block.

- :binoculars: Teste dein Spiel! Oben links siehst du jetzt drei Herzen.


#### ~ tutorialhint
```blocks
// @highlight
info.setLife(3)
```


## {Schritt 2: Kohle fällt vom Himmel}

**Die Kohle fällt genauso wie die Geschenke – nur etwas seltener.**

---

- :circle: Ziehe aus ``||game:Spiel||`` einen **dritten** <br/>
``||game:wenn Spiel aktualisiert alle [500] ms||``-Block <br/>
in einen freien Bereich und trage **1500** ein.

- :paper plane: Baue darin **genau dasselbe** wie bei den Geschenken:
    - ``||variables(sprites):setze [kohle] auf Sprite [ ] vom Typ [Enemy]||`` – male ein **Kohlestück** (schwarz-grau), nenne die Variable **kohle** und wähle den Typ **``Enemy``**
    - ``||sprites:setze Position von [kohle] auf x [0] y [0]||`` mit ``||math:wähle zufällige Zahl von [10] bis [150]||`` für x und **5** für y
    - ``||sprites:setze [kohle] [vy] auf [50]||`` – ziehe hier wieder die Variable **tempo** hinein
    - ``||sprites:setze [kohle] [auto destroy] [AN]||``

💡 _Tipp: Du kannst den fertigen Geschenk-Block mit der rechten Maustaste **duplizieren** und dann umbauen. Das spart viel Zieherei!_


#### ~ tutorialhint
```blocks
let kohle: Sprite = null
let tempo = 50
// @highlight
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
```


## {Schritt 3: Kohle tut weh}

**Wer Kohle fängt, verliert ein Leben.**

---

- :paper plane: Ziehe einen **zweiten** <br/>
``||sprites:wenn [sprite] vom Typ [Player] [otherSprite] vom Typ [Enemy] berührt||``-Block <br/>
in einen freien Bereich. Achte darauf, dass rechts **Enemy** steht.

- :paper plane: Ziehe ``||sprites:zerstöre [mySprite]||`` hinein und setze wieder die Variable **otherSprite** ein.

- :id card: Ziehe ``||info:ändere Leben um [-1]||`` hinein und trage **-1** ein.

- :binoculars: Teste dein Spiel! Sind alle drei Leben weg, ist das Spiel vorbei.


#### ~ tutorialhint
```blocks
// @highlight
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

- :game: **Schräger Fall:** Gib den Geschenken auch eine seitliche Geschwindigkeit (``vx``), dann fallen sie schräg.

- :tree: **Schneeflocken:** Lass im Hintergrund kleine weiße Sprites herunterrieseln – ganz ohne Punkte, nur als Deko.


```template
let geschenk: Sprite = null
let tempo = 50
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
    geschenk.vy = tempo
    geschenk.setFlag(SpriteFlag.AutoDestroy, true)
})

game.onUpdateInterval(10000, function () {
    tempo += 20
})

sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    otherSprite.destroy(effects.confetti, 200)
    info.changeScoreBy(1)
})
```
