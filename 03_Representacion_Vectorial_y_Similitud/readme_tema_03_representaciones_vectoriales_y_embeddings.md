# Tema 03: Representaciones Vectoriales y Embeddings

## 1. Descripción del módulo

Este módulo reúne el trabajo de clase del cuaderno `tema_03_representaciones_vectoriales_y_embeddings.ipynb` sobre cómo pasar del texto a representaciones numéricas y vectoriales en Procesamiento de Lenguaje Natural:

- **One Hot Encoding:** Representación binaria de cada token mediante vectores con un único `1` en la posición correspondiente al vocabulario y `0` en el resto, junto con el cálculo práctico del tamaño de una matriz densa en memoria.
- **Bag of Words (BoW):** Representación de oraciones o documentos como vectores sobre el vocabulario para comparar coincidencia de términos mediante producto punto.
- **Frecuencia de Términos (TF):** Tokenización con `TreebankWordTokenizer`, conteo de ocurrencias con `Counter`, eliminación de *stopwords* en inglés y normalización de frecuencias.
- **Embeddings GloVe:** Uso de vectores densos preentrenados (`glove-wiki-gigaword-100` a través de `gensim`) para consultar representaciones vectoriales, medir similitud, resolver analogías y detectar términos que no encajan en un grupo.

---

## 2. Fundamento matemático

### Vectores One Hot
Dado un vocabulario ordenado $V = \{w_1, w_2, \dots, w_{|V|}\}$ de tamaño $|V|$, un token $w_j \in V$ se representa como un vector binario $e_j \in \{0,1\}^{|V|}$ tal que:

$$(e_j)_k = \begin{cases} 1 & \text{si } k = j \\ 0 & \text{si } k \neq j \end{cases}$$

Para un corpus de $N_{\text{palabras}}$ tokens y entradas de $b$ bytes en una matriz densa, el volumen de almacenamiento en bytes es:

$$\text{Bytes} = N_{\text{palabras}} \cdot |V| \cdot b$$

### Producto punto entre vectores de documentos
Para dos vectores de representación $u, v \in \mathbb{R}^{|V|}$ asociados a dos documentos u oraciones sobre el mismo vocabulario, su producto punto es:

$$u \cdot v = \sum_{k=1}^{|V|} u_k\, v_k$$

En representaciones de presencia o conteo, este valor resume la coincidencia de términos compartidos entre ambos textos.

### Frecuencia de Términos (TF) y similitud coseno en embeddings
De forma general, la frecuencia normalizada de un término $t$ en un documento $d$ se expresa como:

$$\text{TF}(t, d) = \frac{f_{t,d}}{\text{denominador}}$$

donde $f_{t,d}$ es el número de veces que aparece $t$ en $d$ y el denominador corresponde a la escala elegida en el cuaderno (número de tokens únicos, longitud del documento o tamaño del léxico).

En espacios vectoriales densos como **GloVe**, cada palabra $w$ se asocia a un vector $x_w \in \mathbb{R}^d$ (por ejemplo, $d = 100$) entrenado a partir de estadísticas globales de coocurrencia palabra-palabra. La similitud entre dos vectores no nulos $x_a, x_b \in \mathbb{R}^d$ suele evaluarse mediante la similitud coseno:

$$\cos(\theta) = \frac{x_a \cdot x_b}{\|x_a\|_2 \, \|x_b\|_2}$$

---

## 3. Aplicaciones, ventajas y limitaciones

| Representación | Aplicaciones habituales | Ventajas | Limitaciones |
| :--- | :--- | :--- | :--- |
| **One Hot Encoding** | Codificación categórica inicial o esquemas básicos de índices de vocabulario. | Simple y directa de construir para vocabularios pequeños. | Alta dimensionalidad y dispersión; crece mucho en memoria y no representa similitud entre palabras. |
| **Bag of Words (BoW)** | Comparación básica de documentos, conteo de términos y líneas base de clasificación. | Fácil de interpretar y operar con álgebra lineal. | Pierde el orden de las palabras y trata cada término de forma aislada. |
| **Frecuencia de Términos (TF)** | Ponderación inicial de términos más frecuentes dentro de un texto o colección. | Refleja mayor peso de términos repetidos dentro de una unidad textual. | Las palabras muy frecuentes sin carga temática pueden dominar si no se filtran o ponderan. |
| **Embeddings GloVe** | Búsqueda por similitud, analogías, agrupación y representación densa de palabras. | Dimensión compacta y continua que captura regularidades de coocurrencia. | Vectores estáticos por palabra (no cambian según el contexto de la oración) y dependen del corpus de entrenamiento. |

---

## 4. Notas extra del módulo: dispersión, orden y contexto

Al contrastar las técnicas trabajadas en el cuaderno, destacan tres puntos prácticos:

1. **Costo de la dispersión en One Hot:** Con un vocabulario de $1{,}000{,}000$ de palabras y $157{,}500{,}000$ tokens ($3{,}000$ libros $\times$ $3{,}500$ oraciones $\times$ $15$ palabras) a $4$ bytes por celda, la matriz densa alcanza unos $573\text{ TB}$, lo que motiva buscar representaciones más compactas o estructuras dispersas.
2. **Pérdida de orden y estructura en representaciones de bolsa:** Tanto en *Bag of Words* como en los conteos de *TF* del cuaderno, contar palabras ignora la secuencia en la que aparecen, por lo que oraciones con significados distintos o negaciones pueden compartir términos sin distinguir su función sintáctica.
3. **Relaciones vectoriales en GloVe:** Los *embeddings* permiten operaciones como similitud, analogías (`king - man + woman` o `paris - france + italy`) y detección de elementos atípicos en un grupo, aunque siguen asignando un único vector fijo a cada palabra fuera de contexto.

---

## 5. Referencias

1. Pennington, J., Socher, R., & Manning, C. D. (2014). *GloVe: Global Vectors for Word Representation*. [https://nlp.stanford.edu/projects/glove/](https://nlp.stanford.edu/projects/glove/)
2. Bird, S., Klein, E., & Loper, E. *Natural Language Processing with Python* (NLTK — `TreebankWordTokenizer` y `stopwords`). [https://www.nltk.org/](https://www.nltk.org/)
3. Documentación de Gensim (`gensim.downloader` y modelos preentrenados). [https://radimrehurek.com/gensim/](https://radimrehurek.com/gensim/)