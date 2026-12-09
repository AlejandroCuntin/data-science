# Predictor de Precios de Viviendas en España · Regresión Tabular y *Feature Selection*

Proyecto de **regresión supervisada** para predecir el **precio de venta real (`€`)** de viviendas en España a partir de sus características físicas (superficie en m², habitaciones, baños, planta, ascensor, garaje, terraza…) y su **ubicación** (barrio / distrito).

Conecta directamente con el [Proyecto 01 (EDA Vivienda España)](../01-eda-vivienda-espana/): allí analizamos el esfuerzo hipotecario a nivel macroeconómico; aquí bajamos al terreno real construyendo un **tasador automático con Machine Learning**.

---

## 🎯 ¿Qué vamos a aprender aquí que NO tenían los proyectos anteriores?

En el **Proyecto 03** programamos una Regresión Lineal desde cero con **1 sola variable** (`Años de experiencia -> Salario`), y en los **Proyectos 02 y 04** resolvimos problemas de **clasificación** (etiquetas). Ahora damos el salto a la **regresión tabular del mundo real** con decenas de variables:

### 1. Métricas de Error en Dinero Real (`MAE`, `RMSE` y `R²`)
En clasificación medíamos `Accuracy` y `F1-Score`. Aquí no tiene sentido preguntar si acertaste al céntimo exacto si una casa vale `342.500 €`:
* **Qué aprenderemos:** Medir cuánto se equivoca el modelo en euros reales con **MAE** (*Error Absoluto Medio*, ej. *"falla ±28.000 € de media"*), **RMSE** (castiga mucho más los fallos gordos en pisos de lujo) y **$R^2$** (qué porcentaje de la variación del precio explica el modelo).

### 2. Selección de Características (*Feature Selection*) y Regularización (`Lasso L1` vs `Ridge L2`)
Cuando tienes muchas columnas (baños, m², garaje, piscina, trastero, orientación, planta, distrito…), algunas disparan el precio y otras son puro ruido.
* **Qué aprenderemos:**
  * Usar mapas de correlación y **Regularización Lasso (`L1`)**, capaz de **apagar automáticamente a `0` el peso de las variables irrelevantes**.
  * Comparar **Ridge (`L2`)** vs **Lasso (`L1`)** y validar con `Feature Importances` qué pesa de verdad (ubicación, m², baños…) frente a detalles secundarios.

### 3. Precios Asimétricos (*Log-Transform*) y *Outliers*
Los precios de vivienda no siguen una campana simétrica: la mayoría están entre `150.000 €` y `500.000 €`, pero unos pocos áticos de lujo de `3.000.000 €` arrastran y distorsionan a los modelos lineales.
* **Qué aprenderemos:** Detectar y tratar *outliers* reales (errores de carga, viviendas extremas) y comprobar cómo predecir `log(Precio)` y revertirlo con `exp()` estabiliza el error.

### 4. Modelos de Regresión No Lineales (*Random Forest* y *Gradient Boosting*)
* **Qué aprenderemos:** Ir más allá de la Regresión Lineal entrenando `RandomForestRegressor` y estrenando **`GradientBoostingRegressor`** (árboles que corrigen secuencialmente los errores del árbol anterior), el rey de los datos tabulares.

---

## 📋 Plan de Trabajo (Hoja de ruta en 6 Fases para hacer por mi cuenta)

Sigue estos pasos dentro de `notebooks/01-vivienda-espana.ipynb`:

### Fase 1: Descargar el Dataset de Viviendas en España y hacer la "Autopsia Inicial" ✅
- [x] Descargar el CSV de viviendas reales en España (`data/houses_Madrid.csv`, **21.742 viviendas × 58 columnas**) y cargarlo con `pandas`.
- [x] Inspeccionar filas, columnas, tipos de datos (`df.info()`) y valores nulos (`df.isnull().sum()`), detectando **10 columnas 100% vacías** y columnas con *Data Leakage* (`buy_price_by_area`, `rent_price`).
- [x] Revisar estadísticas descriptivas (`df.describe().T`): `buy_price` entre `36.000 €` y `8.800.000 €` (mediana `375.000 €`, media `653.736 €`), `sq_mt_built` (mediana `100 m²`) y errores reales como `built_year = 8170`.

### Fase 2: Análisis Exploratorio Visual (EDA) y Relevancia de Variables ✅
- [x] **Gráfico 1 (Distribución del Precio):** Histograma del precio en `€` vs `log(Precio)` para comprobar la asimetría (`reports/figures/01_distribucion_precio.png`).
- [x] **Gráfico 2 (Ubicación y Correlaciones):** Comparar el precio mediano por **distrito de Madrid** y pintar una matriz de correlación (`heatmap`) entre variables numéricas (`reports/figures/02_correlacion_y_barrios.png`).
- [x] Analizar visualmente relaciones clave (`sq_mt_built`, `n_bathrooms`, `n_rooms`, `distrito`).

### Fase 3: Limpieza, Gestión de *Outliers*, *Feature Engineering* y *Encoding*
- [ ] Limpiar columnas con exceso de nulos o irrelevantes, e imputar los huecos restantes con criterio.
- [ ] Filtrar *outliers* extremos (p. ej. precios o superficies incoherentes) documentando cuántas filas se descartan y por qué.
- [ ] Crear variables derivadas útiles (ej. `m2_por_habitacion`, `ratio_banos_habitacion` o indicadores de extras) **sin cometer *Data Leakage*** (nunca usar el precio para crear columnas predictoras).
- [ ] Codificar las variables categóricas (distrito/barrio, tipo de vivienda) con *One-Hot Encoding* (`pd.get_dummies`).

