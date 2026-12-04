# Guion de la sustentación · DOPO Soccer

Unos 15 minutos para 22 diapositivas. Las que más pesan (patrones, física y torneo) tienen más tiempo.

**Cómo leerlo:**

- El texto entre comillas es lo que dices. Apréndete la idea, no las palabras exactas.
- **Señala** indica a qué parte de la diapositiva apuntas mientras hablas.
- **Si preguntan** trae la respuesta corta a la pregunta más probable.

**Regla de oro:** en cada diapositiva cuenta **qué problema había, cómo lo resolvimos y qué ganamos**. Siempre en ese orden.

---

## 1 · Portada · DOPO Soccer (≈20 s)

"Buenos días. Somos Elian Ibarra y Oscar Poveda y vamos a presentar DOPO Soccer, un juego de fútbol 2D de cabezones hecho en Java: ocho selecciones, poderes especiales, un torneo y una máquina que juega contra ti."

"Más que mostrar el juego, queremos contar cómo lo diseñamos: la arquitectura, qué patrones usamos y qué problema resolvió cada uno."

---

## 2 · Cómo pensamos el juego (≈50 s)

"Antes de escribir código hicimos cinco cosas."

**Señala el punto 1:**
"Primero leímos la guía y sacamos los sustantivos: jugador, balón, partido, poder, efecto. Esas fueron nuestras primeras clases."

**Señala el punto 2:**
"Después separamos lo que cambia de lo que no. Hay varios modos, varios tipos de partido, varios poderes, varias IA y varios efectos. Pero el partido y el jugador son siempre los mismos."

**Señala el punto 3, en amarillo:**
"Todo lo que cambia lo pusimos detrás de una abstracción, una interfaz o una clase abstracta. De ahí salieron Strategy y Template Method, que vamos a ver en detalle."

**Señala el punto 4 y la captura de Figma:**
"En paralelo diseñamos las pantallas en Figma, para tener claro el flujo de menús, selección, partido y torneo antes de tocar Swing."

**Señala el punto 5:**
"Y decidimos no programar la física a mano: los choques y rebotes los resuelve una librería, dyn4j, y nosotros nos encargamos de las reglas del juego."

**Si preguntan** *"¿por qué Figma primero?"*: "Para no rehacer vistas en Swing. Con el flujo claro sabíamos qué pantallas y qué datos necesitaba cada una."

---

## 3 · Tres capas, una sola puerta (≈45 s)

"La arquitectura tiene tres capas, más la física aislada."

**Señala las cajas de izquierda a derecha:**
"La **presentación** es Swing: la ventana, las vistas, el game loop y el teclado. La **fachada**, DOPOSoccer, es la única puerta de entrada. El **dominio** tiene todas las reglas: modos, partido, jugadores, poderes, efectos e IA. Y la **física** está en PhysicsEngine, que envuelve la librería dyn4j."

**Señala las flechas:**
"Las flechas son las únicas dependencias permitidas, y eso nos deja tres reglas:"

**Señala las tres frases de abajo:**
"La GUI solo habla con DOPOSoccer. El dominio no conoce Swing: no importa nada de la vista. Y solo una clase conoce dyn4j, así que cambiar de librería toca un solo archivo."

"Lo que ganamos es que el dominio se puede probar con JUnit sin abrir ninguna ventana."

---

## 4 · Siete patrones, siete problemas (≈30 s)

"Este es el mapa de los patrones que usamos: Fachada, Strategy, Template Method, Factory Method, Composición, Observer y MVC."

"No los pusimos por ponerlos. Cada uno resuelve un problema concreto del juego, y en cada tarjeta está dónde se usa y para qué."

"Vamos a empezar por los dos más importantes, Strategy y Template Method. De cada uno vemos primero el problema y después el diagrama y el código."

**No te detengas en cada tarjeta.** Esta diapositiva es el índice de lo que viene.

---

## 5 · Strategy: el problema (≈50 s)

**Arranca con el problema:**
"En el juego hay cosas que no son siempre iguales. Al jugador lo puede mover una persona con el teclado o la máquina, que tiene cuatro estilos de IA. Además, cada personaje dispara un poder distinto y el partido puede terminar por tiempo, por goles o por supervivencia."

**Señala la tarjeta "Sin Strategy":**
"Sin el patrón, Player tendría que preguntar en cada frame: '¿quién me controla?'. Si es humano hace una cosa, si es la ofensiva otra, si es la defensiva otra. Y cada vez que agregamos una IA hay que abrir Player y meter otro `if`, con el riesgo de romper lo que ya funcionaba."

