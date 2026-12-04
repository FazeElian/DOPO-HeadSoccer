# Guion de estudio: el dominio de DOPO Soccer de punta a punta

> Para quien hizo sobre todo la presentación y necesita **entender y explicar** el dominio.
> Todo está verificado contra el código de `src/domain` (constantes, nombres y orden de las llamadas).
> Léelo en orden: cada capítulo usa lo del anterior. Al final de cada uno hay **"lo que debes poder decir"**; si puedes decirlo en voz alta sin mirar, pasa al siguiente.

## Índice
0. [Cómo estudiar con este guion](#c0)
1. [La idea en tres frases](#c1)
2. [El mapa de clases](#c2)
3. [Capítulo 1 · Arrancar un juego: `newGame`](#c3)
4. [Capítulo 2 · Los modos: `GameMode`, `ArcadeMode`](#c4)
5. [Capítulo 3 · Los tipos de partido: `MatchType`](#c5)
6. [Capítulo 4 · El partido: `Match`](#c6)
7. [Capítulo 5 · El jugador: `Player`](#c7)
8. [Capítulo 6 · Quién decide: los controladores](#c8)
9. [Capítulo 7 · Los poderes: `PowerShot` y `Ball`](#c9)
10. [Capítulo 8 · Los efectos: `Effect`](#c10)
11. [Capítulo 9 · La física: `PhysicsEngine`](#c11)
12. [Capítulo 10 · El torneo: `TournamentMode`](#c12)
13. [Capítulo 11 · El progreso: perfiles, monedero y stats](#c13)
14. [Capítulo 12 · La fachada y los errores](#c14)
15. [Capítulo 13 · Guardar y abrir](#c15)
16. [Tres recorridos completos](#c16)
17. [Patrones: dónde está cada uno](#c17)
18. [Estructuras de datos](#c18)
19. [Autoevaluación (30 preguntas)](#c19)

---

<a id="c0"></a>
## 0. Cómo estudiar con este guion

| Tiempo | Qué |
|---|---|
| 1 h | Capítulos 1 a 4 (arranque, modos, tipos, partido) con el código abierto al lado |
| 1 h | Capítulos 5 a 8 (jugador, controladores, poderes, efectos) |
| 45 min | Capítulos 9 a 13 (física, torneo, progreso, fachada, guardar) |
| 30 min | Los tres recorridos completos, **en voz alta** |
| 30 min | Autoevaluación; repasa solo lo que fallaste |

Truco: tú conoces la GUI. Cada vez que leas un método del dominio, pregúntate **"¿qué botón o tecla de la GUI termina llamando esto?"**.

---

<a id="c1"></a>
## 1. La idea en tres frases

1. **`DOPOSoccer` es la única puerta**: la GUI solo habla con ella, y ella valida, crea los objetos y responde.
2. **Un juego es un `GameMode` (cómo se organiza) que tiene un `Match` (el partido en curso), y el `Match` tiene un `MatchType` (cuándo termina).**
3. **Cada frame**, el partido hace actuar a los dos `Player`, actualiza sus efectos, le pide a `PhysicsEngine` que mueva todo con dyn4j y revisa si hubo gol.

Si solo recuerdas esto, ya puedes explicar el 60 % de la presentación.

---

<a id="c2"></a>
## 2. El mapa de clases

```
DOPOSoccer (fachada)
 ├── GameMode (abstract) ─┬─ ArcadeMode
 │                         └─ TournamentMode ◆── BracketMatch ×7
 │        └── Match
 │             ├── Player ×2 (LEFT, RIGHT) ──► PlayerController ─┬─ HumanController
 │             │        │                                         └─ AIController (abstract)
 │             │        │                                              ├─ ClumsyAI
 │             │        │                                              ├─ OffensiveAI
 │             │        │                                              ├─ DefensiveAI
 │             │        │                                              └─ ExpertAI
 │             │        ├──► GameCharacter ──► PowerShot ─┬─ BlueAuraShot
 │             │        │                                  ├─ LightningShot
 │             │        │                                  ├─ TornadoShot
 │             │        │                                  └─ IllusionShot
 │             │        ├──► Stats
 │             │        └──► Effect (+ StunEffect) ─┬─ PushEffect, ElectrocutedEffect,
 │             │                                     └─ UnconsciousEffect, IllusionEffect, StunEffect
 │             ├── Ball (+ FakeBall ×N)        ← las tres heredan de Entity
 │             ├── ScoreBoard, Stadium (Goal ×2)
 │             ├── MatchType (abstract) ─┬─ TimeMatch, GoalsMatch, SurvivalMatch
 │             └── PhysicsEngine ──► dyn4j (World, Body…)
 ├── PlayerProfile ×2 ──► Wallet, Stats, desbloqueos
 ├── catálogos: personajes (GameCharacter), balones (BallSkin)
 └── Settings (volúmenes)
Transversales: DOPOSoccerException, Log, enums (Side, Action, MatchEvent, MatchKind, Modality, ModeType, Resolution, StatType, AIProfile, Team)
```

**Lo que debes poder decir:** "DOPOSoccer tiene un modo; el modo tiene un partido; el partido tiene dos jugadores, un balón, un tipo de partido y un motor de física. Cada jugador tiene un controlador, un personaje con su poder, sus stats y, a veces, un efecto."

---

<a id="c3"></a>
## 3. Capítulo 1 · Arrancar un juego: `newGame`

La GUI llama, por ejemplo:
```java
game.newGame("PVM", "EXPERT", "MEDIUM", "ARCADE", "Colombia", "Argentina", "TIME", 2);
//          modalidad  perfil IA  resolución  modo     izquierda   derecha    tipo   minutos/goles
```

Qué hace `DOPOSoccer.newGame`, en orden:
1. **Valida la modalidad**: `PVP` o `PVM`; si no, `UNKNOWN_MODALITY`.
2. **Valida el modo**: `ARCADE` o `TOURNAMENT`; si no, `UNKNOWN_MODE`.
3. **Torneo de supervivencia prohibido** → `INVALID_TOURNAMENT_TYPE`.
4. **Busca los dos personajes** en el catálogo (`character(...)`); si no existen, `UNKNOWN_CHARACTER`.
5. **Comprueba los desbloqueos**: el de J1 siempre; el de J2 solo si es una persona (PVP y no torneo). La máquina juega con cualquiera. Si no, `CHARACTER_LOCKED`.
6. **Supervivencia solo contra la máquina** → `SURVIVAL_ONLY_PVM`.
7. **Crea el `MatchType`** con `createType(tipo, cantidad)`: `TimeMatch(minutos)`, `GoalsMatch(meta)` o `SurvivalMatch()`.
8. **Crea el modo**:
   - Torneo: `new TournamentMode(...)` con los otros 7 personajes como rivales, IA según el perfil y `new Random()`. La modalidad queda en `PVM`.
   - Arcade: el rival es `createAI(perfil)` si es PVM, o `new HumanController()` si es PVP. Las stats del rival son `new Stats()` (la máquina) o las del perfil de J2.
9. **`newMode.start()`** crea el primer `Match`, y se reinician `paused`, `pointsGiven` y `lastPoints`.

**Lo que debes poder decir:** "newGame valida todo antes de crear nada; si algo está mal, lanza una DOPOSoccerException con un mensaje y no cambia el juego actual. Luego arma el tipo de partido, los controladores y el modo, y lo arranca."

---

<a id="c4"></a>
## 4. Capítulo 2 · Los modos: `GameMode`, `ArcadeMode`

`GameMode` (abstract) guarda lo común: personajes, stats y controladores de los dos lados, el `MatchType`, la resolución, el balón (`BallSkin`), el estadio y el `match` actual.

| Método | Qué hace |
|---|---|
| `start()` *(abstract)* | Crea el primer partido |
| `createMatch(rival[, estadio])` | Hace `type.reset()` y crea `new Match(...)` |
| `update(dt)` | Si hay partido, `match.update(dt)` |
| `nextMatch()` | Por defecto lanza `INVALID_STATE`; los modos que tienen "siguiente" lo redefinen |
| `isOver()` *(abstract)* | ¿Se acabó el modo entero? |
| `isMatchFinished()`, `getMatchWinner()` | Delegan en el `match` |

**`ArcadeMode`**:
- `start()`: `round = 1` y crea el partido contra `rightCharacter`.
- `isOver()`: el partido terminó **y** el tipo no continúa → `!type.continuesAfter(ganador)`.
- `nextMatch()`: solo si el partido terminó y el modo no; `round++` y crea otro partido contra el mismo rival. **Solo pasa en supervivencia.**

**Template Method:** `GameMode` fija el esqueleto (`update`, `createMatch`) y cada modo define `start`, `isOver` y (si aplica) `nextMatch`.

**Lo que debes poder decir:** "El modo organiza los partidos. Arcade es un partido, o una serie si es supervivencia; el torneo es una llave. Los dos heredan de GameMode y solo cambian cómo empiezan, cuándo terminan y qué pasa entre partidos."

---

<a id="c5"></a>
## 5. Capítulo 3 · Los tipos de partido: `MatchType`

`MatchType` (abstract) responde **cuándo termina un partido y quién gana**. Es una **Strategy** del `Match`.

| Método | Por defecto | Lo redefinen |
|---|---|---|
| `isMatchOver(match)` | abstract | los tres |
| `getWinner(match)` | abstract | los tres |
| `onGoal(scorer, match)` | nada | `SurvivalMatch` |
| `getTimeLeft(match)` | `-1` | `TimeMatch` |
| `isSuddenDeath()` | `false` | `TimeMatch` |
| `reset()` | nada | `TimeMatch`, `SurvivalMatch` |
| `getBalls(side)` | `INVALID_STATE` | `SurvivalMatch` |
| `getTarget()` | `-1` | `GoalsMatch` |
| `continuesAfter(winner)` | `false` | `SurvivalMatch` |

**`TimeMatch(minutos)`**
- Guarda `seconds = minutos × 60` (minutos ≤ 0 → `INVALID_MINUTES`).
- `isMatchOver`: si no pasó el tiempo, no. Si pasó y van **empatados**, activa `suddenDeath = true` y **sigue**. Si no, termina.
- Por eso la muerte súbita funciona sola: el siguiente gol rompe el empate y la próxima pregunta devuelve `true`.

**`GoalsMatch(meta)`**
- Meta ≤ 0 → `INVALID_GOAL_TARGET`.
- Termina cuando alguien llega a la meta; gana ese.

**`SurvivalMatch()`**
- Cada lado empieza con `INITIAL_BALLS = 3`.
- `onGoal`: el que **recibe** el gol pierde un balón.
- Termina cuando alguien llega a 0.
- `continuesAfter(winner)`: la serie sigue **si ganó LEFT** (J1).
- `reset()` solo repone los balones de **la derecha** (la máquina). Así **J1 conserva sus balones** de un partido a otro, que es la regla de la serie.

**Lo que debes poder decir:** "El partido no sabe cuándo termina: se lo pregunta a su MatchType. Tiempo, goles y supervivencia son tres estrategias. La muerte súbita sale de que TimeMatch no termina si hay empate, y la serie de supervivencia sale de continuesAfter y de que reset solo recarga a la máquina."

---

<a id="c6"></a>
## 6. Capítulo 4 · El partido: `Match`

**Lo que tiene:** `leftPlayer`, `rightPlayer`, `ball` (radio 22), `fakeBalls` (`ArrayList<FakeBall>`), `stadium`, `scoreBoard`, `physics` (`PhysicsEngine`), `type` (`MatchType`), `elapsed` (segundos jugados) y `ended` (terminado a mano).

**El constructor** crea el `Stadium` según la resolución y el estadio, el balón, los dos `Player` (LEFT y RIGHT), el marcador y el motor de física, y llama `placeForKickOff()`.

### `update(dt)`: el corazón del juego (dt en segundos, ≈ 0,016)
```
1. if (isFinished()) return;
2. elapsed += dt;
3. leftPlayer.act(this);  rightPlayer.act(this);        ← deciden y actúan (teclas o IA)
4. leftPlayer.update(dt); rightPlayer.update(dt);       ← barra de poder, patada, efectos
5. balones falsos: update y se borran los expirados (recorrido de atrás hacia adelante)
6. si el balón lleva poder pero va a menos de 200 px/s → clearCharge()  (el tiro "se apagó")
7. physics.step(this, dt);                               ← dyn4j mueve todo y reporta choques
8. checkGoals();
```

### `checkGoals()`
Para cada portería: si el balón está dentro (`stadium.isInGoal`), entonces:
- `scoreBoard.addGoal(scorer)`
- `addEvent("GOAL")`, para el sonido
- `getPlayer(defensor).onGoalAgainst()`: +25 % de barra al que recibió
- `type.onGoal(scorer, this)`: en supervivencia, quita un balón
- `fakeBalls.clear()` y `placeForKickOff()`: saque

### `placeForKickOff()`
Jugadores al 22 % y al 78 % del ancho, sobre el suelo y quietos; balón en el centro arriba (15 % del alto) con `ball.reset` (que también le quita el poder); sin balones falsos.

### Terminar y ganar
- `isFinished()` = `ended || type.isMatchOver(this)`.
- `getWinner()` = `null` si se terminó a mano o aún no termina; si no, `type.getWinner(this)`.
- `end()` pone `ended = true` (lo usa `endGame`).

### Eventos para el sonido
`addEvent("KICK" | "POST" | "GOAL")` los guarda en una lista `transient`; `pollEvents()` devuelve una copia y la vacía. La GUI los pide cada frame.

**Lo que debes poder decir:** "Match.update hace, en orden: actuar, actualizar jugadores y balones falsos, apagar el tiro si va lento, física y goles. Match no decide cuándo termina; se lo pregunta a su MatchType."

---

<a id="c7"></a>
## 7. Capítulo 5 · El jugador: `Player`

**Constantes que conviene saber:**

| Constante | Valor | Qué es |
|---|---|---|
| `WIDTH × HEIGHT` | 105 × 90 px | Tamaño |
| `BASE_SPEED` | 250 px/s | Velocidad base |
| `BASE_JUMP` | 450 px/s | Impulso del salto |
| `KICK_SPEED` | 650 px/s | Fuerza de la patada normal |
| `KICK_DAMAGE` | 10 | Daño de una patada al rival |
| `POWER_RATE` | 10 s | Tiempo en llenar la barra |
| `GOAL_AGAINST_BONUS` | 0,25 | Barra extra al recibir gol |
| `KICK_WINDOW` | 0,25 s | Duración de la pierna estirada |

**Estado:** `side`, `character`, `stats`, `controller`, `life` / `maxLife`, `powerCharge` (0..1), `aura`, `onGround`, `kickTimer`, `effect` (el del poder recibido) y `stun` (el aturdido).

### `act(match)`: qué hace este frame
```
si !canAct() → nada                       (aturdido, empujado o inconsciente)
actions = controller.nextActions(this, match)   ← Strategy: teclas o IA
izquierda / derecha / quieto
JUMP  → jump()
POWER → activatePower()
KICK  → kick(match)
```

### `update(dt)`: el paso del tiempo
- La barra sube: `powerCharge += dt / 10` (tope 1).
- `kickTimer` baja.
- `effect.update(dt)`: si expira, `effect = null`.
- `stun.update(dt)`: si expira, `stun = null` y **vida completa**.

### Moverse, saltar y patear
- **Correr:** `vx = ±runSpeed()` con `runSpeed = 250 × stats.speed × effect.getSpeedFactor()`.
- **Saltar:** solo si está en el suelo **y** el efecto lo permite (`canJump`): `vy = −450 × stats.jump`.
- **`kick(match)`:**
  1. Si ya está pateando (`kickTimer > 0`), no hace nada.
  2. `kickTimer = 0,25`, que es lo que la GUI ve como `isKicking()` para el sprite `-kick`.
  3. Si alcanza el balón: evento `KICK`. **Con aura** → `match.onBallTouch(this)` (dispara el poder). **Sin aura** → impulso normal (650 hacia adelante y algo hacia arriba).
  4. Si alcanza al rival: le hace `10 × multiplicador de patada` de daño.

### Poder, daño y efectos
- `activatePower()`: si no tiene aura y la barra está llena → barra a 0 y `aura = true`.
- `takeDamage(n)`: si ya está aturdido, no recibe más. Si la vida llega a 0 → `stun = new StunEffect()`.
- `applyEffect(e)`: `effect = e` (reemplaza al anterior) y `e.onApply(this)` (empujones inmediatos).
- `canAct()` = sin aturdido **y** (sin efecto **o** el efecto lo permite).
- `getStates()`: lista con el nombre del efecto y el del aturdido (en ese orden), construida al momento.
- `press` / `release` los delega en el controlador (solo el humano los usa).

**Lo que debes poder decir:** "El jugador no sabe quién lo maneja: le pide las acciones a su controlador. Cada frame actúa según esas acciones y, en update, carga la barra y descuenta los efectos. Si tiene un efecto, le pregunta si puede actuar, saltar y a qué velocidad correr."

---

<a id="c8"></a>
## 8. Capítulo 6 · Quién decide: los controladores

`PlayerController` (interface, **Strategy**):
```java
Set<String> nextActions(Player self, Match match);
default void press(String action) { }     // solo una persona reacciona al teclado
default void release(String action) { }
```

**`HumanController`**: un `HashSet<String> pressed`. `press` añade la acción y `release` la quita; `nextActions` devuelve **una copia**. La GUI llama `game.press("LEFT","JUMP")` → `Player.press` → `HumanController.press`.

**`AIController`** (abstract, **Template Method** por dentro):
```
nextActions(self, match):            ← la plantilla, fija
   cooldown -= tiempo transcurrido
   si cooldown <= 0:
       lastActions = decide(self, match)    ← el paso que cambia
       cooldown = getReactionTime()         (0,2 s; la experta 0,1 s)
   return copia de lastActions
decide(...)                          ← abstract
```
Ayudas que comparten: `moveTo`, `isBallNear`, `isBallInOwnHalf`, `guard` (volver a la portería) y `playBall`, que es como juega toda IA: se pone detrás del balón, patea si lo tiene cerca, **activa el poder si su barra está llena** y salta si el balón va por arriba.

| Perfil | `decide` |
|---|---|
| `ClumsyAI` | Solo el 40 % de las veces juega el balón (`FOCUS = 0.4`); el resto hace una acción al azar |
| `OffensiveAI` | Siempre `playBall`: va por el balón |
| `DefensiveAI` | Sale solo si el balón está en su mitad; si no, cuida su portería |
| `ExpertAI` | Reacciona el doble de rápido (0,1 s). Ataca si el balón está en su mitad o si está más cerca que el rival; si no, defiende. Patea en cuanto está frente a la portería rival |

**Lo que debes poder decir:** "Humano y máquina implementan la misma interfaz, por eso Player es el mismo. La IA usa Template Method: el ritmo de reacción es fijo y cada perfil solo escribe decide."

---

<a id="c9"></a>
## 9. Capítulo 7 · Los poderes: `PowerShot` y `Ball`

`PowerShot` (interface, **Strategy**):
```java
String getName();
int getBaseDamage();
Effect createEffect();                       // Factory Method
void launch(Match match, Player shooter);    // cómo sale el balón
boolean ignoresGravity();
default void hitBall(Match match, Player opponent) { }
```

| Poder | Daño | Velocidad | Gravedad | Efecto que crea | Extra |
|---|---|---|---|---|---|
| `BlueAuraShot` "Aura Azul" | 40 | 1400 recto | no | `PushEffect` | |
| `LightningShot` "Rayo" | 60 | 1100 recto | no | `ElectrocutedEffect` | |
| `TornadoShot` "Tornado" | 40 | 900, rebote 350 | sí | `UnconsciousEffect` | |
| `IllusionShot` "Ilusión" | 30 | 850, sube 350 | sí | `IllusionEffect` | `spawnFakeBalls(7, 2.5 s)` |

`GameCharacter` = país + `PowerShot` + precio (0 = gratis). Personajes: Corea del Sur y España (800) con Aura Azul; Camerún y Argentina con Rayo; Nigeria y Japón (1200) con Tornado; Estados Unidos y Colombia con Ilusión.

**`Ball`**: guarda `charge` (el `PowerShot` que lleva) y `shooter` (quién lo lanzó).
- `launchPowerShot(shot, shooter, vx, vy)`: guarda ambos y fija la velocidad.
- `getGravityScale()`: **0** si lleva un poder que ignora la gravedad; si no, **0,7**.
- `clearCharge()` y `reset(x, y)`: quitan el poder.

### `Match.onBallTouch(p)`: el momento clave
```
si p tiene aura:                         → DISPARA su poder
    p.useAura(); ball.clearCharge(); p.launchPowerShot(this)   (→ character → shot.launch)
    return
si el balón lleva poder y p NO es quien lo lanzó:   → RECIBE el poder
    daño = base del poder × multiplicador de PATADA del que disparó
    p.takeDamage(daño)
    p.applyEffect(shot.createEffect())
    shot.hitBall(this, p)
    ball.clearCharge()
```
Se llama desde dos sitios: `PhysicsEngine.onContact` (el balón choca con un jugador) y `Player.kick` (patear con aura).

**Lo que debes poder decir:** "Con el aura, tocar el balón lo carga con el PowerShot del personaje. Si ese balón toca al rival, recibe daño según la patada del que disparó y el efecto que fabrica el poder. Match no sabe qué efecto es: se lo pide a createEffect."

---

<a id="c10"></a>
## 10. Capítulo 8 · Los efectos: `Effect`

`Effect` (abstract, **Template Method**): guarda `remaining` (segundos que le quedan).

| Método | Por defecto |
|---|---|
| `update(dt)` | `remaining -= dt` |
| `isExpired()` | `remaining <= 0` |
| `onApply(p)` | nada |
| `canAct()` | `true` |
| `canJump()` | `true` |
| `getSpeedFactor()` | `1` |
| `getName()` | abstract |

| Efecto | Nombre | Dura | Qué redefine |
|---|---|---|---|
| `PushEffect` | Empuje | 1,5 s | `onApply`: lo lanza hacia su portería (900) y arriba (250) · `canAct` false |
| `ElectrocutedEffect` | Electrocutado | 3 s | `canJump` false · `getSpeedFactor` 0,5 |
| `UnconsciousEffect` | Inconsciente | 3 s | `onApply`: lo lanza hacia arriba (750) · no actúa ni salta |
| `IllusionEffect` | Confusión | 2,5 s | nada (el engaño son los balones falsos) |
| `StunEffect` | Aturdido | 3 s | no actúa ni salta · **viene de quedar sin vida, no de un poder** |

**Lo que debes poder decir:** "Cada efecto solo redefine lo que cambia. El jugador nunca pregunta qué efecto tiene: pregunta si puede actuar, saltar y a qué velocidad. El aturdido va en otro campo, así que puede convivir con otro efecto, y al terminar devuelve la vida."

---

<a id="c11"></a>
## 11. Capítulo 9 · La física: `PhysicsEngine`

**Idea:** la única clase que conoce dyn4j. Traduce el dominio a la librería y de vuelta.

**Unidades:** dominio en **píxeles y por la esquina**; dyn4j en **metros y por el centro**. `PIXELS_PER_METER = 100`. Gravedad `9,8 m/s²` hacia abajo.
- Ida: `centro = (x + ancho/2) / 100`. Velocidad: `vx / 100`.
- Vuelta: `x = centro × 100 − ancho/2`.

**Lo que guarda (todo `transient`):** `world`, `bodies` (`Entity → Body`), `players` (`Body → Player`), `borders`, `crossbars`, `contacts` (`LinkedHashSet<List<Body>>`), `ballBody`.

### `step(match, dt)`
```
1. si world == null → createWorld()       (primera vez, o después de abrir una partida)
2. syncToBodies(match)    dominio → dyn4j: crea los cuerpos que faltan con e.addTo(this),
                          borra los que ya no están (balones falsos expirados), copia posición,
                          velocidad y escala de gravedad
3. contacts.clear(); world.step(1, dt)    dyn4j simula; el listener anota cada contacto
4. syncFromBodies()       dyn4j → dominio: posición y velocidad; onGround de cada jugador
5. por cada contacto → onContact(a, b, match)
```

- **`createWorld()`**: `new World`, gravedad, suelo, paredes, techo, los dos **travesaños** (`addCrossbar`, triángulos para que el balón ruede hacia la cancha), las **áreas de portería** (`addGoalArea`: los jugadores no entran a la portería) y el `ContactListener` (**Observer**) que anota los pares en `contacts`.
- **Cuerpos:**
  - `addPlayer`: cabeza (círculo de radio 33) + pies (cápsula 45×20), sin fricción ni rebote y **sin girar** (`FIXED_ANGULAR_VELOCITY`).
  - `circle()` (balón real y falsos): densidad 0,5, fricción 0,3, rebote 0,7, `bullet` (detección continua para que no atraviese paredes) y amortiguación 0,05.
- **Filtros de colisión (bits):** `STATIC = 1`, `PLAYER = 2`, `BALL = 4`, `FAKE = 8`, `GOAL_AREA = 16`.
  - Balón real: choca con `STATIC | PLAYER`.
  - Balón falso: solo con `STATIC`, así que **atraviesa a los jugadores**.
  - Jugador: choca con `STATIC | PLAYER | BALL | GOAL_AREA`.
- **`onContact(a, b, match)`**: si uno de los dos es el balón real:
  - el otro es un jugador → `match.onBallTouch(p)`;
  - es un borde → `match.onBallHitsBorder()` (apaga el tiro); si es travesaño, además evento `POST`.
- **Polimorfismo:** cada entidad sabe crearse: `Player.addTo` → `addPlayer`, `Ball.addTo` → `addBall`, `FakeBall.addTo` → `addFakeBall`.

**Lo que debes poder decir:** "PhysicsEngine copia el dominio a dyn4j, deja que la librería simule y copia el resultado de vuelta, dividiendo y multiplicando por 100. Los choques los avisa dyn4j con un listener y se procesan después del paso. Con bits de colisión logramos que los balones falsos atraviesen a los jugadores."

---

<a id="c12"></a>
## 12. Capítulo 10 · El torneo: `TournamentMode`

- Hereda de `GameMode`. En el constructor, el rival va en `null` (cambia cada ronda) y el estadio en `"default"` (cada partido sortea el suyo).
- `others` = los 7 rivales. `bracket` = `ArrayList<BracketMatch>` (**composición**). `round` = 1..3. `Random` **inyectado**.

**`start()`**: baraja `others` con `Collections.shuffle(others, random)`; cuartos: jugador vs `others[0]` y tres cruces IA vs IA; crea tu `Match` en un estadio al azar.

**`BracketMatch`** (no hereda de `Match`: es un **registro**): ronda, equipo izquierdo y derecho, goles y si se jugó.
- `simulate(random)`: goles al azar de 0 a 3 por lado; si empatan, `nextBoolean()` decide quién suma uno. Nunca hay empate.

**`nextMatch()`**:
1. Si tu partido no terminó → `INVALID_STATE`. Si el torneo ya acabó → `GAME_OVER`.
2. Guarda tu resultado en tu `BracketMatch`.
3. Simula los cruces de la ronda que no se jugaron.
4. Junta los ganadores de esta ronda (`matchesOf(round)`), sube la ronda y los empareja de dos en dos (con el jugador siempre a la izquierda).
5. Crea tu siguiente `Match` en un estadio al azar.

**Estado calculado** (no se guardan banderas):
- `isOver()` = tu partido terminó **y** (perdiste **o** era la final).
- `isChampion()` = ganaste la final.
- `getPrize()` = 500 si eres campeón; si no, 0.

**Lo que debes poder decir:** "Solo tu partido tiene física; los demás se simulan sin empates. nextMatch guarda, simula, junta ganadores y arma la ronda siguiente. El Random llega por constructor para probarlo con semilla 42."

---

<a id="c13"></a>
## 13. Capítulo 11 · El progreso: perfiles, monedero y stats

**`PlayerProfile`** (uno por jugador; `DOPOSoccer.profiles` es un arreglo de 2): nombre, `Wallet`, `Stats`, `HashSet` de balones y personajes desbloqueados, y balón elegido.
- `unlockCharacter` / `unlockBall`: si ya lo tiene → `ALREADY_OWNED`; cobra con `wallet.spend(precio)` y lo añade.
- `selectBall`: bloqueado → `BALL_LOCKED`.
- `upgrade(stat)`: cobra `getUpgradeCost` y sube la stat.

**`Wallet`**: `add` (nunca negativo) y `spend` (si no alcanza → `NOT_ENOUGH_POINTS`).

**`Stats`**: velocidad, salto, patada y vida, de **1 a 10** (`MAX_STAT` → `STAT_AT_MAX`).
- Multiplicador: `1 + 0,10 × (nivel − 1)`, es decir +10 % por nivel.
- Vida máxima: `100 × multiplicador de vida`.
- Costo de mejora: `500 × 2^(nivel − 1)` (500, 1000, 2000…).

**Puntos (`givePoints`, una vez por partido):** ganador **100**, perdedor **25**. Contra la máquina, solo J1 recibe (la máquina no tiene monedero). En el torneo, además, el premio (500 si eres campeón). Terminar a mano (`endGame`) no da puntos.

**Lo que debes poder decir:** "Cada jugador tiene un perfil con monedero, stats y desbloqueos. Comprar cobra del monedero y falla con un mensaje si no alcanza. Cada nivel de stat da +10 %."

---

<a id="c14"></a>
## 14. Capítulo 12 · La fachada y los errores

**`DOPOSoccer`** guarda: catálogos (`LinkedHashMap` de personajes y de balones), el balón elegido, la modalidad, el `mode`, `tournament`, `paused`, `pointsGiven`, `lastPoints`, el estadio, y `profiles` y `settings` como `transient`.

| Método | Qué hace |
|---|---|
| `update(dt)` | Si hay modo y no está en pausa: `mode.update(dt)`; si el partido terminó, `givePoints()` una sola vez |
| `press` / `release` | `player(side).press(action)` |
| `pause` / `resume` | Cambian `paused` |
| `endGame()` | Si ya terminó → `GAME_OVER`; si no, `match.end()` y sin puntos |
| `nextMatch()` | Delega en el modo |
| getters | Todo lo que la GUI dibuja: vida, barra, aura, estados, posiciones, marcador, tiempo… |

Ayudantes internos: `match()` lanza `GAME_NOT_STARTED` si no hay partido; `player(side)` e `index(side)` lanzan `UNKNOWN_SIDE`.

**`DOPOSoccerException`**: 28 mensajes en español listos para el usuario. Los errores de archivo guardan la **causa** (`new DOPOSoccerException(MENSAJE, e)`), y la GUI los registra con `Log.record(e)` en `DOPOSoccer.log`.

**Lo que debes poder decir:** "La fachada es la única puerta. Valida, delega y convierte cualquier error en una excepción con mensaje; la GUI solo muestra ex.getMessage()."

---

<a id="c15"></a>
## 15. Capítulo 13 · Guardar y abrir

| Qué | Archivo | Cómo |
|---|---|---|
| Progreso (los 2 perfiles) | `DOPOSoccer.progress` | `saveProgress` / `loadProgress`, automático; errores `SAVE_FAILED` / `LOAD_FAILED` |
| Partida en curso | `*.ds` | `saveGame(file)`: `writeObject(this)`, el `DOPOSoccer` **entero**. Si el modo ya terminó → `GAME_OVER`; si falla → `GAME_SAVE_FAILED` |
| Abrir partida | `*.ds` | `static openGame(file)`: lee un **objeto nuevo**, recrea `settings` y los perfiles, carga el progreso **actual** y la deja **en pausa**. Si falla → `GAME_OPEN_FAILED` |

- `transient`: `profiles`, `settings`, la lista de eventos de `Match` y todo lo de dyn4j en `PhysicsEngine`. Al abrir, el mundo físico se rearma en el primer `step` (`world == null`).
- Por qué los perfiles no van en el `.ds`: así abrir una partida vieja **nunca quita** puntos ni compras.

**Lo que debes poder decir:** "Usamos serialización. El progreso va aparte y se guarda solo; una partida es el objeto DOPOSoccer completo. Lo que no se puede o no se debe guardar es transient y se reconstruye al abrir."

---

<a id="c16"></a>
## 16. Tres recorridos completos (apréndelos en voz alta)

### A. El jugador salta
```
Tecla W (GUI, KeyEventDispatcher → toAction) → game.press("LEFT", "JUMP")
→ DOPOSoccer.press → Player.press → HumanController.press: pressed.add("JUMP")
… siguiente frame: Timer → game.update(dt) → mode.update → Match.update
→ leftPlayer.act(match) → controller.nextActions → {"JUMP"} → jump()
   (solo si onGround y el efecto permite saltar) → vy = −450 × stats.jump
→ physics.step: syncToBodies copia vy/100 a dyn4j → world.step aplica la gravedad → syncFromBodies
→ GUI: repaint → MatchView.drawPlayer lee getPlayerY
```

### B. Un Rayo electrocuta al rival
```
Q → press("LEFT","POWER") → Player.act → activatePower(): barra llena → aura = true, barra 0
S → kick(): alcanza el balón y tiene aura → match.onBallTouch(this)
   → useAura, clearCharge, launchPowerShot → GameCharacter → LightningShot.launch
   → ball.launchPowerShot(rayo, "LEFT", ±1100, 0)   (gravedad 0: va recto)
physics.step → el balón choca con el rival → onContact → match.onBallTouch(rival)
   → no tiene aura, el balón lleva poder y no es suyo
   → takeDamage(60 × patada del que disparó) → applyEffect(new ElectrocutedEffect())
   → clearCharge
Siguientes frames: rival.update → effect.update(dt)… 3 s → expira
Mientras tanto: canJump false, velocidad × 0,5; GUI: getStates = ["Electrocutado"] → sprite "-electrocuted"
```

### C. Un gol en supervivencia
```
Match.update → physics.step → checkGoals: el balón está en la portería RIGHT
→ scoreBoard.addGoal("LEFT"), evento GOAL, rival.onGoalAgainst (+25 % barra)
→ SurvivalMatch.onGoal("LEFT"): rightBalls − 1
→ placeForKickOff
Si rightBalls llega a 0: isMatchOver → true, ganador LEFT
→ DOPOSoccer.update: givePoints (100 a J1)
→ continuesAfter("LEFT") = true → ArcadeMode.isOver = false → la GUI llama nextMatch
→ round++, createMatch → type.reset(): la máquina vuelve a 3 balones; J1 conserva los suyos
```

---

<a id="c17"></a>
## 17. Patrones: dónde está cada uno

| Patrón | Dónde | Por qué |
|---|---|---|
| **Fachada** | `DOPOSoccer` | La GUI no conoce las clases internas |
| **Strategy** | `PlayerController` (humano / 4 IAs) · `PowerShot` (4 tiros) · `MatchType` (3 tipos) | Comportamientos intercambiables sin `if` |
| **Template Method** | `GameMode` (`start`, `isOver`) · `AIController` (`nextActions` → `decide`) · `Effect` (valores por defecto) | Esqueleto fijo; cada hija cambia un paso |
| **Factory Method** | `PowerShot.createEffect()` | `Match` no conoce los efectos concretos |
| **Composición** | `TournamentMode ◆ BracketMatch` · `Match` → jugadores, balón, motor | Las partes pertenecen al todo |
| **Observer** | `ContactListener` en `PhysicsEngine` (y los listeners de Swing en la GUI) | Avisar en vez de preguntar |
| **Polimorfismo / doble despacho** | `Entity.addTo(engine)` | Cada entidad crea su propio cuerpo físico |
| **Estado calculado** | `isFinished`, `isOver`, `isChampion`, `getStates` | Nada que pueda quedar desactualizado |
| **Inyección de dependencias** | `Random` en `TournamentMode` | Pruebas reproducibles |

---

<a id="c18"></a>
## 18. Estructuras de datos

| Estructura | Dónde | Por qué |
|---|---|---|
| `LinkedHashMap<String, GameCharacter>` / `<String, BallSkin>` | `DOPOSoccer.characters`, `DOPOSoccer.balls` | Buscar por nombre en O(1) y conservar el orden para la tienda |
| `HashSet<String>` | `HumanController.pressed`, `PlayerProfile.unlockedCharacters / unlockedBalls`, `AIController.lastActions` | Sin duplicados; "¿está?" en O(1) |
| `ArrayList<BracketMatch>` | `TournamentMode.bracket` | 7 cruces en orden; se filtran por ronda |
| `ArrayList<FakeBall>` | `Match.fakeBalls` | Se recorre al revés para borrar sin saltarse elementos |
| `HashMap<Entity, Body>` / `HashMap<Body, Player>` | `PhysicsEngine.bodies / players` | Ir del dominio a dyn4j y de vuelta |
| `HashSet<Body>` | `PhysicsEngine.borders / crossbars` | "¿Es un borde / travesaño?" en O(1) |
| `LinkedHashSet<List<Body>>` | `PhysicsEngine.contacts` | Cada choque una sola vez y en orden |
| `List<String>` (`transient`) | `Match.events` | Cola de eventos que la GUI vacía |
| `List.of(...)` inmutable | `GameMode.STADIUMS` | Lista fija de estadios |
| `PlayerProfile[2]`, `int[2]` | `DOPOSoccer.profiles`, `lastPoints` | Tamaño fijo: siempre J1 y J2 |

---

<a id="c19"></a>
## 19. Autoevaluación (30 preguntas)

Tapa las respuestas, contesta en voz alta y luego compara.

<details><summary><b>1.</b> ¿Qué tres cosas hace la fachada?</summary>Valida, crea y responde; y convierte los errores en DOPOSoccerException con mensaje.</details>
<details><summary><b>2.</b> ¿En qué orden hace sus pasos <code>Match.update</code>?</summary>Revisar si terminó, sumar el tiempo, act de los dos, update de los dos, balones falsos, apagar el tiro si va lento, physics.step y checkGoals.</details>
<details><summary><b>3.</b> ¿Cómo sabe el partido que terminó?</summary>Le pregunta a su MatchType (isMatchOver), o porque se terminó a mano (ended).</details>
<details><summary><b>4.</b> ¿Cómo funciona la muerte súbita?</summary>TimeMatch, al acabar el tiempo con empate, activa suddenDeath y devuelve false; el siguiente gol rompe el empate y entonces termina.</details>
<details><summary><b>5.</b> ¿Por qué J1 conserva sus balones en la serie de supervivencia?</summary>SurvivalMatch.reset solo repone los balones de la derecha (la máquina).</details>
<details><summary><b>6.</b> ¿Cuándo sigue la serie de supervivencia?</summary>Cuando ganó LEFT: continuesAfter devuelve true y ArcadeMode.isOver es false.</details>
<details><summary><b>7.</b> ¿Qué hace <code>Player.act</code> si el jugador está electrocutado?</summary>Actúa normal (canAct es true), pero no puede saltar y corre a la mitad.</details>
<details><summary><b>8.</b> ¿Y si está empujado o inconsciente?</summary>canAct es false, así que act no hace nada.</details>
<details><summary><b>9.</b> ¿Cuánto tarda en llenarse la barra y qué la acelera?</summary>10 s; recibir un gol suma 25 %.</details>
<details><summary><b>10.</b> ¿Qué pasa al pulsar la tecla de poder con la barra llena?</summary>activatePower: barra a 0 y aura = true. El poder sale al tocar el balón.</details>
<details><summary><b>11.</b> ¿De qué depende el daño de un poder?</summary>Del daño base del poder por el multiplicador de PATADA del que disparó.</details>
<details><summary><b>12.</b> ¿Desde dónde se llama <code>onBallTouch</code>?</summary>Desde PhysicsEngine.onContact (choque con un jugador) y desde Player.kick (patear con aura).</details>
<details><summary><b>13.</b> ¿Por qué el Rayo va recto?</summary>ignoresGravity es true, así que Ball.getGravityScale devuelve 0 mientras lo lleva.</details>
<details><summary><b>14.</b> ¿Cuándo deja el balón de ser tiro de poder?</summary>Al ir a menos de 200 px/s, al tocar un borde, al impactar al rival o en el saque.</details>
<details><summary><b>15.</b> ¿Qué es Factory Method aquí?</summary>PowerShot.createEffect: cada poder fabrica su efecto y Match no conoce los efectos concretos.</details>
<details><summary><b>16.</b> ¿En qué se diferencia el aturdido de los otros efectos?</summary>Viene de quedar sin vida, va en otro campo (stun), no recibe más daño mientras dura y al terminar devuelve la vida completa.</details>
<details><summary><b>17.</b> ¿Qué hace la IA entre decisión y decisión?</summary>Repite lastActions hasta que pasa su tiempo de reacción (0,2 s; la experta 0,1 s).</details>
<details><summary><b>18.</b> ¿Dónde está Template Method en la IA?</summary>nextActions es fijo (el ritmo); decide es abstract y cada perfil lo implementa.</details>
<details><summary><b>19.</b> ¿Por qué se divide entre 100 en la física?</summary>dyn4j trabaja en metros; PIXELS_PER_METER = 100. Además se pasa de la esquina al centro.</details>
<details><summary><b>20.</b> ¿Cómo atraviesan los balones falsos a los jugadores?</summary>Su máscara de colisión solo incluye STATIC.</details>
<details><summary><b>21.</b> ¿Por qué los contactos se procesan después del <code>world.step</code>?</summary>El listener solo los anota; procesarlos después evita cambiar velocidades en medio de la simulación.</details>
<details><summary><b>22.</b> ¿Por qué <code>BracketMatch</code> no hereda de <code>Match</code>?</summary>No es un partido con física: es un registro de un cruce. Heredar lo obligaría a tener métodos sin sentido.</details>
<details><summary><b>23.</b> ¿Cómo se evitan los empates en los partidos simulados?</summary>Si empatan, nextBoolean decide quién suma un gol.</details>
<details><summary><b>24.</b> ¿Cuándo <code>isOver</code> es true en el torneo?</summary>Cuando tu partido terminó y perdiste, o cuando era la final.</details>
<details><summary><b>25.</b> ¿Cómo prueban el torneo si usa azar?</summary>El Random se inyecta por constructor; en las pruebas usan semilla 42.</details>
<details><summary><b>26.</b> ¿Cuánto cuesta subir una stat del nivel 3 al 4?</summary>500 × 2² = 2000 puntos.</details>
<details><summary><b>27.</b> ¿Quién recibe puntos en un partido contra la máquina?</summary>Solo J1: 100 si gana, 25 si pierde; nada si se termina a mano.</details>
<details><summary><b>28.</b> ¿Qué no se guarda en un <code>.ds</code> y por qué?</summary>Perfiles, ajustes, eventos y objetos de dyn4j (transient): unos no son serializables y otros deben venir del progreso actual.</details>
<details><summary><b>29.</b> Si cambiaran dyn4j por otra librería, ¿qué tocarían?</summary>Solo PhysicsEngine, que es la única que la importa.</details>
<details><summary><b>30.</b> ¿Qué hay que hacer para añadir una IA nueva?</summary>Una clase que extienda AIController e implemente decide, un valor en AIProfile y un caso en createAI. Player y Match no cambian.</details>

---

> **Frase de cierre para la sustentación:** "Cada problema del juego tiene una pieza con un solo trabajo: la fachada separa la GUI, las estrategias cambian el comportamiento sin `if`, las plantillas fijan el esqueleto, y la física está encerrada en una sola clase."
