# Guion de Elian · diapositivas 1 a 9

Este guion está armado con **tus propias palabras**, tomadas de tu audio. Solo le quité muletillas y repeticiones, ordené las ideas por diapositiva y corregí cuatro datos técnicos que estaban imprecisos. Lo que corregí está marcado con ✏️ y explicado al final.

Duración: unos 6 minutos.

---

## 1 · Portada (≈15 s)

"Buenos días. Mi nombre es Elian Ibarra y junto con mi compañero Óscar Poveda les vamos a presentar nuestro proyecto final de DOPO: DOPO Soccer."

---

## 2 · Cómo pensamos el juego (≈60 s)

"Antes de hablar de cómo se desarrolló el proyecto, quiero contar cómo lo pensamos al principio, cuando recibimos los requisitos."

"Primero fuimos directo a la fuente: descargamos el juego original, lo probamos y vimos qué tenía, para tener una idea de una versión inicial."

**Señala el punto 1:**
"Cuando nos llegaron los requisitos, leímos el documento y empezamos a identificar cosas. Primero, los sustantivos: lo que podíamos abstraer como objetos y que después se convirtieron en clases candidatas."

**Señala el punto 2:**
"Luego identificamos qué cambia y qué no. Cambian los modos, los tipos de partido, los poderes, que dependen del personaje, las cuatro IA y los efectos ✏️ **que los poderes le aplican al rival**. Lo que se mantiene es el partido y el jugador."

**Señala el punto 3:**
"Todo eso que cambia lo pusimos detrás de una abstracción, y después lo mejoramos con patrones de diseño, sobre todo Strategy y Template Method."

**Señala el punto 4 y la captura de Figma:**
"Después construimos las pantallas en Figma, para manejar el flujo y ver cómo se iba a ver la interfaz antes de escribir código en Swing."

**Señala el punto 5:**
"Y por último, la física. Teníamos dos opciones: hacerla a mano o usar una librería. Elegimos la librería, porque nos da la gravedad y las colisiones de forma más rápida y más confiable que hacerlo nosotros."

---

## 3 · Tres capas, una sola puerta (≈50 s)

**Señala las cajas:**
"La arquitectura está dividida en tres capas. La presentación, que solo habla con una clase del dominio: la fachada, DOPOSoccer. El dominio, con todas las reglas. Y la física, donde ✏️ **la librería dyn4j queda envuelta únicamente en la clase PhysicsEngine**."

**Señala la primera frase de abajo:**
"Algo importante es que, desde presentación, solo una clase tiene contacto con el dominio: la fachada. No queremos que, por ejemplo, al crear una partida nueva la GUI llame directamente a Match o al modo de juego. Todo lo que la presentación necesita, para mostrar información o para crear cosas, lo pide a la fachada."

**Cierra con las otras dos frases:**
"Además, el dominio no conoce Swing, y solo PhysicsEngine conoce la librería de física. Por eso podemos probar el dominio sin abrir ninguna ventana."

---

## 4 · Siete patrones, siete problemas (≈45 s)

"En total aplicamos siete patrones de diseño."

**Señala cada tarjeta mientras la nombras:**
"La **fachada**, que ya mencioné. **Strategy** y **Template Method**, que voy a explicar en detalle porque son los más importantes. **Factory Method**. **Composición**, que aplicamos en una funcionalidad nueva: el torneo. **Observer**, ✏️ **en la física y en los eventos de la interfaz**. Y **modelo-vista-controlador** en toda la arquitectura: el modelo es el dominio, las vistas son la GUI, y el controlador es la clase principal de presentación, que tiene una función que maneja los eventos de cada vista."

---

## 5 · Strategy: el problema (≈45 s)

"Uno de los problemas que encontramos en el desarrollo fue este: el jugador no sabía cuál controlador lo estaba manejando, si un humano o una IA, y en ese caso cuál de las cuatro."

