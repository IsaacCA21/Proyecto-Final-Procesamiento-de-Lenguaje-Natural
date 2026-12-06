# Tema 05: Reducción de Dimensionalidad, SVD y LSA

## 1. Descripción del módulo

Este módulo reúne los siete cuadernos de clase integrados en `tema_05_reduccion_dimensionalidad_svd_lsa.ipynb`. El objetivo es estudiar cómo representar datos numéricos y documentos con un número menor de dimensiones, relacionando técnicas de álgebra lineal con tareas de Procesamiento del Lenguaje Natural.

El cuaderno desarrolla los siguientes enfoques:

- **Análisis de Componentes Principales (PCA):** reducción de variables numéricas mediante direcciones ortogonales que maximizan la varianza.
- **Descomposición en Valores Singulares (SVD):** factorización matricial y aproximación de rango reducido.
- **Análisis Semántico Latente (LSA):** aplicación de SVD truncada a matrices de texto para representar documentos y términos en un espacio latente.
- **Análisis Discriminante Lineal (LDA):** proyección supervisada que busca separar clases conocidas.
- **Evaluación de la reducción:** comparación de similitud, varianza explicada y error de reconstrucción.

El cuaderno principal integra `01_PCA_Iris.ipynb`, `02_TFIDF_LSA_y_Similitud.ipynb`, `03_Analisis_Discriminante_Lineal.ipynb`, `04_SVD_y_LSA.ipynb`, `05_LSA_3D.ipynb`, `06_Error_de_Reconstruccion.ipynb` y `07_PCA_Mensajes_SMS.ipynb`.

## 2. Fundamento matemático

### Descomposición en valores singulares (SVD)

Para una matriz \(X\in\mathbb{R}^{m\times n}\), la descomposición en valores singulares se expresa como:

\[
X=U\Sigma V^T
\]

Las columnas de \(U\) y \(V\) son vectores singulares ortonormales, mientras que \(\Sigma\) contiene los valores singulares ordenados de mayor a menor:

\[
\sigma_1\geq\sigma_2\geq\cdots\geq\sigma_r>0
\]

Al conservar únicamente los primeros \(k\) valores singulares se obtiene:

\[
X_k=U_k\Sigma_kV_k^T
\]

Esta aproximación representa la matriz original con menos componentes. El parámetro \(k\) controla el nivel de reducción y la cantidad de información que se conserva.

### Error de reconstrucción y teorema de Eckart–Young

La SVD truncada proporciona la mejor aproximación de rango \(k\) en norma de Frobenius. El error relativo utilizado en el cuaderno es:

\[
E_k=\frac{\|X-X_k\|_F}{\|X\|_F}\times100
\]

donde:

\[
\|A\|_F=\sqrt{\sum_i\sum_j a_{ij}^2}
\]

Al aumentar \(k\), el error de reconstrucción disminuye o permanece igual. Si se conservan todas las dimensiones disponibles, la reconstrucción puede recuperar la matriz original y el error llega a cero.

### Análisis de Componentes Principales (PCA)

PCA busca direcciones ortogonales que expliquen la mayor varianza de los datos. Primero se centra la matriz:

\[
X_c=X-\mathbf{1}\mu^T
\]

Después se obtiene la matriz de covarianza:

\[
S=\frac{1}{m-1}X_c^TX_c
\]

Los vectores propios de \(S\) determinan las direcciones principales. Si \(W_k\) contiene los primeros \(k\) vectores propios, la proyección se calcula como:

\[
Z=X_cW_k
\]

La proporción de varianza explicada por la componente \(i\) es:

\[
\rho_i=\frac{\lambda_i}{\sum_j\lambda_j}
\]

PCA permite visualizar datos, reducir variables redundantes y preparar representaciones para otros algoritmos. Cuando las variables tienen escalas muy distintas, debe evaluarse si conviene estandarizarlas antes del análisis.

### Análisis Semántico Latente (LSA)

LSA aplica SVD truncada a una matriz documento-término, que puede construirse con frecuencias o pesos TF-IDF. En la orientación utilizada en el cuaderno:

\[
X\in\mathbb{R}^{m\times n}
\]

La factorización truncada es:

\[
X\approx U_k\Sigma_kV_k^T
\]

