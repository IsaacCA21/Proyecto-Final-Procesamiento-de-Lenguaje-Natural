# Tema 02: Tokenización, Stopwords y Análisis Semántico Latente (LSA)

## 1. Descripción del módulo

Este módulo reúne el trabajo práctico del cuaderno `notebook_tema_02_tokenizacion_stopwords_y_lsa.ipynb` sobre la preparación inicial de texto y el análisis de estructuras léxicas y temáticas:

- **Tokenización con expresiones regulares:** Segmentación de cadenas en unidades (*tokens*) mediante `re.split` y `re.compile(...).split`, contrastando patrones que descartan los delimitadores frente a patrones con grupos de captura que los conservan.
- **Filtrado de *stopwords*:** Depuración de palabras funcionales frecuentes (artículos, preposiciones, conjunciones, pronombres, etc.) utilizando una lista manual, catálogos de `nltk.corpus.stopwords` (inglés y español) y `spacy.lang.es.stop_words`.
- **Matrices de frecuencia y similitud por producto punto:** Construcción de representaciones vectoriales por oración en `pandas.DataFrame` para cuantificar coincidencias de términos entre pares de oraciones.
- **Análisis Semántico Latente (LSA):** Vectorización de documentos con `CountVectorizer` (eliminando *stopwords* de spaCy), extracción de componentes latentes mediante `TruncatedSVD` y evaluación del error de reconstrucción al variar el número de dimensiones retenidas.

---

## 2. Fundamento matemático

### Producto punto entre vectores de frecuencia
Dado un vocabulario de tamaño $V$ y dos oraciones o documentos representados por sus vectores de conteo $v_a, v_b \in \mathbb{R}^V$, el producto punto se define como:

$$v_a \cdot v_b = \sum_{j=1}^{V} v_{a,j}\, v_{b,j}$$

Un valor mayor indica mayor coincidencia en términos ponderados por su frecuencia en cada vector, sin normalizar por longitud ni por norma euclidiana.

### Descomposición en valores singulares truncada (LSA)
Sea $X \in \mathbb{R}^{m \times n}$ una matriz término-documento de $m$ documentos y $n$ términos. La aproximación de rango $k$ mediante SVD truncada es:

$$X_k = U_k \Sigma_k V_k^T$$

donde $U_k \in \mathbb{R}^{m \times k}$ representa los documentos en el espacio de $k$ dimensiones latentes, $\Sigma_k \in \mathbb{R}^{k \times k}$ es una matriz diagonal con los $k$ mayores valores singulares y $V_k \in \mathbb{R}^{n \times k}$ contiene los pesos de cada término en cada componente.

El error relativo de reconstrucción para $k$ dimensiones, medido en norma de Frobenius, se expresa como:

$$e(k) = \frac{\|X - X_k\|_F}{\|X\|_F}$$

A medida que $k$ crece hacia $\min(m, n)$, la aproximación $X_k$ recupera más varianza de $X$ y el error relativo disminuye.

---

## 3. Aplicaciones, ventajas y limitaciones

| Componente / Técnica | Aplicaciones habituales | Ventajas | Limitaciones |
| :--- | :--- | :--- | :--- |
| **Tokenización por regex** | Limpieza inicial, división de oraciones o separadores y extracción básica de unidades. | Rápida, transparente y fácil de ajustar a formatos específicos. | Puede producir cadenas vacías o cortar contracciones, siglas o decimales si el patrón es simple. |
| **Filtrado de *stopwords*** | Reducción de ruido antes de conteos, búsquedas o modelado temático. | Disminuye el tamaño del vocabulario y el peso de palabras muy frecuentes. | Distintas librerías incluyen listas distintas y quitar palabras vacías puede alterar el sentido en frases cortas. |
| **Producto punto sobre conteos** | Comparación rápida de coincidencia léxica entre oraciones o fragmentos. | Cálculo directo sobre matrices numéricas. | Sensible a la longitud de los textos; no distingue sinonimia ni relaciones morfológicas o contextuales. |
| **LSA (`TruncatedSVD`)** | Exploración de tópicos y reducción dimensional sobre matrices de frecuencias. | Captura patrones de coocurrencia en un espacio de menor dimensión. | Los tópicos son combinaciones lineales que pueden resultar difíciles de interpretar y requieren suficiente corpus. |

---

## 4. Notas extra del análisis: selección de *stopwords* y elección de $k$

Al contrastar los enfoques del cuaderno y el preprocesamiento de texto en español, conviene tener presentes dos puntos prácticos:

1. **Diferencia entre catálogos de *stopwords*:** En el cuaderno se observan distintos tamaños de listas según la fuente (una lista manual breve, `nltk.corpus.stopwords` con $198$ palabras en inglés y $313$ en español, y `spacy.lang.es.stop_words` con $521$ palabras). Cambiar el catálogo modifica qué palabras se conservan y, por tanto, altera tanto la matriz término-documento como los pesos de los componentes en LSA.
2. **Compromiso entre compresión y fidelidad al elegir $k$:** Retener pocas dimensiones ($k$ pequeño) simplifica la representación y resalta los ejes principales de coocurrencia, pero aumenta el error de reconstrucción respecto a la matriz original; retener más dimensiones reduce el error a costa de menor compresión.

---

## 5. Referencias

1. Bird, S., Klein, E., & Loper, E. *Natural Language Processing with Python* (NLTK). [https://www.nltk.org/](https://www.nltk.org/)
2. Documentación oficial de spaCy (Stop words y modelos en español). [https://spacy.io/usage/linguistic-features#stop-words](https://spacy.io/usage/linguistic-features#stop-words)
3. Documentación de scikit-learn (`TruncatedSVD` y `CountVectorizer`). [https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.TruncatedSVD.html](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.TruncatedSVD.html)