**Señala la tarjeta "Sin Strategy":**
"Eso nos obligaba a que, si cambiábamos una IA o creábamos una nueva, había que modificar la clase Player con un `if` o un `switch` para cambiar su comportamiento."

**Señala la tarjeta "Con Strategy":**
"Con Strategy usamos una interfaz, PlayerController, y cada forma de controlar al jugador es su propia clase que la implementa. Player solo le pide `nextActions` y no sabe quién le responde."

---

## 6 · Strategy: diagrama y código (≈50 s)

**Señala el diagrama:**
"Los controladores son dos. El primero es **HumanController**, la persona: sus acciones vienen de las teclas que presiona el jugador, con el método `press`."

"El segundo es **AIController**, que también implementa la interfaz y además funciona como clase abstracta para las cuatro IA que tenemos. En vez de reaccionar a una tecla, la IA **decide** por sí misma qué movimientos hacer."

**Señala el código:**
"Las dos responden al mismo método de la interfaz, `nextActions`. ✏️ **Player solo llama ese método y ejecuta las acciones que le devuelven**, sin importar si vienen del teclado o de una IA."

**Señala el diagrama de PowerShot:**
"Y el mismo esquema lo usamos con los poderes: PowerShot es una interfaz y cada poder, el Aura Azul, el Rayo, el Tornado y la Ilusión, la implementa a su manera."

---

## 7 · Template Method: el problema (≈45 s)

"Algo interesante es que, desde afuera, en PlayerController, HumanController y AIController se ve el Strategy. Pero dentro de AIController aparece otro problema."

**Señala la tarjeta "Sin Template Method":**
"Como les decía, la IA no funciona con una tecla como el humano: decide por sí misma. Pero las cuatro IA lo hacen con el mismo ritmo: ✏️ **no deciden en cada momento, sino que esperan su tiempo de reacción, el cooldown, y mientras tanto repiten lo último que decidieron.** Si cada IA escribiera eso por su cuenta, tendríamos el mismo código cuatro veces."

**Señala la tarjeta "Con Template Method":**
"Entonces lo que cambia entre ellas es solo **qué deciden**. Las cuatro, la Clumsy, que es la torpe, la Ofensiva, la Defensiva y la Experta, deciden de forma distinta."

---

## 8 · Template Method: diagrama y código (≈50 s)

**Señala el código:**
"Por eso aplicamos Template Method en AIController. ✏️ **Su método `nextActions` es la plantilla**: valida el cooldown y, cuando ya puede, llama a `decide`, que es el movimiento. `decide` es abstracto, y cada una de las cuatro IA lo implementa a su manera."

**Señala el diagrama:**
"Aquí se ven AIController arriba y las cuatro IA abajo, cada una con su propio `decide`."

**La frase de cierre:**
"Lo interesante es que AIController usa los dos patrones a la vez: vista desde PlayerController es una estrategia, y por dentro es una plantilla."

---

## 9 · Fachada: una sola puerta al dominio (≈60 s)

"Otro patrón que implementamos fue la fachada. ✏️ **Esta clase es la única del dominio con la que habla la presentación.**"

**Señala la tarjeta "Crea":**
"Si quiero crear un partido, se hace desde ahí: la fachada arma el modo, crea el tipo de partido y el controlador de cada uno de los dos jugadores."

**Señala la tarjeta "Valida":**
"También valida antes de crear, para evitar combinaciones que no se pueden dar. Por ejemplo, el modo supervivencia no está disponible ni en el torneo ni en jugador contra jugador: solo en jugador contra máquina. O cuando quiero elegir un personaje o un balón ✏️ **que todavía está bloqueado**."

**Señala la tarjeta "Traduce":**
"La clase principal de la GUI llama a los métodos `get` de la fachada para mostrar la información en la interfaz y en el HUD: la puntuación, los goles, la barra de carga del poder, etcétera."

