# Ruleta & Sartén: diseño del juego

> Copia en Markdown del documento de diseño (original en claude.ai: https://claude.ai/artifact/ScvLkZyftaQAMykVswyJ9o, al 15 de diciembre de 2026). Los diagramas del original están descritos en texto. Si el original y esta copia difieren, manda el original.

## Resumen

Ruleta & Sartén es un juego cooperativo para parejas: giran una ruleta, cocinan juntos la receta que sale y, al calificarla, suman estrellas, medallas y una página nueva en su álbum de cenas.

Parte como prototipo web para nosotros dos. Si funciona, se abre a otras parejas y se migra a una app de celular (iOS y Android) en React Native.

**Decisiones tomadas**

- **Nombre:** Ruleta & Sartén.
- **Qué suma progreso:** cocinar la receta y que cada uno la califique de 1 a 5 desde su celular, con foto opcional.
- **Estructura:** mapa de 6 mundos con 60 recetas, cada mundo con niveles fácil, media y chef.
- **Ritmo:** ocasional y sin presión. No hay rachas que se rompan ni progreso que se pierda.
- **Elementos de juego:** niveles, medallas, mundos temáticos y una ruleta opcional de roles y retos.
- **Pareja:** los dos celulares comparten el progreso; se vinculan con un código.
- **Gustos:** cada persona responde un cuestionario de gustos, la app cruza los de la pareja para elegir las recetas, y los conflictos los resuelven juntos.
- **Tecnología:** React + Vite + TypeScript para la web, con Supabase para cuentas, progreso y fotos.

## Cómo se juega una cena

Una partida es una cena: de la ruleta al álbum, en seis pasos.

1. **Elegir mundo.** En el mapa abren un mundo desbloqueado.
2. **Girar la ruleta.** Solo salen recetas desbloqueadas que respetan su perfil de gustos. Si no les tinca, giran de nuevo; no se repite una receta hasta que salgan todas las del mundo.
3. **Revisar el menú.** Ven la ilustración, el menú completo (plato, acompañamiento, ensalada y postre), el tiempo, el equipo y los ingredientes para dos. Lo aceptan con «¡Esta va!».
4. **Sortear roles y reto (opcional).** Una segunda ruleta reparte quién hace qué y propone un reto.
5. **Cocinar.** Lista de compras compartida, paso a paso con pasos que se marcan y temporizadores.
6. **Cerrar la cena.** Cada uno toca «La cocinamos» y califica desde su celular, con foto opcional. Cuando califican los dos, la receta queda completada: se suman estrellas, se revisan medallas y desbloqueos, y la cena entra al álbum.

**Estrellas por cena:** 1 por cocinarla, 1 más si los dos la califican, y 1 extra si cumplen el reto. Máximo 3 por cena.

## Gustos y match de pareja

El catálogo es el mismo para todos, pero cada pareja ve solo lo que les sirve. Cada persona responde un cuestionario de gustos al crear su cuenta, y la app cruza las respuestas de los dos para armar las recetas de la pareja.

### Cuestionario de cada persona

Primero se pregunta por grupo (por ejemplo, «¿Comes mariscos?»). Si la respuesta no es un sí completo, se abre el detalle: camarones, pulpo, ostras, etc. Las respuestas se pueden cambiar cuando quieran desde el perfil.

| Respuesta | Qué significa | Qué hace la app |
| --- | --- | --- |
| Me encanta | Lo busca | Las recetas con eso salen un poco más seguido en la ruleta |
| Como | Sin problema | Nada cambia |
| Tolero un poco | No le gusta, pero lo acepta en poca cantidad | Se mantiene donde es secundario o se puede servir aparte |
| No como | No lo quiere en el plato | Saca la receta o usa su variante sin eso |
| Soy alérgico | Riesgo de salud | Saca siempre la receta; ningún acuerdo de pareja la devuelve |

| Grupo | Detalle que se puede marcar |
| --- | --- |
| Mariscos | Camarones y langostinos, almejas y machas, choritos, ostiones, ostras, pulpo, calamar, jaiba y centolla, locos |
| Pescados | Salmón, atún, pescados blancos (merluza, reineta, congrio), pescado crudo (ceviche, sushi), salsa de pescado y anchoas |
| Carnes | Vacuno, cerdo, cordero, pollo, pavo, embutidos |
| Verduras y otros | Palta, cilantro, champiñones, cebolla cruda, pimentón, picante, coco |
| Alergias e intolerancias | Maní y frutos secos, lácteos, gluten, huevo |
| Alcohol en la cocción | Vino o cerveza en la receta |

Cada receta lleva etiquetas de sus ingredientes y marca cuáles son principales y cuáles secundarios (por ejemplo, la palta de unas fajitas se sirve aparte). Algunas recetas traen una variante: pollo en vez de camarones, o pico de gallo en vez de guacamole.

### Cómo se decide cada receta

Diagrama del original («Una alergia siempre saca la receta; lo demás lo decide la pareja»), como árbol de decisión por receta:

1. ¿Alguno es alérgico a un ingrediente? **Sí → Fuera.** No → paso 2.
2. ¿Alguno no lo come o lo tolera poco? **No → Para los dos** (sale tal cual). Sí → paso 3.
3. ¿El ingrediente es secundario o la receta tiene variante? **Sí → Con ajuste** (sale con variante o aviso). No → paso 4.
4. ¿Qué decidió la pareja en ese conflicto? **Dejarla → Con ajuste. Quitarla → Fuera.**

La ruleta solo usa recetas «Para los dos» y «Con ajuste». En la ficha, una receta con ajuste dice qué cambia y para quién.

### Conflictos al crear la pareja

Cuando a uno le gusta algo que el otro no come o tolera poco, la app lo muestra como conflicto y deja elegir, con el número de recetas que afecta cada opción:

- **Quitar esas recetas:** no sale nada con ese ingrediente.
- **Dejarlo solo donde es secundario:** salen las recetas donde se puede servir aparte o cambiar.
- **Dejar todas:** salen todas; si hay variante, quien no lo come usa la variante.

Ejemplo: a uno le encanta la palta y el otro la tolera un poco. Eligen «Dejarlo solo donde es secundario»: salen las fajitas con palta aparte, pero no el poke de salmón con palta.

Las alergias no aparecen como conflicto, porque siempre sacan la receta. Las decisiones se pueden cambiar después desde el perfil de pareja.

## Mapa de mundos y desbloqueo

El juego tiene 6 mundos. Chile en casa y Fiestas están abiertos desde el inicio; Italia, México y Asia se abren en cadena al completar 3 recetas del mundo anterior, y el Mundo Chef se abre con 3 mundos completos.

Diagrama del original («Chile en casa abre el mapa y el Mundo Chef corona el juego»):

- Chile en casa (12 recetas, abierto) → *3 recetas* → Italia (12) → *3 recetas* → México (9) → *3 recetas* → Asia (9).
- Fiestas (9 recetas): abierto siempre; para ocasiones como Navidad, aniversario o cumpleaños.
- Mundo Chef (9 recetas de nivel chef): se abre con 3 mundos completos.
- Dentro de cada mundo: Fácil → *2 cocinadas* → Media → *2 cocinadas* → Chef.

Dentro de cada mundo, las recetas medias se abren al completar 2 fáciles y las chef al completar 2 medias. Nada se vuelve a bloquear. Un mundo cuenta como completo cuando la pareja cocinó todas las recetas que le quedan después del match.

## Las 60 recetas

El catálogo trae 60 recetas para dos, todas hechas con olla a presión y dos sartenes: 20 ya escritas (las de la ruleta navideña, hoy en `index.html`) y 40 nuevas por escribir. Veinte de las nuevas llevan mariscos, pescado o palta, así que cada pareja ve menos de 60 según su match; a nosotros nos quedarían unas 40. Cada una trae su menú completo (acompañamiento, ensalada y postre).

### Recetas listas (20)

Los niveles se reasignaron para que cada mundo tenga recetas de los tres niveles.

| Mundo | Receta | Nivel | Equipo |
| --- | --- | --- | --- |
| Chile en casa | Carne mechada con arroz graneado | Fácil | Olla y sartenes |
| Chile en casa | Plateada a la olla con puré | Fácil | Olla y sartenes |
| Chile en casa | Pollo a la mostaza y miel | Fácil | Olla y sartenes |
| Chile en casa | Pollo a la cerveza | Media | Olla y sartenes |
| Chile en casa | Chuletas de cerdo con manzana | Media | Olla y sartenes |
| Chile en casa | Pechuga rellena de jamón y queso | Media | Olla y sartenes |
| Chile en casa | Lomo de cerdo en salsa de ciruelas | Chef | Olla y sartenes |
| Chile en casa | Lomo vetado con mantequilla de ajo | Chef | Sartenes |
| Italia | Spaghetti con albóndigas | Fácil | Olla y sartenes |
| Italia | Fettuccine Alfredo con pollo | Fácil | Olla y sartenes |
| Italia | Risotto de champiñones | Media | Olla y sartenes |
| Italia | Osobuco con polenta cremosa | Media | Olla y sartenes |
| México | Fajitas de pollo | Fácil | Sartenes |
| Asia | Pollo teriyaki con arroz | Fácil | Sartenes |
| Asia | Pollo al curry suave | Media | Sartenes |
| Asia | Lomo saltado | Media | Olla y sartenes |
| Fiestas | Costillar BBQ con papas doradas | Fácil | Olla y sartenes |
| Fiestas | Pollo al champiñón | Fácil | Sartenes |
| Fiestas | Estofado al vino tinto | Media | Olla y sartenes |
| Fiestas | Trutro de pavo a la naranja | Media | Olla y sartenes |

### Recetas nuevas sin mariscos, pescado ni palta (20)

| Mundo | Receta | Nivel | Equipo |
| --- | --- | --- | --- |
| Italia | Pasta carbonara con ensalada verde | Fácil | Olla y sartenes |
| Italia | Pollo saltimbocca con puré | Media | Sartenes |
| Italia | Ñoquis caseros con ragú | Chef | Olla y sartenes |
| Italia | Ravioles caseros de ricotta y espinaca | Chef | Olla y sartenes |
| México | Tacos de carne mechada | Fácil | Olla y sartenes |
| México | Chili con carne | Media | Olla a presión |
| México | Enchiladas de pollo en sartén | Media | Sartenes |
| México | Carnitas con tortillas caseras | Chef | Olla y sartenes |
| México | Birria de res a la olla | Chef | Olla y sartenes |
| Asia | Arroz chaufa de cerdo | Fácil | Sartenes |
| Asia | Gyozas caseras de cerdo | Chef | Sartenes |
| Asia | Ramen con cerdo chashu (caldo sin pescado) | Chef | Olla y sartenes |
| Fiestas | Medallones de lomo a la pimienta | Chef | Sartenes |
| Fiestas | Pierna de cordero a la olla con hierbas | Chef | Olla y sartenes |
| Mundo Chef | Pollo Kiev con puré | Chef | Olla y sartenes |
| Mundo Chef | Panqueques de pollo y champiñones con salsa blanca | Chef | Sartenes |
| Mundo Chef | Asado de tira braseado con reducción de vino | Chef | Olla y sartenes |
| Mundo Chef | Empanadas de pino fritas con masa casera | Chef | Sartenes |
| Mundo Chef | Lomo liso en salsa de vino tinto con papas fondant | Chef | Sartenes |
| Mundo Chef | Baos de cerdo al vapor | Chef | Olla y sartenes |

### Recetas nuevas con mariscos, pescado o palta (20)

La columna Contiene muestra lo que el cuestionario puede filtrar. Todas las recetas llevan estas etiquetas completas en la app.

| Mundo | Receta | Nivel | Equipo | Contiene |
| --- | --- | --- | --- | --- |
| Chile en casa | Churrasco italiano casero | Fácil | Sartenes | Palta |
| Chile en casa | Salmón a la plancha con papas y ensalada chilena | Fácil | Olla y sartenes | Pescado (salmón) |
| Chile en casa | Machas a la parmesana en sartén | Media | Sartenes | Mariscos (machas), lácteos |
| Chile en casa | Caldillo de congrio | Media | Olla a presión | Pescado (congrio) |
| Italia | Linguine con salmón y crema | Fácil | Olla y sartenes | Pescado (salmón), lácteos |
| Italia | Spaghetti con almejas | Media | Olla y sartenes | Mariscos (almejas), vino |
| Italia | Risotto de camarones | Media | Olla y sartenes | Mariscos (camarones), vino |
| Italia | Fritto misto de calamares y camarones | Chef | Sartenes | Mariscos (calamar, camarones) |
| México | Ceviche de pescado con tostadas y guacamole | Fácil | Sartenes | Pescado crudo, palta |
| México | Tacos de pescado con salsa de palta | Media | Sartenes | Pescado blanco, palta |
| México | Tacos de camarón al ajillo | Media | Sartenes | Mariscos (camarones) |
| Asia | Poke bowl de salmón con palta | Fácil | Olla y sartenes | Pescado crudo (salmón), palta |
| Asia | Pad thai con camarones | Media | Sartenes | Mariscos (camarones), salsa de pescado, maní |
| Asia | Rolls de sushi caseros | Chef | Olla y sartenes | Pescado crudo, palta (secundaria) |
| Fiestas | Langostinos al ajillo con pan tostado | Fácil | Sartenes | Mariscos (langostinos) |
| Fiestas | Salmón glaseado con miel y mostaza | Fácil | Sartenes | Pescado (salmón) |
| Fiestas | Paila marina para dos | Media | Olla a presión | Mariscos (choritos, almejas), pescado |
| Mundo Chef | Pulpo a la gallega con papas | Chef | Olla a presión | Mariscos (pulpo) |
| Mundo Chef | Risotto negro de calamar | Chef | Olla y sartenes | Mariscos (calamar), vino |
| Mundo Chef | Ceviche nikkei de reineta | Chef | Sin cocción | Pescado crudo (reineta) |

## Medallas y logros

Hay 18 medallas. Se ganan una sola vez, quedan para siempre y ninguna depende de cocinar seguido. Las de mundo cuentan solo las recetas que la pareja tiene disponibles.

| Medalla | Cómo se gana |
| --- | --- |
| Primera cena | Completar la primera receta |
| Ruleta valiente | Aceptar la primera receta que salió, sin volver a girar, 5 veces |
| Maestros de la olla | Completar 5 recetas en olla a presión |
| Dulce final | Completar 5 postres (5 cenas completas, con postre incluido) |
| Cena perfecta | Los dos califican una cena con 5 estrellas |
| Álbum de fotos | Subir foto en 10 cenas |
| Cambio de roles | Cocinar con roles sorteados 3 veces, alternando quién es chef |
| Retadores | Cumplir 5 retos |
| Trotamundos | Completar al menos una receta en cada mundo abierto |
| Chile en casa | Completar todas las recetas de Chile en casa |
| Nonna aprobada | Completar todas las recetas de Italia |
| ¡Qué rico, compadre! | Completar todas las recetas de México |
| Palillos de oro | Completar todas las recetas de Asia |
| Anfitriones | Completar todas las recetas de Fiestas |
| Primer chef | Completar la primera receta de nivel chef |
| Estrella Michelin casera | Completar todas las recetas del Mundo Chef |
| Media centena de estrellas | Juntar 50 estrellas |
| Ruleta completa | Completar todas las recetas disponibles para la pareja |

## Roles y retos en pareja

Después de aceptar la receta, la app pregunta «¿Sorteamos roles?». Es opcional: si aceptan, la ruleta reparte los roles entre los dos y propone un reto. Cumplir el reto da 1 estrella extra; lo confirman los dos al cerrar la cena.

**Roles** (se reparten dos por persona)

- **Chef:** cocina el plato principal y manda en la cocina.
- **Ayudante:** pica, mide, lava y tiene todo listo para el chef.
- **Repostero:** prepara el postre y la ensalada.
- **Ambientador:** pone la mesa, elige la música y sirve.

**Retos**

- Cena sin celulares: solo se usan para la receta.
- Emplatado de restaurante: sacar una foto digna de carta.
- Brindis con un recuerdo: cada uno cuenta una anécdota de la pareja.
- Mesa especial: vela, mantel o flores.
- Chef a ciegas: el ayudante no puede ver la receta; el chef le dicta cada paso.
- Silencio de cocina: los primeros 15 minutos se cocina sin hablar, solo con gestos.
- Toque secreto: cada uno agrega un ingrediente sorpresa al postre y el otro adivina cuál es.
- Playlist del primer año: música de cuando se conocieron.

## Pantallas de la app

El estilo visual es «Mesa lúdica» (blanco, verde azulado, mantequilla y coral, con modo oscuro), con ilustraciones propias para cada plato. Las pantallas dibujadas están en `docs/pantallas/` (ver su README).

| Pantalla | Qué se ve y qué se hace |
| --- | --- |
| Bienvenida e ingreso | Entrar con correo (código de un solo uso, sin contraseña) |
| Cuestionario de gustos | Cada persona marca por grupo y por detalle: me encanta, como, tolero un poco, no como o soy alérgico |
| Crear o unirse a pareja | Uno crea la pareja y recibe un código de 6 letras; el otro lo ingresa |
| Conflictos de pareja | Lo que a uno le gusta y el otro no come, con 3 opciones y cuántas recetas afecta cada una |
| Perfil de pareja | Nombres, gustos de cada uno, decisiones de conflictos, equipo de cocina y cuántas recetas les quedan |
| Mapa de mundos | Los 6 mundos, cuáles están abiertos, estrellas por mundo y qué falta para abrir el siguiente |
| Mundo | La ruleta del mundo y las recetas por nivel: completadas, disponibles y bloqueadas |
| Ficha de receta | Ilustración, menú completo, tiempo, equipo, ingredientes y el ajuste si lo tiene; botones «Girar otra vez» y «¡Esta va!» |
| Roles y reto | Segunda ruleta opcional con el reparto de roles y el reto |
| Cocina | Paso a paso con pasos que se marcan, temporizadores y lista de compras compartida |
| Cierre de cena | Nota de 1 a 5 de cada uno, comentario corto, foto opcional, reto cumplido o no; muestra estrellas, medallas y desbloqueos nuevos |
| Álbum y medallas | Las cenas como tarjetas con foto, fecha y notas de los dos; la vitrina de medallas ganadas y por ganar |

## Pareja, cuentas y sincronización

Cada persona tiene su cuenta y su celular, pero el progreso pertenece a la pareja: lo que marca uno lo ve el otro al instante.

**Cómo se vinculan**

1. Cada uno entra con su correo y un código de un solo uso que le llega ahí.
2. Uno crea la pareja y la app le muestra un código de 6 letras.
3. El otro ingresa ese código y quedan vinculados. Una persona pertenece a una sola pareja.

Al vincularse, la app cruza los cuestionarios de los dos y muestra los conflictos para resolverlos juntos (ver Gustos y match de pareja). Si alguien cambia sus gustos después, el match se recalcula y los conflictos nuevos aparecen en el perfil.

**Qué se comparte en vivo**

- Recetas completadas, estrellas, medallas y mundos abiertos.
- La receta en curso: qué salió en la ruleta, los roles y el reto.
- Los pasos marcados y la lista de compras, para cocinar o comprar cada uno desde su celular.
- Las notas, comentarios y fotos del álbum.

**Qué queda en cada celular**

- Los temporizadores: suenan en el celular donde se iniciaron.
- Preferencias de pantalla, como el sonido de la alarma.

**Privacidad:** cada pareja solo puede leer sus propios datos y fotos. Lo garantizan las reglas de acceso de la base de datos, no solo la app.

## Tecnología

La web se hace en React + Vite + TypeScript y los datos viven en Supabase. La lógica del juego va en una carpeta aparte, sin pantallas, para llevarla tal cual a React Native.

Diagrama del original («La lógica del juego vive aparte, lista para la app de celular»):

- Dos celulares (navegador o app instalada) → **Prototipo web** (GitHub Pages o Vercel), que tiene dos capas: **Pantallas** (React + Vite: mapa, ruleta, cocina, álbum y medallas) que usan la **Lógica del juego** (TypeScript: recetas, match, desbloqueos y medallas; sin pantallas, se reutiliza tal cual).
- El prototipo web lee y guarda en **Supabase** (plan gratuito): Cuentas (ingreso con correo y código único), Base de datos (pareja y cenas; cada pareja ve lo suyo), Tiempo real (lo que marca uno lo ve el otro) y Fotos (álbum de cenas, privadas por pareja).
- Después: **App React Native** (iOS y Android, con pantallas nuevas) que reutiliza la lógica del juego y usa el mismo Supabase.

- **Pantallas:** React + Vite, con rutas por pantalla. Se instala en el celular como PWA.
- **Lógica del juego:** TypeScript puro, con pruebas automáticas para el match de pareja, desbloqueos, estrellas y medallas.
- **Recetas:** archivos de datos versionados en el repositorio, no en la base de datos, para revisarlas y corregirlas fácil. Cada receta trae sus etiquetas de ingredientes, cuáles son principales y sus variantes.
- **Supabase:** cuentas por correo, tablas de pareja, miembros, gustos, decisiones de conflictos, cenas y calificaciones, cambios en tiempo real y fotos en almacenamiento privado.
- **Publicación:** GitHub Pages (ya funciona) o Vercel (enlaces de prueba por cada cambio).

## Plan por fases

Son 4 fases y cada una termina con una prueba real: cocinar con la app. Se pasa a la siguiente solo si se cumple el criterio.

| Fase | Qué incluye | Criterio para pasar a la siguiente |
| --- | --- | --- |
| 1 · Base del juego | React + Vite, las 20 recetas, mapa y niveles, ruleta y cocina, en un celular | 3 cenas jugadas |
| 2 · Pareja en línea | Cuentas en Supabase, código de pareja, sincronización, notas de los dos, fotos y álbum | Los 2 celulares sincronizan bien |
| 3 · Juego completo | Medallas, roles y retos, 40 recetas nuevas, cuestionario y match | Unas semanas jugando y nos sigue gustando |
| 4 · App de celular | React Native (Expo), misma lógica, mismo Supabase, tiendas si se abre | — |

La fase 1 no necesita Supabase, así que puede partir de inmediato. La cuenta de Supabase hace falta desde la fase 2.

## Preguntas abiertas

- [ ] ¿Las 40 recetas nuevas de las tablas les gustan, o cambiamos alguna?
- [ ] ¿Las recetas del Mundo Chef son lo bastante desafiantes sin volverse difíciles de más?
- [ ] ¿La app sugiere un postre fijo por menú o el postre también se sortea?
- [ ] ¿Qué retos sacamos o agregamos?
- [ ] ¿Queremos poder agregar recetas propias desde la app, o el catálogo lo definimos nosotros?
- [ ] ¿Publicamos en Vercel (con enlaces de prueba) o seguimos en GitHub Pages?
- [ ] Crear la cuenta gratuita de Supabase (la crea el dueño del proyecto; después se configura el resto).
- [ ] ¿El cuestionario ofrece dietas completas (vegetariana, vegana)? Hoy el catálogo casi no tiene recetas para eso.
- [ ] ¿Qué tanto más seguido salen las recetas con algo que «me encanta»?
- [ ] ¿Qué aviso llevan las alergias? Por ejemplo, que la app no reemplaza consejo médico y no controla trazas en los ingredientes que compran.
