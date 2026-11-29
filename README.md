# Halo C.E Android Trucos Mods (OpenCE)

Versión de **Halo: Combat Evolved para Android** basada en [OpenCE (Open Community Edition)](https://github.com/OpenCommunityEdition/OpenCE), con **menús en español**, un **menú de trucos**, una **flecha guía hacia el objetivo de la misión** y la posibilidad de **mover las partes del HUD**.

Este parche de trucos se creó y se aplica sobre el repositorio oficial de OpenCE: hice un parche con los cambios y un workflow de GitHub Actions que se los aplica al código oficial de OpenCE y compila el APK.

**Creador: freddVelp ([@freedsny](https://github.com/freedsny)).**

> Proyecto no oficial de un aficionado. No tiene relación con Microsoft, Xbox Game Studios, Halo Studios, Activision ni Bungie. Halo y Halo: Combat Evolved son marcas de Microsoft Corporation. **No incluye el juego**: necesitas tu propia copia (imagen de disco de Xbox, `.iso` o `.xiso`), como pide OpenCE.

![Jugando en el teléfono: controles táctiles, HUD moderno, radar redondo y flecha guía](capturas/jugando.jpg)

## Contenido
- [Menús en español](#menús-en-español)
- [Menú TRUCOS](#menú-trucos) (y [dónde está cada opción](#dónde-está-cada-opción))
- [Flecha guía](#flecha-guía)
- [HUD movible](#hud-movible)
- [HUD moderno](#hud-moderno-opcional)
- [Radar redondo](#radar-redondo)
- [Ajustes](#ajustes)
- [Que vaya fluido y no se caliente](#que-vaya-fluido-y-no-se-caliente)
- [Cómo conseguir el APK](#cómo-conseguir-el-apk)
- [Cómo está hecho este repositorio](#cómo-está-hecho-este-repositorio)

## Qué incluye

### Menús en español
El menú principal (CAMPAÑA, MULTIJUGADOR, PERFILES, AJUSTES, SALIR), los ajustes del perfil, la selección de perfil, el menú de campaña, el de multijugador y los botones (VOLVER, ACEPTAR, CANCELAR...) están en español. Las palabras del menú principal y los títulos (TRUCOS, HUD, AJUSTES, GUIA) se dibujan con la fuente de OpenCE y en el mismo estilo que las del juego.

- Los menús quedan en español **siempre**, también si tienes mapas de Custom Edition (con su propio `loc.map`) o un `config.toml` viejo.
- Algunas pantallas internas de OpenCE (gráficos, controles, red) siguen en inglés.
- Los textos que salen **durante el juego** (subtítulos, mensajes de la misión) vienen del disco: para tenerlos en español mira **IDIOMA DEL JUEGO** en [Ajustes](#ajustes).

### Menú TRUCOS
Se abre en **AJUSTES > tu perfil > TRUCOS**, y en partida en **pausa > AJUSTES > TRUCOS**. Los cambios se ven al volver al juego, sin reiniciar, y quedan guardados para la próxima vez.

![El menú TRUCOS](capturas/menu_trucos.jpg)

| Opción | Qué hace |
|---|---|
| Munición infinita | La munición de reserva nunca se acaba |
| Sin recargar | El cargador nunca se vacía |
| Súper salto | Saltas mucho más alto. Con el **modo dios** apagado, la caída puede matarte |
| Modo dios | No mueres por disparos ni caídas (sirve junto con el súper salto y el jetpack) |
| Matar de un golpe | Tus disparos matan al instante |
| Medusa | Los enemigos que te miran mueren |
| Jetpack | Puedes volar: con el truco en ON, **mantén disparar y granada a la vez** (en la pantalla, los dos botones con dos dedos) y vuelas hacia donde miras; suéltalos para bajar. Tampoco te hacen daño las caídas. Puede dejar la misión trabada si llegas a donde no deberías: **guarda antes de usarlo** |
| Poseer al chocar | Al chocar con un enemigo o vehículo lo controlas |
| Sentir el daño de otros | Cuando otros reciben daño, tu pantalla reacciona (sacudida, destellos) como si te golpearan a ti |

En **TRUCOS > ARMAS, LINTERNA Y MAS**:

| Opción | Qué hace |
|---|---|
| Todas las armas | Caen todas las armas cerca de ti |
| Todos los vehículos | Caen en círculo alrededor de ti, separados |
| Un arma | Eliges una (pistola, rifle de asalto, escopeta, francotirador, lanzacohetes, lanzallamas, pistola o rifle de plasma, needler, cañón de combustible, espada de energía) y cae cerca de ti. **SIGUIENTE DEL MAPA** saca, una por cada uso, todas las armas que el mapa tenga guardadas, con su nombre en pantalla |
| Un vehículo | Eliges uno (Warthog, Warthog de cohetes, Scorpion, Ghost, Banshee, torreta, Wraith, Pelican) y aparece frente a ti. **SIGUIENTE DEL MAPA** saca, uno por cada uso, todos los vehículos que el mapa tenga guardados (no todos se pueden manejar) |
| Todos los powerups | Caen todos los powerups cerca de ti |
| Sobrescudo infinito | El escudo amarillo del powerup (tres veces más fuerte), siempre: se vuelve a cargar solo cuando dejan de dispararte. Ver [cómo funciona](#sobrescudo-infinito) |
| Camuflaje activo | ON: eres invisible (al disparar se nota un poco, y vuelve aunque mueras). OFF: vuelves a ser visible |
| Luz infinita | La linterna nunca se apaga: su batería siempre está llena |
| Linterna amplia | La linterna alumbra 1,7 veces más lejos y con un cono más ancho |
| Teletransporte | Aparece un botón **Ir** debajo de Options: al tocarlo te lleva a donde apunta la flecha guía (necesita la flecha guía encendida). Si no cabes justo ahí, busca un sitio libre alrededor (hasta 10 m); si no hay ninguno, no te mueve. El botón no sale cuando el objetivo está en otra parte del mapa que aún no se ha cargado |

En **TRUCOS > MAS TRUCOS**:

| Opción | Qué hace |
|---|---|
| Forzar punto de control | Guarda la partida ahí mismo, como un punto de control (sale "Punto de control... hecho"). Funciona como botón: lo pones en ON, vuelves al juego y vuelve solo a OFF. Solo en la campaña y estando vivo. **No lo uses cayendo o a punto de morir**: volverías siempre a ese momento |
| Sin daño por caída | Las caídas no te hacen daño, sin ponerte a volar como el jetpack. Caer fuera del mapa sí te sigue matando |
| No caer del vehículo | Si el vehículo se voltea, sigues adentro en vez de salir disparado |
| Traer armas | Cada misión de la campaña carga con las armas de las otras misiones que no tiene (escopeta, francotirador, lanzacohetes, espada…), para que **UN ARMA** y **TODAS LAS ARMAS** puedan darte cualquiera. La primera vez, en el menú principal, el juego saca las armas de tus mapas a `tag_pack/trucos_armas.pack` (tarda unos minutos, una sola vez). Se aplica al **empezar o reiniciar** la misión, no al volver al punto de control. Usa el copiador de [Halo Content Evolved](https://github.com/Watanoge/halo-content-evolved) |
| Escoger armas al empezar | Al empezar una misión de la campaña, después de elegir la dificultad, sale la pantalla **ARMAS**: **Las de la misión** (las normales), **Escogidas** (la primera y la segunda arma que elijas, entre las de **UN ARMA**: pistola, rifle de asalto, escopeta, francotirador, lanzacohetes, lanzallamas, pistola y rifle de plasma, needler, cañón de combustible y espada de energía (la espada el jugador no la puede sostener: queda otra arma en su lugar); la segunda puede ser **Ninguna** para empezar con una sola) o **Al azar** (dos armas distintas cada vez que empiezas la misión). Las armas que la misión no tiene se traen de las otras misiones, como en *Traer armas* (la primera vez el juego las saca de tus mapas: espera a que termine y toca **ACEPTAR** otra vez). Se aplica al **empezar o reiniciar** la misión. Con esta opción encendida la misión carga con todas las armas que le faltan, como con *Traer armas*; si cambias esto o *Traer armas*, la partida guardada de antes de la misión ya no se continúa y la misión empieza de nuevo (antes el juego se podía cerrar). En la misma pantalla se puede apagar para que ya no salga. Igual que el *PLAYER LOADOUT* de [Halo Content Evolved](https://github.com/Watanoge/halo-content-evolved) |
| Tercera persona | A pie, la cámara va detrás de ti, por encima del hombro. **Hombro**: derecho, izquierdo o centro (desde arriba de la cabeza). **Distancia**: cerca, normal o lejos. La mira sigue en el centro de la pantalla y los disparos van a donde apuntas; si hay una pared detrás, la cámara se acerca sola. La cámara gira en cada cuadro, al mismo tiempo que mueves el dedo, para que se sienta fluida. Con la mira de un arma (zoom) vuelve a primera persona, y en los vehículos y las escenas de video es como siempre. Viene de [Halo Content Evolved](https://github.com/Watanoge/halo-content-evolved) |

Armas, vehículos y powerups funcionan como **botones**: las pones en ON (o eliges el arma o el vehículo), vuelves al juego, se ejecutan una vez y vuelven solas a OFF (o a NINGUNA). Solo aparecen las armas, vehículos y powerups que el mapa actual tiene cargados: cada misión trae solo los suyos, así que no se puede sacar un Scorpion en una misión que no lo tiene (sale un aviso "no está en este mapa").
Los trucos **solo funcionan en partidas que no son en red**. En el juego de otro jugador valen sus reglas.

#### Sobrescudo infinito
Es el mismo **sobrescudo** del powerup (el cubo que hace que el escudo se ponga amarillo), pero que no se acaba. El escudo tiene dos capas: la **azul**, el escudo normal, y encima la **amarilla**, el sobrescudo, que vale el doble que la azul. En total aguantas el triple.

![El sobrescudo infinito en el HUD moderno, paso a paso](capturas/sobrescudo.jpg)

1. Al activarlo, el escudo se carga hasta el triple y la barra se pone toda **amarilla**.
2. Cuando te disparan, primero baja el **amarillo**. En el HUD moderno se achica desde la derecha y deja ver el azul lleno debajo.
3. Cuando se acaba el amarillo queda el **azul** lleno, y si te siguen disparando baja el azul como siempre.
4. Cuando dejan de dispararte, el juego espera un momento y recarga el **azul**; en cuanto está lleno, vuelve el **amarillo** hasta llenar la barra otra vez.

- No te hace invencible: si te disparan mucho seguido o te cae una granada, puedes morir igual. Para no morir nunca está el **modo dios**.
- La **pistola de plasma cargada** de los enemigos borra el escudo completo de un golpe, con sobrescudo o sin él, como en el juego original.
- Al ponerlo en **OFF**, el sobrescudo que te quede se gasta con los disparos como el del powerup normal y ya no vuelve.
- Funciona igual con el **HUD original** y con el **moderno**: lo que cambia es solo cómo se dibuja la barra. El HUD original usa la barra del escudo del juego, que muestra el sobrescudo con sus propios colores.

![TRUCOS > ARMAS Y VEHICULOS (antes de sumar camuflaje y linterna)](capturas/armas_vehiculos.jpg)

### Dónde está cada opción
Todo está dentro de **TRUCOS** (pausa > AJUSTES > TRUCOS):

| Pantalla | Qué tiene |
|---|---|
| **GRAFICOS** | Modo fresco (que no se caliente), preset (original, mejorados, máximos), bordes suaves, texturas nítidas, sombras, luz por píxel, detalle de modelos, HDR, brillo, aclarar sombras, color y nitidez |
| **TRUCOS** | Munición infinita, sin recargar, súper salto, modo dios, matar de un golpe, medusa, jetpack, poseer al chocar, sentir el daño de otros |
| **ARMAS, LINTERNA Y MAS** | Todas las armas, todos los vehículos, un arma, un vehículo, todos los powerups, sobrescudo infinito, camuflaje, luz infinita, linterna amplia, teletransporte |
| **MAS TRUCOS** | Forzar punto de control, sin daño por caída, no caer del vehículo, traer armas de otras misiones, escoger armas al empezar, tercera persona (hombro y distancia) |
| **HUD: ESTILO** | HUD moderno ON/OFF |
| **HUD: RADAR** | Radar redondo, tamaño del radar, barrido, y moverlo (horizontal y vertical, grueso y fino) |
| **HUD: ESCUDO / VIDA / MUNICION / GRANADAS** | Mover cada parte (horizontal y vertical, grueso y fino) |
| **GUIA** | Flecha guía: apagada, auto, objetivo de la misión, aliado o enemigo cercano |
| **AJUSTES** | Idioma del juego, HDR, exposición, curva de tonos, desbloquear niveles, animaciones mejoradas, bots |

### Flecha guía
Una **flecha con la distancia en metros** que te indica hacia dónde ir: naranja hacia el objetivo, roja hacia los enemigos y verde hacia un arma. Se dibuja igual que los marcadores que el propio juego pone en algunas misiones: una flecha sobre el lugar y los metros debajo. No es azul para que no se confunda con los niveles que tienen mucho azul. Si lo que busca queda detrás de ti o fuera de la pantalla, la flecha se pega al borde de la pantalla del lado por donde tienes que girar.

#### Cómo activarla
**Pausa > AJUSTES > TRUCOS > GUIA > FLECHA GUIA** (también desde **AJUSTES > tu perfil > TRUCOS > GUIA**). Tiene cinco opciones:

| Opción | A dónde apunta |
|---|---|
| **APAGADA** | No se muestra (así viene) |
| **AUTO** | La recomendada: elige sola lo que te sirve en cada momento. Ver [AUTO](#auto) |
| **OBJETIVO MISION** | Al lugar al que la misión espera que llegues para avanzar |
| **ALIADO CERCANO** | Al aliado vivo más cercano (marines y demás compañeros) |
| **ENEMIGO CERCANO** | Al enemigo vivo más cercano |

El cambio se ve al volver al juego, sin reiniciar. La elección se guarda.

![TRUCOS > GUIA](capturas/guia.jpg)

![La flecha guía (flecha doble y metros) en un pasillo](capturas/flecha_guia.jpg)

#### Objetivo de la misión
- En la campaña, cada misión tiene zonas invisibles que hacen avanzar la historia cuando entras en ellas (abrir una puerta, que llegue un Pelican, la siguiente escena). La flecha **lee en vivo qué zona está esperando la misión** y apunta a ella.
- Cambia sola cuando avanzas o cambia el objetivo, y funciona también al **cargar una partida guardada** o al empezar desde un punto de control.
- Está preparada para las **diez misiones**: The Pillar of Autumn, Halo, The Truth and Reconciliation, The Silent Cartographer, Assault on the Control Room, 343 Guilty Spark, The Library, Two Betrayals, Keyes y The Maw.
- Si en un momento la misión **no espera que llegues a ningún lugar** (por ejemplo, mientras tienes que eliminar a todos los enemigos de una zona, defender un punto o esperar una escena), **la flecha no aparece**. Vuelve sola cuando la misión vuelve a esperar que camines a algún sitio.
- Fuera de la campaña (multijugador, mapas sin misión) esta opción no muestra nada.

#### AUTO
Va cambiando sola, en este orden:

1. **Un arma (flecha verde).** Si el arma que tienes en la mano se quedó sin balas, apunta al arma con balas más cercana que esté en el suelo (hasta unos 75 m), y debajo de los metros dice **SIN BALAS: TOMA ESTA ARMA**. Cuando la recoges, o cambias a un arma con balas, vuelve a lo de siempre.
2. **Los enemigos que la misión espera que elimines (flecha roja).** Cuando la misión no avanza hasta que mueran ciertos enemigos, apunta al más cercano de ellos, y debajo de los metros dice cuántos faltan: **QUEDAN 3**, **QUEDAN 2**... Lo hace cuando esos enemigos están cerca (unos 75 m) o cuando no hay ningún lugar al que ir.
3. **El objetivo de la misión (flecha naranja)**, como en **OBJETIVO MISION**.
4. **El enemigo más cercano (flecha roja)**, cuando no hay nada de lo anterior. Así, en el multijugador y en los mapas sin misión, también sirve.

#### Lo que dice la flecha
- **SUBE** o **BAJA**, debajo de los metros, cuando lo que busca está en otro piso (más arriba o más abajo que tú). Sirve en los edificios de varios pisos y en las rampas.
- **QUEDAN N** y **SIN BALAS: TOMA ESTA ARMA**, en el modo AUTO (ver arriba).
- **OBJETIVO**: en **AUTO** y en **OBJETIVO MISION**, en un recuadro a la izquierda, debajo de los mensajes del juego, sale lo que tienes que hacer en esa parte de la misión (por ejemplo, salvar a los marines o llegar al puente). Para que no estorbe, no está siempre: sale unos **8 segundos** cuando cambia el objetivo o cuando la flecha vuelve (después de una escena, al cargar o al salir de la pausa), y luego **6 segundos cada 2 minutos**.

#### Aliado y enemigo cercano
- **Aliado**: cualquier personaje vivo que no sea tu enemigo. No apunta a los que ya tienes al lado (a menos de unos 12 metros), para que te lleve con el resto del grupo.
- **Enemigo**: el enemigo vivo más cercano, esté donde esté. Sirve para encontrar al último Covenant que te falta para que la misión avance.
- "Más cercano" es en línea recta: puede ser alguien al otro lado de una pared. La flecha te lleva por el camino para llegar a él (ver abajo).

#### Funciona como un GPS
La flecha **no apunta a través de las paredes**: te lleva por donde se puede caminar, a cualquier distancia.

- **El mapa de distancias.** Cada vez que la flecha tiene un objetivo nuevo, el juego recorre una sola vez todo el piso de la parte del nivel que está cargada, empezando en el objetivo y extendiéndose hacia afuera, y anota en cada pedazo de piso cuántos metros faltan caminando y cuál es el siguiente pedazo hacia el objetivo. Cuenta el piso por donde caminan los marines y los Covenant, y también lo que solo tú puedes pasar: pendientes empinadas (hasta unos 60°), escalones y taludes que subes de un salto (hasta 1,5 m) o bajas (hasta 6 m). Los acantilados de verdad cuentan como paredes.
- **El tramo corto.** Desde donde estás, la flecha sigue ese mapa unos 24 m hacia el objetivo, y el buscador de caminos de la IA calcula el tramo hasta ahí esquivando columnas y bordes. La flecha apunta a la **siguiente esquina, puerta o rampa** de ese tramo; cuando la pasas (o vas más cerca de la siguiente), salta a la siguiente.
- **Sin trabas.** El mapa se arma en segundo plano, unos 1.500 pedazos de piso por tick y como mucho 3 milisegundos, así que tarda menos de un segundo y el juego no se pone lento. Mientras se arma, la flecha usa el buscador de la IA solo.

Lo que ves:

- **Los metros** son la distancia **caminando** hasta el objetivo final cuando el mapa la conoce (si no, en línea recta), no hasta la esquina a la que apunta la flecha.
- **Flecha doble (⌄⌄)**: es el GPS, el camino a seguir. En una curva puede quedar a un lado: apunta a la curva, no al destino.
- **Rombo (◆)**: no hay camino que calcular y apunta en **línea recta** al objetivo. Te acerca igual, pero puede apuntar a una pared o a una puerta.
- El camino se recalcula unas tres veces por segundo (el doble en un vehículo), y antes si el objetivo se mueve (un aliado o enemigo que camina).

#### Cuándo sale el rombo
- **El objetivo está en otra parte del mapa que todavía no está cargada.** Los mapas se cargan por partes: estando dentro de un edificio, el exterior no está cargado, y al revés (por ejemplo, en The Silent Cartographer). En cuanto cruzas a esa parte, la flecha vuelve a ser GPS.
- **Vas en un ascensor o una plataforma que se mueve**, o el objetivo está arriba o abajo de uno, o en el aire: el GPS no sabe usar ascensores (pasa mucho en The Library).
- **Una puerta que la misión abre más tarde**: el camino pasa por ella, y hay que esperar o hacer lo que pide la misión.

#### Consejos
- Si la flecha parece rara, camina unos pasos: se recalcula enseguida.
- Probado en Halo (con el Warthog), 343 Guilty Spark, The Library y The Silent Cartographer.
- La flecha es solo una ayuda visual: no cambia la misión ni hace trampa con los enemigos.

### HUD movible
La forma más fácil es **con el dedo**: en partida toca **Options > Edit buttons layout**. Sobre el escudo, la vida, el radar, la munición y las granadas aparecen cuadros azules, cada uno con una pestaña con su nombre. Arrastra la pestaña (o el cuadro) y la parte del HUD se mueve en vivo; al pulsar **Save** queda guardada.

También se puede ajustar con números en **TRUCOS > HUD**, que tiene una pantalla para cada parte. Cada una se mueve en horizontal y vertical con un ajuste **grueso** (de 100 en 100, hasta ±1000) y uno **fino** (de 5 en 5, se suma al grueso): por ejemplo, 625 es 600 y +25. Un número positivo mueve a la derecha o hacia abajo; 0 deja cada parte donde el juego la pone. Lo que mueves con el dedo aparece ahí también. La mira no se puede mover.

- Para volver una parte a su lugar original, pon sus cuatro valores en **0**.
- El radar también se puede hacer más grande o más pequeño: ver [Radar redondo](#radar-redondo).
- Si una parte del HUD queda debajo de un botón táctil (por ejemplo, el radar junto a **Options**), mueve una de las dos con el editor.

### HUD moderno (opcional)
En **TRUCOS > HUD: ESTILO > HUD MODERNO: ON** el HUD cambia a un estilo como el de los Halo recientes:

- **Escudo**: una barra larga arriba en el centro, de una sola pieza con puntas, en relieve (más clara arriba, más oscura abajo) y con brillo. Se vacía de derecha a izquierda y parpadea cuando está casi vacío. Con el sobrescudo, una capa dorada va encima de la azul: se gasta primero y deja ver el azul debajo (ver [Sobrescudo infinito](#sobrescudo-infinito)).
- **Vida**: debajo, el "+" en su propia figura y al lado una barra verde agua; se pone roja cuando estás bajo de vida.
- **Líneas de visor**: salen de los lados, bajan en diagonal y pasan por debajo del escudo.
- **Radar**: en un panel de ocho lados con anillos, cruz, marcas y la flecha del jugador. Solo se ve con **RADAR REDONDO: OFF**; con el radar redondo encendido (como viene), se usa el redondo también en el HUD moderno.

La munición y las granadas siguen siendo las del juego. Las partes nuevas también se mueven con el dedo en el editor de botones.

Es una **modificación opcional**: viene **encendido** (ON), y si prefieres el **HUD original** del juego lo pones en OFF. Puedes cambiar entre los dos cuando quieras.

![TRUCOS > HUD: ESTILO](capturas/hud_moderno_opcion.jpg)

![El HUD moderno con RADAR REDONDO: OFF (el radar en el panel de ocho lados)](capturas/flecha_y_hud_moderno.jpg)

El estilo se basó en esta **imagen de referencia**. Es una ilustración, no una captura del juego: el paisaje y la munición/granadas de la imagen no son parte de esta versión, solo la idea del escudo, la vida y el radar.

![Imagen de referencia del HUD moderno (ilustración)](capturas/hud_referencia.jpg)

### Radar redondo
El radar del juego cambia por un **disco redondo verde azulado**, inspirado en el de Halo: Spartan Assault. Viene **activado**.

![El radar redondo en el juego](capturas/radar_redondo.jpg)

*El rombo rojo del radar (arriba a la derecha del borde) apunta hacia el mismo lado que el marcador de la flecha guía, a 201,9 m a la derecha.*

![El radar redondo de cerca, con el barrido](capturas/radar_redondo_cerca.jpg)

Cómo es:
- **Disco transparente** verde azulado, un poco más fuerte hacia el borde, para que el piso se siga viendo debajo.
- **Borde brillante** con un resplandor suave alrededor.
- **Dos anillos** adentro y **rayitas cortas**: ocho cerca del borde y cuatro en el anillo del medio.
- **Base oscura y línea oscura fina** por fuera del borde, para que el radar no se pierda cuando el fondo es muy claro (el cielo de la playa en The Silent Cartographer, la nieve).
- Los **puntos** son los del juego: rojo los enemigos, amarillo los aliados. Se mueven igual que siempre.

#### El rombo rojo
El rombo rojo del borde del radar **apunta hacia tu objetivo**: el mismo lugar que marca la [flecha guía](#flecha-guía). (No es el mismo rombo naranja de la flecha guía que se explica en [Cuándo sale el rombo](#cuándo-sale-el-rombo): ese está en la pantalla, este en el radar.)
- Se mueve por el borde según hacia dónde mires: si el objetivo queda a tu izquierda, el rombo sale a la izquierda; si queda detrás, sale abajo.
- Igual que la flecha, apunta a la **siguiente esquina del camino**, no a través de las paredes.
- **Solo se ve con la flecha guía encendida** (TRUCOS > GUIA) y cuando hay un objetivo. Si la flecha no se muestra, el rombo tampoco.

#### Opciones (TRUCOS > HUD: RADAR)
| Opción | Qué hace |
|---|---|
| **RADAR REDONDO** | ON (como viene): el radar redondo. OFF: el radar de antes (el del juego, o el panel de ocho lados con el HUD moderno) |
| **TAMANO DEL RADAR** | De **70%** a **150%**, de 5 en 5. Viene en **115%**. Los puntos crecen con el radar, así que las distancias siguen siendo correctas. Funciona con el radar redondo y con el del HUD moderno; el radar original del juego es una imagen del mapa y no cambia de tamaño |
| **RADAR CON BARRIDO** | Un barrido que gira sobre el radar, una vuelta cada tres segundos: verde azulado sobre el radar redondo, azul en los demás. Con el HUD original y sin el radar redondo, también dibuja una cruz y dos anillos. OFF: sin barrido |
| **RADAR HORIZONTAL / VERTICAL** (y FINO) | Moverlo de lugar, como las demás partes del HUD (o con el dedo en el editor) |

Para tener el **radar original del juego, tal cual**: RADAR REDONDO OFF, RADAR CON BARRIDO OFF y, en HUD: ESTILO, HUD MODERNO OFF (viene en ON).

### Gráficos
En **TRUCOS > GRAFICOS**, para que el juego se vea más moderno sin cambiar su estilo. Lo más fácil: **MODO FRESCO: NO** y **PRESET: MEJORADOS**, que pone todo de una vez.

| Opción | Valores | Qué hace |
|---|---|---|
| **MODO FRESCO** | Sí / No | Viene en **Sí**: pone bajito VIDEO y las opciones de abajo para que el teléfono no se caliente (ver [Que vaya fluido y no se caliente](#que-vaya-fluido-y-no-se-caliente)). En **No** te devuelve lo que tenías |
| **PRESET** | Personal, original, mejorados, máximos | Al elegir uno, cambia de una vez todas las opciones de abajo. **Mejorados** es lo recomendado; **máximos** puede bajar la fluidez; **original** deja el juego como en el Xbox. Personal no toca nada |
| **BORDES SUAVES** | No, FXAA, MSAA 2X, MSAA 4X | Quita los bordes dentados. FXAA es liviano; MSAA es más nítido y gasta más |
| **TEXTURAS NITIDAS** | No, 2X a 16X | Suelos y paredes nítidos de lejos |
| **SOMBRAS** | 128 a 1024 | Calidad de las sombras de los objetos (128 como el Xbox) |
| **LUZ POR PIXEL** | Sí / No | Luz más suave en personajes, armas y vehículos |
| **DETALLE DE MODELOS** | Original, pantalla, máximo | Más detalle en los modelos que están lejos |
| **HDR (MAS BRILLO)** | Sí / No | Necesario para el brillo, aclarar sombras, color y nitidez |
| **BRILLO** | 0.75 a 3.0 | El brillo de toda la imagen, 1.0 es lo normal (es la misma EXPOSICION HDR de AJUSTES) |
| **ACLARAR SOMBRAS** | No, poco, medio, bastante, mucho | Aclara lo oscuro sin quemar lo claro. Para cuando el juego se ve muy oscuro |
| **COLOR** | Gris, normal, vivo, más vivo, intenso | Qué tan vivos se ven los colores |
| **NITIDEZ** | No, poca, media, alta, máxima | La imagen más definida. Mucha puede dejar bordes brillantes |

Los gráficos mejorados gastan más batería y calientan más el teléfono que los originales.

### Ajustes
En **TRUCOS > AJUSTES**:

![TRUCOS > AJUSTES](capturas/ajustes.jpg)

| Opción | Valores | Qué hace |
|---|---|---|
| **IDIOMA DEL JUEGO** | Inglés, español, francés, alemán, italiano, japonés | El idioma de los textos que vienen del disco (subtítulos, mensajes). Depende de tu copia: una europea trae español e italiano. Cambia al **reiniciar** el juego |
| **HDR (MAS BRILLO)** | ON / OFF | Necesario para la exposición. Si el juego se ve oscuro, actívalo. Puede bajar la fluidez |
| **EXPOSICION HDR** | 0.5 a 4.0 | El brillo de la imagen con HDR: más es más claro, 1.0 es lo normal |
| **CURVA DE TONOS HDR** | Neutral, ACES, Reinhard | Neutral: la imagen como es. ACES: más contraste. Reinhard: más suave y más oscura |
| **DESBLOQUEAR NIVELES** | ON / OFF | Los perfiles **nuevos** empiezan con todos los niveles de la campaña abiertos. Los perfiles que ya tienes no cambian |
| **ANIMACIONES MEJORADAS** | ON / OFF | Las piernas siguen moviéndose al lanzar granadas, y los pasajeros sueltan el agarre al recargar |
| **BOTS (CANTIDAD)** | 0 a 15 | Bots en partidas **locales de Slayer a pantalla dividida**. 0: ninguno |
| **BOTS (NIVEL)** | Fácil, normal, heroico, legendario | Qué tan bien juegan |
| **BOTS (EQUIPOS)** | Repartidos, contra mí | Repartidos en los dos equipos, o todos en el equipo contrario |

Si el juego se ve muy oscuro: **HDR ON**, y sube la **EXPOSICION** a 1.5 o 2.0.

### Que vaya fluido y no se caliente
**MODO FRESCO** (TRUCOS > GRAFICOS, la primera opción) viene en **SÍ**. Al prenderlo cambia de verdad tus ajustes de VIDEO y GRAFICOS, y en esos menús se ve lo que puso:
- la pantalla a **60 Hz** (antes la app pedía la más alta, 120 Hz en muchos teléfonos);
- el juego a sus **30 cuadros** originales (MOVIMIENTO SUAVE: NO), con V-Sync;
- **la mitad de la resolución** como máximo (escala 50%; ORIGINAL, que ya es más baja, se queda);
- **sin** HDR, bordes suaves, texturas nítidas, luz por píxel ni brillo de los escudos;
- sombras en 128 y modelos como en el Xbox.

Guarda lo que tenías antes. En **NO** te lo devuelve y la pantalla vuelve a su frecuencia más alta en unos segundos. Si mientras está prendido cambias algo en VIDEO o GRAFICOS, ese cambio se respeta.

Sin MODO FRESCO, en **AJUSTES > tu perfil > VIDEO** (o pausa > AJUSTES > VIDEO):

| Opción | Recomendado | Por qué |
|---|---|---|
| **ESCALA DE RESOLUCION** | **75%** (50% si se sigue calentando) | Es lo que más alivia al teléfono; en una pantalla de celular casi no se nota |
| **V-SYNC** | ON | No dibuja cuadros que la pantalla no alcanza a mostrar |
| **LIMITE DE CUADROS** | **30** | El Halo original iba a 30 en la Xbox. A 60 se ve más suave, pero el teléfono trabaja el doble |
| **EFECTOS EXTRA** | Apagar lo que no te importe | Son efectos que el juego original no tenía y gastan gráficos |

El **HDR** (TRUCOS > AJUSTES) también gasta: si el teléfono se calienta, prueba apagarlo o bajar la exposición, aunque algunos niveles se verán más oscuros. Ayuda también no jugar mientras el teléfono carga.

### Otros detalles
- La app se llama **Halo C.E**.
- Las versiones se firman siempre con la misma llave, así que cada APK nuevo **se instala encima del anterior sin borrar tu partida**.
- Al entrar a una partida **en línea** con un mapa que no tienes, el juego lo **descarga solo** (con sus `bitmaps.map`, `sounds.map` y `loc.map`) a la carpeta `custom_maps`. No es nada dañino; si no quieres que lo haga, apaga **AJUSTES > tu perfil > RED > MAP SHARING**.
- El juego **no busca actualizaciones oficiales** de OpenCE por su cuenta (borrarían los trucos): las versiones nuevas llegan por este repositorio (ver [Actualización automática](#actualización-automática)).

## Cómo conseguir el APK

El APK se compila solo con **GitHub Actions** a partir del código oficial de OpenCE, al que se le aplica el parche (`trucos/trucos.patch`).

1. Entra a la pestaña **Releases** (Lanzamientos) de este repositorio.
2. Descarga el APK de la versión más reciente (marcada como "Latest"). Su nombre lleva la versión de OpenCE con la que se compiló y el número de la versión, el mismo del título: por ejemplo, la versión **(#106)** se descarga como `HaloCE-trucos-build-374-n106.apk`. Así sabes cuál es la más nueva sin abrir la página.
3. Instálalo en tu celular (puede pedirte permitir instalar apps de fuentes desconocidas).

Para compilar una versión nueva: **Actions > Compilar OpenCE con trucos (APK) > Run workflow**. Por defecto usa la última versión de OpenCE; también puedes escribir una específica, por ejemplo `build-335`.

### Actualización automática
Cada día, GitHub revisa si OpenCE publicó una versión nueva (**Actions > Vigilar versiones nuevas de OpenCE**). Si la hay, compila y publica el APK solo, sin que tengas que hacer nada.

Si una compilación falla (por ejemplo, porque una versión nueva de OpenCE cambió algo que toca el parche), se abre un aviso en **Issues** con el enlace al error. Mientras ese aviso esté abierto, no se vuelve a intentar sola; se cierra cuando el parche quede arreglado.

### Versiones de prueba
Los cambios nuevos se prueban primero en la rama **`pruebas`**. Lo que se compila desde ahí es **privado**: sale en **Releases** como **borrador (Draft)**, que solo ve el dueño del repositorio, y es **otra app** ("Halo PRUEBA", paquete `com.halo.decomp.pruebas`) que se instala al lado de la normal sin reemplazarla. Tiene su propia carpeta para los archivos del juego y las partidas. Cuando la prueba sale bien, el cambio pasa a la rama `main`.

### Versión con GOAT H1
Hay otra versión con los mismos trucos sobre **[GOAT H1 (OpenH1)](https://github.com/OpenH1/goath1)**, otro port de Halo CE para Android con sus propios controles táctiles, soporte de control y gráficos con Vulkan, y **toda en español**: menús, descripciones, títulos, controles táctiles y los textos del juego. Tiene su propio repositorio: **[Halo-GOAT-H1-Trucos-Mod-Espa-ol](https://github.com/freedsny/Halo-GOAT-H1-Trucos-Mod-Espa-ol)**. Se instala al lado de las otras.

## Cómo está hecho este repositorio

Este repositorio **no es un fork** del código de OpenCE: solo guarda los cambios.

| Archivo | Para qué sirve |
|---|---|
| `.github/workflows/build-android.yml` | Descarga OpenCE, aplica los trucos, compila y publica el APK |
| `.github/workflows/vigilar-opence.yml` | Revisa cada día si hay una versión nueva de OpenCE y la compila |
| `trucos/trucos.patch` | Los cambios al código de OpenCE: trucos, flecha guía, HUD y menús |
| `trucos/regenerar_menus.py` | Genera las pantallas del menú, las registra y las pasa al español |
| `trucos/textos_es.py` | Los textos en español de los menús |
| `trucos/menu_es.py` | Dibuja en español las palabras del menú principal y los títulos |
| `trucos/header_*.png` | Los títulos TRUCOS, HUD, AJUSTES y GUIA |
| `capturas/` | Las capturas de este README |
| `trucos/README.md` | Una nota corta sobre la carpeta `trucos/` |
| `LICENSE` | La licencia GNU AGPL v3, la misma de OpenCE |

Si OpenCE cambia las partes que toca el parche, la compilación puede fallar en el paso "Aplicar los trucos" y habrá que ajustar el parche.

## Créditos y licencia

- **OpenCE** y todo el código del juego: [OpenCommunityEdition/OpenCE](https://github.com/OpenCommunityEdition/OpenCE), bajo la licencia **GNU AGPL v3**. Los cambios de este repositorio se comparten bajo esa misma licencia (ver [LICENSE](LICENSE)).
- Trucos (armas y vehículos a elección, sobrescudo infinito, linterna, teletransporte y más), menús en español, flecha guía, HUD movible, HUD moderno, radar redondo y compilación automática: **freddVelp** ([@freedsny](https://github.com/freedsny)).
- La flecha de objetivo usa solo los nombres de los scripts de cada misión como referencia; no incluye scripts ni datos del juego.
- Halo: Combat Evolved © Microsoft Corporation.
