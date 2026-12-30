# Prompt maestro para Neon: de maqueta a juego de galaxia, diseño complejo y lujoso

Trabaja sobre `~/workspace/prueba-3d-neon/nave2.html` y conviértelo en un JUEGO completo y
funcional en el navegador: pilotar la nave por una galaxia. Tienes presupuesto de uso largo
(la ventana de 5 horas de cuota): NO entregues a la primera. Itera en rondas, cada ronda con
captura, autocrítica escrita y mejora concreta, hasta agotar el presupuesto o hasta que el
resultado sea impecable. Prioriza en este orden: 1) diseño de la nave, 2) vuelo y controles,
3) mundo/galaxia, 4) efectos y acabado, 5) pulido final y rendimiento.

## La nave: compleja, lujosa, aerodinámica, sin chapas
Mantén el esqueleto paramétrico (eje x=0, espejo por código, anclas) y el mecanismo visible
de alas en X plegables. Pero el diseño debe subir de nivel: no una sola forma lisa, sino un
objeto complejo y lujoso, completamente aerodinámico, como un yate espacial de alta gama:
- Formas compuestas: fuselaje con curvas continuas tipo gota alargada, carenados que fluyen
  unos dentro de otros sin cortes, entradas de aire integradas con labios suaves, quilla
  ventral elegante, estabilizadores y superficies de control con perfil aerodinámico real.
- Materiales de lujo: blanco perla satinado con iridiscencia, grafito pulido, detalles en
  dorado champán o cian (un solo acento, consistente), cristal ahumado de visor, metal
  cepillado en el mecanismo de alas. Cero chapas, cero remaches, cero hollín.
- Detalle fino con función: sensores, antenas integradas, luces de navegación, tren de
  aterrizaje retráctil si encaja, compuertas que se abren, radiadores que se despliegan al
  acelerar, superficies móviles que responden al pilotaje (alerones, timones, vectorización
  de toberas que se orientan al girar).
- El mecanismo de alas sigue visible y funcionando: pivotes, actuadores hidráulicos con
  vástago que se extiende lo exacto, engranajes, mangueras. Alas en X = modo ataque;
  plegadas = modo crucero, con diferencias de manejo entre modos.

## El vuelo: movilidad avanzada y completamente funcional
- Controles: W/S acelerador/freno (o Shift/Ctrl para empuje), A/D alabeo (giro sobre el eje
  longitudinal), ratón o flechas para cabeceo y guiñada, Q/E guiñada fina o desplazamiento
  lateral, Espacio impulso (boost) con efecto visual, X alas, C cambiar cámara
  (persecución, cabina, órbita), R reiniciar. Muestra los controles en pantalla de forma
  elegante y mínima. Soporte táctil básico si es viable sin romper lo demás.
- Física de vuelo creíble y divertida: inercia, deriva al girar, amortiguación, velocidad
  máxima por modo de alas, aceleración progresiva, giro sobre el eje con alabeo coordinado
  (la nave se inclina al virar), loopings y toneles posibles, sin límites invisibles absurdos.
- Efectos de propulsor: plumas con conos de Mach que crecen con el empuje, resplandor que
  ilumina la cola y el entorno cercano, partículas de escape, distorsión por calor si es
  viable, estelas en puntas de ala al maniobrar fuerte, vibración sutil de cámara en boost,
  FOV que se abre al acelerar, motion blur sutil en partículas cercanas, sonido generado
  (WebAudio) de motor que sube con el empuje, con botón de silencio. Sin assets externos.
- HUD elegante: velocidad, empuje, modo de alas, brújula/rumbo, minimapa o radar simple,
  retícula. Tipografía fina, cian sobre oscuro, sin tapar la vista.

## La galaxia: un mundo que merezca volarse
- Escena espacial grande y navegable: campo de estrellas con paralaje real (varias capas),
  nebulosas volumétricas suaves de colores profundos, al menos 3-4 planetas con atmósferas
  y anillos en alguno, una estrella con resplandor y lens flare contenido, cinturón de
  asteroides navegable con colisiones suaves (rebote, no muerte instantánea), estaciones o
  estructuras espaciales con luces, tráfico lejano de naves con estelas, polvo espacial
  cercano que da sensación de velocidad.
- Iluminación cinematográfica: luz de estrella direccional con sombras suaves, rellenos de
  nebulosa, etalonaje frío y elegante, bloom contenido, viñeta leve.
- Objetivo jugable mínimo: anillos/puertas de ruta que atravesar en orden con tiempo, o
  puntos de interés marcados en el HUD para visitar; algo que dé propósito sin complicar.
  Contador y mensaje al completar. Reiniciable.

## Calidad y verificación en cada ronda
- Capturas 1440x900 miradas por ti: nave en reposo tres cuartos, frontal, superior,
  volando con boost, en el cinturón de asteroides, cerca de un planeta, HUD visible.
- Sin errores de consola. Rendimiento fluido: reutiliza geometrías, instancing para
  asteroides y estrellas, LOD donde haga falta. Que no se arrastre en un portátil normal.
- Juntas cerradas, simetría, cabina centrada, sin piezas clavadas ni pixelado: lo de siempre.
- Cada ronda: escribe qué fallaba, qué mejoraste y qué queda. Sigue iterando mientras haya
  presupuesto y mejoras reales que hacer; no te conformes con «funciona».

## Entrega
Un solo `nave2.html` autocontenido (Three.js por CDN), que se abre y se juega. Al final,
resumen de controles, rondas hechas y estado honesto de lo conseguido y lo que falte.
