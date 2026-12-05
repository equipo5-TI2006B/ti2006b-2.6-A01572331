# Reto FEMSA: detección de registros que incumplen la devengación contable

**Autora:** Jessica Lizeth Salazar Muñoz (A01572331) · Equipo 5, Grupo 303 · Soporte analítico para la toma de decisiones (TI2006B)
**Socio formador:** Coca-Cola FEMSA, Auditoría Interna (Vertical Financiera)

## Qué resuelve

Auditoría Interna necesita saber qué registros contables incumplen la devengación (reconocer gastos e ingresos en el periodo en que ocurren). Este repositorio contiene la evidencia individual de las etapas 1 a 4 del reto: exploración de datos, perfilamiento, reglas de negocio, métricas, modelo dimensional y pruebas de calidad.

## Evidencia de la materia

| Subcompetencia | Dónde está |
| --- | --- |
| STI0202 · Exploración e interpretación de datos | [`reports/reto-femsa-etapas-1a4.md`](reports/reto-femsa-etapas-1a4.md) y [`notebooks/04-reto-femsa-etapas-1a4.ipynb`](notebooks/04-reto-femsa-etapas-1a4.ipynb) |
| STI0203 · Uso estratégico de datos | [`reports/Reporte_Ejecutivo_Reto_FEMSA_Jessica_Salazar.pptx`](reports/Reporte_Ejecutivo_Reto_FEMSA_Jessica_Salazar.pptx) y [`dashboards/powerbi/README.md`](dashboards/powerbi/README.md) |
| Video de 8 a 12 minutos | https://youtu.be/MF3n8jxuJAQ?si=SrAe_tczzm2XYt5y |

## Resultados principales

- 856 asientos piden atención con prioridad alta, de 84,893 documentos revisados.
- Monto por revisar: 76.87M MXN. El 79.79% de ese monto viene de capturas manuales.
- 54 documentos de Activos vs Provisiones, todos capturados a mano, son la prioridad más alta.

## Datos

- Registros de partidas de enero a septiembre de 2026, de cuatro sociedades: 1505 y 1506 (México), 2105 (Colombia) y 3105 (Guatemala).
- 200,000 partidas en 84,893 documentos.
- Datos sintéticos con formato SAP. No se incluye ningún archivo de registros en este repositorio.

## Cómo revisar el análisis

1. Crear el entorno desde [`environment.yml`](environment.yml) (`conda env create -f environment.yml`).
2. Abrir [`notebooks/04-reto-femsa-etapas-1a4.ipynb`](notebooks/04-reto-femsa-etapas-1a4.ipynb) desde la raíz del repositorio.

## Limitaciones

- Los datos son sintéticos; las cifras no representan a una empresa real.
- No hay balanzas de comprobación, así que no se puede cuadrar contra saldos.
- Las reglas R6 y R7 (FAR e inversiones en proceso) están inactivas porque no hay esos datos.