**Señala la tarjeta "Con Strategy":**
"Con Strategy, cada forma de decidir es su propia clase y todas implementan la misma interfaz, PlayerController. Player solo guarda una y le dice `nextActions(this, match)`: 'dime qué hago'. No sabe si le responde una persona o la máquina."

**Señala la franja de abajo:**
"Eso es Strategy: cada comportamiento que puede variar va en su propia clase, detrás de una interfaz común, para cambiarlo sin tocar a quien lo usa. Lo usamos tres veces: PlayerController decide quién mueve, PowerShot cómo dispara cada personaje y MatchType cuándo termina el partido."

---

## 6 · Strategy: diagrama y código (≈50 s)

**Señala el diagrama de Astah, de arriba hacia abajo:**
"En el diagrama, Player tiene un PlayerController. Es una relación de composición: Player *tiene* un controlador, no *es* un controlador. PlayerController es una interfaz y la implementan dos clases: HumanController, que lee las teclas, y AIController, de la que salen las cuatro IA: Clumsy, Offensive, Defensive y Expert."

**Señala el código:**
"En el código se ve lo importante: Player solo hace `actions = controller.nextActions(this, match)`. Recibe un conjunto de acciones, como moverse, saltar o patear, y las ejecuta en `act()`."

**Cierre de esta parte:**
"¿Quién decide qué controlador recibe cada jugador? La fachada, DOPOSoccer. Cuando empieza la partida crea un HumanController o una IA según lo que eligió el usuario y se lo pasa a Player. Por eso una IA nueva es solo una clase nueva: Player no cambia ni una línea."

### El diagrama de abajo: PowerShot (≈35 s)

**Conecta con lo anterior:**
"El mismo esquema se repite con los poderes. Aquí abajo está PowerShot."

**Señala la caja de arriba, `<<interface>> PowerShot`:**
"PowerShot es una interfaz: es el contrato que cumple todo poder. Cada poder tiene que saber decir su nombre (`getName`), cuánto daño hace (`getBaseDamage`), cómo sale disparado el balón (`launch`), si el balón ignora la gravedad (`ignoresGravity`) y qué efecto le deja al rival (`createEffect`)."

**Señala las flechas de la izquierda, `powerShot 1` y `charge 0..1`:**
"Dos clases la usan. Cada personaje tiene exactamente **un** PowerShot: es su poder. Y el balón tiene una **carga** que puede estar vacía o tener un PowerShot. Por eso dice 0..1: está llena solo mientras va un tiro de poder."

**Señala las cuatro clases de abajo:**
"Las cuatro implementaciones son los cuatro poderes, cada uno con sus números:"
- "**Aura Azul**: 40 de daño y sale a 1400. Va recta y sin gravedad."
- "**Rayo**: es el que más pega, 60, y sale a 1100. También va recto y sin gravedad."
- "**Tornado**: 40 de daño, a 900, y sale con un rebote hacia el piso."
- "**Ilusión**: hace menos daño, 30, a 850. Sale en arco hacia arriba y suelta 7 balones falsos que duran 2,5 segundos."

**El punto clave, que es por qué esto es Strategy:**
"Todos tienen los mismos métodos, pero cada uno hace `launch` a su manera. El código que dispara no pregunta '¿eres el Rayo o el Tornado?': llama `powerShot.launch(match, shooter)` y cada poder sabe cómo salir."

**Puente a Factory:**
"Y fíjense en `createEffect()`: cada poder además fabrica su propio efecto. Eso es Factory Method, que vamos a ver más adelante."

**Si preguntan** *"¿y MatchType?"*: "Es la misma idea para el tipo de partido. TimeMatch, GoalsMatch y SurvivalMatch implementan cuándo termina el partido. Match solo pregunta '¿ya terminó?', sin saber cuál de los tres es."

**Ojo:** la diapositiva dice "cómo dispara cada **equipo**". Al hablar di "cada **personaje**", porque el poder es del GameCharacter.

---

## 7 · Template Method: el problema (≈50 s)

**Conecta con la anterior:**
"Ahora, dentro de las IA aparece otro problema."

