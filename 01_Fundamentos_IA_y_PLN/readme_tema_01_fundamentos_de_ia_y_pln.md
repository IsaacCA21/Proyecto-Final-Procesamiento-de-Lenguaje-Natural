# Tema 01: Fundamentos de IA y PLN

## 1. Descripción y objetivos del módulo

En este primer módulo revisamos cómo pasa una máquina de trabajar con señales físicas y números binarios a procesar texto y lenguaje humano. El objetivo es conectar las bases matemáticas y de cómputo con los primeros modelos de inteligencia artificial y las etapas iniciales de un sistema de **Procesamiento de Lenguaje Natural (PLN)**.

Al terminar este tema, el lector podrá:
- Diferenciar los **lenguajes formales** (como los lenguajes de programación) de los **lenguajes naturales**, entendiendo por qué estos últimos son ambiguos y cambian con el tiempo.
- Explicar cómo se representan los datos en hardware (bits, bytes, hexadecimales, `DWORD` y punto flotante IEEE 754) y cómo se traducen a instrucciones.
- Ubicar los hitos históricos clave de la IA y el PLN: desde los autómatas antiguos y la lógica de McCulloch y Pitts hasta el Test de Turing, el Perceptrón, los sistemas expertos, el invierno de la IA y el giro empírico.
- Comprender el funcionamiento de las **expresiones regulares**, las **máquinas de estados finitos (FSM)**, los **transductores de estados finitos (FST)**, el pipeline por capas del PLN y las primeras métricas de distancia o similitud de texto.

---

## 2. Resumen de los cuadernos y temas cubiertos

En esta carpeta se agrupan los temas base del primer bloque del curso:

- **`01_introduccion_pln_y_representacion`**: Diferencia entre lenguaje natural y de programación, papel del PLN, representación binaria/polinomial, espacios vectoriales discretos ($\mathbb{F}_2^8$, $\mathbb{F}_2^{32}$), estándar IEEE 754, lenguaje máquina y ensamblador, Ley de Moore y aplicaciones del PLN.
- **`02_historia_ia_y_modelos_clasicos`**: Antecedentes de autómatas, Alan Turing y el Test de Turing, neurona de McCulloch y Pitts, regla de Hebb, SNARC, Sistema de Resolución General de Problemas (GPS), IPL y LISP, Perceptrón, retropropagación, sistemas expertos y el enfoque empírico/estadístico.
- **`03_expresiones_regulares_automatas_y_distancias`**: Expresiones regulares, jerarquía de autómatas y lenguajes formales, falsos positivos y negativos, teoría computacional clásica vs. conexionismo, distancias de caracteres (Euclidiana, Jaccard y Levenshtein), *Bag of Words*, notación Big $O$ y arquitectura de chatbots.

---

## 3. Desarrollo teórico y formulación matemática

### 3.1. Lenguajes formales vs. lenguajes naturales y la barrera binaria

Un **lenguaje de programación** o formal tiene reglas estrictas y está pensado para que una instrucción tenga una interpretación exacta en una computadora. En cambio, el **lenguaje natural** lo usamos las personas para comunicarnos todos los días: tiene contexto implícito, metáforas, ironía, errores de escritura y cambia de forma constante.

Para una computadora, cualquier texto o instrucción comienza como una secuencia de estados físicos (como presencia o ausencia de voltaje) codificados en un alfabeto binario $\Sigma = \{0, 1\}$. El reto del PLN es convertir esa información cruda en estructuras numéricas y modelos que permitan extraer patrones útiles sin perder el significado.

#### Representación polinomial en base 2
En un sistema posicional de base $2$, un número representado en binario con parte entera y parte fraccionaria se evalúa mediante la suma ponderada de sus dígitos $d_i \in \{0, 1\}$:

$$N = \sum_{i} d_i \cdot 2^i$$

Por ejemplo, el valor binario $11.01_2$ se descompone como:

$$1 \cdot 2^1 + 1 \cdot 2^0 + 0 \cdot 2^{-1} + 1 \cdot 2^{-2} = 2 + 1 + 0 + 0.25 = 3.25_{10}$$

#### Bits, bytes, `DWORD` y estándar IEEE 754
Desde el álgebra lineal discreta, un bit pertenece al cuerpo finito de dos elementos $\mathbb{F}_2 = \{0, 1\}$. Un byte (u octeto) puede verse como un vector de $8$ dimensiones en $\mathbb{F}_2^8$, con una cardinalidad de:

$$|\mathbb{F}_2^8| = 2^8 = 256 \text{ estados posibles}$$

Al agrupar $4$ bytes se obtiene una palabra doble (`DWORD`) en $\mathbb{F}_2^{32}$, con:

