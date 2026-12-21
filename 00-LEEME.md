# Pack de auditoría de un sistema agéntico

Espacio de trabajo para auditar flows de agentes (orquestador, tools, servidores MCP, hooks) y encontrar sus fallos y puntos de mejora. El criterio es un recorte del «Temario de IA aplicada» (contenido a 20 de diciembre de 2026): se conserva solo lo que sirve para auditar, organizado en dimensiones para que cada una la revise un agente distinto en paralelo.

Empieza por `GUIA-auditoria-con-claude.pdf`: explica cómo preparar la sesión, qué exige ISO/IEC 27001 antes de empezar y cómo lanzar la auditoría.

## Qué hay en la carpeta

| Ruta | Qué es | Quién lo usa |
| --- | --- | --- |
| `GUIA-auditoria-con-claude.pdf` | Cómo hacer la auditoría con Claude, paso a paso. | Tú |
| `HERRAMIENTAS-open-source-ISO27001.pdf` | Software open source para analizar flujos agénticos, con criterio ISO/IEC 27001. | Tú |
| `config/` | La política de solo lectura de la sesión de Claude Code y una configuración de MCP vacía. | Tú, al arrancar la sesión |
| `prompts/` | Las instrucciones de cada fase: inventario, orquestador, auditor de dimensión, verificador y consolidador. | El sistema auditor |
| `criterios/` | Un archivo de criterio por dimensión (01 a 11) y la tabla de controles ISO/IEC 27001. | Los agentes auditores |
| `plantillas/` | El formato común de hallazgo y la estructura del informe final. | Los agentes auditores |
| `evidencias/` | Trazas, costes y exportaciones del sistema que aporta el equipo. | Los agentes auditores (lectura) |
| `hallazgos/` | Salida: inventario, hallazgos por dimensión, verificación e informe. | El sistema auditor (escritura) |
| `referencia/` | El temario completo en PDF y Markdown. Nadie debe leerlo entero: ocupa unos 480k tokens. | Consulta puntual |

## Perfil del sistema a auditar

Sistema agéntico en producción que lanza entre decenas y centenares de procesos al día, de 30 a 60 minutos cada uno, con orquestador, tools, servidores MCP y hooks.

Por qué importa a esta escala:

- Un proceso de 30 a 60 minutos son muchos pasos, y cada paso reenvía el historial: el contexto, la caché y el número de pasos dominan el coste.
- Lo que se desperdicia en un proceso se multiplica por todos los del día: un ahorro pequeño por proceso es grande al mes.
- En procesos largos es más probable una interrupción a mitad: importan el estado, la reanudación y la idempotencia de las acciones con efectos.
- Con muchos procesos simultáneos mandan los límites de uso de la cuenta, la concurrencia y los reintentos.
- Nadie mira cada proceso: los fallos se detectan con trazas, métricas, alertas y evals, o no se detectan.

## Dimensiones

| N.º | Dimensión | Archivo en `criterios/` | Temas de origen (secciones incluidas) | Tamaño aprox. |
| --- | --- | --- | --- | --- |
| 01 | Arquitectura y control del bucle | `01-arquitectura-y-control-del-bucle.md` | 04 (8/10), 16 (1/10) | 13k tokens |
| 02 | Tools y MCP | `02-tools-y-mcp.md` | 05 (10/10), 02 (2/10) | 18k tokens |
| 03 | Contexto, prompts y memoria | `03-contexto-prompts-y-memoria.md` | 03 (7/8), 01 (1/10) | 14k tokens |
| 04 | Coste y eficiencia de tokens | `04-coste-y-eficiencia-de-tokens.md` | 12 (9/9), 04 (1/10), 02 (2/10), 16 (1/10) | 19k tokens |
| 05 | Seguridad | `05-seguridad.md` | 10 (10/10), 05 (2/10) | 18k tokens |
| 06 | Fiabilidad | `06-fiabilidad.md` | 11 (10/10), 02 (2/10) | 18k tokens |
| 07 | Observabilidad y operación | `07-observabilidad-y-operacion.md` | 09 (10/10) | 14k tokens |
| 08 | Evaluación y calidad | `08-evaluacion-y-calidad.md` | 07 (8/10), 08 (3/10) | 15k tokens |
| 09 | Harness, hooks y sub-agentes | `09-harness-hooks-y-subagentes.md` | 15 (5/9) | 10k tokens |
| 10 | Privacidad y gobernanza | `10-privacidad-y-gobernanza.md` | 14 (8/11) | 11k tokens |
| 11 | Recuperación de información (opcional) | `11-recuperacion-rag-opcional.md` | 06 (5/11) | 8k tokens |

