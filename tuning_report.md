# StreamLoop: informe de ajuste del modelo de cancelación

**Conclusión:** el Random Forest ajustado detecta 296 de 374 cancelaciones en test, frente a 186 de la línea base. A cambio, hace 151 ofertas innecesarias más. Antes de producción conviene compararlo con una regresión logística, que lo iguala en F2 en validación cruzada. El detalle está en `churn_tuning.ipynb`.

## Línea base frente al modelo ajustado (test: 1.409 clientes)

La línea base es un Random Forest con hiperparámetros por defecto. Ambos modelos usan el mismo preprocesamiento, la misma partición (80/20 estratificada, semilla 42) y el umbral por defecto.

| Métrica | Línea base | Ajustado | Cambio |
|---|---:|---:|---:|
| **F2** | 0,517 | **0,718** | +0,201 |
| Recall | 0,497 | 0,791 | +0,294 |
| Precisión | 0,612 | 0,524 | −0,088 |
| Accuracy | 0,783 | 0,754 | −0,029 |
| Average precision | 0,615 | 0,659 | +0,044 |
| ROC AUC | 0,822 | 0,845 | +0,023 |
| Cancelaciones detectadas | 186 | 296 | +110 |
| Cancelaciones no detectadas | 188 | 78 | −110 |
| Ofertas innecesarias | 118 | 269 | +151 |
| Clientes contactados | 304 | 565 | +261 |

El intervalo bootstrap del 95 % para el F2 del modelo ajustado es 0,679–0,751. El cambio compensa si el beneficio neto de contactar a un cliente que iba a cancelar supera **1,37 veces** el coste de una oferta innecesaria.

La mayor parte de la mejora en F2 se asocia al balanceo de clases, que lleva a marcar más clientes en riesgo. La capacidad de ordenarlos por riesgo (average precision) mejora mucho menos.

## Hiperparámetros finales

| Hiperparámetro | Valor |
|---|---|
| `n_estimators` | 307 |
| `max_depth` | 14 |
| `max_features` | 0.4 |
| `min_samples_leaf` | 62 |
| `min_samples_split` | 22 (sin efecto con hojas de al menos 62) |
| `class_weight` | `balanced_subsample` |
| `criterion` | `entropy` |
| `random_state` | 42 |

El resto queda por defecto. Las variables numéricas se escalan y las categóricas se codifican con one-hot, dentro del `Pipeline`.

## Elección de la métrica: F2

Perder un cliente que cancela cuesta más que hacer una oferta innecesaria. F2 da más peso al recall sin ignorar la precisión: en su fórmula, un falso negativo pesa 4 veces más que un falso positivo.

- **Accuracy:** responder siempre «No» obtiene 0,735 en validación sin detectar ninguna cancelación.
- **Recall solo:** responder siempre «Yes» obtiene 1,0.
- **Referencia para F2:** responder siempre «Yes» obtiene 0,644 en validación.

F2 es un supuesto, porque no disponemos de los costes reales del negocio.

## Búsqueda y estabilidad

Se hizo una búsqueda aleatoria (60 combinaciones) y después una rejilla (144 combinaciones), con validación cruzada estratificada de 5 folds y solo con los datos de entrenamiento. En `cv_results_`, el F2 de cada uno de los 5 mejores candidatos de cada búsqueda cambia entre 0,037 y 0,055 según el fold. Sus promedios difieren en menos de 0,005.

Después se compararon los modelos en 5 folds repetidos 5 veces, con otras particiones del entrenamiento:

| Modelo | F2 en búsqueda (media ± std) | F2 repetido (media ± std) | Rango repetido | Brecha entrenamiento-validación |
|---|---:|---:|---:|---:|
| Línea base | 0,503 ± 0,014 | 0,509 ± 0,031 | 0,438–0,571 | 0,487 |
| **Búsqueda amplia (elegida)** | 0,7246 ± 0,0158 | 0,723 ± 0,021 | 0,682–0,760 | **0,014** |
| Búsqueda fina | 0,7277 ± 0,0133 | 0,722 ± 0,018 | 0,684–0,756 | 0,024 |

En la columna «F2 en búsqueda», la línea base se evaluó con los mismos 5 folds.

**Compromiso elegido:** en la validación repetida, los dos modelos ajustados están empatados en promedio. La diferencia (fina menos amplia) es −0,0009 ± 0,0069, y la fina gana en 11 de 25 folds. Se eligió la búsqueda amplia por su menor brecha entre entrenamiento y validación.

**No es la opción que menos varía entre folds:** la fina tiene una desviación algo menor y tenía el mayor promedio en la búsqueda. Elegirla también sería defendible. La regla de desempate por brecha se fijó antes de ver la validación repetida.

## Límites y siguientes pasos

- **Alternativa más simple:** una regresión logística balanceada y sin ajustar obtiene F2 0,723 en validación repetida, con una brecha de 0,004. No se evaluó en test. Si no hay otra razón para preferir el Random Forest, se recomienda la logística.
- **Uso del test:** el notebook lo usa para evaluar la línea base y el modelo final. Durante el desarrollo, esas evaluaciones se repitieron para comprobar la reproducibilidad y tras corregir el código. Los modelos y sus cifras no cambiaron. La búsqueda fina y la logística no se evaluaron en test.
- **Comprobación posterior:** después de ver el test se probaron hojas más pequeñas, solo con entrenamiento, porque el óptimo de la rejilla estaba en su límite. No mejoraron el F2 ni se cambió el modelo.
- **Validación:** la validación repetida reutiliza los datos del ajuste (no es validación anidada) y sus folds no son independientes. No hay validación con datos posteriores en el tiempo.
- **Antes de producción:** definir los costes reales, ajustar el umbral solo con entrenamiento, calibrar las probabilidades si se van a usar como riesgo y validar con datos nuevos.
