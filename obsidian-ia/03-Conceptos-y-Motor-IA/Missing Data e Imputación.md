---
tags:
  - concepto
  - preprocesamiento
  - limpieza
---

# 🩹 Missing Data e Imputación

> **Proyecto donde lo usé:** [[04-Supervivencia del Titanic]]
> **Volver al centro:** [[00-Mapa-Mental-IA]]

---

## 💡 ¿Qué es en 1 frase sencilla?
Los **datos faltantes (`NaN`)** son huecos vacíos en una tabla del mundo real que hacen fallar a los algoritmos de Machine Learning; la **imputación** consiste en rellenarlos con criterio estadístico en lugar de tirar filas valiosas a la basura.

---

## ⚖️ Las 3 Estrategias ante Valores Nulos

| Estrategia | Cuándo usarla | Ejemplo en [[04-Supervivencia del Titanic]] |
|---|---|---|
| **1. Eliminar la columna (`drop`)** | Cuando falta un porcentaje enorme (>60–70%) o es ruido irrelevante | Eliminamos `Cabin` (**77% vacío**, 687 de 891 nulos) y columnas de ID/texto libre (`PassengerId`, `Name`, `Ticket`). |
| **2. Imputar con la Mediana por grupo** | En variables numéricas con huecos moderados (~20%) donde el valor depende de otro grupo | Rellenamos los **177 huecos de `Age`** con la mediana de cada clase (`Pclass`: **37 años** en 1ª, **29** en 2ª, **24** en 3ª). Es más preciso que usar una sola media global y resiste valores extremos (*outliers*). |
| **3. Imputar con la Moda (valor más frecuente)** | En variables categóricas (texto) con muy pocos huecos | Rellenamos los **2 huecos de `Embarked`** con `"S"` (Southampton), el puerto más común. |

---

## 💻 Código en Python ([[pandas]])
```python
# 1. Detectar nulos
df.isnull().sum()

# 2. Imputar Age con la mediana según Pclass
df["Age"] = df["Age"].fillna(df.groupby("Pclass")["Age"].transform("median"))

# 3. Imputar Embarked con la moda
df["Embarked"] = df["Embarked"].fillna(df["Embarked"].mode()[0])

# 4. Verificar que ya no quedan nulos
df.isnull().sum()  # Todo 0
```

---

## 🔗 Relacionado
* [[DataFrame, Limpieza y Deflactar]] · [[Feature Engineering]] · [[Categorical Encoding (Binario y One-Hot)]]