Total: unos 157k tokens. Cada archivo cabe holgadamente en el contexto de un agente y deja sitio para el material del sistema.

Las dimensiones 09 y 11 son condicionales: la 09 aplica si los flows corren sobre un harness de agente de código o un SDK de agentes (hooks, skills, sub-agentes); la 11, si consultan una base documental o un buscador.

Cada archivo de criterio tiene la misma estructura:

1. **Alcance**: qué revisa la dimensión.
2. **Evidencias que pedir o localizar**: qué material del sistema hace falta.
3. **Fallos a buscar**: lista de comprobación con los errores más comunes.
4. **Criterio de referencia**: la teoría con la que se justifica cada hallazgo.
5. **Qué ha cambiado**: prácticas que han quedado obsoletas o han cambiado hace poco.
6. **Vocabulario** y **Fuentes esenciales**.

Algunas secciones aparecen en dos archivos a propósito (por ejemplo, la seguridad de MCP está en 02 y en 05), para que cada agente sea autónomo. Por eso habrá hallazgos repetidos que se fusionan en la consolidación.

## Las cuatro fases

| Fase | Qué se hace | Instrucciones | Salida en `hallazgos/` |
| --- | --- | --- | --- |
| 0 | Inventario del sistema. Una persona lo revisa antes de seguir. | `prompts/0-inventario.md` | `00-inventario.md` |
| 1 | Un agente por dimensión, en paralelo. | `prompts/2-auditor-dimension.md` | un archivo por dimensión |
| 2 | Un agente distinto intenta refutar los hallazgos críticos y altos. | `prompts/3-verificador.md` | `verificacion-…` |
| 3 | Consolidación: fusiona, prioriza y escribe el informe. | `prompts/4-consolidador.md` | `INFORME.md` |

`prompts/1-orquestador.md` coordina las cuatro fases desde una sola sesión.

## Qué se ha quitado del temario

La guía de proyecto, la edición divulgativa, los tests, el enfoque de entrevista y los temas de fundamentos, fine-tuning y casi toda la estadística, que no aportan criterio de auditoría. El temario completo está en `referencia/`.

## Dónde está cada tema del temario

Los criterios citan «tema NN» y a veces «sección N» del temario completo. Esta tabla dice en qué archivos de `criterios/` hay secciones de cada tema; los temas que no aparecen (13, y la mayor parte de 01, 08 y 16) solo están en el temario completo.

| Tema | Título | Archivos de `criterios/` |
| --- | --- | --- |
| 01 | Cómo funciona un LLM | `03-contexto-prompts-y-memoria.md` |
| 02 | Trabajar con APIs de modelos | `02-tools-y-mcp.md`, `04-coste-y-eficiencia-de-tokens.md`, `06-fiabilidad.md` |
| 03 | Prompt engineering y context engineering | `03-contexto-prompts-y-memoria.md` |
| 04 | Agentes: patrones, bucle y control | `01-arquitectura-y-control-del-bucle.md`, `04-coste-y-eficiencia-de-tokens.md` |
| 05 | Diseño de tools y Model Context Protocol (MCP) | `02-tools-y-mcp.md`, `05-seguridad.md` |
| 06 | RAG y recuperación de información | `11-recuperacion-rag-opcional.md` |
| 07 | Evaluación de sistemas con LLMs (evals) | `08-evaluacion-y-calidad.md` |
| 08 | Estadística para decidir con evals | `08-evaluacion-y-calidad.md` |
| 09 | Observabilidad y operación de sistemas con LLMs | `07-observabilidad-y-operacion.md` |
| 10 | Seguridad de aplicaciones con LLMs y agentes | `05-seguridad.md` |
| 11 | Fiabilidad: sistemas distribuidos aplicados a LLMs | `06-fiabilidad.md` |
| 12 | Coste y latencia | `04-coste-y-eficiencia-de-tokens.md` |
| 14 | Privacidad, regulación y gobernanza (lo imprescindible) | `10-privacidad-y-gobernanza.md` |
| 15 | Programar con agentes de código | `09-harness-hooks-y-subagentes.md` |
| 16 | Diseño de sistemas con LLMs para entrevistas | `01-arquitectura-y-control-del-bucle.md`, `04-coste-y-eficiencia-de-tokens.md` |