Las coordenadas de los documentos en el espacio latente se obtienen mediante:

\[
Z=U_k\Sigma_k
\]

La representación permite comparar documentos mediante similitud del coseno y explorar patrones de coocurrencia entre términos. LSA no comprende el lenguaje como una persona: sus resultados dependen del corpus, el vocabulario, el preprocesamiento y el número de componentes retenidas.

### Diferencia entre PCA, SVD, LSA y LDA

| Método | Tipo | Objetivo principal | Aplicación en el módulo |
|---|---|---|---|
| **PCA** | No supervisado | Maximizar la varianza explicada | Iris y mensajes SMS |
| **SVD** | Factorización matricial | Descomponer y aproximar matrices con menor rango | Fundamento de la reducción |
| **LSA** | No supervisado, basado en SVD | Representar documentos mediante patrones latentes | Búsqueda semántica y temas |
| **LDA** | Supervisado | Encontrar proyecciones que separen clases conocidas | Ejemplo de clasificación de mensajes |

En este cuaderno, LDA significa *Linear Discriminant Analysis*. No se refiere a *Latent Dirichlet Allocation*, que es otro método utilizado para modelado de temas.

## 3. Aplicaciones, ventajas y limitaciones

| Enfoque / experimento | Aplicaciones habituales | Ventajas | Limitaciones |
|---|---|---|---|
| **PCA — Iris** | Exploración y visualización de datos numéricos | Resume varias variables en componentes y permite medir la varianza explicada | Las componentes son combinaciones de las variables originales y pueden ser difíciles de interpretar |
| **TF-IDF + LSA** | Búsqueda de información y comparación de documentos | Puede relacionar documentos con vocabulario parcialmente distinto | Depende del corpus y puede perder información al reducir dimensiones |
| **SVD** | Compresión, aproximación y análisis de matrices | Ofrece una factorización matemática y una aproximación de rango reducido | La truncación introduce error; el costo depende del tamaño de la matriz |
| **LDA supervisado** | Clasificación y separación de clases | Utiliza las etiquetas para buscar direcciones discriminantes | Requiere etiquetas y su evaluación debe realizarse con datos no vistos |
| **PCA — SMS** | Exploración de mensajes representados con TF-IDF | Permite estudiar la varianza acumulada en datos textuales vectorizados | Una muestra pequeña no representa necesariamente la distribución de mensajes reales |

## 4. Resultados y notas metodológicas

Al ejecutar el cuaderno con los datos de ejemplo se obtienen las siguientes observaciones:

1. **PCA con Iris:** las tres primeras componentes explican aproximadamente el `99.48 %` de la varianza del conjunto de datos (PC1: `92.46 %`, PC2: `5.31 %` y PC3: `1.71 %`).
2. **Búsqueda semántica:** para la consulta sobre un perro feliz, el documento que menciona un canino alegre obtiene una similitud de `0.9978`, seguido por el documento que menciona un perro (`0.9714`). Se trata de un corpus didáctico pequeño.
3. **Comparación TF-IDF y LSA:** las similitudes cambian al proyectar los documentos en el espacio latente. La reducción puede acercar algunas parejas y separar otras; no garantiza un aumento general de similitud.
4. **LDA supervisado:** el ejemplo utiliza seis mensajes tanto para ajustar el modelo como para revisar sus predicciones. Por ello, sus resultados son demostrativos y no constituyen una evaluación de generalización.
5. **Error de reconstrucción:** en el corpus utilizado, el error disminuye de `85.53 %` con \(k=1\) a `0 %` con \(k=11\). El último resultado corresponde a conservar todas las dimensiones disponibles.
6. **PCA en SMS:** por defecto se utiliza un corpus de respaldo de 16 mensajes. La varianza acumulada llega al `100 %` al conservar todas las componentes disponibles para esa muestra; no debe interpretarse como evidencia de que una representación de pocas dimensiones sea suficiente para cualquier colección de SMS.

### Consideraciones de evaluación

