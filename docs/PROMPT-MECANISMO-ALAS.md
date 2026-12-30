# Prompt para Neon: mecanismo visible de alas plegables en X

Trabaja sobre `~/workspace/prueba-3d-neon/nave2.html`, manteniendo el esqueleto paramétrico
(eje x=0, espejo por código, anclas), la estética sofisticada uniforme (blanco perla satinado,
grafito, un acento cian, sin chapas ni remaches) y todo lo ya corregido.

## El mecanismo (esto es el centro de la tarea)
Ahora mismo las alas salen del cuerpo sin que se entienda cómo se mueven. Quiero un mecanismo
mecánico VISIBLE y creíble que conecte las cuatro alas al fuselaje y que permita juntarlas
(plegadas, paralelas, modo crucero/aterrizaje) o abrirlas en X (modo ataque), animado con la
tecla [X] como hasta ahora, pero con la mecánica a la vista:

- Por cada lado, una góndola-mecanismo integrada en el flanco del fuselaje: carcasa grafito
  con forma de tambor/caja de engranajes, con una ranura-guía curva visible por la que se
  desplaza el brazo de cada ala al abrir/cerrar.
- Cada ala nace de un brazo-pivote corto y robusto que sale de la góndola: eje de rotación
  horizontal longitudinal (paralelo al fuselaje) bien definido, con disco de pivote, collar
  y tornillería fina de diseño (no remaches de chapa: pernos hexagonales pequeños y limpios,
  propios de maquinaria premium).
- Actuadores hidráulicos visibles: por cada ala, un cilindro hidráulico (camisa grafito +
  vástago cromado brillante) anclado entre la góndola y el brazo del ala, que se extiende y
  se recoge de verdad durante la animación, siguiendo la geometría: el vástago entra y sale
  de la camisa la cantidad exacta que exige el ángulo del ala. Rótulas esféricas en ambos
  extremos del actuador.
- Engranaje sectorial o cremallera parcial visible en la base de cada brazo, que gira con el
  ala, con dientes finos y limpios.
- Cables y mangueras hidráulicas flexibles desde la góndola al brazo, que se curvan con el
  movimiento sin atravesar piezas ni quedar rígidos como palos.
- Todo espejado por código: defines el mecanismo de estribor una vez y lo reflejas.
  Las alas superiores e inferiores de cada lado se mueven en sentidos opuestos y simétricos,
  sincronizadas, con easing mecánico (arranque suave, velocidad constante, frenada suave,
  leve asentamiento final como maquinaria pesada, sin rebote de juguete).
- Estados: X abierta (diedro ±18° como ahora) y plegadas (alas casi paralelas horizontales,
  diedro ~±2°, juntas). La animación dura unos 2,5 segundos. Durante el movimiento, ninguna
  pieza atraviesa otra: comprueba colisiones brazo-góndola y ala-fuselaje en ángulos
  intermedios (9°, 4°).
- Detalle de diseño: línea cian fina en el borde de la ranura-guía que se ilumina durante el
  movimiento y se apaga al terminar; pequeña luz de estado en la góndola que cambia al
  completar el despliegue. Sin texto ni HUD nuevo salvo el rótulo existente.

## Verificación obligatoria (mírala tú en capturas 1440x900)
1. Tres cuartos con alas en X: mecanismo visible y legible.
2. Tres cuartos con alas plegadas: juntas y paralelas, mecanismo en su otra posición,
   vástagos en la extensión contraria.
3. Zoom del mecanismo de un lado en X y otro plegado: pivote, actuador, engranaje y
   mangueras sin huecos, sin piezas clavadas, sin atravesarse.
4. Frontal en X y frontal plegadas: simetría perfecta en ambos estados.
5. Un fotograma a mitad de animación: sin colisiones.
Si algo falla, corrige y repite. Entrega las capturas y explica cómo funciona el mecanismo.
