# Detección de jugadas de ajedrez en vídeo

Programa en Python que ve una partida de ajedrez grabada en vídeo y escribe las jugadas en notación española, sin que nadie le diga dónde está el tablero. Trabajo final de Visión por Computador (AIVA, Grado en Ciencia e Ingeniería de Datos, UPCT).

![Salida del programa](imagenes/salida_ejemplo.png)

## Qué hace
- Encuentra el tablero en el vídeo y lo deja recto con una homografía.
- Detecta si las blancas están abajo o arriba.
- Lee las piezas de cada casilla.
- Espera a que el tablero esté quieto, compara con la posición anterior y deduce la jugada (incluye enroques, coronaciones y captura al paso).
- Genera un vídeo con el tablero y un panel con la jugada actual y el historial.

## Cómo funciona

1. **Tablero:** busco el contorno cuadrado más grande y lo uso como esquinas. Con `findHomography` y `warpPerspective` lo llevo a 800x800, así cada casilla son 100x100 píxeles.
2. **Clasificación de casillas:** devuelve una matriz 8x8 con la pieza de cada casilla (aquí comparo tres métodos, ver abajo).
3. **Detección de jugada:** cuento fotogramas en los que la imagen no cambia (la diferencia máxima entre fotogramas es pequeña). Cuando el tablero lleva 10 fotogramas quieto y es distinto del último, comparo la matriz nueva con la anterior. Las casillas que cambian dan el movimiento.
4. **Notación:** 2 casillas = movimiento o captura, 3 = captura al paso, 4 = enroque. La pieza y la columna salen de lo que había antes y después.
5. **Vídeo de salida:** pinto de amarillo las casillas de la última jugada y añado el panel.

![Tablero rectificado y casillas](imagenes/homografia_casillas.png)

## Tres formas de leer las casillas
Hice el mismo programa con tres métodos para comparar cómo se comportan.

| Carpeta | Método | Entrenamiento | Idea |
|---|---|---|---|
| `notebooks/` | CNN | Sí | Una red neuronal clasifica cada casilla (13 clases) |
| `matching/` | Template matching | No | Saco plantillas de la posición inicial del propio vídeo y comparo siluetas |
| `yolo/` | YOLOv8 | Sí (modelo incluido) | Detecta todas las piezas del tablero de una vez |

**Matching.** Saca la silueta de la pieza (contorno relleno) y la compara con las plantillas con IoU. Como las plantillas salen del propio vídeo, no hace falta entrenar nada.

![Silueta en matching](imagenes/matching_silueta.png)

**YOLO.** Cada pieza es una caja del tamaño de su casilla. Las imágenes de entrenamiento y sus etiquetas las generé automáticamente a partir de posiciones comprobadas, sin etiquetar a mano.

![Detección con YOLO](imagenes/yolo_deteccion.png)

## Resultados (jugadas bien leídas)

| Método | Partida de Azarov | Partida propia |
|---|---|---|
| CNN | 64 de 65 (98,5 %) | — |
| YOLO | 64 de 65 (98,5 %) | 34 de 44 (77,3 %) |
| Matching | 55 de 65 (84,6 %) | 34 de 44 (77,3 %) |

Evalúo comparando la lista de jugadas del programa con la real usando `difflib`. YOLO está entrenado con imágenes de estos mismos vídeos, así que el resultado no demuestra que funcione en vídeos nuevos.

## Qué aprendí
- Con la CNN, ampliar los datos de entrenamiento mejoró mucho más el resultado que cambiar la red.
- Matching no necesita datos pero es más frágil: un fallo de lectura en un solo fotograma (por ejemplo, por las flechas del vídeo) puede contar como jugada. La CNN y YOLO son más robustas.
- Cuando dos jugadas pasan casi a la vez, no da tiempo a que el tablero esté quieto y el programa las junta en una. Es la principal causa de fallo en mi partida.
- Etiquetar a mano es lo que más tiempo se lleva. Generar las etiquetas a partir de algo que ya sabes que es cierto ahorra mucho trabajo.

## Cómo ejecutarlo
    pip install -r requirements.txt
1. Abre el cuaderno del método que quieras (`notebooks/programa.ipynb`, `matching/programa_matching.ipynb` o `yolo/programa_yolo.ipynb`).
2. Pon la ruta de tu vídeo en `video_path`.
3. Ejecuta todas las celdas. Se crea un vídeo `salida_...mp4`.

Los vídeos no están en el repositorio. El vídeo debe ser de frente, con el tablero entero visible.

## Estructura
    notebooks/   CNN: cnn, preparacion, programa + modelo_ajedrez.h5
    matching/    programa_matching.ipynb
    yolo/        programa_yolo.ipynb + modelo_yolo.pt
    imagenes/    capturas del README

## Cuándo usaría cada método
- **CNN:** cuando las imágenes a clasificar son recortes pequeños y ya sé dónde está cada cosa (aquí, una casilla del tablero ya recortada). Es sencilla y precisa, pero necesita un dataset etiquetado. Aquí fue lo más robusto.
- **YOLO:** cuando no sé dónde están los objetos y hay que encontrarlos y clasificarlos a la vez en una imagen entera (personas, coches, productos en una estantería). Aquí la posición de las casillas ya era conocida, así que fue una forma distinta de hacer lo mismo, no una necesidad.
- **Template matching:** cuando tengo pocos datos, los objetos siempre se ven igual y quiero algo sin entrenar. Es rápido de montar, pero se rompe si cambia la luz, aparecen flechas encima o cambia el estilo de la pieza, como se ve en sus resultados.

## Limitaciones
- Umbrales y número de fotogramas quietos ajustados a mis vídeos.
- Solo vídeos vistos de frente.
- Si dos jugadas salen casi seguidas, se leen como una.
- No escribe jaque (+) ni mate (#) ni dice quién gana.
- La CNN y YOLO dependen del estilo de las piezas con que se entrenaron.
- El panel solo cabe 56 jugadas.

## Mejoras posibles
- Comprobar cada jugada con una librería de ajedrez (por ejemplo, python-chess) para descartar jugadas imposibles y detectar jaque, mate y resultado.
- Probar con más estilos de piezas y tableros para ver si generaliza.
- Detectar el tablero de forma más robusta con otros ángulos.

## Tecnologías
Python, OpenCV, NumPy, TensorFlow/Keras, Ultralytics (YOLOv8), Matplotlib.