- Los ejemplos de búsqueda y extracción de temas utilizan corpus pequeños construidos para observar el funcionamiento de LSA.
- El ejemplo de LDA revisa los mismos mensajes usados para entrenar. Para medir su capacidad predictiva se requiere una separación entre entrenamiento y prueba o validación cruzada.
- El conjunto SMS utiliza un corpus de respaldo por defecto. Puede intentarse la descarga del conjunto público modificando `USAR_DATASET_REMOTO = True` en el bloque correspondiente.
- El error de reconstrucción depende de la matriz y de las dimensiones disponibles. Un error de cero al conservar el rango completo no significa que una reducción intensa no haya perdido información.
- El signo de los vectores singulares y de las componentes puede cambiar sin alterar la validez matemática de la representación.

## 5. Desarrollo práctico del cuaderno

1. **PCA con Iris:** exploración de las cuatro características, proyección en tres componentes y análisis de varianza explicada.
2. **TF-IDF, LSA y búsqueda semántica:** vectorización del corpus, reducción mediante SVD truncada y ordenamiento por similitud del coseno.
3. **Comparación de similitud:** cálculo de similitud y distancia en el espacio TF-IDF y en el espacio latente.
4. **LDA supervisado:** proyección de mensajes etiquetados como normales o spam.
5. **Factorización SVD:** revisión de las matrices \(U\), \(\Sigma\) y \(V^T\).
6. **LSA en dos dimensiones:** representación de documentos y términos en el espacio latente.
7. **LSA en tres dimensiones:** visualización de documentos y planos de referencia.
8. **Error de reconstrucción:** comparación del error relativo para distintos valores de \(k\).
9. **Análisis de corpus propios:** lectura de archivos `.txt`, extracción de temas y análisis de reconstrucción.
10. **PCA aplicado a mensajes SMS:** representación TF-IDF, reducción de variables y varianza acumulada.

## 6. Variación experimental

Se propone modificar el número de componentes \(k\) y comparar:

- La varianza explicada acumulada en PCA.
- El error relativo de reconstrucción en SVD.
- La similitud entre documentos antes y después de la proyección LSA.
- La interpretación de los términos y documentos en los espacios latentes 2D y 3D.

También se puede sustituir el corpus de ejemplo por archivos de texto propios. Para ello, se coloca cada archivo `.txt` en el mismo directorio del cuaderno; cada línea no vacía se interpreta como un documento.

## 7. Requisitos y ejecución

Dependencias principales:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter nltk
```

Para ejecutar localmente:

```bash
jupyter notebook
```

Después, abre `tema_05_reduccion_dimensionalidad_svd_lsa.ipynb` y ejecuta las celdas en orden. También puede abrirse directamente en Google Colab.

El conjunto Iris se carga desde scikit-learn. El análisis SMS utiliza un corpus de respaldo pequeño por defecto; la descarga del conjunto público es opcional. Los archivos `.txt` propios deben colocarse junto al cuaderno o en el directorio de trabajo de Colab.

## 8. Referencias

1. Deerwester, S., Dumais, S. T., Furnas, G. W., Landauer, T. K. y Harshman, R. (1990). *Indexing by Latent Semantic Analysis*. Journal of the American Society for Information Science, 41(6), 391–407. [https://doi.org/10.1002/(SICI)1097-4571(199009)41:6<391::AID-ASI1>3.0.CO;2-9](https://doi.org/10.1002/(SICI)1097-4571(199009)41:6<391::AID-ASI1>3.0.CO;2-9)
2. Halko, N., Martinsson, P. G. y Tropp, J. A. (2011). *Finding Structure with Randomness: Probabilistic Algorithms for Constructing Approximate Matrix Decompositions*. SIAM Review, 53(2), 217–288. [https://doi.org/10.1137/090771806](https://doi.org/10.1137/090771806)
3. Scikit-learn. *PCA, TruncatedSVD y LinearDiscriminantAnalysis*. Documentación oficial: [PCA](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html), [TruncatedSVD](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.TruncatedSVD.html) y [LinearDiscriminantAnalysis](https://scikit-learn.org/stable/modules/generated/sklearn.discriminant_analysis.LinearDiscriminantAnalysis.html).
4. Wolfram MathWorld. *Eckart–Young Theorem*. [https://mathworld.wolfram.com/Eckart-YoungTheorem.html](https://mathworld.wolfram.com/Eckart-YoungTheorem.html)


