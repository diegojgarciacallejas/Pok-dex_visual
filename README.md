<p align="center">
  <img src="docs/banner.png" alt="Pokédex visual" width="100%">
</p>
 
# Pokédex visual · Reto 1
![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![CLIP](https://img.shields.io/badge/CLIP-ViT--B%2F32-orange)
![FAISS](https://img.shields.io/badge/FAISS-index-blue)
![License](https://img.shields.io/badge/code-MIT-green)
![Dataset](https://img.shields.io/badge/dataset-CC%20BY%204.0-lightgrey)
 
**Autores:**
- Diego José García Callejas · dj.garcia.callejas@alumnos.upm.es
- Héctor Fernández Cano · hector.fernandez@alumnos.upm.es
 
**Grado:** Grado en Ciencia de Datos e Inteligencia Artificial (UPM)
 
**Asignatura:** Algoritmos y Arquitecturas para Procesado de Imágenes · Curso 2026–2027
 
| Cuaderno | Qué hace | Abrir |
|---|---|---|
| [`pokedex_visual.ipynb`](pokedex_visual.ipynb) | Cuaderno principal: análisis completo, experimentos y respuesta al reto | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/diegojgarciacallejas/Pok-dex_visual/blob/main/pokedex_visual.ipynb) |
| [`demo_pokedex.ipynb`](demo_pokedex.ipynb) | Demo: recorre un caso concreto y los resultados sin volver a entrenar | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/diegojgarciacallejas/Pok-dex_visual/blob/main/demo_pokedex.ipynb) |
 
**Vídeo de la demo (2 min):** [ver en OneDrive](https://upm365-my.sharepoint.com/:v:/g/personal/dj_garcia_callejas_alumnos_upm_es/IQD9cyFi01JlR6uevhl6ZS4iAatDC1DkXTIajhsXLAmMImQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=qUqJj6) · **Presentación:** [`presentacion_pokedex_visual.pdf`](presentacion_pokedex_visual.pdf)
 
## Descripción del reto
¿Se puede adivinar el tipo de un Pokémon solo con mirarlo? Este proyecto trata las imágenes como datos visuales para predecir `Type1` y `Type2`, y responde a dos preguntas: **qué tipos son indistinguibles a la vista** y **qué Pokémon es el peor clasificado y por qué**.
 
## Solución propuesta
1. **Datos y partición.** 809 originales; se excluye `Flying` como `Type1` (3 imágenes), quedando 806 originales y 17 clases. Test fijo de 162 originales (20 %, estratificado, semilla 42) y 5 folds de validación con el resto. El aumento de datos solo se aplica al entrenamiento.
2. **Rasgos clásicos.** Color (HSV, Lab, histogramas), forma (silueta, momentos de Hu), textura (GLCM, LBP, entropía, HOG) y puntos locales (SIFT/ORB con bolsa de palabras visuales). Selección por información mutua dentro de cada fold y cinco clasificadores ajustados con `GridSearchCV`.
3. **Embeddings profundos congelados.** ResNet18, ResNet50, EfficientNetB0, DINOv2-small y CLIP ViT-B/32, comparados con kNN y clasificadores ligeros.
4. **CLIP zero-shot.** Cinco estrategias de prompts y dos encuadres de la imagen, sin entrenar con nuestras etiquetas.
5. **Índice FAISS HNSW** sobre los embeddings de CLIP: votación de los 5 vecinos, comparación de tiempos con la búsqueda exhaustiva y recuperación multietiqueta de `Type2`.
6. **Modelo final.** Fusión tardía de probabilidades de Random Forest (60 %) y CLIP con regresión logística (40 %), combinada con el voto de FAISS (10 %; la fusión pesa el 90 % restante). Seleccionado con validación cruzada anidada.
 
## Dataset
Se usan dos versiones del dataset. Los cuadernos las descargan solos; no hace falta bajarlas a mano.
 
| Versión | Descripción | Descarga |
|---|---|---|
| **Original** | Tal como se publica en Kaggle: 809 imágenes PNG de 120×120 y `pokemon.csv` con `Type1` y `Type2`. | [OneDrive (original, ≈4 MB)](https://upm365-my.sharepoint.com/:u:/g/personal/dj_garcia_callejas_alumnos_upm_es/IQAWr1Ia_bp2TZZZH5nPwWHUAUUoHcJxVmKW2VdwjSZWzdI?e=ekSCVa&download=1) |
| **Modificado** | Versión balanceada con aumento de datos: sin la clase Flying y con 200 imágenes por tipo (`Type1`), completadas con transformaciones geométricas y fotométricas suaves (ver detalle más abajo). | [OneDrive (modificado, ≈26 MB)](https://upm365-my.sharepoint.com/:u:/g/personal/dj_garcia_callejas_alumnos_upm_es/IQBa-667zO4SQ56FIOlNR607AVm0KvE6x44WblfdgF_-4rQ?e=C284Pt&download=1) |
| **Resultados para la demo** | Embeddings de CLIP, predicciones de test y tablas exportadas por el cuaderno principal (apartado 13). | [OneDrive (`demo_pokedex.zip`, ≈7 MB)](https://upm365-my.sharepoint.com/:u:/g/personal/dj_garcia_callejas_alumnos_upm_es/IQCNaUPOgl2QTI35y1YwfFZEAaxqvop7w3PiTvJkCzCD8vE?e=26bXRJ&download=1) |
 
**Balanceo de clases.** Se elimina la clase `Flying` de `Type1`, porque solo tiene 3 imágenes (aparece mucho más como `Type2`, pero no se usa como clase principal). Las 17 clases restantes se completan hasta **200 imágenes cada una** aplicando las transformaciones descritas a continuación sobre imágenes originales de esa clase. `Type2` se conserva como etiqueta secundaria.
 
<details>
<summary><b>Transformaciones aplicadas al dataset modificado</b></summary>
 
| Transformación | Parámetros y aplicación |
|---|---|
| Rotación | Ángulo entre −12° y +12°, con interpolación bicúbica. Se utiliza un lienzo intermedio ampliado para evitar cortar el objeto. |
| Transformación afín | Escala uniforme entre 0,92 y 1,04 y desplazamientos horizontales y verticales de hasta ±3 % del ancho y alto. La escala y la posición finales se limitan si es necesario para mantener el Pokémon completo dentro del lienzo. |
| Recorte del fondo (*crop*) | Se elimina hasta un 4 % por lado, limitado al margen transparente disponible. Se conserva todo el objeto, se redimensiona uniformemente y se centra sobre un lienzo del tamaño original. |
| Brillo | Factor entre 0,92 y 1,08 mediante `ImageEnhance.Brightness`. |
| Saturación | Factor entre 0,95 y 1,05 mediante `ImageEnhance.Color`. |
| Contraste | Factor entre 0,92 y 1,08 mediante `ImageEnhance.Contrast`, calculado sobre los píxeles del objeto, excluyendo el fondo completamente transparente. |
| Gamma | Exponente entre 0,92 y 1,08, aplicando `salida = 255 × (entrada / 255)^gamma` a los canales RGB. |
| Ruido gaussiano suave | Media cero y desviación estándar entre 1 y 2,5, en la escala de intensidad 0–255. Se aplica únicamente a píxeles con alfa mayor que cero. Cada píxel recibe la misma perturbación en R, G y B para evitar motas de colores. |
| Desenfoque gaussiano | Radio entre 0,2 y 0,45 píxeles mediante `ImageFilter.GaussianBlur`. Se trabaja con colores premultiplicados por alfa para evitar bordes oscuros artificiales. |
| Reducción de resolución | Se reduce cada dimensión al 85–95 % de su tamaño y después se recuperan las dimensiones originales mediante interpolación bicúbica. |
 
</details>
 
**Fuente original:** [Pokemon Image Dataset](https://www.kaggle.com/datasets/vishalsubbiah/pokemon-images-and-types), de Vishal Subbiah, en Kaggle.
 
**Subconjunto usado (modificado):** 806 imágenes originales + 2.594 aumentadas = 3.400 imágenes (200 por cada uno de los 17 tipos de `Type1`).
 
## Resultados principales
 
| Enfoque | F1 macro (validación) |
|---|---|
| kNN con color | 0,284 |
| kNN con CLIP | 0,290 |
| Random Forest con rasgos clásicos | 0,329 |
| CLIP + SVM | 0,347 |
| CLIP zero-shot (atributos + recorte alfa) | 0,272 |
| **Fusión RF + CLIP-LR + FAISS** (CV anidada) | **0,364** |
 
**Test (162 originales):** F1 macro **0,468** (IC 95 %: 0,391–0,537) y accuracy **50,0 %** (IC 95 %: 43,2–56,8 %), frente a un F1 ≈ 0,06 del azar y un 14,1 % de accuracy prediciendo siempre la clase mayoritaria.
 
**FAISS HNSW frente a búsqueda exhaustiva:** recuperan los mismos 5 vecinos y el mismo F1 (0,235). Con un índice tan pequeño, la búsqueda exhaustiva es más rápida (0,016 frente a 0,038 ms por consulta).
 
**Respuesta al reto**
- **Tipos más reconocibles:** Ice (F1 0,80), Fire y Steel (0,73), Ghost (0,67).
- **Tipos prácticamente indistinguibles a la vista:** Rock (0,14), Dark (0,17), Dragon (0,22) y Psychic (0,25).
- **Pares que se confunden en los dos sentidos:** Poison ↔ Water, Dragon ↔ Rock y Dark ↔ Poison, sobre todo por el color dominante.
- **Peor clasificado:** Scrafty (Dark, predicho Fire con margen 0,671). Su cresta roja y su piel amarilla y anaranjada se parecen a las de un Pokémon de fuego.
 
## Cómo reproducir
 
### En Google Colab (recomendado)
1. Abrir el cuaderno con el botón **Open in Colab** de la tabla de arriba.
2. Activar una GPU: *Entorno de ejecución → Cambiar tipo de entorno de ejecución → GPU T4*.
3. *Entorno de ejecución → Ejecutar todo*. La primera celda instala las dependencias que falten y genera `requirements.txt`; el cuaderno descarga solo los datasets de OneDrive.
4. El apartado 6 muestra cómo se generó el dataset modificado. A partir del 7.1 se usa la versión publicada en OneDrive, para que todos los resultados salgan de las mismas imágenes. Semilla 42 en la partición y en los aumentos.
5. Al final (apartado 13) se exporta `demo_pokedex.zip` con los resultados que usa la demo.
 
**Entorno de Colab gratuito:** GPU NVIDIA T4 (16 GB), unos 12 GB de RAM y 2 núcleos de CPU. La GPU solo acelera la extracción de embeddings (CNN, DINOv2 y CLIP). Las partes más largas (búsqueda de hiperparámetros y validación anidada) se ejecutan en CPU, así que en Colab tardan bastante más que en el equipo de referencia. No hemos medido el tiempo total en Colab.
 
La **demo** no necesita GPU: descarga `demo_pokedex.zip` y se ejecuta entera en unos segundos.
 
### En local
```bash
pip install -r requirements.txt
```
Abrir `pokedex_visual.ipynb` con Jupyter o VS Code y ejecutar todo. En Mac con Apple Silicon, PyTorch usa la GPU mediante MPS; con NVIDIA, CUDA. Sin GPU también funciona, más despacio.
 
### Tiempos de ejecución
Medidos por el propio cuaderno (tabla del apartado 13) en el equipo donde se ejecutó la versión entregada:
 
**Equipo de referencia:** Apple M5 Max (CPU de 18 núcleos y GPU de 48 núcleos), 64 GB de RAM, PyTorch 2.15 con MPS y Python 3.14.
 
| Etapa | Tiempo |
|---|---|
| Extracción de rasgos clásicos (color, forma, textura, SIFT/ORB, BoVW) | ≈ 40 s |
| Selección exploratoria de variables (información mutua y redundancia) | ≈ 5 min |
| Búsqueda de hiperparámetros de los 5 modelos clásicos | ≈ 13 min |
| Embeddings profundos (ResNet18/50, EfficientNetB0, DINOv2, CLIP) | ≈ 45 s |
| Comparación de representaciones y clasificadores sobre CLIP | ≈ 2 min |
| Ablación del efecto del aumento | ≈ 2,5 min |
| Validación cruzada anidada (5 folds) | ≈ 30 min |
| **Total medido** | **≈ 55 min** |
 
El total no incluye la descarga de los datasets y de los modelos preentrenados ni el entrenamiento de la WGAN, que el cuaderno no cronometra.
 
## Licencia y créditos
- **Código:** licencia MIT (ver [`LICENSE`](LICENSE)).
- **Dataset original:** *Pokemon Image Dataset*, de Vishal Subbiah, disponible en [Kaggle](https://www.kaggle.com/datasets/vishalsubbiah/pokemon-images-and-types). Licencia [Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
- **Dataset modificado:** derivado del anterior, por lo que se redistribuye bajo la misma licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), con atribución al autor original e indicación de los cambios realizados (ver tabla de Dataset).
- Pokémon y sus nombres son marcas de Nintendo, Game Freak y The Pokémon Company. Uso exclusivamente académico.
 
