# Ruleta & Sartén

Contexto del proyecto para Claude Code. Léelo antes de diseñar o programar.

## Qué hay hoy (MVP)

- `index.html`: la app actual, un solo archivo sin dependencias, publicada en GitHub Pages: https://danielgsaavedra.github.io/ruleta-cena-navidena/
- Hace esto: una ruleta de 20 menús para dos, la ficha del menú (plato, acompañamiento, ensalada, postre, ingredientes), el paso a paso con temporizadores, la lista de compras, y guarda la cena elegida. Todo vive en un solo celular (`localStorage`, claves `cena23:*`).
- Mantén el MVP funcionando hasta que la app nueva lo reemplace.

## Hacia dónde va

**Ruleta & Sartén** es un juego cooperativo de cocina para parejas: giran una ruleta, cocinan juntos la receta que sale y, al calificarla, suman estrellas, medallas y una página en su álbum de cenas. Primero es para una pareja (los dueños del proyecto); después se abre a otras parejas y se migra a una app de celular en React Native.

## Documentos de referencia

Son privados en claude.ai; pídele el acceso al dueño si no los puedes abrir.

- Documento de diseño del juego (fuente de verdad): https://claude.ai/artifact/ScvLkZyftaQAMykVswyJ9o
- Lienzo con las pantallas: https://claude.ai/artifact/Vu4RCu1XqwXAYR4W7smcE5
  - Página «MVP · camino feliz»: las 5 pantallas del MVP en el estilo nuevo, en claro y oscuro.
  - Páginas «Mesa lúdica · pantallas» y «Mesa lúdica · pantallas oscuras»: las 15 pantallas de la app completa.
  - Página «Direcciones visuales»: las 4 direcciones que se evaluaron.

## Decisiones tomadas

- **Stack del prototipo:** React + Vite + TypeScript para la web. La lógica del juego (recetas, match, desbloqueos, estrellas, medallas) va en TypeScript puro, sin pantallas, en una carpeta aparte (por ejemplo `src/game/`), con pruebas automáticas, para reutilizarla en React Native. Se instala como PWA.
- **Datos:** Supabase para cuentas (correo con código de un solo uso), pareja, gustos, decisiones de conflictos, cenas, calificaciones, tiempo real y fotos privadas por pareja. Las reglas de acceso de la base de datos garantizan que cada pareja solo lee lo suyo.
- **Recetas:** archivos de datos versionados en el repositorio, no en la base de datos.
- **Publicación:** GitHub Pages (ya funciona) o Vercel (enlaces de prueba por cambio); está por decidir.
- **Progreso:** una receta cuenta cuando la cocinan y cada uno la califica de 1 a 5 desde su celular, con foto opcional.
- **Estrellas por cena:** 1 por cocinarla, 1 si los dos la califican y 1 si cumplen el reto (máximo 3).
- **Ritmo:** ocasional y sin presión. No hay rachas que se rompan ni progreso que se pierda.

## El juego

- **Mapa de 6 mundos, 60 recetas:** Chile en casa (12), Italia (12), México (9), Asia (9), Fiestas (9), Mundo Chef (9). Veinte recetas llevan mariscos, pescado o palta y solo las ven las parejas que las comen.
- **Desbloqueo:** Chile en casa y Fiestas abiertos desde el inicio. Italia, México y Asia se abren en cadena al completar 3 recetas del mundo anterior. El Mundo Chef se abre con 3 mundos completos. Dentro de cada mundo, 2 recetas fáciles abren las medias y 2 medias abren las chef. Un mundo está completo cuando la pareja cocinó todas las recetas que le quedan después del match.
- **Ruleta:** solo salen recetas desbloqueadas y compatibles con la pareja; no se repite una receta hasta que salgan todas las del mundo.
- **Roles y retos:** después de aceptar la receta, una segunda ruleta opcional reparte roles (chef, ayudante, repostero, ambientador) y propone un reto.
- **18 medallas:** se ganan una vez y quedan para siempre; las de mundo cuentan solo las recetas disponibles para la pareja.

