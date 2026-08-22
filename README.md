# Bienestar Bogotá

Proyecto del equipo para el **DataJam Multiuniversitario 2026** de la Alcaldía Mayor de
Bogotá. Fecha límite de entrega: **27 de agosto de 2026**.

**Equipo:** Fernanda (datos) · Yeiver (modelado) · Laura (comunicación)

## Descripción del problema

Este proyecto analiza cómo la **distribución percibida de las tareas domésticas y de
cuidado** dentro del hogar se relaciona con el **bienestar emocional** de sus
integrantes, y si esa relación es distinta según el sexo de quien encabeza el hogar.

**Hipótesis de trabajo:** el impacto percibido de la distribución de tareas domésticas y
de cuidado (`ind_distribuciontareas_202`) sobre el bienestar afecta de forma **más
marcada los síntomas de ansiedad** (`ind_salud_102`, escala GAD-7) **en hogares con
jefatura femenina** que en hogares con jefatura masculina (`sexo_jefe`), controlando por
localidad (`Nom_Locali`) y por el acceso percibido a servicios de salud, educación,
empleo y alimentación (`IASS_A`, `IASS_B`, `IASS_C`, `IASS_F`).

Como referencia y punto de comparación con el ejemplo mostrado por la Alcaldía en su
capacitación oficial, también se analiza una variable de resultado secundaria: la salud
autopercibida binaria (`ind_salud_101`).

**Resultado principal (ver `notebooks/03_modelado.ipynb`):** la interacción central de
la hipótesis (distribución de tareas × jefatura del hogar) **no resultó
estadísticamente significativa** en ninguna de las especificaciones probadas. Sí se
encontró evidencia sólida de que (a) percibir la distribución de tareas como neutra o
negativa se asocia con mayor ansiedad **en todos los hogares por igual**, y (b) la
jefatura femenina tiene un **efecto principal propio** (independiente de las tareas)
sobre la probabilidad de ansiedad moderada/severa. Ver la sección de conclusiones del
notebook para el detalle completo y las cifras.

Este análisis busca aportar evidencia para el diseño de política pública distrital sobre
corresponsabilidad en el cuidado y su relación con la salud mental, con foco en posibles
brechas de género en la jefatura de hogar.

## Fuentes de datos

1. **Encuesta Distrital de Percepción (EDP) 2025** de Bogotá, Alcaldía Mayor de Bogotá
   (fuente principal, entregada para el DataJam).
   - `data/raw/base_ano_movil_2025.xlsx`: microdatos de la base "año móvil" 2025 —
     **13,082 encuestas de hogares**, 19 localidades, 30 UPL, periodicidad mensual
     (`periodo` = 202501 a 202512). Cada fila es un hogar distinto (muestra transversal
     repetida mes a mes, no un panel).
   - `data/raw/20260331_diccionario_base_ano_movil_2025.xlsx`: diccionario de datos
     oficial.