$$\mathbb{F}_2^{32} \cong \mathbb{F}_2^8 \times \mathbb{F}_2^8 \times \mathbb{F}_2^8 \times \mathbb{F}_2^8, \qquad |\mathbb{F}_2^{32}| = 2^{32} = 4{,}294{,}967{,}296 \text{ estados}$$

Para representar números reales en punto flotante, el estándar **IEEE 754** divide la palabra en signo ($s$), exponente ($E$, con sesgo o *bias*) y mantisa/significando ($M$):

$$v = (-1)^s \times 2^{E - \text{sesgo}} \times (1.M)$$

Las precisiones principales comparadas en clase son:
- **Precisión simple (32 bits):** $1$ bit de signo, $8$ bits de exponente y $23$ bits de mantisa.
- **Precisión doble (64 bits):** $1$ bit de signo, $11$ bits de exponente y $52$ bits de mantisa.
- **Precisión cuádruple (128 bits):** $1$ bit de signo, $15$ bits de exponente y $112$ bits de mantisa.

---

### 3.2. Crecimiento del hardware y bases matemáticas de la IA

#### Ley de Moore
La densidad de transistores en un circuito integrado ha crecido de forma exponencial a lo largo de décadas, acercándose a límites físicos de tamaño y disipación de calor:

$$N(t) = N_0 \cdot 2^{t / T}$$

donde $N_0$ es la cantidad inicial de transistores, $t$ es el tiempo transcurrido y $T \approx 2\text{ años}$ es el periodo aproximado de duplicación.

#### Neurona de McCulloch-Pitts, regla de Hebb y Perceptrón
- **Neurona de McCulloch y Pitts (1943):** Modela una unidad de umbral discreta $f : \{0,1\}^n \to \{0,1\}$ capaz de representar funciones lógicas como `AND`, `OR` y `NOT`.
- **Regla de Hebb (1949):** Plantea que la fuerza de una conexión crece cuando las neuronas conectadas se activan de manera repetida y simultánea, idea base para el ajuste de pesos ($\Delta w$).
- **Perceptrón de Frank Rosenblatt (1958):** Clasificador lineal que separa regiones mediante un hiperplano $w^T x + b = 0$ y una función de activación escalón:

$$f(x) = \begin{cases} 1 & \text{si } w^T x + b > 0 \\ 0 & \text{en otro caso} \end{cases}$$

Su regla iterativa de actualización de pesos es:

$$w^{(t+1)} = w^{(t)} + \alpha (y_i - \hat{y}_i) x_i$$

donde $\alpha$ es la tasa de aprendizaje, $y_i$ es la etiqueta real y $\hat{y}_i$ es la predicción del modelo. Por el **teorema de convergencia de Novikoff (1962)**, converge en un número finito de pasos si los datos son linealmente separables, aunque un perceptrón simple no resuelve problemas no linealmente separables como `XOR` (señalado por Minsky y Papert en 1969).

#### Búsqueda heurística, retropropagación y descenso de gradiente
En los sistemas simbólicos tempranos como el **GPS** (*General Problem Solver*, 1957), la búsqueda sobre un espacio de estados $G = (V, E)$ usa **análisis medios-fines** para reducir la distancia $d(s_i, s_{\text{meta}})$ hacia una meta.

Más adelante, el algoritmo de **retropropagación** (*backpropagation*, Rumelhart, Hinton y Williams, 1986) aplica la regla de la cadena para calcular cómo cambia el error $E$ respecto a cada peso $w_{jk}$:

$$\frac{\partial E}{\partial w_{jk}} = \frac{\partial E}{\partial a_j} \frac{\partial a_j}{\partial z_j} \frac{\partial z_j}{\partial w_{jk}}$$

y actualiza los parámetros mediante **descenso de gradiente** con tasa de aprendizaje $\eta$:

$$\Delta w_{ij} = -\eta \frac{\partial E}{\partial w_{ij}}$$

---

### 3.3. Expresiones regulares, autómatas y métricas de similitud

Las **expresiones regulares** permiten buscar o extraer patrones de texto y se relacionan con las **Máquinas de Estados Finitos (FSM / DFA)** y los **Transductores de Estados Finitos (FST)**, que además de cambiar de estado emiten símbolos de salida (por ejemplo, en etiquetado gramatical o `str.translate`). En la jerarquía de autómatas y lenguajes formales, los lenguajes regulares son un subconjunto de los lenguajes libres de contexto y sensibles al contexto; el lenguaje natural presenta fenómenos que superan las reglas regulares simples.

En la práctica, las reglas manuales pueden generar **falsos positivos** (coinciden con frases que no corresponden a la intención real) o **falsos negativos** (fallan ante errores de escritura o variaciones). Además, las implementaciones modernas de regex en lenguajes como Python incluyen funciones que van más allá de una gramática regular estricta, por lo que un patrón mal diseñado puede volverse lento o entrar en bucles.

Para comparar textos cuando no usamos modelos semánticos densos, se emplean métricas basadas en vectores o conjuntos:

