# Procesamiento de Lenguaje Natural
## Portafolio académico de Matemáticas Aplicadas

Repositorio académico que reúne los materiales, cuadernos de trabajo y recursos desarrollados durante el curso de **Procesamiento de Lenguaje Natural (PLN)**. El proyecto organiza los contenidos por módulos y combina fundamentos teóricos, formulación matemática e implementación en Python.

**Repositorio:** [Proyecto Final – Procesamiento de Lenguaje Natural](https://github.com/IsaacCA21/Proyecto-Final-Procesamiento-de-Lenguaje-Natural)

| Datos del proyecto | |
|---|---|
| **Curso** | Procesamiento de Lenguaje Natural |
| **Carrera** | Licenciatura en Matemáticas Aplicadas |
| **Autor** | Isaac Cortés Arellano |
| **Modalidad** | Proyecto integrador individual |
| **Periodo** |5to Semestre|
| **Plataforma** | GitHub |

---

## Descripción

El propósito de este repositorio es integrar y organizar los conocimientos estudiados a lo largo del curso, desde los fundamentos de la Inteligencia Artificial y el procesamiento de texto hasta los métodos de representación vectorial, clasificación, reducción dimensional y redes neuronales aplicadas al lenguaje.

Cada módulo reúne los cuadernos de Jupyter Notebook trabajados durante el curso y materiales complementarios para facilitar su consulta. Se incluyen explicaciones en Markdown, desarrollo matemático, ejemplos computacionales, resultados, visualizaciones, referencias e infografías.

El repositorio busca funcionar como un portafolio académico reproducible y como material de consulta para revisar los principales métodos y herramientas del PLN.

## Objetivos

- Comprender los fundamentos del Procesamiento de Lenguaje Natural y su relación con la Inteligencia Artificial.
- Representar texto mediante estructuras que puedan analizarse matemáticamente y procesarse con algoritmos.
- Aplicar herramientas de álgebra lineal, probabilidad, estadística y optimización a problemas de lenguaje.
- Implementar y comparar métodos de preprocesamiento, vectorización, clasificación y reducción dimensional en Python.
- Explorar modelos neuronales para el análisis y la generación de texto.
- Documentar los procedimientos, resultados, ventajas y limitaciones de cada método.
- Mantener un repositorio organizado que permita consultar y reproducir las prácticas del curso.

## Contenido del repositorio

Los módulos siguen la organización temática propuesta para el proyecto. Los enlaces apuntan a las carpetas correspondientes dentro de este repositorio.

| Módulo | Contenido principal |
|---|---|
| [01. Fundamentos de IA y PLN](./01_Fundamentos_IA_y_PLN/) | Lenguaje natural y formal, fundamentos de IA, autómatas, máquinas de estados finitos, Test de Turing y Habitación China. |
| [02. Preprocesamiento y morfología](./02_Preprocesamiento_y_Morfologia/) | Tokenización, normalización, expresiones regulares, stopwords, stemming, lematización y etiquetado gramatical. |
| [03. Representación vectorial y similitud](./03_Representacion_Vectorial_y_Similitud/) | Bag-of-Words, n-gramas, frecuencia de términos, TF-IDF y medidas de similitud y distancia entre textos. |
| [04. Modelos probabilísticos y análisis de sentimiento](./04_Modelos_Probabilisticos_y_Sentimiento/) | Clasificación de texto, Naive Bayes, Teorema de Bayes, independencia condicional, suavizado de Laplace y análisis de sentimientos. |
| [05. Reducción de dimensionalidad, SVD y LSA](./05_Reduccion_Dimensionalidad_SVD_y_LSA/) | PCA, SVD, LSA, aproximación de matrices de bajo rango, teorema de Eckart–Young y error de reconstrucción. |
| [06. Redes neuronales para PLN](./06_Redes_Neuronales_para_PLN/) | Perceptrón, perceptrón multicapa, descenso de gradiente, redes feedforward, CNN 1D, análisis de sentimiento con IMDB y generación de texto con Qwen. |

## Organización general

```text
Proyecto-Final-Procesamiento-de-Lenguaje-Natural/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── 01_Fundamentos_IA_y_PLN/
├── 02_Preprocesamiento_y_Morfologia/
├── 03_Representacion_Vectorial_y_Similitud/
├── 04_Modelos_Probabilisticos_y_Sentimiento/
├── 05_Reduccion_Dimensionalidad_SVD_y_LSA/
├── 06_Redes_Neuronales_para_PLN/
│
├── recursos/
└── infografias/
```

Cada carpeta temática puede contiene el cuaderno integrador del módulo, su README, la infografía y los recursos o datos necesarios para desarrollar las actividades.

## Herramientas y tecnologías

El proyecto utiliza principalmente Python y el ecosistema de herramientas para análisis de datos y PLN:

- **Python:** lenguaje utilizado para implementar los ejercicios.
- **Jupyter Notebook / Google Colab:** entornos para ejecutar y documentar los cuadernos.
- **NumPy y pandas:** operaciones numéricas y manipulación de datos.
- **Matplotlib y Seaborn:** elaboración de gráficas y visualizaciones.
- **NLTK y spaCy:** procesamiento lingüístico, tokenización y recursos léxicos.
- **scikit-learn:** vectorización, clasificación y reducción dimensional.
- **TensorFlow / Keras:** construcción y entrenamiento de redes neuronales.
- **PyTorch y Transformers:** carga y uso del modelo generativo Qwen en el módulo de redes neuronales.
- **Git y GitHub:** control de versiones y publicación del proyecto.

## Requisitos e instalación

Se recomienda utilizar **Python 3.10 o superior**, junto con Jupyter Notebook o Visual Studio Code con la extensión de Jupyter. Algunas prácticas pueden requerir versiones o recursos adicionales según la librería utilizada.

### 1. Clonar el repositorio

```bash
git clone https://github.com/IsaacCA21/Proyecto-Final-Procesamiento-de-Lenguaje-Natural.git
cd Proyecto-Final-Procesamiento-de-Lenguaje-Natural
```

### 2. Crear un entorno virtual (recomendado)

En Windows:

```bash
python -m venv .venv
.venv\Scripts\activate
```

En macOS o Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Instalar las dependencias

Si el repositorio incluye `requirements.txt`:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Las dependencias pueden variar entre módulos. Algunos cuadernos también descargan recursos lingüísticos o modelos durante su ejecución; las instrucciones específicas deben consultarse en el README de cada tema.

### 4. Abrir y ejecutar los cuadernos

**En Jupyter Notebook o VS Code:**

```bash
jupyter notebook
```

Abre la carpeta del módulo que quieras consultar y ejecuta el cuaderno correspondiente en orden, desde la primera celda hasta la última.

**En Google Colab:**

También es posible abrir los archivos `.ipynb` desde GitHub con Google Colab. En los cuadernos que utilicen archivos externos, verifica que los datos estén disponibles en el entorno de Colab y que las rutas de acceso sean correctas.

> Algunas actividades pueden requerir descargas de corpus, modelos preentrenados o recursos de NLTK y spaCy. Revisa las indicaciones del módulo antes de ejecutar todas las celdas.

## Datos y recursos utilizados

Los cuadernos emplean conjuntos de datos y recursos lingüísticos con fines de práctica, exploración y evaluación. Su procedencia y forma de acceso se documentan en el módulo correspondiente. Entre los recursos utilizados se encuentran:

- **Iris:** conjunto de datos de flores disponible desde `sklearn.datasets`, utilizado en ejercicios de análisis y reducción dimensional.
- **Movie Reviews:** corpus de reseñas de películas accesible mediante `nltk.corpus`, empleado en prácticas de clasificación y análisis de texto.
- **IMDB:** colección de reseñas de películas disponible mediante `keras.datasets.imdb`, utilizada para entrenar y evaluar modelos de análisis de sentimiento.
- **SMS Spam Collection:** conjunto de mensajes etiquetados como legítimos o spam, utilizado para explorar clasificación y representación vectorial de documentos. Su descarga y procedencia se indican en el módulo que lo utiliza.
- **GloVe:** vectores preentrenados de palabras desarrollados por el grupo de investigación de Stanford; pueden obtenerse mediante los recursos de descarga de Gensim.
- **UCI Machine Learning Repository:** repositorio de conjuntos de datos utilizados como fuente para distintas prácticas de clasificación y análisis.

Los datos que no estén incluidos directamente en el repositorio deben contar con un enlace de descarga o instrucciones para obtenerlos. No se deben asumir rutas locales específicas: cada cuaderno debe indicar dónde colocar los archivos externos que necesita.

## Desarrollo matemático y computacional

A lo largo de los módulos se relacionan conceptos de Matemáticas Aplicadas con procedimientos computacionales. Entre los principales se encuentran:

- **Teoría de conjuntos y relaciones:** clasificación, equivalencia y organización de unidades lingüísticas.
- **Álgebra lineal:** representación de documentos como vectores, productos punto, matrices término-documento, factorizaciones y proyecciones.
- **Probabilidad y estadística:** modelos probabilísticos para clasificación y análisis de sentimientos.
- **Optimización:** ajuste de parámetros mediante descenso de gradiente y funciones de pérdida.
- **Reducción dimensional:** PCA, SVD y aproximaciones de rango bajo para estudiar estructuras de datos y texto.
- **Aprendizaje automático y redes neuronales:** entrenamiento, evaluación y análisis de modelos aplicados a tareas de PLN.

## Reproducibilidad y uso

Para facilitar la revisión y reproducción de las actividades:

1. Ejecuta los cuadernos en el orden indicado y verifica las dependencias de cada módulo.
2. Conserva las salidas relevantes, como tablas, métricas y gráficas, para que los resultados puedan consultarse directamente desde GitHub.
3. Consulta las notas de Markdown para conocer el propósito de cada bloque y la interpretación de sus resultados.
4. Descarga los corpus y modelos externos siguiendo las instrucciones documentadas en cada tema.
5. Si cambias parámetros, datos o algoritmos, registra las modificaciones y explica cómo afectan los resultados.

Los resultados de los cuadernos dependen de los datos, las versiones de las librerías, los parámetros y el entorno de ejecución. Por ello, las observaciones deben interpretarse dentro de las condiciones específicas de cada práctica.

## Referencias y créditos

Las fuentes académicas, artículos, libros y documentos técnicos se citan en los README de los módulos o en los cuadernos donde se utilizan. Se da prioridad a publicaciones originales y documentación oficial de las herramientas.

Los conjuntos de datos, corpus, modelos preentrenados, librerías e imágenes de terceros conservan sus respectivas fuentes y atribuciones. Este repositorio tiene fines académicos y no reclama la autoría de materiales externos.

## Autor

**Isaac Cortés Arellano**  
Estudiante de la Licenciatura en Matemáticas Aplicadas.

Repositorio: [IsaacCA21 – Proyecto Final de Procesamiento de Lenguaje Natural](https://github.com/IsaacCA21/Proyecto-Final-Procesamiento-de-Lenguaje-Natural)

---

*Proyecto integrador individual del curso de Procesamiento de Lenguaje Natural.*
