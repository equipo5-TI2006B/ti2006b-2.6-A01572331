# Power BI: tablero de documentos por revisar

**Reporte:** Reto FEMSA · Auditoría Interna · Coca-Cola FEMSA, enero–septiembre 2026
**Fuente:** datos sintéticos con formato SAP (ver README principal)
**Refresh:** [PENDIENTE: frecuencia y método de actualización]
**Dataset / modelo semántico:** [PENDIENTE: nombre del modelo]
**Seguridad a nivel de fila:** no aplica (datos sintéticos)

## Páginas

| Página | Pregunta que responde | Audiencia |
| --- | --- | --- |
| Ejecutivo | ¿Cuántos documentos hay que revisar y cuánto monto representan? | Dirección de Auditoría Interna |
| Táctico | ¿Dónde y cuándo se concentra el riesgo? | Jefatura de auditoría por sociedad y mes |
| Operativo | ¿Qué documentos revisar primero? | Equipo de auditoría |

## Métricas principales

| Métrica | Valor en el reporte |
| --- | --- |
| Documentos | 85K |
| % docs por revisar | 5.24% |
| Monto por revisar | 76.87M MXN |
| % monto manual en por revisar | 79.79% |
| Señales por mil docs | 7.35 |
| Alertas en excepción | 22,308 |
| Falsos positivos | 17,859 |
| Docs por revisar | 4,449 |

## Casos por revisar por regla y país

| Regla | Colombia | Guatemala | México | Total |
| --- | --- | --- | --- | --- |
| Activos vs Gastos | 193 | 122 | 281 | 596 |
| Activos vs Provisiones | 5 | 32 | 17 | 54 |
| Efectivo vs Gastos | 611 | 478 | 2,105 | 3,194 |
| Efectivo vs Ingresos | 103 | 99 | 345 | 547 |
| Pasivos/Provisiones vs Ingresos | 6 | 11 | 41 | 58 |
| **Total** | **918** | **742** | **2,789** | **4,449** |

## Conclusiones del tablero

- La captura manual es solo el 12% de los casos por revisar, pero concentra cerca del 80% del monto.
- Prioridad: los 54 documentos de Activos vs Provisiones, todos capturados a mano.
- El porcentaje de documentos por revisar es parejo entre sociedades (de 4.95% a 5.75%) y entre meses. Las señales se concentran en septiembre.

## Limitaciones

- Datos sintéticos: los nombres de sociedad aparecen como "Sociedad Dummy" y las cifras no representan a una empresa real.
- Sin balanzas de comprobación, no se puede cuadrar contra saldos.
- Las reglas R6 y R7 (FAR e inversiones en proceso) no tienen datos, así que no se aplican.

## Archivos

- Capturas de las tres páginas: [PENDIENTE: subir a esta carpeta]
- Archivo `.pbix`: no se sube a Git (ver regla en el README principal).
