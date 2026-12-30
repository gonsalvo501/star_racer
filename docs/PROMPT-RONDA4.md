Ronda 4 de mejora sobre ~/workspace/prueba-3d-neon/nave2.html. El juego ya funciona y las capturas j3 se ven bien; sigue iterando con la misma disciplina: captura, autocrítica escrita, mejora concreta, sin romper nada de lo conseguido (esqueleto, simetría, mecanismo de alas, estética lujosa sin chapas, controles, HUD, circuito de 10 puertas).

Prioridades de esta ronda:
1. Pantalla de inicio elegante (título, controles, botón de despegue que también desbloquea el audio) y pausa con Esc/P. Que el juego no arranque moviéndose solo sin que el jugador haga nada.
2. Aterrizaje: plataforma de aterrizaje en una estación con tren retráctil desplegable (tecla G), aproximación guiada por HUD cuando estás cerca y posado suave con detección de velocidad; despegue de nuevo. Si es demasiado para una ronda, deja el tren y la plataforma con colisión suave y marcador.
3. Planetas con más detalle superficial procedural (continentes/nubes en el oceánico, bandas en el anillado, casquetes en el glacial) sin perder rendimiento; atmósfera con terminador suave día/noche según la estrella.
4. Distorsión por calor sutil tras las toberas en boost si no rompe el rendimiento; si no es viable, partículas de escape más ricas y resplandor dinámico mejor.
5. Sonido: capas (motor, viento espacial al maniobrar, aviso al pasar puerta, impacto suave con asteroide, mecanismo de alas) con WebAudio, todo generado, botón de silencio [M] ya existente.
6. Rendimiento y robustez: mide FPS en la captura de verificación, reutiliza buffers, nada de errores de consola, prueba interactiva de teclado (W, A/D, Espacio, X, C, G, R, Esc) y redimensionado de ventana.
7. Pulido visual final: revisa las capturas j3 y corrige lo que veas flojo (alas planas, saturación de toberas, línea cian tipo Tron) sin perder el acabado premium.

Entrega capturas 1440x900 nuevas (inicio, vuelo boost, aterrizaje/plataforma, planeta cercano, cabina, reposo tres cuartos) y resumen de la ronda: qué fallaba, qué mejoraste, qué queda. Si te queda presupuesto, sigue con otra ronda de pulido tras esta sin esperar instrucciones.
