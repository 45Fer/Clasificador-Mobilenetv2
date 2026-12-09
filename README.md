# Clasificador de Imágenes con MobileNetV2

Proyecto del 3er parcial desarrollado en Google Colab utilizando **Transfer Learning** con la arquitectura preentrenada **MobileNetV2** en TensorFlow/Keras para clasificar tres objetos físicos capturados en fotografías propias (`casco`, `goggles` y `mp4_5b`).

## Archivos del Repositorio
- `Clasificador_LuisFernandoLeonVelazquez.ipynb`: Cuaderno de Google Colab con el código ejecutado, gráficas y análisis.
- `matriz_confusion.png`: Matriz de confusión obtenida en validación.
- Imágenes `IMG_*.JPG`: 15 fotografías inéditas (5 por clase) usadas en la prueba final.

## Resumen de Resultados
| Métrica | Resultado |
| :--- | :---: |
| Imágenes de entrenamiento (80%) | 72 fotos (24 por clase) |
| Imágenes de validación (20%) | 18 fotos (6 por clase) |
| Exactitud en entrenamiento (`accuracy`) | **100.0%** |
| Exactitud en validación (`val_accuracy`) | **100.0%** |
| Exactitud en 15 fotos nuevas inéditas | **100.0% (15/15)** |

## Prompt Utilizado
> Ayúdame a implementar, entrenar y evaluar un modelo de clasificación de imágenes en Google Colab utilizando Transfer Learning con MobileNetV2 en TensorFlow/Keras para distinguir 3 clases personalizadas (casco, goggles y mp4_5b) a partir de un dataset propio de 90 fotografías (dividido en 80% entrenamiento y 20% validación), generando la curva de exactitud, la matriz de confusión y la validación con 15 imágenes nuevas fuera del dataset.

![Matriz de Confusión](matriz_confusion.png)
