---
tags:
  - metrica
  - clasificacion
  - explicabilidad
---

# 📊 Feature Importances

> **Proyectos donde lo usé:** [[02-Clasificación Iris]] · [[04-Supervivencia del Titanic]]
> **Volver al centro:** [[00-Mapa-Mental-IA]]

---

## 💡 ¿Qué es en 1 frase sencilla?
Es una propiedad de los modelos basados en árboles (como [[Árbol de Decisión]] y [[Random Forest]]) que suma `1.00` (**100%**) y te dice **qué porcentaje de importancia tuvo cada columna** para tomar las decisiones.

---

## ⚙️ ¿En qué se basa Random Forest para calcularlo? (Impureza de Gini)

No adivina ni usa opiniones: mide matemáticamente **cuánto logra "limpiar" o separar las clases cada pregunta** (reducción media de la **Impureza de Gini**):

* **Impureza máxima (`0.50`):** Un grupo mezclado 50% sobreviven / 50% mueren (puro caos).
* **Impureza cero (`0.00`):** Un grupo 100% puro (todos sobreviven o todos mueren).
* Cada vez que un árbol hace una pregunta (ej: *¿Es mujer?*), calcula cuánta impureza logró reducir, multiplicado por cuánta gente pasó por ese nodo.
* Al final, suma toda la "limpieza" conseguida por cada columna a lo largo de los cientos de árboles y la normaliza para que la suma total sea **100%**.

---

## 🚢 Ejemplo en [[04-Supervivencia del Titanic]]

| Variable | Importancia en Random Forest |
|---|---|
| **`Sex`** | **44.44%** |
| **`Fare`** (precio del billete) | **16.19%** |
| **`Pclass`** (clase) | **13.30%** |
| **`Age`** (edad) | **10.99%** |
| **`FamilySize`** (creada con [[Feature Engineering]]) | **6.09%** |
| Resto (`SibSp`, `Parch`, `Embarked_S`, `ViajaSolo`, `Embarked_Q`) | **8.99%** |

**Conclusión:** `Sex`, nivel socioeconómico (`Fare` + `Pclass`) y `Age` concentran el **84.92%** del poder de separación del modelo.

---

## 🔬 Cómo cerró el círculo en [[02-Clasificación Iris]]

En el Paso 1 del proyecto, al mirar el [[EDA y Pairplot]] con nuestros ojos, dijimos: *"Parece que los pétalos separan genial a las flores y los sépalos las mezclan"*.
En el Paso 5, le preguntamos a los 200 árboles de nuestro [[Random Forest]] (`best_rf.feature_importances_`) a qué medidas les hicieron caso realmente:

| Medida de la flor | Importancia en el Random Forest |
|---|---|
| **`petal_length` (Largo del pétalo)** | **45.80%** (`0.4580`) |
| **`petal_width` (Ancho del pétalo)** | **40.88%** (`0.4088`) |
| `sepal_length` (Largo del sépalo) | **10.20%** (`0.1020`) |
| `sepal_width` (Ancho del sépalo) | **3.12%** (`0.0312`) |

**Conclusión matemática:** Las dos medidas del **pétalo concentran el 86.68% de toda la decisión**, confirmando al 100% nuestra intuición visual del EDA.

---

## 💻 Código en Python
```python
importancias = pd.Series(best_rf.feature_importances_, index=X.columns).sort_values()
importancias.plot(kind="barh", color="teal")
```
*(Recuerda: se accede con punto `best_rf.feature_importances_`, porque es un atributo guardado dentro del modelo entrenado).*