**El problema:**
"Las cuatro IA no deciden en cada frame, porque serían perfectas e imposibles de ganar. Esperan su tiempo de reacción y mientras tanto repiten lo último que decidieron. Ese ritmo es igual para las cuatro. Lo único que cambia es *qué* deciden: la ofensiva va por el balón, la defensiva cuida su portería."

**Señala "Sin Template Method":**
"Sin el patrón, cada IA copiaría este mismo bloque: si el cooldown llegó a cero, decido y reinicio el tiempo. Es el mismo código cuatro veces, y si hay un error hay que arreglarlo en las cuatro clases."

**Señala "Con Template Method":**
"Con Template Method, la clase padre, AIController, escribe esos pasos fijos una sola vez y deja abierto el único paso que cambia: `decide()`. Cada IA hereda el ritmo y solo escribe su decisión."

**Señala la franja:**
"Eso es Template Method: la clase padre fija el orden de los pasos y las hijas solo rellenan el que cambia. También lo usamos en Effect, que trae comportamiento por defecto que cada efecto redefine, y en GameMode."

---

## 8 · Template Method: diagrama y código (≈60 s)

**Señala el código, línea por línea:**
"Este es el método plantilla, `nextActions` de AIController. Primero descuenta el tiempo que pasó. Si el cooldown llegó a cero, llama a `decide()`, guarda el resultado en `lastActions` y reinicia el cooldown con su tiempo de reacción. Al final devuelve `lastActions`. Si no le tocaba decidir, devuelve la decisión anterior."

**Señala `abstract decide(…)`:**
"`decide` es abstracto: es el hueco que llena cada hija. OffensiveAI, por ejemplo, solo escribe `decide` y adentro va por el balón. No sabe nada del cooldown porque lo heredó."

**Señala el diagrama:**
"En el diagrama se ve AIController arriba como clase abstracta y las cuatro IA abajo, cada una con su `decide`. La Expert además reacciona más rápido: 0,1 segundos en vez de 0,2."

**La frase importante (dila despacio):**
"Aquí se juntan los dos patrones. Hacia afuera, AIController es una **estrategia** de PlayerController: Player no sabe que es una IA. Por dentro es una **plantilla**: fija el ritmo y deja abierta la decisión."

**Si preguntan** *"¿cuál es la diferencia entre los dos?"*: "Strategy cambia el comportamiento completo por **composición**: Player *tiene* un controlador y se lo puedo cambiar por otro. Template Method cambia **un solo paso** por **herencia**: la IA *extiende* AIController y solo rellena `decide`. El primero responde '¿quién decide?' y el segundo '¿qué decide?'."

---

## 9 · Fachada: una sola puerta al dominio (≈45 s)

**El problema:**
"La GUI necesita usar el juego: empezar partidas, mover jugadores, comprar personajes. Pero si conociera Player, Match y todas las clases internas, cualquier cambio en el dominio la rompería."

**Señala el 86:**
"Por eso existe DOPOSoccer, la fachada. Tiene 86 métodos públicos y es lo único que la GUI conoce. Ninguna otra clase del dominio aparece en la presentación."

**Señala las cuatro tarjetas:**
"La fachada hace cuatro cosas. **Valida**: `newGame` rechaza combinaciones inválidas, como un torneo de supervivencia o un personaje bloqueado. **Crea**: arma el modo, el tipo de partido y el controlador de cada jugador. **Traduce**: la GUI le habla con textos y números y por dentro hay objetos. Esos textos (`"LEFT"`, `"TIME"`, `"SURVIVAL"`, `"KICK"`…) están centralizados en **enums** del dominio: `Side`, `MatchKind`, `Action`, `AIProfile`, `Team`, `ModeType`, `Modality` y `StatType`. Cada constante guarda su texto, y la fachada compara lo que le llega, por ejemplo con `MatchKind.SURVIVAL.getName().equals(matchType)`, para decidir qué objeto crear. Así un texto se cambia en un solo lugar y no queda escrito a mano por todo el código. **Protege**: todo error sale como una DOPOSoccerException con un mensaje listo para mostrar."

**Señala la frase de abajo:**
"Lo que ganamos es que el dominio puede cambiar por dentro sin tocar la interfaz gráfica."

**Si preguntan** *"¿86 métodos no es mucho?"*: "Es mucho, pero es el precio de que la GUI no conozca nada más. Si creciera más, la partiríamos en fachadas por tema: tienda, partido, perfiles."

---

## 10 · Factory Method y Composición (≈55 s)

