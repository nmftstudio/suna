# Suna · jardín zen de arena

Un jardín zen (karesansui) para armar y contemplar en el navegador. Se rastrilla la arena con el dedo, se apoyan piedras, un Buda, fuentes de agua y un cuenco, y se puede dejar todo en silencio con una guía de respiración.

Un archivo, sin instalación ni servidor. Hecho por [NMFT Studio](https://nmft.ar).

## Qué se puede hacer

- **Rastrillar la arena.** El rastrillo (5 púas), el dedo (un solo surco) y la herramienta de alisar. Los surcos tienen relieve, con luz y sombra.
- **Colocar objetos.** Piedras (cada una con forma, tamaño y musgo distintos), un Buda sentado en 3D, fuentes con agua que ondula y un cuenco tibetano.
- **Anillos automáticos.** Al apoyar un objeto, se dibujan alrededor los círculos concéntricos que se rastrillan en un jardín real.
- **Mover y quitar.** Con "Mover" se arrastra cualquier objeto. "Quitar" borra el seleccionado, y también funcionan las teclas Suprimir y Retroceso.
- **Sonido.** Viento suave, agua que sube con cada fuente, el roce del rastrillo según la velocidad y el cuenco, que suena al tocarlo. El audio arranca con el primer toque y se silencia con el botón "Sonido".
- **Respirar.** Oculta la interfaz y muestra un aro que guía la respiración: 4 segundos inhalando y 6 exhalando. Se sale tocando la pantalla o con Escape.
- **Guardado automático.** El jardín (arena y objetos) se guarda en el navegador y se recupera al volver.
- **Vaciar.** Borra todo, con confirmación en dos pasos.

## Controles

| Herramienta | Qué hace |
| --- | --- |
| Rastrillo | Arrastrá para dibujar 5 surcos paralelos |
| Dedo | Arrastrá para dibujar un surco simple |
| Alisar | Pasá el dedo para borrar surcos |
| Piedra, Buda, Fuente, Cuenco | Tocá la arena para colocar el objeto |
| Mover | Arrastrá un objeto. Tocá el cuenco para hacerlo sonar |
| Quitar | Elimina el objeto seleccionado |

## Cómo usarlo

Abrí `suna.html` en un navegador moderno (Chrome, Edge, Firefox o Safari, en escritorio o celular). No necesita build ni dependencias locales.

Para publicarlo en GitHub Pages, renombrá el archivo a `index.html`, subilo al repositorio y activá Pages desde *Settings → Pages*.

## Tecnología

- **HTML, CSS y JavaScript puros** en un solo archivo.
- **Canvas 2D** para la arena, los surcos, las piedras, la fuente y el cuenco. El lienzo interno es de 1000 × 630 px y se escala al tamaño de la pantalla.
- **Three.js r128** (desde cdnjs) para el Buda. Se modela con geometría procedural (base de loto, torso con pliegues, brazos, rostro y rizos), se renderiza **una sola vez** a un sprite y se dibuja sobre la arena, así que no pesa en el celular.
- **Web Audio API** para el sonido, todo sintetizado (ruido filtrado y osciladores), sin archivos de audio.
- **Pointer Events** para mouse y táctil con el mismo código.
- **localStorage** (clave `suna-v1`) para guardar los objetos y la arena.

## Detalles de diseño

- Si Three.js no carga o el dispositivo no tiene WebGL, el Buda se dibuja con una versión 2D de respaldo.
- La interfaz se adapta al modo claro u oscuro del sistema. La caja de arena mantiene siempre su aspecto.
- Respeta `prefers-reduced-motion`: se detienen las ondas del agua y el aro de respiración deja de escalar.
- Los botones tienen foco visible para navegación con teclado.

## Estructura

```
suna.html   # toda la aplicación (HTML + CSS + JS)
README.md
```

## Limitaciones conocidas

- El guardado depende de `localStorage`. En navegación privada o con el almacenamiento bloqueado, el jardín no se conserva.
- Al mover un objeto, los anillos de arena que dejó quedan en su lugar, y se limpian con la herramienta de alisar.
- El Buda es un sprite fijo: no rota ni cambia con la luz de la escena.

## Ideas para seguir

- Linterna de piedra, bonsái o arbusto podado.
- Rotar y escalar objetos, y deshacer el último trazo.
- Rastrillo con patrones (olas, espirales).
- Exportar el jardín como imagen.
- Distintos materiales para el Buda (piedra, bronce, musgo).

---

Hecho en Calamuchita, Córdoba, Argentina · [nmft.ar](https://nmft.ar)
