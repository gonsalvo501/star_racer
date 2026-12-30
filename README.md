# VX-47 Kestrel — Juego de galaxia

**Jugar en la web: https://gonsalvo501.github.io/star_racer/**

Juego 3D en el navegador: pilota un interceptor de lujo con alas plegables en X por el
sector Aurelia. Circuito cronometrado de 10 puertas entre asteroides y planetas, dos
plataformas de aterrizaje (Aegis Spire y Helios Citadel), vuelo 6DOF con inercia,
mecanismo visible de alas (pivotes, actuadores hidráulicos con vástago que se extiende lo
exacto, engranajes sectoriales y mangueras dinámicas) y audio procedural con WebAudio.
Todo en un solo archivo, sin assets externos: la geometría, las texturas y el sonido se
generan por código. Three.js se carga desde CDN.

## Cómo abrirlo

- Doble clic en `index.html` (necesita internet la primera vez para cargar Three.js), o
- sírvelo con cualquier servidor estático, por ejemplo `python3 -m http.server` en esta
  carpeta y abre `http://localhost:8000`.

Pulsa **DESPEGAR · ACTIVAR AUDIO** para empezar (el botón también desbloquea el audio).

## Controles

| Acción | Teclado / ratón | Gamepad |
| --- | --- | --- |
| Empuje / freno | W / S | RT / LT |
| Alabeo (giro sobre el eje, 360°) | A / D | Stick derecho |
| Cabeceo y guiñada | Ratón o flechas | Stick izquierdo |
| Desplazamiento lateral | Q / E | — |
| Boost | Espacio | A |
| Alas Ataque X / Crucero plegadas | X | RB / X |
| Tren de aterrizaje | G | B |
| Cámara (persecución / cabina / órbita) | C | Y |
| Pausa | Esc o P | — |
| Reiniciar / otra vuelta | R | — |
| Silencio | M | — |

Modos de alas: **Ataque X** = más agilidad de giro y alabeo; **Crucero plegadas** = más
velocidad punta. El mejor tiempo del circuito se guarda en `localStorage`. En móvil hay
controles táctiles básicos.

## Estructura del código

Todo vive en `index.html`, con comentarios de sección en español:

- **Esqueleto paramétrico**: eje central x=0, secciones del fuselaje interpoladas, simetría
  por espejo de código y anclas nombradas. Toda pieza nace de una ancla; nada se coloca a ojo.
- **Nave**: fuselaje lujoso uniforme sin chapas (blanco perla satinado, grafito, un acento
  cian), cabina visor, alerones y timones activos, radiadores desplegables, toberas con
  vectorización, tren de aterrizaje retráctil.
- **Mecanismo de alas**: góndola-tambor con ranura-guía, brazo-pivote, actuadores
  hidráulicos con carrera real según el ángulo, engranajes 3.2:1 y mangueras Bézier dinámicas.
- **Vuelo**: física 6DOF con inercia, deriva, alabeo coordinado y diferencias por modo.
- **Galaxia**: estrellas con paralaje, nebulosas, 4 planetas procedurales con terminador
  día/noche (Aurelia anillado, Vespera oceánico, Kael lunar, Cryos glacial), cinturón de
  asteroides instanciado con rebote suave, 2 estaciones con plataforma, tráfico con estelas,
  circuito de 10 puertas cronometrado.
- **HUD y audio**: velocidad, empuje, boost, modo, brújula, radar, marcador de puerta;
  WebAudio multicapa (motor, viento, puertas, escudo, servos) sin archivos de sonido.

Presets de verificación por URL (para capturas): `?view=front|top|bottom|rear|side|rear_34|zoom_mechanism|zoom_cannon|zoom_wingroot|zoom_cockpit|zoom_tail|zoom_nose`,
`&wings=open|closed|mid`, `&static=1`.

## Cómo seguir modificándolo desde T3

1. Clona este repo y abre la carpeta en tu T3 Code.
2. Pídele a tu agente que trabaje sobre `index.html` manteniendo las reglas de diseño:
   esqueleto paramétrico con eje x=0 y espejo por código, juntas cerradas, transiciones
   carenadas, sin chapas ni remaches, un solo color de acento, y verificación con capturas
   (frontal y superior para simetría, zooms para juntas) antes de entregar.
3. Los prompts y especificaciones con los que se construyó están en `docs/`:
   `ESPECIFICACION-NAVE.md`, `PROMPT-MECANISMO-ALAS.md`, `PROMPT-JUEGO-GALAXIA.md`,
   `PROMPT-RONDA4.md` y `PROMPT-RONDA6.md`. Reutilízalos como plantilla: especificación
   exhaustiva primero, rondas de captura + autocrítica + corrección después.

## Estado

Jugable y verificado sin errores de consola: inicio, vuelo, boost, alas, tren, aterrizaje
en dos plataformas, circuito completo con récord persistente, pausa, gamepad y táctil.
Margen futuro: distorsión por calor en postproceso y aterrizaje planetario.