**Lado izquierdo, Factory Method. El problema:**
"Cuando un balón con poder golpea al rival hay que ponerle un efecto, y cada poder pone uno distinto."

**Señala la pastilla amarilla:**
"En vez de que Match tenga un `if` por cada poder, Match llama `shot.createEffect()`, y cada poder fabrica su propio efecto."

**Señala las flechas de los cuatro poderes:**
"El Aura Azul fabrica un empuje, el Rayo un electrocutado, el Tornado un inconsciente y la Ilusión un efecto de ilusión. Match no conoce ningún efecto concreto, así que un poder nuevo no lo toca."

**Lado derecho, Composición. El problema:**
"El torneo necesita una llave de 7 cruces que vive y muere con él."

**Señala TournamentMode y el rombo:**
"El rombo es composición: el torneo es dueño de sus cruces. Si el torneo desaparece, su llave también. Son 4 cuartos, 2 semifinales y 1 final."

**Señala las dos pastillas de abajo:**
"La composición no está solo en el torneo. Se repite en otras dos partes del juego."

- **`GameCharacter → PowerShot`:** "Cada personaje es dueño de su poder. Cuando la fachada crea los personajes, a cada uno le pasa un poder nuevo: Corea del Sur nace con un `new BlueAuraShot()`, Camerún con un `new LightningShot()`, y así con todos. Ese poder es un campo `final` del personaje: se le asigna al nacer y nunca cambia. El poder no existe por fuera de su personaje."
- **`Match → Player ×2, Ball`:** "Y el partido es dueño de lo que pasa en la cancha. En su propio constructor, Match crea el balón con `new Ball(...)` y los dos jugadores con `new Player(...)`. Nadie se los presta: los fabrica él. Cuando el partido termina, esos jugadores y ese balón desaparecen con él, y el siguiente partido crea los suyos."

**Señala la frase final:**
"Por eso BracketMatch no hereda de Match. Un Match es dueño de jugadores, balón y física. Un BracketMatch solo **registra** un cruce: qué dos personajes juegan, cuántos goles hizo cada uno y si ya se jugó. Si heredara de Match, cada cruce simulado cargaría una física que nunca usa."

**La idea que tienes que dejar clara:**
- **Composición** es que el todo crea a sus partes y las partes mueren con él. El torneo crea sus cruces, el partido crea su balón y sus jugadores, y el personaje nace con su poder.
- **No es herencia:** BracketMatch *registra* un partido, no *es* un partido.

**Si preguntan** *"¿cuál es la diferencia entre composición y agregación?"*: "En la agregación la parte puede vivir sola y compartirse. Por ejemplo, el GameCharacter que usa un Player existe en el catálogo de la fachada antes y después del partido, y el jugador solo lo referencia. En la composición la parte nace y muere con su dueño, como el Ball y los Player de un Match."

---

## 11 · Observer: avisar en vez de preguntar (≈45 s)

**La idea:**
"Observer es que un objeto avisa a sus suscriptores cuando pasa algo, en vez de que ellos pregunten todo el tiempo."

**Señala la caja Física:**
"En la física, PhysicsEngine se suscribe a dyn4j con `addContactListener`. Cada vez que empieza un choque, dyn4j nos llama y nosotros lo anotamos. Después se procesa con `onBallTouch`."

**Señala la caja Presentación:**
"En la GUI es lo mismo: los botones, los sliders y el teclado son los sujetos, y DOPOSoccerGUI es el observador que reacciona y llama al dominio."

**Señala la decisión de abajo:**
"Y aquí tomamos una decisión distinta: para los sonidos **no** usamos Observer. El partido guarda los eventos y la GUI los pide con `pollEvents()`. Lo hicimos así porque una lista de observadores no se puede guardar fácil cuando serializamos la partida en un archivo."

---

## 12 · ¿Por qué una librería de física? (≈60 s)

**La idea en una frase:**
"Java2D sabe **dibujar** formas, pero no sabe **mover** cosas que chocan."

**Introducción:**
"En un head soccer la física es el juego: el balón rebota, cae, choca con cabezas y travesaños, y los poderes salen a más de mil píxeles por segundo. La alternativa era usar las formas que trae Java, como Ellipse2D o Rectangle2D. Esta tabla compara lo que necesitábamos con lo que da cada opción."

**Señala cada fila al decirla:**

