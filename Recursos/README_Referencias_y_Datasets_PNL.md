# Referencias de investigación y conjuntos de datos del curso

## Presentación

Este documento reúne las fuentes académicas, libros y recursos técnicos que sirven de apoyo a los contenidos estudiados durante el curso de Procesamiento de Lenguaje Natural (PLN), aprendizaje automático y reducción dimensional. Las referencias se organizan por áreas temáticas para facilitar la identificación de los fundamentos teóricos, los métodos matemáticos y las herramientas utilizadas en las prácticas.

También se describen los conjuntos de datos y recursos lingüísticos empleados en los ejercicios, indicando su procedencia y la forma en que se relacionan con las actividades del curso.

---

## 1. Referencias de investigación y documentación

### 1.1. Fundamentos de inteligencia artificial y redes neuronales

Estas fuentes permiten contextualizar el desarrollo de los modelos neuronales, desde los primeros planteamientos matemáticos de una neurona artificial hasta las discusiones sobre la posibilidad de que una máquina manifieste comportamiento inteligente.

1. **Lane, H., Howard, C., & Hapke, H. (2019). _Natural Language Processing in Action_. Manning Publications.**  
   Libro orientado a la aplicación práctica del PLN. Explica técnicas para representar, procesar y analizar texto, y sirve como referencia para relacionar los conceptos del curso con implementaciones computacionales.  
   Sitio oficial: https://www.manning.com/books/natural-language-processing-in-action

2. **Turing, A. M. (1950). “Computing Machinery and Intelligence”. _Mind_, 59(236), 433–460.**  
   Trabajo histórico que plantea la pregunta de si las máquinas pueden pensar y propone el conocido juego de imitación como una forma de abordar esa cuestión. Su relación con el curso es principalmente histórica y conceptual: aporta contexto al desarrollo de la inteligencia artificial.  
   Documento: https://courses.cs.umbc.edu/471/papers/turing.pdf

3. **McCulloch, W. S., & Pitts, W. (1943). “A logical calculus of the ideas immanent in nervous activity”. _Bulletin of Mathematical Biophysics_, 5(4), 115–133.**  
   Investigación fundamental para los modelos neuronales artificiales. Presenta una formulación lógica y matemática de redes idealizadas de neuronas, antecedente importante de los modelos computacionales estudiados en el tema de perceptrón y redes neuronales.  
   Documento: https://www.cs.cmu.edu/~./epxing/Class/10715/reading/McCulloch.and.Pitts.pdf

### 1.2. Tokenización, procesamiento de texto y palabras vacías

Estas referencias respaldan las operaciones de preparación del texto, como la separación en tokens, el filtrado de palabras frecuentes con poca carga informativa y el uso de herramientas de PLN.

1. **Bird, S., Klein, E., & Loper, E. _Natural Language Processing with Python_.**  
   Material de referencia para el uso de NLTK en tareas como tokenización, acceso a corpus y eliminación de palabras vacías (*stopwords*).  
   Sitio oficial: https://www.nltk.org/

2. **spaCy. Documentación oficial: Linguistic Features — Stop Words.**  
   Describe cómo spaCy identifica palabras vacías mediante sus modelos y atributos lingüísticos. Es útil para comprender que las listas de *stopwords* dependen del idioma y de la biblioteca utilizada.  
   Documentación: https://spacy.io/usage/linguistic-features#stop-words

3. **scikit-learn. Documentación de `CountVectorizer` y `TruncatedSVD`.**  
   `CountVectorizer` permite transformar documentos en matrices de frecuencias de términos, mientras que `TruncatedSVD` reduce la dimensionalidad de matrices dispersas. Ambos recursos se relacionan con la representación vectorial y el análisis de documentos.  
   `TruncatedSVD`: https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.TruncatedSVD.html  
   `CountVectorizer`: https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.CountVectorizer.html

### 1.3. Representación vectorial y similitud semántica

Las siguientes fuentes se relacionan con la representación de palabras mediante vectores numéricos y con el uso de modelos preentrenados para comparar relaciones entre términos.

