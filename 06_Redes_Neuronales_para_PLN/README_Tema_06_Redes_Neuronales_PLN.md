# Tema 06. Redes neuronales para PLN

## Descripción

Este tema recorre la aplicación de redes neuronales al procesamiento de lenguaje natural: desde el perceptrón y las redes multicapa hasta las CNN 1D para clasificación de sentimientos y la generación de texto con Qwen. El cuaderno combina fundamentos matemáticos, experimentos con NumPy y Keras, y un ejemplo de generación mediante Hugging Face.

## Fundamento teórico

### Perceptrón

Una neurona calcula una suma ponderada de sus entradas más un sesgo:

\[
z=\mathbf{w}\cdot\mathbf{x}+b
\]

La función escalón produce una salida binaria según el umbral \(\theta\). Cuando la predicción difiere de la etiqueta esperada, la regla del perceptrón actualiza los parámetros:

\[
w_i\leftarrow w_i+(y-\hat y)x_i,\qquad
b\leftarrow b+(y-\hat y)
\]

El ejercicio utiliza esta regla para aprender OR, una función linealmente separable.

### Perceptrón multicapa y descenso de gradiente

Las capas ocultas y las funciones de activación no lineales permiten aprender fronteras que una sola neurona no puede representar, como XOR. El entrenamiento minimiza una función de pérdida mediante:

\[
\mathbf{w}\leftarrow\mathbf{w}-\eta\nabla_{\mathbf{w}}L
\]

Keras calcula los gradientes mediante retropropagación. El cuaderno compara XOR, con una capa oculta de 10 neuronas `tanh`, y AND, con una sola neurona sigmoide.

### Redes neuronales y lenguaje

Las redes *feedforward* tradicionales reciben vectores de tamaño fijo, pero no modelan explícitamente el orden ni la proximidad de las palabras. El cuaderno introduce el análisis espacial —patrones en ventanas de tokens— y el temporal —relaciones a lo largo de una secuencia—. Las CNN detectan patrones locales mediante filtros; las RNN se orientan al procesamiento secuencial.

## Desarrollo práctico

### 1. Perceptrón y compuerta OR

Se calcula la activación con el producto punto entre entradas y pesos, más el sesgo. Después se aplica un umbral y se corrigen los pesos cuando hay un error. Con pesos iniciales pequeños, la neurona comienza prediciendo 0 para los ejemplos; tras varias pasadas alcanza 4 aciertos de 4 en la iteración 3 y mantiene ese resultado.

### 2. MLP con Keras: XOR y AND

Para XOR se utiliza una red de dos entradas, 10 neuronas ocultas `tanh` y una salida sigmoide. Se entrena con SGD, tasa de aprendizaje 0.1 y entropía cruzada binaria durante 200 épocas. El redondeo reproduce \((0,1,1,0)\), aunque las probabilidades siguen cerca de 0.5 y la pérdida reportada todavía es relativamente alta: es un aprendizaje inicial, no una separación plenamente consolidada.

Para AND se utiliza una neurona sigmoide, suficiente porque la función es linealmente separable. Tras 200 épocas, las predicciones redondeadas coinciden con \((0,0,0,1)\); el último caso queda apenas por encima de 0.5 y la pérdida aún podría reducirse.

### 3. CNN 1D y análisis de sentimiento

Se utiliza IMDB de Keras: 25 000 reseñas de entrenamiento y 25 000 de prueba, etiquetadas como negativas (0) o positivas (1). Se limita el vocabulario a 5 000 palabras y cada reseña se ajusta a 100 tokens.

La arquitectura ilustrativa incluye `Conv1D` con 16 filtros, ventana de 3 tokens, activación ReLU y `padding='same'`. Después, `GlobalMaxPooling1D` resume cada filtro y reduce la salida de \((100,16)\) a 16 valores. Una capa densa de 250 neuronas, `Dropout(0.2)` y una salida sigmoide completan el clasificador.

En el modelo entrenable se incorpora `Embedding` para aprender vectores de 128 dimensiones. Se entrena durante 5 épocas, con lotes de 32 y validación sobre el conjunto de prueba.