- **Choques entre formas:** "Con Java2D, `intersects()` solo responde sí o no: 'se tocan'. No dice dónde ni hacia qué lado rebotar. dyn4j nos da el punto y la dirección del choque y calcula el rebote."
- **Gravedad, rebote y fricción:** "En Java2D no existen; habría que programar la caída y el rebote frame por frame. En dyn4j son propiedades de cada cuerpo: nosotros solo pusimos gravedad 9,8 y rebote 0,7 para el balón."
- **Tiros muy rápidos:** "Java2D solo mira la posición en cada frame. A 1400 píxeles por segundo el balón avanza unos 22 píxeles por frame: si la pared es más delgada que ese salto, pasa al otro lado sin tocarla. dyn4j tiene **modo bullet**, que revisa todo el trayecto entre un frame y otro."
- **Quién choca con quién:** "Con Java2D sería un `if` por cada pareja. dyn4j usa **filtros por bits**: STATIC 1, PLAYER 2, BALL 4, FAKE 8. Los balones falsos de la Ilusión solo chocan con STATIC; por eso atraviesan a los jugadores."
- **Saber cuándo hubo un toque:** "Con Java2D habría que comparar todo contra todo en cada frame. dyn4j nos avisa con el **ContactListener**, que es el Observer de la diapositiva anterior."

**Señala la franja de abajo:**
"dyn4j es Java puro y viene en un solo jar. Para que esa dependencia no se riegue por el código, la encerramos en PhysicsEngine: es la única clase que la importa."

**Ejemplo para aterrizarlo:**
"Cuando el Aura Azul pega en el travesaño a 1400 píxeles por segundo, nosotros no calculamos nada: dyn4j detecta el choque, lo hace rebotar y nos avisa. Nosotros solo decidimos qué significa ese choque para el juego: se acaba el tiro de poder."

**Si preguntan:**
- *"¿No era más fácil hacerlo a mano?"* "Para un rectángulo que cae, sí. Pero con cabeza circular, pies en cápsula, travesaños, balones falsos y tiros rápidos terminaríamos escribiendo un motor de física, y ese no era el objetivo."
- *"¿Qué hace Java2D en el proyecto entonces?"* "Dibujar. MatchView pinta con Graphics2D. Java2D dibuja y dyn4j mueve."

---

## 13 · PhysicsEngine y dyn4j: un frame (≈60 s)

"Así funciona la física en cada frame. Son cinco pasos y la idea es: dominio, dyn4j y dominio otra vez."

**Señala el paso 1:**
"`createWorld` se ejecuta solo la primera vez. Crea el World de dyn4j con su gravedad, arma la cancha fija (suelo, paredes, techo, travesaños y áreas de portería) y se suscribe a los choques."

**Señala el paso 2:**
"`syncToBodies` pasa del dominio a dyn4j. Crea los cuerpos que faltan, borra los que ya no están, como los balones falsos que expiraron, y copia posición y velocidad dividiendo entre 100, porque dyn4j trabaja en metros."

**Señala el paso 3, en amarillo:**
"`world.step` es donde trabaja la librería: calcula gravedad, choques y rebotes. Mientras tanto, el listener anota cada contacto."

**Señala el paso 4:**
"`syncFromBodies` hace el camino de vuelta: copia posición y velocidad multiplicando por 100 y marca si el jugador está pisando el suelo."

**Señala el paso 5:**
"`onContact` recorre los choques anotados. Si el balón tocó a un jugador, avisa a Match con `onBallTouch`. Si tocó un borde, termina el tiro de poder."

**Señala las dos franjas de abajo:**
"El jugador es una cabeza circular más unos pies en forma de cápsula que no giran. El balón es un círculo con rebote 0,7 y modo bullet."

---

## 14 · Un poder, de la tecla al rival (≈50 s)

"Este fue uno de los problemas más grandes, y aquí se juntan Strategy, Template Method y Factory Method. Lo contamos en cuatro pasos."

**Señala el paso 1:**
"**Aura.** La barra de poder se llena con el tiempo. Cuando está llena y pulsas la tecla de poder, `activatePower()` enciende el aura."

**Señala el paso 2:**
"**Disparo.** Con el aura encendida, al tocar el balón sale el PowerShot del personaje: cada personaje tiene el suyo, y eso es Strategy."

**Señala el paso 3:**
"**Impacto.** Si ese balón toca al rival, `onBallTouch` le quita vida, el daño base por el multiplicador de patada del que disparó, y le aplica el efecto que fabrica el poder: Factory Method."

