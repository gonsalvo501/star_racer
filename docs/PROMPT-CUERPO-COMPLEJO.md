# Prompt para Neon: cuerpo complejo por piezas, morro que encaje

Trabaja sobre el juego en `~/workspace/prueba-3d-neon/juego-galaxia/index.html`
(la nave vive ahí; mantén juego, controles, galaxia y HUD funcionando igual).
Mantén esqueleto paramétrico, espejo por código, mecanismo de alas visible y estética
sofisticada sin chapas. Esto es una corrección de diseño del CUERPO, exigida por el usuario:

## El fallo que vio el usuario
1. El cuerpo de la nave es UNA SOLA FORMA lisa, un tubo-gota con alas. Quiere algo COMPLEJO:
   un cuerpo construido por piezas con función, como una máquina de lujo de verdad.
2. En el morro hay una pieza que no encaja: la cuña/espina negra sobre el morro termina
   de golpe y no funde con el fuselaje; se lee como una pieza pegada encima.

## Lo que debe ser el cuerpo ahora
Construye el fuselaje como un conjunto de módulos integrados, cada uno con función y con
transición carenada al siguiente, nada de tubo único:
- Morro sensorial: punta con sensores y sonda integrada, sección que cambia de forma
  (de filo a óvalo) con carenados laterales que nacen del fuselaje, sin cuñas pegadas.
  La espina dorsal negra actual desaparece o se convierte en un canal rehundido continuo
  que recorre el lomo desde el morro hasta la cola, con bordes fundidos, no una pieza encima.
- Bloque de cabina: visor integrado en una estructura con montantes finos, carenado trasero
  que fluye hacia la espina, tomas de aire laterales con labio suave y rejilla oscura.
- Sección central de sistemas: lomo con radiadores desplegables, compuertas de mantenimiento
  con líneas de corte finas, abultamientos laterales de tanques con forma de gota que se
  funden con el fuselaje, quilla ventral con sensor y tren retráctil integrado.
- Bloque de propulsión trasero: carenados de motor que envuelven las toberas, aletas de
  refrigeración, estabilizadores con perfil aerodinámico, vectorización visible.
- Cada módulo se distingue por forma y por un cambio sutil de material (perla, grafito,
  metal cepillado, cristal), pero todo fluye: ninguna arista viva sin chaflán, ninguna
  pieza clavada, ninguna superficie que se corte de golpe contra otra.
- Detalle fino funcional: antenas integradas en carenados, luces, sensores en burbujas
  pequeñas, conductos que siguen la superficie fundidos con ella, no tubos pegados.
- Complejo NO significa chapas: cero remaches, cero placas, cero hollín. Complejidad de
  formas y módulos, acabado de producto de lujo.

## Verificación obligatoria (capturas 1440x900 miradas por ti)
Tres cuartos delantero, tres cuartos trasero, lateral, superior, frontal, zoom del morro
(la pieza que no encajaba debe haber desaparecido como problema), zoom de la sección
central y zoom de la cola. Comprueba: cuerpo legible como módulos con función, transiciones
fundidas en cada unión, simetría y cabina centrada, mecanismo de alas intacto, juego sigue
funcionando sin errores de consola (prueba de vuelo con boost y una puerta).
Itera rondas hasta que el cuerpo ya no se lea como una sola forma.