1. **Distancia Euclidiana:** Generaliza la distancia en línea recta entre dos vectores $p, q \in \mathbb{R}^n$ (por ejemplo, frecuencias en *Bag of Words*):

$$d(p, q) = \sqrt{\sum_{i=1}^{n} (q_i - p_i)^2}$$

Es sensible a la longitud del documento (un texto largo tiende a tener frecuencias mayores que uno corto).

2. **Similitud y distancia de Jaccard:** Compara dos conjuntos de palabras o *tokens* $A$ y $B$:

$$J(A, B) = \frac{|A \cap B|}{|A \cup B|}, \qquad d_J(A, B) = 1 - J(A, B)$$

Mide superposición de vocabulario en $[0, 1]$, pero ignora el orden de las palabras y su frecuencia.

3. **Distancia de Levenshtein:** Mide el mínimo número de operaciones de edición (inserción, eliminación o sustitución de un carácter) para transformar una cadena en otra. Ayuda con errores tipográficos, pero no capta el significado (por ejemplo, `"sal"` y `"sol"` difieren en un carácter, mientras que `"bien"` y `"ok"` significan algo parecido con letras distintas).

#### Complejidad algorítmica (notación Big $O$)
Para evaluar cómo crece el esfuerzo de un algoritmo al aumentar el tamaño de entrada $n$, usamos la notación Big $O$:
- $O(1)$: tiempo constante.
- $O(\log n)$: tiempo logarítmico.
- $O(n)$: tiempo lineal.
- $O(n \log n)$: tiempo linearítmico.
- $O(n^2)$: tiempo cuadrático (común al comparar pares con ciclos anidados).
- $O(2^n)$ y $O(n!)$: crecimiento exponencial y factorial, poco viables para entradas grandes.

---

### 3.4. Ventajas, limitaciones y casos de uso

| Enfoque / Herramienta | Ventajas | Limitaciones | Casos de uso en PLN |
| :--- | :--- | :--- | :--- |
| **Reglas y Expresiones Regulares (FSM / FST)** | Rápidas, predecibles y fáciles de inspeccionar en patrones acotados. | Rígidas ante variaciones del idioma, ambigüedad y mantenimiento manual costoso. | Validación de formatos, saludos iniciales en bots, extracción básica y *tokenizers*. |
| **Distancias Léxicas / de Caracteres** | Sencillas de calcular; útiles para errores de escritura o superposición directa. | No entienden sinonimia ni contexto; afectadas por longitud o falta de orden. | Corrección ortográfica simple, búsqueda aproximada y detección de duplicados/plagio. |
| **Modelos Estadísticos y Neuronales** | Aprenden de datos, manejan mejor ambigüedad y escalan a tareas complejas. | Requieren datos, cómputo y validación empírica cuidadosa. | Clasificación, análisis de sentimiento, búsqueda semántica y chatbots modernos. |

#### Variación experimental propuesta para el cuaderno
Como experimento propio para este módulo, se puede tomar un conjunto de frases cortas en español con saludos, errores de escritura y sinónimos (por ejemplo, *"hola"*, *"ola"*, *"buenos dias"*, *"qué tal"*, *"sal"* vs. *"sol"*), probar una expresión regular básica para detectar saludos y comparar los resultados con la **distancia de Levenshtein** y la **similitud de Jaccard** en Python, registrando qué casos aciertan o fallan en cada método.

---

## 4. Recursos adicionales del tema

- **Estudio sobre Teoría de la Mente en LLMs:** Trabajo de Michal Kosinski (Universidad de Stanford) citado en clase sobre la comparación de desempeño humano y modelos de lenguaje en tareas de teoría de la mente.

---

## 5. Fuentes y referencias bibliográficas

Las siguientes fuentes fueron consultadas e investigadas para respaldar los conceptos teóricos, históricos y matemáticos de este módulo:

1. Lane, H., Howard, C., & Hapke, H. (2019). *Natural Language Processing in Action*. Manning Publications. Sitio oficial del libro: [https://www.manning.com/books/natural-language-processing-in-action](https://www.manning.com/books/natural-language-processing-in-action)
2. Turing, A. M. (1950). Computing Machinery and Intelligence. *Mind*, 59(236), 433–460. Documento disponible en: [https://courses.cs.umbc.edu/471/papers/turing.pdf](https://courses.cs.umbc.edu/471/papers/turing.pdf)
3. McCulloch, W. S., & Pitts, W. (1943). A logical calculus of the ideas immanent in nervous activity. *Bulletin of Mathematical Biophysics*, 5(4), 115–133. Texto disponible en: [https://www.cs.cmu.edu/~./epxing/Class/10715/reading/McCulloch.and.Pitts.pdf](https://www.cs.cmu.edu/~./epxing/Class/10715/reading/McCulloch.and.Pitts.pdf)