**Señala el paso 4:**
"**Duración.** Cada frame, `effect.update(dt)` descuenta tiempo. Cuando expira, el jugador vuelve a la normalidad. Lo que el efecto permite o no lo define Effect con métodos por defecto: Template Method."

**Señala el sprite de Argentina electrocutado:**
"El dominio solo cambia el estado: aura, poder del balón y efecto. La GUI lo lee y elige el sprite, como este electrocutado."

---

## 15 · dyn4j, encerrado en una clase (≈50 s)

**Señala "Conversión de unidades":**
"Hay dos mundos distintos. El dominio guarda cada cosa en píxeles y por su esquina superior izquierda, porque así dibuja Swing. dyn4j trabaja en metros y por el centro del cuerpo."

**Señala las fórmulas:**
"Por eso, al ir a dyn4j, sumamos la mitad del ancho y dividimos entre 100. Al volver multiplicamos por 100 y restamos la mitad."

**Señala el ejemplo:**
"Un jugador en x = 400 con ancho 105 tiene el centro en 452,5 píxeles, o sea 4,525 metros. Un empuje de 900 píxeles por segundo son 9 metros por segundo."

**Señala "Conexión con la librería":**
"Solo PhysicsEngine importa dyn4j. Guarda el World y dos mapas: de entidad a cuerpo y de cuerpo a jugador. Cada entidad sabe crear su propio cuerpo con `addTo`, que llama a `addPlayer`, `addBall` o `addFakeBall`: es polimorfismo en vez de un `if` por tipo."

**Señala la franja de bits:**
"Y con los filtros por bits decidimos quién choca con quién."

**Si preguntan** *"¿y al guardar la partida?"*: "Todo lo de dyn4j es transient y no se guarda. El mundo se rearma solo en el primer paso después de abrir la partida."

---

## 16 · Torneo: ocho equipos, un solo partido con física (≈55 s)

**El problema:**
"El torneo tiene ocho equipos, pero solo uno lo juegas tú."

**Señala la llave, siguiendo el camino amarillo:**
"Al empezar, el torneo baraja los 7 rivales con `Collections.shuffle` y te pone en el primer cruce. Solo tu partido es un Match con física, en un estadio al azar. Los cruces grises, IA contra IA, se simulan."

**Señala los 5 pasos de `nextMatch`:**
"Cuando termina tu partido, `nextMatch` hace cinco cosas. Valida que el partido haya terminado y que el torneo siga vivo. Guarda tu resultado en tu BracketMatch. Simula los demás con goles al azar, y si hay empate lo rompe con `nextBoolean`. Junta a los ganadores y los empareja de dos en dos. Y sube la ronda y crea tu siguiente partido."

**Señala la tabla:**
"El estado no se guarda en banderas: `isOver` e `isChampion` se calculan cada vez. Así nunca quedan desactualizados."

**Si preguntan** *"¿cómo lo probaron si es al azar?"*: "El Random llega por constructor. En las pruebas usamos semilla 42 y la llave sale siempre igual."

---

## 17 · Estructuras de datos (≈45 s)

"Cada colección la elegimos por cómo se usa."

**Señala cada fila:**
- "**LinkedHashMap** en DOPOSoccer para personajes y balones: buscamos por nombre en O(1) y además conserva el orden, para mostrarlos siempre igual en la tienda."
- "**HashSet** para las teclas pulsadas y lo desbloqueado: no hay duplicados y saber si algo está es inmediato."
- "**ArrayList** para la llave del torneo, los 7 cruces en orden."
- "**ArrayList** para los balones falsos, que se recorre al revés para poder borrar los que expiran."
- "**Dos HashMap** en PhysicsEngine para ir de entidad a cuerpo y de vuelta."
- "**LinkedHashSet** para los contactos: cada choque una sola vez y en orden."
- "**Un arreglo de 2** para los perfiles, porque siempre son J1 y J2."

**Si preguntan** *"¿por qué al revés?"*: "Si borras mientras recorres hacia adelante, los índices se corren y te saltas uno. Hacia atrás eso no pasa."

---

## 18 · MVC con Swing y un game loop (≈55 s)

**Señala las tres tarjetas:**
"La presentación sigue MVC. El **modelo** es el dominio, detrás de DOPOSoccer. Las **vistas** heredan de View y solo construyen y dibujan. El **controlador** es DOPOSoccerGUI: escucha botones y teclas, llama al dominio y actualiza la vista."