1. **Pennington, J., Socher, R., & Manning, C. D. (2014). “GloVe: Global Vectors for Word Representation”.**  
   Presenta GloVe, un método para obtener representaciones vectoriales de palabras a partir de estadísticas globales de coocurrencia. Es relevante para estudiar cómo las relaciones entre palabras pueden expresarse en un espacio vectorial.  
   Proyecto: https://nlp.stanford.edu/projects/glove/

2. **Bird, S., Klein, E., & Loper, E. _Natural Language Processing with Python_ (NLTK).**  
   La documentación de NLTK sirve como apoyo para el uso de `TreebankWordTokenizer`, que segmenta texto siguiendo convenciones lingüísticas, y de los corpus de palabras vacías.  
   Sitio oficial: https://www.nltk.org/

3. **Gensim. Documentación de `gensim.downloader` y modelos preentrenados.**  
   Explica cómo consultar y cargar recursos vectoriales previamente entrenados. En las prácticas, Gensim funciona como herramienta de acceso a modelos; los vectores GloVe tienen como referencia original el proyecto de Stanford citado anteriormente.  
   Documentación: https://radimrehurek.com/gensim/

### 1.4. Análisis de sentimientos y clasificación de texto

Estas investigaciones y recursos se relacionan con la identificación de opiniones, polaridad y categorías dentro de documentos escritos.

1. **Hutto, C. J., & Gilbert, E. (2014). “VADER: A Parsimonious Rule-based Model for Sentiment Analysis of Social Media Text”. _Proceedings of the International AAAI Conference on Web and Social Media (ICWSM)_.**  
   Presenta VADER, un método basado en reglas y un léxico de palabras asociado a sentimientos. Está orientado especialmente al análisis de textos breves de redes sociales y permite obtener una estimación de su polaridad.  
   Recurso del proyecto: https://github.com/cjhutto/vaderSentiment

2. **Pang, B., & Lee, L. (2004). “A Sentimental Education: Sentiment Analysis Using Subjectivity Summarization Based on Minimum Cuts”.**  
   Investigación sobre clasificación de opiniones y análisis de subjetividad en reseñas. Se relaciona con las prácticas de clasificación de reseñas y con el corpus `movie_reviews` disponible en NLTK.  
   Recurso de corpus y documentación: https://www.nltk.org/

3. **Ali, A., Matuszewski, S., Czupyt, J., & Ahmad, U. (2023). “Recipe Reviews and User Feedback”. UCI Machine Learning Repository, conjunto de datos 911.**  
   Conjunto de datos de reseñas y comentarios de usuarios sobre recetas. Puede utilizarse para estudiar opiniones expresadas en lenguaje natural y desarrollar ejercicios de clasificación o análisis de sentimientos.  
   Repositorio: https://archive.ics.uci.edu/dataset/911/recipe+reviews+and+user+feedback+dataset

### 1.5. Reducción dimensional, análisis semántico latente y descomposición matricial

Estas fuentes respaldan la reducción de matrices término-documento y la búsqueda de estructuras latentes en colecciones de texto.

1. **Deerwester, S., Dumais, S. T., Furnas, G. W., Landauer, T. K., & Harshman, R. (1990). “Indexing by Latent Semantic Analysis”. _Journal of the American Society for Information Science_, 41(6), 391–407.**  
   Trabajo fundacional sobre Análisis Semántico Latente (LSA). Propone utilizar técnicas de álgebra lineal para identificar relaciones de significado a partir de patrones de uso y coocurrencia de términos en documentos.  
   DOI: https://doi.org/10.1002/(SICI)1097-4571(199009)41:6%3C391::AID-ASI1%3E3.0.CO;2-9

2. **Halko, N., Martinsson, P. G., & Tropp, J. A. (2011). “Finding Structure with Randomness: Probabilistic Algorithms for Constructing Approximate Matrix Decompositions”. _SIAM Review_, 53(2), 217–288.**  
   Estudia algoritmos probabilísticos para obtener aproximaciones de descomposiciones matriciales. Es una referencia matemática y computacional relacionada con métodos eficientes de reducción dimensional.  
   DOI: https://doi.org/10.1137/090771806

