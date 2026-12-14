# Detección de jugadas de ajedrez en vídeo

## Ejemplo de salida
![Vídeo con el panel de jugadas](imagenes/salida_ejemplo.png)

## Tablero rectificado y dividido en 64 casillas
![Homografía y casillas](imagenes/homografia_casillas.png)

Proyecto de visión por computador: a partir de un vídeo de una partida de ajedrez grabada de frente, el programa encuentra el tablero, lo rectifica, reconoce las piezas con una CNN y escribe las jugadas en notación española (R D T A C) en un vídeo con un panel.

## Cómo funciona
1. Se elige un fotograma inicial y se detecta el tablero.
2. Una homografía lo deja recto (800x800) y se divide en 64 casillas.
3. Una CNN clasifica cada casilla en 13 clases (6 piezas x 2 colores + vacía).
4. Se compara el estado del tablero entre fotogramas quietos para detectar cada jugada.
5. Se genera un vídeo con el tablero y un panel con el historial de jugadas.

## Archivos
- `notebooks/preparacion.ipynb`: detección del tablero y creación del dataset de casillas.
- `notebooks/cnn.ipynb`: entrenamiento de la CNN.
- `notebooks/programa.ipynb`: detección de jugadas y vídeo de salida.
- `notebooks/modelo_ajedrez.h5`: modelo entrenado.

## Resultados
- Azarov vs Finegold: 64 de 65 jugadas acertadas (98,5 %).
- Tal vs Karpov: 58 de 59 jugadas acertadas (98,3 %).

## Limitaciones
Asume blancas abajo, no detecta jaque, mate ni resultado, y puede juntar dos jugadas muy seguidas.

## Tecnologías
Python, OpenCV, TensorFlow/Keras, NumPy, scikit-learn.