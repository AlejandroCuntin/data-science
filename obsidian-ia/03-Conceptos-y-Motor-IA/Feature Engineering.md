---
tags:
  - concepto
  - preprocesamiento
---

# 🧪 Feature Engineering (Ingeniería de Variables)

> **Proyecto donde lo usé:** [[04-Supervivencia del Titanic]]
> **Volver al centro:** [[00-Mapa-Mental-IA]]

---

## 💡 ¿Qué es en 1 frase sencilla?
Es el arte de **crear columnas nuevas a partir de las originales** usando lógica del problema, para darle al algoritmo pistas mucho más claras de las que venían en bruto.

---

## 🚢 Ejemplo Real en [[04-Supervivencia del Titanic]]

El dataset original traía por separado `SibSp` (hermanos/cónyuge) y `Parch` (padres/hijos). Al combinarlas creamos dos variables nuevas:

1. **`FamilySize = SibSp + Parch + 1`** *(sumando al propio pasajero)*.
2. **`ViajaSolo = 1` si `FamilySize == 1`, si no `0`**.

### ¿Qué descubrimos gracias a estas columnas?
* **Patrón no lineal:** Viajar acompañado aumentaba mucho la supervivencia (**`50.56%`** frente al **`30.35%`** de quienes viajaban solos), pero las familias demasiado grandes (5+ personas) caían bruscamente (~15%) porque era muy difícil mantener a todos juntos hacia los botes.
* **Validación en el modelo:** En [[Feature Importances]] del [[Random Forest]], nuestra columna fabricada `FamilySize` ocupó el **5.º puesto (`6.09%`)**, superando a `SibSp` (`3.07%`) y `Parch` (`2.15%`) por separado.

---

## 💻 Código en Python ([[pandas]])
```python
df["FamilySize"] = df["SibSp"] + df["Parch"] + 1
df["ViajaSolo"] = (df["FamilySize"] == 1).astype(int)
```

---

## 🔗 Relacionado
* [[Missing Data e Imputación]] · [[Categorical Encoding (Binario y One-Hot)]] · [[Feature Importances]] · [[Random Forest]]
