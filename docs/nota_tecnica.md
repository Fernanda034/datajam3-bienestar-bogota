# Nota técnica — Bienestar Bogotá (DataJam Multiuniversitario 2026)

## Fuentes de datos usadas

| Fuente | Nivel | Disponibilidad / actualización |
|---|---|---|
| **Encuesta Distrital de Percepción (EDP) 2025** — Alcaldía Mayor de Bogotá | Hogar, 13,082 encuestas, 19 localidades, mensual (202501–202512) | Entregada directamente para el DataJam; no es de descarga pública abierta permanente |
| **Estratificación Manzana Bogotá D.C.** — Secretaría Distrital de Planeación, vía [Datos Abiertos Bogotá](https://datosabiertos.bogota.gov.co/dataset/estratificacion-para-bogota) | Manzana catastral, 44,260 polígonos | Pública, actualizada 20 nov. 2025 (uso frecuente, "según necesidad") |
| **Localidad. Bogotá D.C.** — SDP, vía [Datos Abiertos Bogotá](https://datosabiertos.bogota.gov.co/dataset/localidad-bogota-d-c) | Localidad, 20 polígonos | Pública, actualizada ago. 2022 (límites administrativos, cambian poco) |

## Complejidad de integrar EDP + estratificación

Ninguno de los datasets públicos de estrato "obvios" trae el nombre de la localidad
listo para cruzar:
- **Estrato Socioeconómico Bogotá D.C.** (nivel predio) solo trae un código de lote
  catastral sin documentación pública para decodificarlo a localidad — se descartó para
  no introducir un error silencioso.
- **Estratificación Manzana** sí tiene geometría, pero tampoco el nombre de localidad
  como atributo.
- La **Encuesta Multipropósito 2021** (microdatos SDP) sí trae estrato y localidad en
  la misma fila, pero el archivo pesa 1.25 GB — inviable dado el plazo del reto.

**Solución aplicada:** join espacial con `geopandas` (centroide de manzana dentro del
polígono de localidad; ambas capas requirieron reproyección porque venían en sistemas
de coordenadas distintos), agregando luego a nivel de localidad. Cobertura: 99.98% de
las manzanas. Ver `notebooks/02b_segundo_dataset.ipynb` para el detalle completo.
**Lección para el equipo/futuros participantes:** los datasets espaciales de Bogotá
rara vez traen el nombre de localidad como atributo plano lo suficientemente a menudo;
conviene presupuestar tiempo para un join espacial, no asumir un cruce directo por
texto.

## Limitaciones encontradas

1. **Tamaño de muestra en localidades pequeñas:** Candelaria (151 hogares) es la
   localidad con menos observaciones; suficiente para efecto fijo de localidad, pero
   no para desagregar aún más (p. ej. por UPL, 30 categorías) sin perder potencia.
2. **Missing no aleatorio en controles IASS:** los hogares sin dato en
   `iass_educacion`/`iass_empleo`/`iass_salud` tienen tasas de ansiedad
   sistemáticamente distintas a los que sí respondieron (no es MCAR). Se corrigió con
   imputación por mediana + variable indicadora de faltante (recupera el 100% de la
   muestra) en vez de excluir esas filas, documentado en `03_modelado.ipynb`.
3. **Ponderación sin diseño muestral completo:** la base pública trae el factor de
   expansión (`fexp_calh_anu`) pero no las variables de conglomerado/estrato de diseño,
   así que los errores estándar se calibran normalizando los pesos al tamaño real de
   muestra + errores robustos (sándwich) — una aproximación estándar, no un diseño
   complejo completo (Taylor linearization/replicate weights).
4. **Modelo ordinal sin ponderar:** `statsmodels.miscmodels.ordinal_model.OrderedModel`
   no admite pesos muestrales; el chequeo de robustez con GAD-7 ordinal completo
   (en vez de binarizado) se corrió sin ponderación, documentado como limitación.
5. **Agregación ecológica del estrato:** `edp_2025_con_estrato.csv` asigna a cada hogar
   el estrato promedio de *su localidad*, no el de su predio individual — es un proxy,
   no una medida directa por hogar.
6. **Ajuste de plazo:** el modelo de Machine Learning opcional (Random Forest/XGBoost +
   SHAP, `03b_modelado_ml.ipynb`) quedó pendiente (TODO) para priorizar el entregable
   principal antes del 27 de agosto de 2026.

## Recomendaciones para mejorar el uso de datos públicos de Bogotá

- Publicar los datasets de estratificación con el **nombre de localidad como atributo
  plano**, no solo como geometría — evitaría joins espaciales innecesarios para análisis
  no geográficos.
- Documentar públicamente la estructura del código catastral (`CODIGO_MANZANA`,
  `ESoCLote`) — hoy no hay una fuente abierta que explique cómo decodificarlo.
- Publicar la Encuesta Multipropósito en extractos livianos (por tema o por localidad)
  además del archivo completo de 1.25 GB, para facilitar su uso en contextos con
  recursos de cómputo/tiempo limitados como un DataJam.

## Pendiente

El **formulario de caracterización y formulación de problemas** oficial
(`FORMULARIO_CARACTERIZACIÓN_FORMULACIÓN_PROBLEMAS`) se diligencia directamente por
Fernanda en el formato entregado por la organización — no se reproduce como notebook.
Ver `docs/TODO_formulario_caracterizacion.md`.
