# Tema 04: Análisis de Sentimientos y Clasificación con Naive Bayes

## 1. Descripción del módulo

Este módulo reúne los tres cuadernos de clase integrados en `tema_04_analisis_de_sentimientos_y_naive_bayes.ipynb` para abordar el análisis de sentimientos desde dos perspectivas complementarias en Procesamiento de Lenguaje Natural:

- **Análisis de sentimientos con VADER (`SentimentIntensityAnalyzer`):** Uso de un lexicón con pesos de polaridad (incluyendo emoticonos, jerga y expresiones multipalabra como `"can't stand"` o `"fed up"`) combinado con reglas de intensidad, negaciones y puntuación para producir proporciones (`neg`, `neu`, `pos`) y un puntaje compuesto (`compound`).
- **Multinomial Naive Bayes en reseñas de películas (`nltk.corpus.movie_reviews`):** Construcción de matrices *Bag of Words* con `Counter` sobre 2,000 reseñas (`pos` / `neg`), entrenamiento de `MultinomialNB`, reescalado de probabilidad a la escala $[-4, 4]$ y evaluación del error medio y la precisión en entrenamiento (`96.50%`).
- **Multinomial Naive Bayes en reseñas de recetas (`ucimlrepo`, ID 911 — *Recipe Reviews and User Feedback*):** Carga del dataset de 18,182 filas y 15 columnas, definición de polaridad binaria a partir de `stars >= 4`, vectorización con `CountVectorizer(stop_words='english', max_features=5000)` y evaluación en entrenamiento (`87.75%` de *accuracy* y error medio `2.7`).

---

## 2. Fundamento matemático

### Puntaje compuesto en VADER
En VADER, cada palabra o expresión con valencia se ajusta según reglas locales (como modificadores de intensidad, negaciones, signos de exclamación o énfasis en mayúsculas) para obtener una suma $x$. El índice `compound` normaliza $x$ al intervalo $[-1, 1]$ mediante:

$$\text{compound} = \frac{x}{\sqrt{x^2 + \alpha}}$$

donde $\alpha$ es una constante de normalización (por defecto $\alpha = 15$).

### Clasificador Multinomial Naive Bayes
Dado un documento representado por su vector de conteos de términos $d = (tf_1, tf_2, \dots, tf_{|V|})$ sobre un vocabulario de tamaño $|V|$, el clasificador *Multinomial Naive Bayes* estima la probabilidad de una clase $c$ mediante el teorema de Bayes y el supuesto de independencia condicional entre palabras dada la clase:

$$P(c \mid d) \propto P(c) \prod_{j=1}^{|V|} P(w_j \mid c)^{tf_j}$$

En los cuadernos de clase, la probabilidad de la clase positiva $\hat{p}_+ = P(c = 1 \mid d)$ obtenida con `predict_proba` se reescala al rango $[-4, 4]$ mediante:

$$\hat{s} = 8\,\hat{p}_+ - 4$$

y el error absoluto respecto a la etiqueta de polaridad $y \in \{-1, 1\}$ se calcula como:

$$\text{error} = |\hat{s} - y|$$

---

## 3. Aplicaciones, ventajas y limitaciones

| Enfoque / Experimento | Aplicaciones habituales | Ventajas | Limitaciones |
| :--- | :--- | :--- | :--- |
| **VADER (`SentimentIntensityAnalyzer`)** | Monitoreo rápido de opiniones, textos breves, redes sociales y comentarios con emoticonos o énfasis. | No requiere entrenar un modelo supervisado; maneja emoticonos, modificadores y negaciones sencillas (`"not a bad choice"`). | Depende de un lexicón predefinido y de reglas fijas; puede quedarse corto ante sarcasmo o dominios muy especializados. |
| **Multinomial NB — Películas (`movie_reviews`)** | Clasificación binaria de reseñas extensas con vocabulario amplio (`39,768` términos en el cuaderno). | Rápido de entrenar sobre conteos de palabras; alcanza `96.50%` de precisión sobre los datos de entrenamiento. | Evalúa en entrenamiento (sin *train/test split*) y usa una matriz dispersa de alta dimensionalidad. |
| **Multinomial NB — Recetas (UCI #911)** | Análisis de sentimiento de comentarios culinarios asociados a calificaciones por estrellas (`stars`). | Escala a `18,182` registros acotando el vocabulario con `CountVectorizer(stop_words='english', max_features=5000)` (`87.75%` de *accuracy*). | También mide desempeño en entrenamiento; requiere revisar `stars = 0` (sin calificación) y ruido textual como entidades HTML. |

---

## 4. Notas extra del módulo: evaluación, datos y preprocesamiento

Al revisar en conjunto los tres notebooks, destacan tres aspectos metodológicos clave:

1. **Evaluación sobre el mismo conjunto de entrenamiento:** Tanto en peliculas como en recetas, la precisión (`96.50%` y `87.75%`) y el error medio (`3.0` y `2.7`) se calculan sobre los mismos datos usados en `.fit()`, por lo que no miden generalización en datos no vistos.
2. **Significado de `stars = 0` en el dataset de recetas:** En la documentación del dataset UCI #911, `stars` va de `1` a `5` y `0` indica ausencia de calificación; al aplicar `s >= 4` para asignar `1` o `-1`, los comentarios sin calificación quedan agrupados junto con las valoraciones bajas (`-1`).
3. **Ruido textual y señales de contexto:** En los comentarios de recetas aparecen fragmentos con entidades HTML o etiquetas (como `&#34;` o `<p>`), mientras que en VADER se evidencia cómo modificadores (`very`) y negaciones (`not a bad choice`) alteran la polaridad resultante.

---

## 5. Referencias

1. Hutto, C. J., & Gilbert, E. (2014). *VADER: A Parsimonious Rule-based Model for Sentiment Analysis of Social Media Text*. ICWSM. [https://github.com/cjhutto/vaderSentiment](https://github.com/cjhutto/vaderSentiment)
2. Pang, B., & Lee, L. (2004). *A Sentimental Education: Sentiment Analysis Using Subjectivity Summarization Based on Minimum Cuts*. ACL (`nltk.corpus.movie_reviews`). [https://www.nltk.org/](https://www.nltk.org/)
3. Ali, A., Matuszewski, S., Czupyt, J., & Ahmad, U. (2023). *Recipe Reviews and User Feedback* (UCI Machine Learning Repository, ID 911). [https://archive.ics.uci.edu/dataset/911/recipe+reviews+and+user+feedback+dataset](https://archive.ics.uci.edu/dataset/911/recipe+reviews+and+user+feedback+dataset)
```