3. **scikit-learn. Documentación de PCA, TruncatedSVD y LinearDiscriminantAnalysis.**  
   Documentación técnica de tres métodos para transformar datos a espacios de menor dimensión. PCA busca componentes que expliquen la varianza; TruncatedSVD aproxima una matriz mediante un número reducido de componentes; y LDA busca proyecciones que favorezcan la separación entre clases.  
   PCA: https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html  
   TruncatedSVD: https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.TruncatedSVD.html  
   LinearDiscriminantAnalysis: https://scikit-learn.org/stable/modules/generated/sklearn.discriminant_analysis.LinearDiscriminantAnalysis.html

4. **Wolfram MathWorld. “Eckart–Young Theorem”.**  
   Recurso matemático que explica el teorema de Eckart–Young, relacionado con la mejor aproximación de una matriz mediante otra de rango reducido bajo determinadas normas. Este resultado ayuda a fundamentar la interpretación de la aproximación de bajo rango en SVD.  
   https://mathworld.wolfram.com/Eckart-YoungTheorem.html

### 1.6 Redes neuronales y generación de texto

- McCulloch, W. S., & Pitts, W. (1943). *A logical calculus of the ideas immanent in nervous activity*. Bulletin of Mathematical Biophysics, 5(4), 115–133. https://www.cs.cmu.edu/~./epxing/Class/10715/reading/McCulloch.and.Pitts.pdf
- Lane, H., Howard, C., & Hapke, H. (2019). *Natural Language Processing in Action*. Manning Publications. https://www.manning.com/books/natural-language-processing-in-action
- Turing, A. M. (1950). *Computing Machinery and Intelligence*. Mind, 59(236), 433–460. https://courses.cs.umbc.edu/471/papers/turing.pdf
- Keras. *Keras API Documentation*. https://keras.io/api/
- Hugging Face. *Transformers Documentation*. https://huggingface.co/docs/transformers/
- Qwen Team. *Qwen2.5-3B-Instruct*. Hugging Face Model Hub. https://huggingface.co/Qwen/Qwen2.5-3B-Instruct

---

## 2. Conjuntos de datos y recursos lingüísticos

Los siguientes recursos se emplean en distintas prácticas para representar documentos, entrenar modelos, evaluar clasificadores y visualizar transformaciones. Algunos son corpus de texto; otros son colecciones de vectores preentrenados o conjuntos de datos numéricos.

### 2.1. Movie Reviews — NLTK

Corpus de reseñas cinematográficas disponible a través de NLTK. Contiene opiniones asociadas a categorías de sentimiento, por lo que permite realizar ejercicios de clasificación de texto, extracción de características y análisis de polaridad.

**Procedencia:** se descarga o carga desde el módulo de corpus de NLTK mediante sus herramientas de acceso a datos.  
**Uso en el curso:** prácticas de análisis de sentimientos y clasificación de reseñas.  
**Fuente:** https://www.nltk.org/

### 2.2. IMDB — Keras

Colección de reseñas de películas etiquetadas como positivas o negativas. En la versión distribuida por Keras se proporciona una división de entrenamiento y otra de prueba, lo que permite entrenar modelos y evaluar su capacidad de clasificación sobre ejemplos separados.

**Procedencia:** se carga mediante `keras.datasets.imdb`; Keras administra la descarga y preparación del conjunto.  
**Uso en el curso:** entrenamiento y evaluación de una red neuronal convolucional 1D para clasificar sentimientos.  
**Documentación:** https://keras.io/api/datasets/imdb/

### 2.3. GloVe — Stanford / Gensim

GloVe es un conjunto de representaciones vectoriales preentrenadas de palabras. Cada término se asocia con un vector numérico que permite estudiar proximidades y relaciones en un espacio semántico.

**Procedencia:** los modelos originales se publican en el proyecto GloVe de Stanford. En las prácticas pueden descargarse mediante `gensim.downloader`, que facilita el acceso a modelos disponibles. Gensim actúa como medio de descarga y carga; no es el creador original de los vectores GloVe.  
**Uso en el curso:** comparación de palabras mediante vectores y exploración de similitud semántica.  
**Fuentes:**  
- Proyecto GloVe: https://nlp.stanford.edu/projects/glove/  
- Gensim: https://radimrehurek.com/gensim/

