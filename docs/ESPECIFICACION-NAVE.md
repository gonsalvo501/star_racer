# Especificación exhaustiva: caza espacial estilo Star Wars (diseño propio)

Objetivo: una nave que parezca diseñada por un concept artist, no primitivas con textura.
Regla de oro: CADA forma tiene una función explicable. Si no sabes para qué sirve, no lo pongas.
Prohibido: faros de coche, haces de luz saliendo del morro, cañones flotantes sin montaje,
alas-tabla planas, tubos con tapa negra como motores, textura de ladrillo en mosaico,
estrellas cuadradas, brillos quemados que tapen la cabina.

## Silueta y proporciones (unidades: metros, nave de 14 m de largo)
- Eje longitudinal Z: morro en z=+7, cola en z=-7. Ancho con alas abiertas: 11 m. Alto: 3,2 m.
- Silueta lateral: morro largo y afilado que se ensancha gradualmente hasta la cabina (a 1/3 desde
  el morro), fuselaje trasero más grueso y facetado que alberga motores y radiadores, cola
  cortada en ángulo, no redondeada.
- Silueta superior: fuselaje central estrecho, cuatro alas en X (dos por lado) barridas hacia
  atrás 25°, con diedro: las superiores suben 18°, las inferiores bajan 18°. Las alas nacen de
  góndolas laterales, no del fuselaje directamente.
- Nada de simetría perfecta de juguete: pequeñas asimetrías funcionales (antena solo a un lado,
  sonda de repostaje solo a estribor, marcas de escuadrón solo en un ala).

## Fuselaje
- Construido por secciones (loft) con perfiles que cambian: morro puntiagudo de sección casi
  triangular, transición a sección trapezoidal en la cabina, sección hexagonal ancha en la zona
  de motores. Superficies facetadas con chaflanes (bevel) en todas las aristas: ninguna arista
  viva de caja, ningún cilindro perfecto sin tocar.
- Paneles del casco: placas grandes (0,8–2 m) con juntas de 2 cm, variación de tono gris entre
  placas vecinas (±8%), remaches solo en bordes de placas de acceso, no por todas partes.
  La textura NO se repite en mosaico visible: usar dos escalas de ruido y rotación por placa.
- Desgaste creíble: hollín detrás de toberas y salidas de escape, desconchados en bordes
  delanteros de alas y morro (donde golpean partículas), chorretones verticales bajo rejillas,
  nada de suciedad uniforme.
- Marcas: franja de escuadrón naranja quemado en morro y puntas de ala, número de serie pequeño
  en el fuselaje trasero, símbolos de advertencia diminutos junto a toberas y escotilla.
  Pintura mate, desvaída por el sol en las superficies superiores.

## Cabina
- Burbuja de cristal ahumado con marco metálico de 3 montantes, integrada en el fuselaje con
  carenado, no una esfera pegada. Interior visible: asiento de eyección con arnés, panel de
  instrumentos con pantallas encendidas (azul/verde, brillo moderado), palanca, HUD proyectado
  verde translúcido. Sin piloto (o silueta con casco si se ve bien; si no, vacío).
- Cristal: refracción/transmisión real, reflejo del entorno en los bordes, centro transparente.
  El brillo especular NO debe quemar la cabina entera: luz principal lateral, no frontal.

## Alas y armamento
- Cada ala: perfil aerodinámico con grosor (raíz 0,35 m, punta 0,12 m), borde de ataque con
  chaflán, borde de salida afilado, punta recortada en ángulo. Superficies de control marcadas
  con juntas (alerones/flaps espaciales) aunque no se muevan.
- Cañón en cada punta de ala: nace de una góndola-montaje carenada integrada en el ala, cañón
  de dos secciones (base gruesa con anillos de refrigeración, tubo fino), longitud 2,2 m desde
  el montaje, bocacha con freno. Nada de palos flotando.
- Radiadores: rejillas en la cara interna de las alas inferiores, con aletas finas y leve
  resplandor térmico apagado (rojo muy oscuro) solo si se ve sutil.
- Luces de navegación: roja en ala izquierda, verde en derecha, blanca intermitente en cola.
  Pequeñas, con carcasa. Nada de faros.

## Propulsión
- Cuatro toberas traseras en rombo dentro de la cola facetada: campana de tobera con interior
  oscuro y anillos, resplandor azul-cian en el fondo, pluma de escape corta y translúcida con
  conos de Mach (anillos brillantes) y partículas. El resplandor ilumina la cola (luz puntual).
- Motores de maniobra RCS: bloques pequeños con boquillas en morro y puntas de ala.
- Tomas de aire/refrigeración laterales con rejilla oscura y labio carenado.

## Detalle fino (greebles con función)
- Antenas: látigo fino en cola, cúpula de sensor bajo el morro, sonda pitot en un ala.
- Escotilla de acceso con bisagras y manija, escalones retráctiles marcados.
- Tuberías externas solo donde tienen sentido: de la góndola del ala al cañón, del fuselaje a
  las toberas, con abrazaderas.
- Cables y conductos siguiendo la superficie, nunca flotando ni atravesando piezas.
- Cada greeble apoyado sobre una superficie, alineado con ella, con sombra de contacto (AO).

## Materiales y luz (las 13 técnicas, bien aplicadas)
1. Ruido procedural multiescala para casco (placas, desgaste, hollín).
2. Mapas de normales derivados de placas y remaches, intensidad moderada.
3. Rugosidad variable: pintura mate 0,6, metal expuesto 0,35, cristal 0,05.
4. Oclusión ambiental en juntas, rejillas y bajo alas (SSAO o AO horneado en textura).
5. Entorno HDRI procedural (nebulosa + estrella) solo para reflejos, intensidad contenida.
6. Sombras suaves PCFSoft de la luz principal (estrella lejana, cálida, lateral superior).
7. Refracción en cabina (transmisión física).
8. Dispersión interna sutil en luces y resplandores translúcidos.
9. Partículas: estrellas puntuales redondas con tamaños variados y twinkle leve, polvo espacial
   fino cerca de cámara, chispas ocasionales en toberas. PROHIBIDAS estrellas cuadradas.
10. Luz volumétrica solo en plumas de motor y resplandor de toberas, nada de haces de faro.
11. Física de flotación: deriva lenta, balanceo con inercia, alas que se abren/cierran en X
    lentamente al pulsar una tecla o en bucle suave; la nave responde con retardo.
12. Motion blur sutil solo en partículas cercanas (estelas), no emborronar la nave.
13. Etalonaje: ACES, contraste cinematográfico, sombras azuladas, altas luces cálidas,
    viñeta leve, grano de película casi imperceptible.

## Escena y cámara
- Fondo: nebulosa profunda azul/violeta con gradiente, una estrella cálida fuera de encuadre
  que justifica la luz principal, planeta lejano opcional en una esquina si no distrae.
- Cámara inicial: tres cuartos delantero, ligeramente por encima, nave ocupando el 70% del
  encuadre, morro hacia la izquierda. Controles de órbita con damping y límites.
- Sin texto en pantalla salvo un rótulo mínimo y elegante en una esquina.

## Proceso de iteración obligatorio
1. Primera versión completa según esta especificación.
2. Captura 1440x900. Autocrítica escrita contra esta lista: silueta, formas sin función,
   textura en mosaico, estrellas, cabina quemada, proporciones.
3. Corregir lo peor y repetir captura+autocrítica. Mínimo 3 rondas o hasta que la autocrítica
   no encuentre fallos graves.
4. Entregar la captura final y el resumen de qué se corrigió en cada ronda.
