# Bienestar Bogotá

Proyecto del equipo para el **DataJam Multiuniversitario 2026** de la Alcaldía Mayor de
Bogotá.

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

Este análisis busca aportar evidencia para el diseño de política pública distrital sobre
corresponsabilidad en el cuidado y su relación con la salud mental, con foco en posibles
brechas de género en la jefatura de hogar.

## Fuente de datos

**Encuesta Distrital de Percepción (EDP) 2025** de Bogotá, publicada por la Alcaldía
Mayor de Bogotá para el DataJam Multiuniversitario 2026.

- `data/raw/base_ano_movil_2025.xlsx`: microdatos de la base "año móvil" 2025 —
  **13,082 encuestas de hogares**, distribuidas en **19 localidades** y **30 UPL**
  (Unidades de Planeamiento Local), con periodicidad mensual (`periodo` = 202501 a
  202512). Cada fila corresponde a un hogar distinto (muestra transversal repetida
  mes a mes, no un panel).
- `data/raw/20260331_diccionario_base_ano_movil_2025.xlsx`: diccionario de datos oficial
  con la descripción, dominio de valores y reglas de validación de cada variable de la
  base.

Todas las estimaciones descriptivas e inferenciales del proyecto usan como ponderador
muestral `fexp_calh_anu` (factor de expansión calibrado por hogar), para que los
resultados sean representativos de la población de hogares de Bogotá y no solo de la
muestra encuestada.

## Metodología general

El trabajo se organiza en notebooks secuenciales, cada uno con su documentación en
celdas markdown:

1. **[`notebooks/01_exploracion.ipynb`](notebooks/01_exploracion.ipynb)** — Carga de las
   variables relevantes de la EDP 2025, verificación de tamaño muestral cruzado
   (`sexo_jefe` x `ind_distribuciontareas_202` x `ind_salud_102`) y por localidad para
   confirmar potencia estadística, exploración de distribuciones ponderadas y sin
   ponderar, identificación de valores faltantes y códigos especiales, y conclusión
   sobre la viabilidad de la hipótesis con los datos disponibles.
2. **[`notebooks/02_limpieza.ipynb`](notebooks/02_limpieza.ipynb)** — Exclusión
   documentada de `sexo_jefe = 3` (jefatura intersexual, n=4, muestra insuficiente),
   recodificación de variables (incluida una versión binaria de la ansiedad GAD-7 para
   tener suficiente potencia estadística), tratamiento de valores faltantes en los
   controles de acceso a servicios, y generación del dataset limpio
   `data/processed/edp_2025_limpio.csv`.
3. **`notebooks/03_modelado.ipynb`** *(en curso — Yeiver)* — Modelado estadístico
   (p. ej. regresión logística ponderada) de la ansiedad en función de la distribución
   de tareas, la jefatura del hogar, su interacción, y los controles de localidad y
   acceso a servicios; comparación con la variable de resultado secundaria de salud
   autopercibida.
4. **`notebooks/04_visualizacion.ipynb`** *(pendiente)* — Visualizaciones finales de
   resultados para el dashboard y la presentación del equipo.

Todos los análisis usan ponderación muestral (`fexp_calh_anu` / `peso_hogar`) y se
documentan paso a paso para alimentar la nota técnica y la comunicación de resultados a
cargo de Laura.

## Estructura del repositorio

```
datajam3-bienestar-bogota/
├── data/
│   ├── raw/                 # Datos originales sin modificar
│   │   ├── base_ano_movil_2025.xlsx
│   │   └── 20260331_diccionario_base_ano_movil_2025.xlsx
│   └── processed/           # Datos limpios listos para modelar
│       └── edp_2025_limpio.csv
├── notebooks/
│   ├── 01_exploracion.ipynb # Exploración y evaluación de viabilidad de la hipótesis
│   ├── 02_limpieza.ipynb    # Limpieza, recodificación y exportación del dataset final
│   ├── 03_modelado.ipynb    # Modelado estadístico (en curso)
│   └── 04_visualizacion.ipynb # Visualizaciones para el dashboard (pendiente)
├── outputs/
│   ├── figuras/              # Gráficos generados por los notebooks
│   └── dashboard/            # Insumos para el dashboard final
├── docs/                     # Nota técnica y documentación adicional
├── requirements.txt          # Dependencias de Python del proyecto
└── README.md
```

## Cómo reproducir el análisis

```bash
pip install -r requirements.txt
jupyter notebook notebooks/01_exploracion.ipynb
```

Ejecutar los notebooks en orden (`01` → `02` → `03` → `04`): cada uno documenta sus
decisiones y supuestos en celdas markdown, y `02_limpieza.ipynb` genera el archivo
`data/processed/edp_2025_limpio.csv` que consumen los notebooks siguientes.