### Fase 4: Selección de Características (*Feature Selection*) y *Baseline* Lineal
- [ ] Dividir en **80% Train / 20% Test** (`train_test_split`) y aplicar `StandardScaler` ajustado solo en Train.
- [ ] Entrenar un *baseline* con **`LinearRegression`**, **`Ridge` (L2)** y **`Lasso` (L1)**.
- [ ] Inspeccionar los coeficientes de **Lasso** para ver qué variables apaga a `0` y cuáles tienen mayor impacto positivo/negativo en el precio.

### Fase 5: Competición de Modelos No Lineales y Optimización
- [ ] Entrenar y optimizar con `RandomizedSearchCV` (`cv=5`, métrica `neg_root_mean_squared_error`):
  * **`RandomForestRegressor`**
  * **`GradientBoostingRegressor`**
- [ ] Comprobar si predecir `log(Precio)` mejora el `RMSE` y el `MAE` en euros reales frente a predecir el precio en bruto.

### Fase 6: Evaluación Final en Test, Análisis de Errores y `Feature Importances`
- [ ] Evaluar todos los modelos en el conjunto de **Test** (`RMSE`, `MAE` en € y `R²`) y rellenar la tabla comparativa de este `README.md`.
- [ ] Dibujar **Precio Real vs Precio Predicho** y el gráfico de **`Feature Importances`** (`reports/figures/03_prediccion_e_importancia.png`) para responder con datos: *¿Qué variables disparan realmente el precio de una vivienda en España y cuáles no importan?*

---

## 1. Dataset y Variables Principales

* **Fuente:** `houses_Madrid.csv` — **21.742 viviendas en venta en Madrid** con **58 columnas** originales (anuncios reales de Idealista).
* **Variable objetivo (`y`):** `buy_price` (precio de venta en `€`). Mediana = **`375.000 €`** | Media = **`653.736 €`** | Rango = `36.000 € – 8.800.000 €` *(fuerte asimetría a la derecha)*.
* **Hallazgos críticos de la autopsia inicial:**
  * **10 columnas 100% vacías (`21.742` nulos):** `latitude`, `longitude`, `portal`, `door`, `rent_price_by_area`, `are_pets_allowed`, `is_furnished`, `is_kitchen_equipped`, `has_private_parking`, `has_public_parking` → se eliminarán.
  * **Trampas de *Data Leakage*:** `buy_price_by_area` (`€/m²`, calculada directamente desde `buy_price`) y `rent_price` (corrupta con valores negativos de `-34 M` y derivada del precio) → **prohibido usarlas en `X`**.
  * **Errores de registro / *outliers* reales:** `built_year` con máximo en el año `8170`, `n_rooms` hasta `24` y `n_bathrooms` hasta `16`.
  * **Variables predictoras clave:** `sq_mt_built` (126 nulos), `n_rooms`, `n_bathrooms` (16 nulos), `neighborhood_id` / `subtitle` (ubicación en Madrid, 0 nulos), `house_type_id`, `floor`, `has_lift`, `has_parking`, `has_terrace`, `has_pool`, `has_ac`, `is_exterior`, `is_renewal_needed`, `is_new_development`, `energy_certificate`, etc.

---

## 2. Análisis Exploratorio (EDA)

![Distribución del Precio vs Log-Precio](reports/figures/01_distribucion_precio.png)

![Precio Mediano por Distrito y Correlaciones](reports/figures/02_correlacion_y_barrios.png)

* **Asimetría del precio:** El precio en bruto presenta una fuerte cola hacia la derecha (pisos de lujo hasta `8.8 M€`), mientras que `log(buy_price)` produce una distribución mucho más simétrica y estable para modelar.
* **Brecha territorial en Madrid (casi 7x):**
  * **Top 5 distritos más caros (mediana):** Moncloa (`929.000 €`), Chamartín (`820.000 €`), Salamanca (`797.000 €`), Chamberí (`710.000 €`) y Hortaleza (`629.000 €`).
  * **Top 5 distritos más baratos (mediana):** Puente de Vallecas (`136.750 €`), Villaverde (`146.000 €`), Usera (`160.000 €`), Carabanchel (`165.000 €`) y Latina (`175.000 €`).

---

## 3. Resultados y Evaluación Final

> *(Rellenar tras completar las Fases 4, 5 y 6)*

| Modelo | CV RMSE (Train) | RMSE (Test) | MAE (Test) | $R^2$ (Test) |
|---|---|---|---|---|
| **Regresión Lineal (*Baseline*)** | *pendiente* | *pendiente* | *pendiente* | *pendiente* |
| **Ridge (L2)** | *pendiente* | *pendiente* | *pendiente* | *pendiente* |
| **Lasso (L1 · Feature Selection)** | *pendiente* | *pendiente* | *pendiente* | *pendiente* |
| **Random Forest Regressor** | *pendiente* | *pendiente* | *pendiente* | *pendiente* |
| **Gradient Boosting Regressor** | *pendiente* | *pendiente* | *pendiente* | *pendiente* |

---

## 4. Estructura del proyecto

```text
05-predictor-vivienda-espana/
├── data/                                     # Dataset CSV de viviendas reales en España
├── notebooks/
│   └── 01-vivienda-espana.ipynb              # EDA, Feature Selection y modelos de regresión
├── reports/
│   └── figures/                              # Gráficos de distribución, barrios, errores e importancia
└── README.md
```

---

## 5. Requisitos e Instalación

```bash
# 1. Activar entorno virtual (desde la raíz del repositorio)
.venv\Scripts\activate

# 2. Instalar librerías necesarias
pip install pandas numpy scikit-learn matplotlib seaborn jupyter

# 3. Abrir el notebook
jupyter notebook notebooks/01-vivienda-espana.ipynb
```