2. **Estratificación socioeconómica por localidad** (segunda fuente, obligatoria por
   reglamento) — Secretaría Distrital de Planeación, vía Datos Abiertos Bogotá:
   [Estratificación Manzana](https://datosabiertos.bogota.gov.co/dataset/estratificacion-para-bogota)
   +
   [Localidad. Bogotá D.C.](https://datosabiertos.bogota.gov.co/dataset/localidad-bogota-d-c),
   combinadas con un join espacial (ver `notebooks/02b_segundo_dataset.ipynb` y
   `data/raw/README.md`).

Todas las estimaciones descriptivas e inferenciales del proyecto usan como ponderador
muestral `fexp_calh_anu` (factor de expansión calibrado por hogar), para que los
resultados sean representativos de la población de hogares de Bogotá y no solo de la
muestra encuestada. Ver `docs/nota_tecnica.md` para el detalle de disponibilidad,
complejidad de integración y limitaciones de cada fuente.

## Metodología general

El trabajo se organiza en notebooks secuenciales, cada uno con su documentación en
celdas markdown:

1. **[`notebooks/01_exploracion.ipynb`](notebooks/01_exploracion.ipynb)** ✅ — Carga de
   variables, verificación de tamaño muestral cruzado y por localidad, distribuciones
   ponderadas vs. sin ponderar, valores faltantes/códigos especiales, conclusión sobre
   viabilidad de la hipótesis.
2. **[`notebooks/02_limpieza.ipynb`](notebooks/02_limpieza.ipynb)** ✅ — Exclusión
   documentada de `sexo_jefe = 3` (n=4), recodificaciones, y generación de
   `data/processed/edp_2025_limpio.csv`.
3. **[`notebooks/02b_segundo_dataset.ipynb`](notebooks/02b_segundo_dataset.ipynb)** ✅ —
   Join espacial de estratificación por manzana con límites de localidad, agregación a
   nivel localidad, y cruce con la EDP en `data/processed/edp_2025_con_estrato.csv`.
4. **[`notebooks/03_modelado.ipynb`](notebooks/03_modelado.ipynb)** ✅ — Regresión
   logística ponderada (interacción tareas × jefatura, control por localidad e IASS),
   con revisión del patrón de missing (imputación + banderas de faltante) y chequeo de
   robustez con GAD-7 como variable ordinal. Odds ratios, IC 95% e interpretación
   completa en el notebook.
5. **[`notebooks/04_visualizacion.ipynb`](notebooks/04_visualizacion.ipynb)** ✅ —
   Forest plot de odds ratios y gráfico de interacción (probabilidad predicha de
   ansiedad por jefatura × distribución de tareas), guardados en `outputs/figuras/`.
6. **`notebooks/03b_modelado_ml.ipynb`** ⏳ *(opcional, TODO — solo si sobra tiempo)* —
   Random Forest/XGBoost + SHAP sobre las mismas variables, para explorar interacciones
   no lineales adicionales. No es requisito para el entregable principal.

Todos los análisis usan ponderación muestral (`fexp_calh_anu` / `peso_hogar`) y quedan
documentados paso a paso para alimentar la nota técnica y la comunicación de resultados
a cargo de Laura.

## Estructura del repositorio

```
datajam3-bienestar-bogota/
├── data/
│   ├── raw/
│   │   ├── README.md                    # Fuente y fecha de cada archivo crudo
│   │   ├── base_ano_movil_2025.xlsx      # EDP 2025 (fuente principal)
│   │   ├── 20260331_diccionario_base_ano_movil_2025.xlsx
│   │   ├── manzanaestratificacion.gpkg   # Estratificación por manzana (SDP)
│   │   └── loca.gpkg                     # Límites de localidad (SDP)
│   └── processed/
│       ├── edp_2025_limpio.csv           # Dataset limpio (13,078 hogares)
│       ├── estrato_por_localidad.csv     # Tabla intermedia de estrato agregado
│       └── edp_2025_con_estrato.csv      # EDP + estrato de localidad
├── notebooks/
│   ├── 01_exploracion.ipynb
│   ├── 02_limpieza.ipynb
│   ├── 02b_segundo_dataset.ipynb
│   ├── 03_modelado.ipynb
│   ├── 03b_modelado_ml.ipynb              # Opcional, pendiente
│   └── 04_visualizacion.ipynb
├── outputs/
│   ├── figuras/                           # PNG generados por los notebooks
│   └── dashboard/                         # Insumos para el dashboard final
├── docs/
│   ├── nota_tecnica.md                    # Fuentes, limitaciones, recomendaciones
│   └── TODO_formulario_caracterizacion.md # Pendiente: formulario oficial (Fernanda)
├── requirements.txt
└── README.md
```

## Cómo reproducir el análisis

1. **Instalar dependencias** (idealmente en un entorno virtual):
   ```bash
   pip install -r requirements.txt
   ```
2. **Ejecutar los notebooks en orden** — cada uno documenta sus decisiones y supuestos
   en celdas markdown, y algunos generan el archivo que consume el siguiente:
   ```bash
   jupyter nbconvert --to notebook --execute --inplace notebooks/01_exploracion.ipynb
   jupyter nbconvert --to notebook --execute --inplace notebooks/02_limpieza.ipynb
   jupyter nbconvert --to notebook --execute --inplace notebooks/02b_segundo_dataset.ipynb
   jupyter nbconvert --to notebook --execute --inplace notebooks/03_modelado.ipynb
   jupyter nbconvert --to notebook --execute --inplace notebooks/04_visualizacion.ipynb
   ```
   O ábrelos con `jupyter notebook` y ejecuta "Run All" en cada uno, en ese mismo orden.
3. **Dependencias entre pasos:** `02_limpieza.ipynb` genera
   `data/processed/edp_2025_limpio.csv` (usado por `02b`, `03` y `04`); `02b` genera
   `data/processed/edp_2025_con_estrato.csv` (dataset con estrato, para análisis
   descriptivo adicional). `03` y `04` parten de `edp_2025_limpio.csv` directamente y
   vuelven a ajustar el modelo internamente (son autocontenidos).
4. Las figuras finales quedan en `outputs/figuras/`.