**Resultados consignados:** la precisión de entrenamiento llega aproximadamente a 0.98, mientras que la de validación se mantiene entre 0.82 y 0.84. La pérdida de validación alcanza su mínimo en la época 2 y después aumenta; esto indica sobreajuste desde la época 3 para esta configuración. El cuaderno plantea detener antes el entrenamiento, aumentar `Dropout` o utilizar `EarlyStopping`.

La función de predicción convierte texto nuevo a índices del vocabulario IMDB y calcula su sentimiento. Los dos ejemplos incluidos producen probabilidades marcadas, pero no sustituyen la evaluación del conjunto completo.

### 4. Generación de texto con Qwen

La sección final utiliza `Qwen2.5-3B-Instruct` con `transformers` y el `pipeline` de Hugging Face. El objetivo es generar una calaverita literaria a partir de datos del protagonista. El prompt solicita dos estrofas de cuatro versos, rima consonante AABB o ABAB, métrica aproximada de ocho sílabas y tono humorístico relacionado con la Catrina.

Se emplean `temperature=0.4`, `top_p=0.7` y `max_new_tokens=150`. La salida debe revisarse en cuanto a estrofas, versos, rima, métrica y tono: incluir estas reglas en el prompt no garantiza su cumplimiento. Esta sección requiere `torch`, `transformers` y `accelerate`; se recomienda GPU.

## Resultados y observaciones

- El perceptrón aprende OR mediante ajustes iterativos de pesos y sesgo.
- Una red multicapa puede representar XOR, aunque las probabilidades reportadas tras 200 épocas permanecen cerca del umbral.
- La neurona sigmoide reproduce AND al redondear las predicciones.
- Las CNN 1D extraen patrones locales del texto con filtros que recorren secuencias de tokens.
- El experimento IMDB presenta una brecha entre entrenamiento y validación, además de aumento de la pérdida de validación: señales de sobreajuste.
- Qwen permite pasar de la clasificación a la generación de texto condicionada por instrucciones, pero la salida necesita evaluación.

## Ventajas y limitaciones

**Ventajas:** el perceptrón facilita comprender el aprendizaje; Keras simplifica la construcción de redes multicapa; las CNN 1D detectan patrones locales útiles para clasificación; y los modelos generativos producen texto condicionado por instrucciones.

**Limitaciones:** el perceptrón simple solo aprende problemas linealmente separables; el rendimiento depende de arquitectura e hiperparámetros; una CNN local no captura por sí sola todas las dependencias de largo alcance; el sobreajuste reduce la generalización; y los modelos grandes requieren memoria y cómputo considerables.

## Referencias bibliográficas y documentación

Las siguientes fuentes fueron consultadas para respaldar los fundamentos teóricos de las redes neuronales, los modelos de aprendizaje y la generación automática de texto desarrollados en este módulo.

1. McCulloch, W. S., & Pitts, W. (1943). *A logical calculus of the ideas immanent in nervous activity*. Bulletin of Mathematical Biophysics, 5(4), 115–133. https://www.cs.cmu.edu/~./epxing/Class/10715/reading/McCulloch.and.Pitts.pdf

2. Turing, A. M. (1950). *Computing Machinery and Intelligence*. Mind, 59(236), 433–460. https://courses.cs.umbc.edu/471/papers/turing.pdf

3. Lane, H., Howard, C., & Hapke, H. (2019). *Natural Language Processing in Action*. Manning Publications. https://www.manning.com/books/natural-language-processing-in-action

4. Keras. *Keras API Documentation*. Documentación oficial para la construcción, configuración y entrenamiento de redes neuronales. https://keras.io/api/

5. Hugging Face. *Transformers Documentation*. Documentación de las herramientas utilizadas para trabajar con modelos de lenguaje preentrenados y generación de texto. https://huggingface.co/docs/transformers/

6. Qwen Team. *Qwen2.5-3B-Instruct*. Modelo de lenguaje utilizado para experimentar con generación de texto mediante instrucciones. Hugging Face Model Hub. https://huggingface.co/Qwen/Qwen2.5-3B-Instruct