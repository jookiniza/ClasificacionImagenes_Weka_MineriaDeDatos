# Clasificacion de Imagenes y Ensamblaje de Modelos en Weka

Este proyecto de Minería de Datos se centra en el preprocesamiento, extracción de características y clasificación automatizada de un banco de imágenes (DB24). Todo el flujo de trabajo, desde el análisis de descriptores hasta la experimentación con algoritmos de Machine Learning, se ha realizado utilizando la herramienta Weka.

## Procesamiento y Extraccion de Caracteristicas
El conjunto de datos original fue transformado mediante la aplicación de filtros de procesamiento de imagen para evaluar su impacto en la clasificación posterior:
* **Filtros aplicados:** Charcoal, Edge2 y Gaussian Blur.

De estas imágenes se extrajeron descriptores globales que representan matemáticamente el contenido visual, generando los archivos de datos relacionales (.arff) presentes en este repositorio:
* **PHOG (Pyramid Histogram of Oriented Gradients):** Representación de formas y estructuras espaciales.
* **Edge Histogram:** Captura la distribución espacial de los bordes.
* **Spatial Pyramid of Local Binary Patterns:** Análisis de texturas mediante patrones binarios locales.

## Modelos de Clasificacion y Experimentacion
La investigación se dividió en dos fases analíticas:

1. **Clasificadores Base:** Evaluación de algoritmos como k-NN (variando métricas de distancia), Naive Bayes, Bayes-Net, Random Forest, Simple Logistic, SMO (Support Vector Machines) e HyperPipes.
2. **Tecnicas de Ensamblaje (Ensemble Learning):** Aplicación de meta-clasificadores para mejorar la robustez y la tasa de acierto:
   * Bagging
   * Boosting
   * Stacking
   * Majority Voting

## Conclusiones y Resultados
Tras las pruebas experimentales, se determinó que la combinación del filtro **Edge2 con el descriptor PHOG** ofrece el mejor rendimiento. Los resultados destacados incluyen:
* **SMO:** 80.5% de precisión (tasa de acierto).
* **Simple Logistic:** 76.5% de precisión.
* **Majority Voting:** Se consolidó como la arquitectura de ensamblaje óptima al combinar tres clasificadores, logrando un equilibrio eficiente entre precisión y coste computacional.

## Estructura del Repositorio
* **/datasets:** Contiene los archivos .arff con las características extraídas de las imágenes.
* **/docs:** Memorias técnicas detalladas de las dos fases del proyecto (modelos base y combinación de clasificadores).