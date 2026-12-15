# Pantallas de Ruleta & Sartén (estilo Mesa lúdica)

Diseños de referencia exportados del lienzo de diseño (https://claude.ai/artifact/Vu4RCu1XqwXAYR4W7smcE5). Cada pantalla viene en dos archivos:

- **`.png`:** captura a 390 × 844 px (escala 2x). Es la referencia visual: la app debe verse igual.
- **`.dc.html`:** el código del diseño, con todos los estilos en línea (colores, tamaños, espacios, radios, fuentes). Úsalo para sacar los valores exactos. Se puede abrir en el navegador.

Sobre los `.dc.html`:

- **Envoltorio de la herramienta de diseño:** `<x-dc>`, `<helmet>`, el `<script type="text/x-dc">` y `support.js` vienen de ahí. Ignóralos.
- **Qué copiar:** el aspecto, no la estructura. La app se escribe como componentes de React, con los colores como variables (tokens) y modo claro y oscuro.
- **Datos de ejemplo:** D y P (la pareja de prueba), notas, códigos, fechas y números. En la app vienen de los datos reales.
- **Enlaces:** los `<a href>` entre archivos muestran el flujo de navegación.
- **Modo oscuro:** cada pantalla tiene su versión `…Oscuro`.

## MVP · camino feliz (`mvp/`)

Lo que hace hoy `index.html`, en el estilo nuevo: sin cuentas, pareja, mundos ni medallas, y todo en un solo celular. Es la referencia para reescribir el MVP en React.

| # | Pantalla | Claro | Oscuro | Lleva a |
| --- | --- | --- | --- | --- |
| 1 | Girar la ruleta (20 menús) | [png](mvp/MvpInicio.png) · [html](mvp/MvpInicio.dc.html) | [png](mvp/MvpInicioOscuro.png) | 2 |
| 2 | Ver el menú que salió | [png](mvp/MvpFicha.png) · [html](mvp/MvpFicha.dc.html) | [png](mvp/MvpFichaOscuro.png) | «Girar otra vez» → 1 · «¡Esta va!» → 3 |
| 3 | Cocinar paso a paso (temporizadores) | [png](mvp/MvpPasos.png) · [html](mvp/MvpPasos.dc.html) | [png](mvp/MvpPasosOscuro.png) | pestaña → 4 · volver → 1 |
| 4 | Lista de compras | [png](mvp/MvpCompras.png) · [html](mvp/MvpCompras.dc.html) | [png](mvp/MvpComprasOscuro.png) | pestaña → 3 |
| 5 | Volver a la cena elegida (al reabrir la app) | [png](mvp/MvpVuelta.png) · [html](mvp/MvpVuelta.dc.html) | [png](mvp/MvpVueltaOscuro.png) | receta → 3 · seguir girando → 2 |

## App completa (`app/`)

Las 15 pantallas de la visión completa (fases 1 a 3 del plan). El menú de abajo (Mapa, Ruleta, Álbum, Medallas, Pareja) está en las pantallas principales.

| # | Pantalla | Archivo base | Fase |
| --- | --- | --- | --- |
| 1 | Ingreso con correo | `app/Ingreso` | 2 |
| 2 | Código de un solo uso | `app/Codigo` | 2 |
| 3 | Cuestionario de gustos | `app/Gustos` | 3 |
| 4 | Formar pareja (código de 6 letras) | `app/Pareja` | 2 |
| 5 | Conflictos de pareja | `app/Conflictos` | 3 |
| 6 | Mapa de mundos | `app/Mapa` | 1 |
| 7 | Mundo y ruleta | `app/Ruleta` | 1 |
| 8 | Ficha de receta | `app/Ficha` | 1 |
| 9 | Roles y reto | `app/Roles` | 3 |
| 10 | Cocina paso a paso | `app/Cocina` | 1 |
| 11 | Lista de compras (en vivo con la pareja) | `app/Compras` | 1 (en vivo: 2) |
| 12 | Cierre de cena (calificar, foto, reto) | `app/Cierre` | 2 |
| 13 | Álbum de cenas | `app/Album` | 2 |
| 14 | Medallas | `app/Medallas` | 3 |
| 15 | Perfil de pareja | `app/Perfil` | 2 |

Cada archivo base tiene `.png` y `.dc.html`, y su versión oscura `…Oscuro.png` / `…Oscuro.dc.html`; por ejemplo, `app/Mapa.png`, `app/Mapa.dc.html`, `app/MapaOscuro.png`.

## Recorrido principal

Ingreso → Código → Gustos → Pareja → Conflictos → Mapa → Ruleta → Ficha → Roles → Cocina ⇄ Compras → Cierre → Álbum. Medallas y Perfil se abren desde el menú de abajo.

## Tokens de diseño

Los colores, fuentes y reglas de contraste están en la sección «Estilo visual: Mesa lúdica» del `CLAUDE.md` en la raíz del repositorio.