"La GUI le habla a la fachada con textos, por ejemplo `"LEFT"`, `"TIME"` o `"SURVIVAL"`, y por dentro hay objetos. Para que esos textos no estén regados por todo el código, los centralizamos en **enums** del dominio: `Side` (LEFT y RIGHT), `MatchKind` (TIME, GOALS y SURVIVAL), `Action` (MOVE_LEFT, MOVE_RIGHT, JUMP, KICK y POWER), `AIProfile` con las cuatro IA, `Team` con las ocho selecciones, y otros como `ModeType`, `Modality` y `StatType`. Cada constante guarda su texto, y la fachada compara lo que le llega con ese texto, por ejemplo `MatchKind.SURVIVAL.getName().equals(matchType)`, para decidir qué objeto crear: un TimeMatch, un GoalsMatch o un SurvivalMatch."

"Así, si un texto cambia, se cambia en un solo lugar, el enum, y no tenemos `"SURVIVAL"` escrito a mano en diez clases distintas, donde un error de tipeo no lo detecta nadie."

**Señala la tarjeta "Protege":**
"Y por último, cuando ocurre un error, la fachada lanza una ✏️ **DOPOSoccerException con el mensaje listo**, y la GUI solo lo muestra en un `showMessageDialog`."

---

## 10 · Composición: el torneo es dueño de su llave (≈50 s)

**El problema, para arrancar:**
"Otra funcionalidad nueva que añadimos fue el torneo. Son ocho selecciones, y el torneo necesita una llave con todos sus cruces: cuartos, semifinales y final. Esa llave solo tiene sentido mientras existe el torneo."

**Señala TournamentMode y el rombo amarillo:**
"Por eso usamos composición. El rombo del diagrama significa que TournamentMode es **dueño** de sus cruces: los crea él y viven solo mientras el torneo existe. Si el torneo desaparece, su llave también."

**Señala las tres cajas de abajo, de izquierda a derecha:**
"Cada cruce es un BracketMatch, y en total son siete: cuatro en cuartos, dos en semifinales y uno en la final. El torneo los guarda en una lista, un ArrayList, en el orden de la llave. Al empezar crea los cuatro de cuartos, y cada vez que termina una ronda crea los de la siguiente con los ganadores."

**Señala la frase de abajo:**
"Algo importante es que BracketMatch **no hereda** de Match. Un Match es un partido con física: dos jugadores, un balón y la librería por detrás. Un BracketMatch solo **registra** un cruce: qué dos selecciones juegan, en qué ronda, cuántos goles hizo cada una y si ya se jugó. Solo el partido del jugador es un Match de verdad; los demás cruces, IA contra IA, se simulan. Si BracketMatch heredara de Match, cada cruce simulado cargaría una física que nunca usa."

**Señala las dos pastillas, `GameCharacter → PowerShot` y `Match → Player ×2, Ball`:**
"Y la composición no está solo en el torneo. Cada personaje nace con su poder y no lo cambia nunca. Cada partido crea su propio balón y sus dos jugadores, y cuando el partido termina, desaparecen con él."

**Frase de cierre:**
"Composición quiere decir que el dueño crea sus partes y las partes no viven sin él."

**Si preguntan** *"¿cuál es la diferencia con la agregación?"*: "En la agregación la parte puede vivir sola o compartirse. Por ejemplo, el personaje que usa un jugador ya existe en el catálogo antes del partido y sigue existiendo después; el jugador solo lo referencia. En la composición, como el torneo y sus cruces, la parte nace y muere con su dueño."

---

# ✏️ Lo que corregí y por qué

1. **"Los efectos que se le aplican a los disparos"** → los efectos se le aplican **al jugador rival** cuando lo golpea un poder: empuje, electrocutado, inconsciente o ilusión. El disparo es el poder; el efecto es lo que le pasa al rival.

2. **"La clase de físicas que se envuelve en PhysicsEngine"** → lo que se envuelve es **la librería dyn4j**. PhysicsEngine es la clase que la envuelve.

