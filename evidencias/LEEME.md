# Evidencias

Deja aquí el material del sistema que no está en su repositorio. Los auditores lo leen; nadie escribe en esta carpeta durante la auditoría.

Antes de copiar nada, quita o enmascara secretos y datos personales: lo que entra aquí se envía al modelo.

| Subcarpeta sugerida | Qué poner | Dimensiones que lo usan |
| --- | --- | --- |
| `trazas/` | Trazas completas de procesos representativos: uno típico, uno largo, uno fallido y uno que agotó algún límite. Con tokens de entrada, salida, razonamiento y caché por paso. | 01, 03, 04, 06, 07 |
| `costes/` | Coste y uso por flow y por proceso (mediana y p95), y la factura o el panel de uso del proveedor. | 04, 07 |
| `tools/` | Estadísticas por tool: llamadas, errores, tamaño de las respuestas. | 02, 04 |
| `incidentes/` | Postmortems e incidencias conocidas. | 05, 06, 07 |
| `evals/` | Resultados de evals y análisis de fallos. | 08 |
| `contexto/` | Notas del equipo: qué hace cada flow, qué preocupa, qué se ha intentado ya. | todas |

Si no hay trazas con uso de tokens por paso, la dimensión 04 (coste y eficiencia de tokens) solo podrá analizar el diseño, no medir el gasto real. En ese caso conviene instrumentar el sistema unos días antes de auditar; `HERRAMIENTAS-open-source-ISO27001.pdf` explica con qué.
