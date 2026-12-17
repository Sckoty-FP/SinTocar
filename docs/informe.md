# Informe de herramientas - Sin Tocar

## 1. Ficha de herramientas (Tema 2)

Para cada cosa que hace la app elegí una herramienta en el móvil y otra en el ordenador. Todas son gratis y procesan en el propio dispositivo, salvo la voz del móvil, que según el teléfono puede usar el servicio de Google.

| Qué hace | Móvil (Android) | Ordenador | Coste |
|----------|-----------------|-----------|-------|
| Postura del cuerpo | ML Kit Pose Detection (Google), que da 33 puntos del cuerpo | Un modelo de MediaPipe que se ejecuta con OpenCV | Gratis |
| Imagen de la cámara | CameraX | OpenCV (`VideoCapture`) con la webcam | Gratis |
| Voz a texto | `SpeechRecognizer` de Android | Vosk, con su modelo pequeño en español (unos 40 MB) y sin Internet | Gratis |
| Texto a voz | `TextToSpeech` de Android | La voz de Windows | Gratis |
| Gestos de la mano | MediaPipe Gesture Recognizer, que reconoce 8 gestos | Un modelo de OpenCV Zoo que saca 21 puntos de la mano, y yo decido el gesto según qué dedos están estirados | Gratis |
| Cara y sonrisa | ML Kit Face Detection, que da la probabilidad de sonrisa | Los clasificadores Haar de OpenCV | Gratis |
| Realidad aumentada | ARCore con SceneView, que detecta el suelo | Un marcador impreso de 15 cm que OpenCV encuentra en la imagen | Gratis |

Alternativas que descarté:
- **MediaPipe en Android para la postura:** ML Kit ya lo hace con menos configuración y es el que usamos en el Tema 6.
- **Voz en la nube (por ejemplo Google Cloud Speech):** mandaría mi voz a un servidor, que es un dato personal, y además cuesta dinero.

## 2. Tabla de medidas (Temas 5 y 6)

Probé en casa con el dispositivo a unos 2,5 m, con luz normal y con menos luz, y en silencio y con la tele a volumen bajo. Usé un móvil Android y un portátil con su webcam.

Los tiempos los medí a ojo con el reloj y con el historial de órdenes de la pantalla Resumen, que guarda la hora de cada orden. Lo que no pude medir lo pongo como «no medido» para no inventarlo.

### Voz
| Medida | Móvil | Ordenador |
|--------|-------|-----------|
| Órdenes obedecidas | 8/10 («pausa» y «sigue» alternadas) | 3/10 (10 órdenes distintas) |
| Tiempo desde que acabo de hablar hasta que reacciona | unos 3 s | unos 10 s |
| Tiempo mínimo entre dos órdenes seguidas (escucha, responde hablando y vuelve a escuchar) | de 4 a 6 s | no medido |
| Palabras que no son órdenes y responde «No te he entendido» | 4/5 | no medido |
| Órdenes falsas en 1 minuto sin hablar | 0 (también con la tele encendida) | no medido |

En el móvil, las 2 órdenes que fallaron fueron porque hablé antes de que el micrófono volviera a escuchar. Mientras la app habla, la escucha se para a propósito para que no se obedezca a sí misma. Con la tele a volumen bajo me seguía entendiendo.

### Postura
| Medida | Móvil | Ordenador |
|--------|-------|-----------|
| Sentadillas contadas de 10 | 10/10 | no medido |
| Zancadas contadas de 10 | 10/10 | 2/10 |
| Brazos en cruz detectados | 5/5 | 1 vez en varios intentos |
| Imágenes por segundo | no medido (la app no lo muestra) | no medido |
| Distancia mínima con encuadre correcto | 2,5 m | más de la que tengo en casa |
| Distancia máxima con encuadre correcto | 8 m o más | no medido |

En el móvil, cuando no bajaba del todo en la sentadilla no la contaba y decía «Baja más». Si estaba demasiado cerca decía «Aléjate».

### Limitaciones que encontré
- **Si una pierna queda tapada, la app no se entera.** A 8 m, detrás de un sofá que me tapaba una pierna, el marcador seguía diciendo «Te veo bien». ML Kit dice si un punto está dentro de la imagen, no si se ve de verdad, y se inventa dónde está la articulación tapada.
- **Las zancadas son permisivas.** En el móvil contó alguna que no estaba del todo bien hecha. Dejé el umbral bajo porque de lado la cámara ve peor la rodilla de atrás.
- **El pitido de Android.** En algunos móviles suena un pitido cada vez que la escucha vuelve a empezar. Lo hace el sistema, no la app.

### Gestos, cara y RA (Temas 7 y 8)
| Medida | Móvil | Ordenador |
|--------|-------|-----------|
| Palma abierta para pausar, de 10 | 7/10 | 10/10 (simulado, sin webcam) |
| Pulgar arriba para ir al siguiente, de 10 | 6/10 | 10/10 (simulado, sin webcam) |
| Distancia máxima a la que reconoce la mano | 2 m | 4 m (simulado, sin webcam) |
| Sonrisa para marcar favorito, de 5 | 4/5 | no medido (sin webcam) |
| Gestos falsos en 1 minuto de entrenamiento | 2 | no medido (sin webcam) |
| Tiempo en encontrar el suelo | unos 2 s | no aplica (usa un marcador) |
| Distancia que da la Zona RA frente a la real (con metro) | no medido | no medido (sin webcam) |

*En la última prueba del ordenador no tenía webcam, así que las cifras de esa columna las saqué simulando el gesto con los controles de la app. Sirven para comprobar que la lógica responde, no para medir cómo reconoce la cámara.*

## 3. Decisión justificada

**Recomiendo el móvil.** Con ML Kit y `SpeechRecognizer` obedeció 8 de 10 órdenes, contó 10 de 10 sentadillas y zancadas y detectó 5 de 5 brazos en cruz, a 2,5 m y en condiciones normales de casa (poca luz y tele de fondo).

En el ordenador la app funciona con el mismo código compartido, pero las medidas son bastante peores: 3 de 10 órdenes, unos 10 s de espera y 2 de 10 zancadas. Creo que las causas más probables son estas:
- La webcam del portátil ve menos ancho y con peor resolución que la cámara del móvil. Para verme entero tengo que alejarme mucho, y de lejos los puntos del cuerpo salen peores.
- El modelo pequeño de Vosk acierta menos que el reconocedor de Google del móvil.
- El portátil hace la postura y la voz a la vez con el procesador, sin tarjeta gráfica, y va más lento.

Aun así dejé Vosk en el ordenador porque funciona sin Internet y mi voz no sale del equipo. La opción en la nube acertaría más, pero manda datos personales a un servidor y cuesta dinero. Para que el ordenador se pueda usar igual, la app tiene dos respaldos: un campo para **escribir la orden** y un **maniquí** con deslizadores que simula el cuerpo. Además, todo se puede hacer con los botones. Si alguien la usa en el ordenador, le recomiendo una webcam externa y un sitio donde pueda ponerse a 3 m o más.
