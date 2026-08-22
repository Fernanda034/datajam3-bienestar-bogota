# Fuentes de datos crudos

## 1. Encuesta Distrital de Percepción (EDP) 2025 — fuente principal

- `base_ano_movil_2025.xlsx` — microdatos de hogares, 13,082 encuestas, 19 localidades,
  30 UPL, periodo mensual 202501–202512.
- `20260331_diccionario_base_ano_movil_2025.xlsx` — diccionario de datos oficial.
- **Fuente:** Alcaldía Mayor de Bogotá (entregado para el DataJam Multiuniversitario
  2026).

## 2. Estratificación socioeconómica por localidad — segunda fuente (obligatoria)

Usada en [`notebooks/02b_segundo_dataset.ipynb`](../notebooks/02b_segundo_dataset.ipynb)
para construir `data/processed/edp_2025_con_estrato.csv`.

- `manzanaestratificacion.gpkg` — polígonos de manzana catastral con estrato
  socioeconómico (0 = sin estrato/no residencial, 1–6 = estrato). 44,260 manzanas.
  **Fuente:** Secretaría Distrital de Planeación, vía
  [Datos Abiertos Bogotá — "Estratificación Manzana Bogotá D.C."](https://datosabiertos.bogota.gov.co/dataset/estratificacion-para-bogota)
  (actualizado 20 nov. 2025).
- `loca.gpkg` — polígonos de límite de las 19 localidades urbanas + Sumapaz (rural).
  **Fuente:** Secretaría Distrital de Planeación, vía
  [Datos Abiertos Bogotá — "Localidad. Bogotá D.C."](https://datosabiertos.bogota.gov.co/dataset/localidad-bogota-d-c)
  (actualizado 5 ago. 2022).

Ninguno de los dos archivos trae el nombre de la localidad directamente en la capa de
manzanas, por eso se combinan con un **join espacial** (centroide de manzana dentro del
polígono de localidad) en `02b_segundo_dataset.ipynb`, en vez de decodificar el código
catastral (no documentado públicamente). Ver `docs/nota_tecnica.md` para el detalle
completo de por qué se descartaron otras fuentes candidatas (estrato a nivel predio sin
localidad, microdatos de la Encuesta Multipropósito 2021 de 1.25 GB).