**Señala la franja del Timer:**
"El juego se mueve con un Timer de 16 milisegundos, unas 60 veces por segundo. En cada tick hace tres cosas: `update` del dominio, `pollEvents` para los sonidos y `repaint`."

**Señala el jugador quieto, luego el texto y luego el que patea:**
"Un ejemplo. En el frame t el jugador está quieto e `isKicking()` es falso. El usuario pulsa S. La GUI no mueve nada: solo llama `game.press(KICK)`. En el siguiente update el dominio pone `kickTimer` en 0,25 segundos. En el repaint, MatchView pregunta `isKicking()`, recibe verdadero y carga la imagen de patada."

**Cierre:**
"La vista nunca decide: solo refleja el estado del dominio en ese frame."

---

## 19 · Persistencia y excepciones (≈45 s)

**Señala la caja Serializable:**
"Guardamos con serialización de Java en dos archivos con propósitos distintos. `DOPOSoccer.progress` tiene los dos perfiles (puntos, compras y mejoras) y se guarda solo. El `.ds` guarda la partida entera: `saveGame` la escribe y `openGame`, que es estático, devuelve un DOPOSoccer nuevo."

"Perfiles, ajustes y cuerpos de dyn4j son transient: no viajan en el `.ds`."

**Señala la caja de la excepción:**
"Para los errores hay una sola excepción, DOPOSoccerException, con 28 mensajes listos para el usuario: personaje bloqueado, puntos insuficientes, partida dañada… Los errores de archivo guardan la causa original y van al log. La GUI solo muestra `getMessage()`."

**Si preguntan** *"¿por qué los perfiles son transient?"*: "Para que abrir una partida vieja no te devuelva puntos viejos: el progreso siempre se lee del archivo actual."

---

## 20 · Añadir algo es añadir una clase (≈45 s)

"Aquí se ve para qué sirvieron los patrones."

**Señala la tabla fila por fila:**
- "Un efecto nuevo es una clase que **extiende Effect** y redefine solo lo que cambia. En la GUI solo hace falta su sprite. Lo permite Template Method."
- "Un poder nuevo **implementa PowerShot** y fabrica su efecto. En la GUI no hay que tocar nada. Strategy y Factory Method."
- "Un perfil de IA **extiende AIController** e implementa `decide`. En la GUI es una opción más. Strategy y Template Method."
- "Un tipo de partido **extiende MatchType**. Strategy."
- "Un modo de juego **extiende GameMode** y trae sus pantallas. Template Method."

**Señala la frase de abajo:**
"Lo que ya existe no se reescribe: la clase nueva se registra en la fachada, y Player, Match y la GUI siguen igual. Eso es el principio abierto-cerrado."

**Clave:** si te piden una extensión en vivo, empieza desde esta tabla: "eso sería una clase que extiende…".

---

## 21 · Probado y medido (≈35 s)

**Señala los cuatro números:**
"170 pruebas de JUnit 5, todas en verde, en 13 clases de prueba. JaCoCo mide 89 % de instrucciones y 83 % de ramas del dominio cubiertas."

**Señala las tres frases de abajo:**
"Esto es posible por la arquitectura: el dominio no depende de la GUI, así que se prueba sin abrir una ventana. Lo que tiene azar, como el torneo, recibe el Random por constructor, y en las pruebas usamos semilla fija. Además pasamos PMD y documentamos todo con Javadoc."

---

## 22 · Para cerrar (≈20 s)

"En resumen: una fachada como única puerta, patrones donde el comportamiento cambia y estructuras de datos elegidas por cómo se usan. Cada problema tiene una pieza con un solo trabajo."

"Muchas gracias. ¿Preguntas?"

---

# Apoyo para preguntas

## Strategy, Template Method y Factory Method, desmenuzados

Los tres sirven para lo mismo: **que una clase no tenga un `if` por cada tipo**. La diferencia está en **qué** cambia y **cómo** se enchufa lo que cambia.

| | Strategy | Template Method | Factory Method |
|---|---|---|---|
| **Qué cambia** | Un comportamiento **completo** | **Un paso** dentro de un proceso fijo | **Qué objeto** se crea |
| **Cómo se enchufa** | Composición: la clase **tiene** un objeto de una interfaz | Herencia: la hija **extiende** al padre y rellena un método abstracto | Un método que **devuelve** un objeto nuevo; cada clase decide cuál |
| **Pregunta que responde** | "¿Quién hace esto?" | "¿Qué hago en este paso?" | "¿Qué objeto fabrico?" |
| **En el proyecto** | `Player` tiene un `PlayerController` | `AIController.nextActions` llama a `decide()` | `PowerShot.createEffect()` |