3. **"Observer para el tema de las físicas"** → también está en la GUI: cada `addActionListener` o `addChangeListener` es Observer. Si solo dices física, te pueden preguntar por la GUI.

4. **"Este método plantilla que es Next Actions, que viene desde la interfaz de PlayerController"** → aquí se mezclan los dos patrones, y es la confusión más peligrosa. `nextActions` en la **interfaz** es el método de la **Strategy**. El **método plantilla** es la versión de `nextActions` que está **dentro de AIController**, porque fija los pasos y llama a `decide`. HumanController también implementa `nextActions`, pero sin plantilla.

5. **"El cooldown es lo que hace que el jugador no se pueda mover"** → no: el jugador se sigue moviendo. El cooldown es **el tiempo entre una decisión y la siguiente**. Mientras corre, la IA repite lo último que decidió. Si dices que no se puede mover, te pueden corregir.

6. **"Si cambiaba una IA o creaba un nuevo personaje"** → quité "personaje". Un personaje nuevo tiene que ver con PowerShot, no con PlayerController. En esa diapositiva habla solo de controladores.

7. **"Seleccionar un personaje que no es bloqueado"** → es al revés: la fachada rechaza el personaje **que sí está bloqueado**.

8. **"La fachada es la única que tiene contacto con el dominio"** → la fachada **es** del dominio. Lo correcto es: es la única clase del dominio **con la que habla la presentación**.

---

# Recomendaciones

## Lo que hiciste muy bien

- **El arranque de la diapositiva 2 es muy bueno.** Contar que primero probaron el juego original y después leyeron los requisitos suena real y demuestra proceso.
- **Explicaste la fachada con ejemplos concretos**: el torneo de supervivencia, el personaje bloqueado, el HUD y el `showMessageDialog`. Así se nota que conoces el código.
- **Viste por tu cuenta que AIController es Strategy hacia afuera y Template Method por dentro.** Es lo que más va a valorar el profe.
- **El ejemplo de "no queremos que la GUI llame a Match para crear un partido"** explica perfecto por qué existe la fachada.

## Lo que hay que mejorar

1. **Muletillas.** Usas mucho "eh", "em", "bueno", "digamos", "pues" y "en este caso". Cuando sientas que viene un "eh", haz una pausa en silencio: suena más seguro que la muletilla.
2. **Arranca siempre con el problema.** En Template Method dijiste "otro problema que teníamos era el Template", pero el Template es la solución, no el problema. Di primero el problema ("las cuatro IA tenían el mismo ritmo y el código se repetía") y después "por eso aplicamos Template Method".
3. **Separa Strategy y Template Method.** En el audio los dos se mezclan en un solo bloque largo. Usa las diapositivas como corte: en la 5 y la 6 solo Strategy, en la 7 y la 8 solo Template Method.
4. **No digas "como bien lo dije"** ni "como mencionaba". Si ya lo dijiste, no hace falta recordarlo; si hace falta, solo repite la idea.
5. **Cuida "supongo".** En la diapositiva 5 dijiste "un nuevo personaje, supongo". Frente al profe, "supongo" resta seguridad. Si no estás seguro de algo, mejor no lo digas.
6. **Termina cada diapositiva con una frase de cierre clara**, del tipo "Player no cambia ni una línea" o "la GUI no conoce nada más". Así el profe sabe que terminaste la idea.
7. **Mira la diapositiva solo para señalar** y habla mirando al profe. Las palabras clave están en la diapositiva; no necesitas leerlas.

## Antes de mañana

- Grábate otra vez solo las diapositivas 5 a 8 con este guion. Es la parte más importante y la que más se mezcló.
- Practica en voz alta la explicación del cooldown, punto 5 de las correcciones, y la del método plantilla, punto 4. Son las dos donde el profe más probablemente pregunte.