### 2.4. Iris — scikit-learn

Conjunto de datos numéricos sobre tres especies de flores Iris. Cada registro contiene cuatro medidas: longitud y anchura del sépalo, y longitud y anchura del pétalo. Incluye la clase correspondiente a cada muestra.

**Procedencia:** puede cargarse directamente desde `sklearn.datasets` mediante `load_iris()`, sin descargar manualmente un archivo externo.  
**Uso en el curso:** experimentos de clasificación y visualización de datos al aplicar técnicas de reducción dimensional.  
**Documentación:** https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_iris.html

### 2.5. SMS Spam Collection — UCI Machine Learning Repository

Colección pública de mensajes SMS en inglés, etiquetados como legítimos (*ham*) o no solicitados (*spam*). Permite trabajar con documentos cortos y comparar sus características lingüísticas para distinguir ambas categorías.

**Procedencia:** se obtiene del repositorio UCI Machine Learning Repository. La ficha del conjunto describe las fuentes que integran la colección y ofrece los archivos para su descarga.  
**Uso en el curso:** representación de mensajes, análisis de documentos y prácticas de clasificación de texto.  
**Fuente:** https://archive.ics.uci.edu/dataset/228/sms

### 2.6. UCI Machine Learning Repository — otros conjuntos de datos

El repositorio de la Universidad de California en Irvine reúne conjuntos de datos utilizados en investigación y docencia sobre aprendizaje automático. En el curso se consulta como fuente de datos para ejercicios de clasificación y análisis; entre los recursos concretos relacionados con las prácticas se encuentra el conjunto de reseñas de recetas (*Recipe Reviews and User Feedback*, conjunto 911) y la colección SMS Spam.

**Procedencia:** los conjuntos se consultan y descargan desde las fichas individuales del repositorio UCI. Es importante citar la ficha específica del conjunto utilizado, en lugar de mencionar únicamente el repositorio general.  
**Uso en el curso:** ejercicios de clasificación y análisis de datos textuales.  
**Fuentes:**  
- Repositorio UCI: https://archive.ics.uci.edu/  
- Recipe Reviews and User Feedback: https://archive.ics.uci.edu/dataset/911/recipe+reviews+and+user+feedback+dataset  
- SMS Spam Collection: https://archive.ics.uci.edu/dataset/228/sms

---

## 3. Relación general con los contenidos del curso

| Área de estudio | Fuentes y recursos relacionados |
|---|---|
| Fundamentos de redes neuronales e inteligencia artificial | McCulloch y Pitts; Turing; Lane, Howard y Hapke |
| Tokenización y preprocesamiento | NLTK; spaCy; scikit-learn |
| Representación vectorial de palabras | GloVe; Gensim; NLTK |
| Análisis de sentimientos | VADER; Pang y Lee; Movie Reviews; IMDB; Recipe Reviews |
| Clasificación de documentos | SMS Spam Collection; UCI Machine Learning Repository |
| Reducción dimensional y LSA | Deerwester et al.; Halko et al.; PCA; TruncatedSVD; LDA; teorema de Eckart–Young |
| Redes neuronales aplicadas al texto | Lane et al.; documentación de Keras e IMDB |

## 4. Consideraciones sobre el uso de las fuentes

Las publicaciones académicas se utilizan como respaldo conceptual e histórico de los métodos estudiados. La documentación oficial se consulta para conocer el funcionamiento de las bibliotecas, sus funciones y sus procedimientos de implementación. Por su parte, los repositorios de datos proporcionan los corpus y colecciones empleados en los experimentos.

Es importante distinguir entre el origen de un recurso y la herramienta utilizada para acceder a él. Por ejemplo, GloVe fue desarrollado por el equipo de Stanford, mientras que Gensim permite descargar y cargar determinados modelos preentrenados. De manera similar, IMDB se obtiene a través de la interfaz de Keras, mientras que los mensajes SMS proceden del repositorio UCI.

Las descripciones de este documento son síntesis orientativas de la utilidad de cada fuente dentro del curso; no sustituyen la consulta de los artículos, libros, documentación o fichas originales. Cuando se utilicen resultados o datos concretos en un informe, se debe citar la fuente específica correspondiente.
