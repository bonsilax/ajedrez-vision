# Detección de jugadas de ajedrez en vídeo

Proyecto de visión por computador: a partir de un vídeo de una partida de ajedrez grabada de frente, el programa encuentra el tablero, lo rectifica, reconoce las piezas con una CNN y escribe las jugadas en notación española (R D T A C) en un vídeo con un panel con el historial.

## Ejemplo de salida
![Vídeo con el panel de jugadas](imagenes/salida_ejemplo.png)

## Tablero rectificado y dividido en 64 casillas
![Homografía y casillas](imagenes/homografia_casillas.png)

## Cómo funciona
1. Se elige un fotograma inicial y se detecta el tablero.
2. Una homografía lo deja recto (800x800) y se divide en 64 casillas.
3. Se mira la posición inicial para saber si las blancas están arriba o abajo, y se gira el estado del tablero si hace falta.
4. Una CNN clasifica cada casilla en 13 clases (6 piezas x 2 colores + vacía).
5. Se compara el estado del tablero entre fotogramas quietos para detectar cada jugada.
6. Se genera un vídeo con el tablero y un panel con el historial de jugadas.

## Versión con jaque, mate y resultado
`programa_jaques.ipynb` usa la librería [python-chess](https://python-chess.readthedocs.io/) para comprobar que cada jugada es legal, escribir el `+` de jaque y el `#` de mate, desambiguar jugadas (por ejemplo `Cbd2`) y decir quién gana. Compara solo los cambios entre fotogramas, así que un fallo fijo de la CNN en una casilla no le afecta. Si varias jugadas pasan sin un momento quieto entre ellas, busca la secuencia de hasta 8 jugadas que explica lo que se ve.

## Archivos
- `notebooks/preparacion.ipynb`: detección del tablero y creación del dataset de casillas.
- `notebooks/cnn.ipynb`: entrenamiento de la CNN.
- `notebooks/programa.ipynb`: detección de jugadas y vídeo de salida.
- `notebooks/programa_jaques.ipynb`: lo mismo, con jaque, mate y resultado.
- `notebooks/modelo_ajedrez.h5`: modelo entrenado.
- `notebooks/piezas/`: imágenes de casillas usadas para entrenar.

## Cómo ejecutarlo
1. Instala las librerías: `pip install -r requirements.txt`
2. Para entrenar la CNN, abre `notebooks/cnn.ipynb` y ejecútalo.
3. Para detectar jugadas, abre `notebooks/programa.ipynb` (o `programa_jaques.ipynb`), pon la ruta de tu vídeo (grabado de frente) y ejecútalo.

## Resultados
Jugadas acertadas, comparando con las jugadas reales de cada partida:
- Azarov vs Finegold: 64 de 65 (98,5 %).
- Tal vs Karpov: 58 de 59 (98,3 %).
- Partida propia (grabada a mano, `programa_jaques.ipynb`): 41 de 44 (93,2 %).

## Limitaciones
- Los parámetros (fotogramas quietos, umbrales) están ajustados a los vídeos probados.
- Está pensado para tableros vistos de frente.
- Si dos jugadas pasan casi seguidas, la posición se recupera bien, pero el orden de esas jugadas en el historial puede salir cambiado.
- `programa_jaques.ipynb` asume que la partida empieza en la posición inicial y da siempre dama al coronar.
- No detecta abandonos ni tablas por acuerdo: solo mate y tablas por reglas.
- El dataset sale de pocos vídeos, así que puede bajar la precisión con otros tableros o piezas pero para esto solo habria que entrenar con esas piezas y un modelo mas robusto.

## Tecnologías
Python, OpenCV, TensorFlow/Keras, NumPy, scikit-learn, python-chess.