## Gustos y match de pareja

- **Cuestionario por persona** al crear la cuenta, primero por grupo (mariscos, pescados, carnes, verduras y otros, alergias, alcohol en la cocción) y luego por detalle (camarones, pulpo, ostras, palta, etc.).
- **Cinco respuestas:** me encanta, como, tolero un poco, no como, soy alérgico.
- **Cada receta** lleva etiquetas de ingredientes, marca cuáles son principales y cuáles secundarios, y puede traer variantes (por ejemplo, pollo en vez de camarones).
- **Resultado por receta:** «Para los dos», «Con ajuste» (variante o ingrediente aparte) o «Fuera». La ruleta usa las dos primeras.
- **Alergia:** saca siempre la receta; ningún acuerdo de pareja la devuelve.
- **Conflictos** (a uno le gusta algo que el otro no come): la pareja elige entre quitar esas recetas, dejarlo solo donde es secundario o dejar todas, viendo cuántas recetas afecta cada opción.

## Recetas: reglas de contenido

- Siempre para dos personas.
- Hechas con olla a presión y dos sartenes no muy grandes; sin horno.
- Ingredientes accesibles, sin productos caros (nada de trufas).
- Español de Chile en nombres e ingredientes (palta, choclo, porotos verdes, zapallo, posta negra, plateada, manjar).
- Cada receta es un menú completo: plato, acompañamiento, ensalada y postre, con ingredientes por parte y pasos con minutos para los temporizadores.

## Estilo visual: Mesa lúdica

Juguetón pero sobrio, con modo claro y oscuro. Tipografía: **Fredoka** (títulos y botones) y **Nunito** (texto). Botones tipo píldora, tarjetas con esquinas de 20 a 28 px, el botón principal con una sombra sólida abajo.

| Uso | Claro | Oscuro |
| --- | --- | --- |
| Fondo | `#FFFFFF` | `#14201D` |
| Tarjeta / superficie | `#E6F2EF`, `#F6FBFA` | `#1C2B27`, `#22332E` |
| Texto | `#23312B` | `#EEF5F2` |
| Texto secundario | `#5C6B64` | `#A9BDB6` |
| Botón principal (fondo / texto) | `#146B5E` / `#FFFFFF` | `#3FB39E` / `#0B1F1B` |
| Sombra del botón | `#0E4A41` | `#1E6F61` |
| Acento de texto | `#146B5E` | `#5FC7B2` |
| Mantequilla | `#F4C95D` | `#F4C95D` |
| Coral | `#E07A5F` | `#E07A5F` |
| Barra de progreso (pista) | `#DCEBE7` | `#2A403A` |

- Todo texto debe tener contraste de al menos 4,5:1 (texto oscuro sobre coral y mantequilla).
- Íconos de trazo, nunca emojis. Objetivos táctiles de 44 px o más.

## Fases

1. **Base del juego:** React + Vite, las 20 recetas actuales, mapa y niveles, ruleta y cocina, en un celular. Pasa a la fase 2 tras jugar 3 cenas.
2. **Pareja en línea:** cuentas en Supabase, código de pareja, sincronización, notas de los dos, fotos y álbum. Pasa a la fase 3 cuando los dos celulares sincronizan bien.
3. **Juego completo:** medallas, roles y retos, 40 recetas nuevas, cuestionario y match. Pasa a la fase 4 tras unas semanas jugando, si les sigue gustando.
4. **App de celular:** React Native con Expo, la misma lógica y el mismo Supabase; tiendas si se abre a otras parejas.

## Cómo trabajar en este repositorio

- Textos de la app en español de Chile.
- El dueño prefiere refinar con preguntas antes de desarrollar: ante una decisión de producto que no esté aquí, pregunta.
- No subas claves ni secretos de Supabase al repositorio.
