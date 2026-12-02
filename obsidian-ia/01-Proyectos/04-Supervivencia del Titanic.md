---
tags:
  - proyecto
  - clasificacion
  - supervisado
---

# 🚢 04 · Supervivencia del Titanic

> **Carpeta en el repositorio:** `04-titanic-supervivencia/`
> **Volver al centro:** [[00-Mapa-Mental-IA]]

---

## 💡 Objetivo del Proyecto
Predecir si un pasajero sobrevivió (`1`) o falleció (`0`) en el hundimiento del Titanic (**891 pasajeros**) enfrentándonos por primera vez a un **dataset sucio del mundo real**: valores nulos (*Missing Data*), texto sin codificar (*Encoding*) y creación de nuevas variables (*Feature Engineering*).

---

## 🔄 Flujo Completo en 6 Fases

1. **Autopsia de Datos Sucios:**
   * Inspeccionamos el dataset con `df.info()` y `df.isnull().sum()`: `Age` (177 nulos), `Cabin` (687 nulos — 77% vacío) y `Embarked` (2 nulos).
2. **EDA Socioeconómico Visual:**
   * **Sexo:** Sobrevivió el **74.20%** de las mujeres frente al **18.89%** de los hombres.
   * **Clase (`Pclass`):** 1ª Clase **62.96%**, 2ª Clase **47.28%**, 3ª Clase **24.24%**.
   * **Edad (`Age`):** Pico claro de supervivencia en niños pequeños (`0–10` años).
3. **Limpieza de Datos Faltantes ([[Missing Data e Imputación]]):**
   * Eliminamos columnas de ruido o exceso de nulos (`Cabin`, `PassengerId`, `Name`, `Ticket`).
   * Imputamos `Age` con la **mediana según `Pclass`** (1ª: 37 años, 2ª: 29, 3ª: 24) y `Embarked` con la **moda** (`"S"`). Resultado: **0 nulos**.
4. **[[Feature Engineering]] y [[Categorical Encoding (Binario y One-Hot)]]:**
   * Creamos `FamilySize = SibSp + Parch + 1` y `ViajaSolo` (acompañados sobrevivieron `50.56%` vs solos `30.35%`).
   * Codificamos `Sex` en binario (`female -> 1, male -> 0`) y `Embarked` con One-Hot Encoding (`pd.get_dummies(..., drop_first=True, dtype=int)`).
5. **Entrenamiento y Optimización ([[RandomizedSearchCV y Validación Cruzada]], `cv=5`):**
   * Dividimos 80% Train / 20% Test ([[Train-Test Split y Data Leakage]]) y aplicamos [[StandardScaler (Escalado)]].
   * Competimos [[Regresión Logística]] vs [[Random Forest]]:

| Modelo | CV Accuracy (Train) | Accuracy (Test) | F1-Score (Test) | Mejores Hiperparámetros |
|---|---|---|---|---|
| [[Regresión Logística]] | `80.33%` | `81.01%` | `0.7606` | `C=0.1` |
| [[Random Forest]] | `83.28%` | **`81.56%`** | `0.7591` | `n_estimators=100, max_depth=5, min_samples_split=5` |

6. **Evaluación Final y Explicabilidad:**
   * Con la [[Matriz de Confusión]] y [[Feature Importances]] comprobamos que `Sex` (`44.44%`), `Fare` (`16.19%`), `Pclass` (`13.30%`) y `Age` (`10.99%`) concentran el **84.92%** de la decisión del modelo.
   * Nuestra variable creada `FamilySize` (`6.09%`) quedó en **5.º lugar**, superando a `SibSp` (`3.07%`) y `Parch` (`2.15%`).

---

## 🔗 Conexiones en el Grafo
* **Tipo de problema:** [[Clasificación vs Regresión]] · [[Aprendizaje Supervisado vs No Supervisado]]
* **Preprocesamiento nuevo:** [[Missing Data e Imputación]] · [[Categorical Encoding (Binario y One-Hot)]] · [[Feature Engineering]]
* **Modelos:** [[Regresión Logística]] · [[Random Forest]]
* **Conceptos:** [[Train-Test Split y Data Leakage]] · [[StandardScaler (Escalado)]] · [[Overfitting vs Underfitting]] · [[RandomizedSearchCV y Validación Cruzada]]
* **Métricas:** [[Accuracy]] · [[F1-Score (Precisión y Recall)]] · [[Matriz de Confusión]] · [[Feature Importances]]
* **Librerías:** [[pandas]] · [[NumPy]] · [[scikit-learn]] · [[matplotlib y seaborn]]