### 1. Strategy: Player y PlayerController

```java
public interface PlayerController {
    Set<String> nextActions(Player self, Match match);
}

public class Player {
    private final PlayerController controller;   // llega por el constructor

    void act(Match match) {
        Set<String> actions = controller.nextActions(this, match);   // no sabe quién responde
        // ...se mueve, salta, patea...
    }
}
```

- Las estrategias concretas son `HumanController` (lee las teclas) y las 4 IA.
- Quien elige es la fachada: `DOPOSoccer.newGame` crea `new HumanController()` o `createAI(perfil)`.
- **Palabra clave: composición.** Player no hereda; guarda un objeto y le delega.

### 2. Template Method: AIController y decide()

```java
public abstract class AIController implements PlayerController {
    public Set<String> nextActions(Player self, Match match) {   // EL MÉTODO PLANTILLA
        cooldown -= tiempoQuePaso;                                   // paso 1
        if (cooldown <= 0) {                                         // paso 2
            lastActions = new HashSet<>(decide(self, match));        // paso 3 <- el que cambia
            cooldown = getReactionTime();                            // paso 4
        }
        return new HashSet<>(lastActions);                           // paso 5
    }
    protected abstract Set<String> decide(Player self, Match match); // el hueco
}

public class OffensiveAI extends AIController {
    protected Set<String> decide(Player self, Match match) { /* ir por el balón */ }
}
```

- **Palabra clave: herencia.** OffensiveAI recibe gratis los pasos 1, 2, 4 y 5 y solo escribe el 3.

### 3. Factory Method: PowerShot y createEffect()

```java
public interface PowerShot {
    Effect createEffect();   // EL MÉTODO FÁBRICA
}
public class BlueAuraShot implements PowerShot {
    public Effect createEffect() { return new PushEffect(); }
}
public class LightningShot implements PowerShot {
    public Effect createEffect() { return new ElectrocutedEffect(); }
}

// Match.onBallTouch
p.applyEffect(shot.createEffect());   // Match no sabe qué efecto sale
```

- **Palabra clave: creación.** Match nunca hace `new` de un efecto concreto. Un poder nuevo trae su propio efecto.

### Cómo se combinan

- **AIController** es Strategy hacia afuera y Template Method por dentro.
- **PowerShot** es Strategy con `launch()`, porque cada personaje dispara a su manera, y Factory Method con `createEffect()`.

### La frase para el examen

> **Strategy** cambia *quién* hace algo, por composición. **Template Method** cambia *un paso*, por herencia. **Factory Method** cambia *qué objeto se crea*.

### Truco para reconocerlos en el código

- Un **campo** de tipo interfaz al que se le delega es **Strategy** (`Player.controller`).
- Un método **concreto** que llama a uno **abstracto** es **Template Method** (`nextActions` → `decide`).
- Un método que hace **`return new Algo()`**, distinto en cada clase, es **Factory Method** (`createEffect`).

## Si te quedas en blanco

Vuelve a la frase de la diapositiva 3: **"La GUI solo habla con DOPOSoccer, el dominio no conoce Swing y solo una clase conoce dyn4j."** Casi cualquier pregunta de diseño se responde desde ahí.

## Las 5 preguntas más probables

1. **"¿Diferencia entre Strategy y Template Method?"** Strategy es composición y cambia todo el comportamiento (Player *tiene* un controlador). Template Method es herencia y cambia un paso (la IA *extiende* AIController y rellena `decide`).
2. **"¿Por qué no un `switch` por tipo de IA?"** Cada IA nueva obligaría a tocar Player. Así es una clase nueva y nada más.
3. **"¿Qué pasa si quitan dyn4j?"** Solo cambia PhysicsEngine. El dominio y la GUI no se enteran.
4. **"¿Dónde se aplica el efecto de un poder?"** En `Match.onBallTouch`, que llama `createEffect()` del poder y `applyEffect` en el rival.
5. **"¿Cómo sabe la GUI qué sprite dibujar?"** Le pregunta al dominio (`isKicking`, `getStates`) en cada repaint. La vista no guarda estado propio.
