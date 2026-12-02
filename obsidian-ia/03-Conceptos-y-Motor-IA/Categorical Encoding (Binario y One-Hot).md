---
tags:
  - concepto
  - preprocesamiento
---

# 🔢 Categorical Encoding (Binario y One-Hot)

> **Proyecto donde lo usé:** [[04-Supervivencia del Titanic]]
> **Volver al centro:** [[00-Mapa-Mental-IA]]

---

## 💡 ¿Qué es en 1 frase sencilla?
Es la traducción obligatoria de **columnas de texto (variables categóricas)** a **números (`0` y `1`)** para que los algoritmos matemáticos de Machine Learning puedan operar con ellas.

---

## ⚙️ Los 2 Métodos que Aplicamos

### 1. Mapeo Binario (cuando solo hay 2 categorías)
Si una columna solo tiene dos valores posibles (como `Sex`: `"female"` y `"male"`), basta con traducirla a `1` y `0`:
```python
df["Sex"] = df["Sex"].map({"female": 1, "male": 0, 1: 1, 0: 0})
```
*(Truco defensivo: incluir `1: 1, 0: 0` hace la celda idempotente para que, si la ejecutas dos veces en Jupyter, no convierta los valores en `NaN`).*

### 2. One-Hot Encoding (cuando hay 3 o más categorías sin orden)
En `Embarked` hay 3 puertos: `"C"`, `"Q"` y `"S"`.
* **Error típico:** Asignar `C=1, Q=2, S=3`. Un modelo como [[Regresión Logística]] pensaría erróneamente que el puerto `S` "vale el triple" que `C`.
* **Solución correcta (`pd.get_dummies`):** Crear columnas binarias (`0` o `1`) indicando si el pasajero embarcó o no en cada puerto:
```python
df = pd.get_dummies(df, columns=["Embarked"], drop_first=True, dtype=int)
```
* **¿Por qué `drop_first=True`?** Si un pasajero tiene `Embarked_Q = 0` y `Embarked_S = 0`, el modelo ya deduce automáticamente que embarcó en `"C"`. Quitar la primera columna evita información redundante (*trampa de las variables dummy / multicolinealidad*).

---

## 🔗 Relacionado
* [[Missing Data e Imputación]] · [[Feature Engineering]] · [[StandardScaler (Escalado)]] · [[pandas]]
