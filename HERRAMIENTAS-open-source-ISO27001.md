# Herramientas open source para analizar flujos agénticos

Qué software abierto sirve para ver, medir y probar un sistema de agentes (orquestador, tools, servidores MCP, hooks), y qué mirar antes de adoptarlo en una organización sujeta a ISO/IEC 27001.

Estado a 21 de diciembre de 2026. Las licencias, adquisiciones e incidentes se han comprobado ese día en los repositorios y páginas oficiales que se citan al final. Lo que no se pudo confirmar está en el apartado 9; compruébalo antes de decidir.

## 1. Para qué las necesita la auditoría

La auditoría de esta carpeta lee código, configuración y las evidencias que se le den. Sin trazas reales solo puede opinar sobre el diseño. Estas herramientas producen la evidencia que falta.

| Familia | Qué aporta | Dimensiones que alimenta |
| --- | --- | --- |
| Trazas y observabilidad | El árbol de cada proceso: pasos, llamadas a tools, tokens de entrada, salida y caché, coste, latencia, errores | 01, 03, 04, 06, 07 |
| Evaluación y análisis de transcripciones | Medir si los flows hacen bien su trabajo y buscar patrones de fallo en muchas ejecuciones | 08, 01 |
| Pruebas de seguridad | Ataques automatizados (inyección de prompt, fuga de datos) y revisión de servidores MCP | 05, 02 |
| Datos personales y secretos | Detectar y enmascarar datos personales en trazas; buscar credenciales en repositorios | 10, 05 |
| Gateways de modelos | Un punto único para límites, presupuestos, reintentos y registro de uso | 04, 06 |

## 2. Recomendación corta

Para un sistema con decenas o centenares de procesos diarios de 30 a 60 minutos:

1. **Instrumenta con OpenTelemetry y pon un Collector en medio.** El Collector enmascara datos personales, muestrea y reenvía. Así el destino de las trazas se puede cambiar sin tocar los agentes, y los datos se filtran antes de almacenarse.
2. **Elige un destino de trazas autoalojado.** Dos opciones razonables:
   - **Langfuse**, si se acepta pagar la licencia Enterprise o compensar lo que falta en la edición abierta. Es la más completa para agentes, pero los registros de auditoría, las políticas de retención, el enmascaramiento en servidor y los permisos por proyecto exigen licencia de pago.
   - **MLflow**, si se quiere licencia Apache-2.0 sin funciones de pago. Tiene permisos por roles y retención de trazas desde la versión 3.13; el inicio de sesión único depende de un complemento de la comunidad o de un proxy.
3. **Para evaluar y analizar transcripciones:** Inspect AI y Inspect Scout.
4. **Para pruebas de seguridad:** garak y PyRIT, ejecutados contra un entorno de pruebas.
5. **Para datos personales y secretos:** Presidio en el camino de las trazas, y un escáner de secretos en los repositorios.
6. **Si los flows corren sobre Claude Code o el Agent SDK:** activa su telemetría OpenTelemetry nativa antes de añadir nada más.

Antes de desplegar cualquiera de ellas, pásala por la lista del apartado 6.

## 3. Trazas y observabilidad

«Clave» significa que la función existe pero exige una licencia de pago.

| Herramienta | Licencia | Qué hay que desplegar | Límites de la edición abierta | Estado en 2026 |
| --- | --- | --- | --- | --- |
| Langfuse | MIT, con carpetas `ee/` propietarias | Postgres, ClickHouse, Redis o Valkey, almacenamiento S3, y dos servicios (web y worker) | Con clave: permisos por proyecto, registros de auditoría, retención, enmascaramiento en servidor, SCIM. Sin clave: SSO empresarial, SSO obligatorio, permisos por organización, enmascaramiento en cliente | Comprada por ClickHouse el 16 de enero de 2026 |
| MLflow | Apache-2.0 | Servidor, base de datos SQL y almacén de artefactos | Nada de pago. Permisos por roles y retención desde 3.13. SSO solo con complemento de la comunidad o proxy | Activo |
| Arize Phoenix | Elastic License 2.0: código visible, pero no es open source según la OSI | Un contenedor con SQLite o Postgres 14 o superior | Sin funciones de pago según su documentación; autenticación local, OIDC y LDAP, tres roles, retención. SAML y permisos finos solo en el producto comercial | Activo |
| Comet Opik | Apache-2.0 | ClickHouse, ZooKeeper, MySQL, Redis, MinIO o S3 | La edición abierta no tiene gestión de usuarios: SSO y permisos solo en la nube o Enterprise | Activo |
| Laminar | Apache-2.0 | Postgres, ClickHouse, Quickwit | Con clave: alertas y funciones de análisis automático. SSO por OIDC en la edición abierta; sin SAML | Activo |
| SigNoz | MIT, con carpetas `ee/` propietarias | ClickHouse | La edición comunitaria no tiene SAML, permisos finos ni registros de auditoría | Activo |
| OpenLIT | Apache-2.0 | ClickHouse | Sin clave de licencia | Activo |
| Grafana Tempo y Loki | AGPL-3.0 | Almacenamiento de objetos y Grafana | Sin vista específica para modelos, sin evals ni coste | Activo |

Bibliotecas de instrumentación, sin servidor propio: **OpenLLMetry** (Apache-2.0; su empresa, Traceloop, se unió a ServiceNow en marzo de 2026 y la biblioteca sigue publicando versiones) y **OpenInference** (Apache-2.0, de Arize). Las dos emiten OpenTelemetry hacia cualquier destino.

Tres cosas que conviene saber:

- **Phoenix no es open source en sentido estricto.** La Elastic License 2.0 permite el uso interno, pero pone condiciones. Si la política de la organización exige licencias aprobadas por la OSI, queda fuera; si no, que la revise quien lleve las licencias.
- **Langfuse recibe OpenTelemetry solo por HTTP**, no por gRPC. Phoenix y MLflow aceptan OTLP; MLflow desde la versión 3.6.
- **Las convenciones de OpenTelemetry para IA generativa siguen en desarrollo**, incluidas las de agentes y MCP. Los nombres de atributos `gen_ai.*` pueden cambiar entre versiones: fija la versión que uses.

### No recomendadas como dependencia nueva

| Herramienta | Motivo |
| --- | --- |
| Helicone | En modo mantenimiento desde que la compró Mintlify el 3 de marzo de 2026 |
| Langtrace | Sin actividad: último cambio en el repositorio en noviembre de 2025 |
| AgentOps | Parada: última versión de la biblioteca en agosto de 2025 |

Depender de un proyecto sin mantenimiento choca con la gestión de vulnerabilidades técnicas (control 8.8).

## 4. Evaluación y análisis de transcripciones

| Herramienta | Licencia | Para qué | Notas |
| --- | --- | --- | --- |
| Inspect AI | MIT | Framework de evals del UK AI Security Institute: tareas, agentes, puntuadores | Activo; versión de diciembre de 2026 |
| Inspect Scout | MIT | Analiza transcripciones ya grabadas con escáneres (un modelo o una búsqueda de texto) y los valida contra etiquetas humanas | Lee registros de Inspect, Phoenix, MLflow y sesiones de Claude Code, entre otros. Langfuse no figura en su lista |
| promptfoo | MIT | Evals y comparación de prompts desde la línea de órdenes, en local | OpenAI anunció su compra el 9 de marzo de 2026 y se comprometió a mantenerlo abierto |
| DeepEval | Apache-2.0 | Métricas para agentes (tarea completada, tool correcta) con estilo de test unitario | La plataforma Confident AI es un servicio aparte |
| Ragas | Apache-2.0 | Métricas de recuperación y RAG | El repositorio se ha movido a `vibrantlabsai/ragas` |

Inspect Scout es la más útil para esta auditoría: responde a preguntas como «¿en cuántos procesos el agente repitió la misma llamada tres veces?» sobre cientos de transcripciones, que es justo lo que los auditores no pueden hacer leyendo cuatro trazas.

## 5. Seguridad, datos personales y gateways

### Pruebas de seguridad

| Herramienta | Licencia | Para qué | Aviso |
| --- | --- | --- | --- |
| garak (NVIDIA) | Apache-2.0 | Escáner de vulnerabilidades de modelos: baterías de sondas de inyección, fuga y jailbreak | Activo |
| PyRIT (Microsoft) | MIT | Framework de red teaming con ataques de varios turnos | El repositorio vigente es `microsoft/PyRIT`; `Azure/PyRIT` está archivado |
| promptfoo, modo red team | MIT | Genera ataques adaptados a la aplicación | **Envía datos fuera por defecto:** la generación de ataques usa un servicio alojado de Promptfoo. Se puede desactivar con `PROMPTFOO_DISABLE_REDTEAM_REMOTE_GENERATION=true`, pero eso no detiene la telemetría |
| Snyk Agent Scan (antes mcp-scan) | Apache-2.0 | Revisa servidores MCP, skills y agentes en busca de descripciones maliciosas | **Envía datos fuera:** exige un token de Snyk y manda a su API los nombres y descripciones de las tools y el contenido de las skills, con los secretos enmascarados |
| Agentic Radar | Apache-2.0 | Análisis estático de flujos de LangGraph, CrewAI, n8n, OpenAI Agents y AutoGen | No cubre el Claude Agent SDK. Su empresa fue comprada por Zscaler en noviembre de 2025 |
| IBM ContextForge | Apache-2.0 | Gateway de MCP con filtro de datos personales y políticas | Es un componente de arquitectura, no una herramienta de auditoría |

Las dos herramientas marcadas con aviso son una transferencia de información a un proveedor. En una organización con ISO/IEC 27001 necesitan la misma aprobación que cualquier otro servicio en la nube (controles 5.14, 5.19 y 5.23).

Las pruebas dinámicas se lanzan contra un entorno de pruebas con datos de prueba, nunca contra producción (controles 8.31, 8.33 y 8.34).

### Datos personales y secretos

| Herramienta | Licencia | Para qué | Notas |
| --- | --- | --- | --- |
| Presidio | MIT | Detecta y anonimiza datos personales en texto | El repositorio ha salido de la organización de Microsoft y ahora es `data-privacy-stack/presidio`: actualiza las referencias |
| gitleaks | MIT | Busca secretos en repositorios y en su historial | Su README lo declara completo: solo recibe parches de seguridad. Su autor trabaja ahora en Betterleaks |
| Betterleaks | MIT | Sucesor de gitleaks, del mismo autor | Activo |
| trufflehog | AGPL-3.0 | Busca secretos y comprueba si siguen activos | Activo. La comprobación de validez hace llamadas a los servicios afectados |
| Procesador de redacción del OTel Collector | Apache-2.0 | Lista de atributos permitidos, enmascarado por expresión regular y hash | Estable en nivel beta para trazas; alfa para registros y métricas |

### Gateways de modelos

| Herramienta | Licencia | Notas |
| --- | --- | --- |
| LiteLLM | MIT, con carpeta `enterprise/` propietaria | **Dos compromisos de la cadena de suministro en 2026** (abajo) |
| Portkey | MIT | Comprada por Palo Alto Networks; la operación se cerró el 29 de mayo de 2026 |
| Bifrost | Apache-2.0 | Activo |
| Agent Router (antes Envoy AI Gateway) | Apache-2.0 | Renombrado y trasladado a la Agentic AI Foundation en septiembre de 2026 |

Los incidentes de LiteLLM, según sus propios comunicados:

- **24 de marzo de 2026.** Las versiones 1.82.7 y 1.82.8 de PyPI incluían un ladrón de credenciales. Estuvieron disponibles unos 40 minutos. La imagen oficial de Docker no se vio afectada.
- **21 de octubre de 2026.** La versión 1.107.0 de PyPI estuvo comprometida algo menos de dos horas, y también las etiquetas `v1.107.0`, `latest`, `main-latest` y `main-stable` de las imágenes en Docker Hub y GHCR. El comunicado recomienda fijar la 1.106.2 o una versión anterior.

Si el sistema auditado usa LiteLLM, comprueba qué versiones estuvieron instaladas en esas fechas. Para cualquier dependencia de este tipo: fija versiones por hash, no uses etiquetas móviles como `latest` y sirve los paquetes desde un repositorio interno (controles 5.21, 8.8 y 8.19).

## 6. Criterios ISO/IEC 27001 para elegir y desplegar

Una plataforma de trazas guarda los prompts, las respuestas y los resultados de las tools: hereda la clasificación de los datos más sensibles que pasen por los agentes. Trátala como un sistema que almacena esa información, no como una herramienta de desarrollo.

Lista para cada herramienta que se quiera adoptar. La correspondencia con controles del Anexo A (2022) es orientativa: valídala con el responsable del SGSI.

| Pregunta | Control |
| --- | --- |
| ¿La licencia permite el uso previsto y está aprobada? Atención a AGPL, a Elastic License y a las carpetas propietarias de los proyectos de núcleo abierto | 5.32 |
| ¿Quién mantiene el proyecto, con qué frecuencia publica y quién es su dueño hoy? En 2026 han cambiado de manos varias de estas herramientas | 5.19, 5.21 |
| ¿Envía datos fuera de la organización (telemetría, generación remota, API del fabricante)? ¿Se puede desactivar del todo? | 5.14, 5.23, 8.12 |
| ¿Las versiones están fijadas por hash y los paquetes e imágenes se sirven desde un repositorio interno? | 5.21, 8.19 |
| ¿Hay un responsable de seguir sus avisos de seguridad y de actualizarla? | 8.8 |
| ¿Se integra con el inicio de sesión único de la organización y permite permisos por rol y por proyecto? Si eso es de pago, ¿se paga o se compensa? | 5.15, 5.18, 8.3, 8.5 |
| ¿Registra quién accede a las trazas y quién cambia la configuración? | 8.15 |
| ¿Se enmascaran los datos personales y los secretos antes de almacenar las trazas? | 5.34, 8.11 |
| ¿Hay un plazo de retención definido y un borrado que se cumple? | 8.10, 5.33 |
| ¿Los datos van cifrados en tránsito y en reposo? | 8.24 |
| ¿Está en una red segregada, sin exposición a internet? | 8.20, 8.22 |
| ¿Tiene copias de seguridad y un procedimiento de restauración probado? | 8.13 |
| ¿Hay entornos separados de pruebas y producción, y los cambios pasan por la gestión de cambios? | 8.31, 8.32 |
| ¿Su configuración está documentada y versionada? | 8.9 |
| ¿Está en el inventario de activos, con un responsable? | 5.9 |

Tres consecuencias prácticas de esta lista:

- **Las funciones de pago coinciden con lo que pide la norma.** En Langfuse, SigNoz y Opik, los registros de auditoría, los permisos finos o la gestión de usuarios están fuera de la edición abierta. O se paga la licencia, o se documenta un control compensatorio (por ejemplo: acceso solo a través de un proxy con SSO y registro, y retención aplicada en la base de datos).
- **Enmascara en el Collector, no en la interfaz.** Lo que no llega al almacén no hay que protegerlo ni borrarlo después.
- **Open source no significa sin proveedor.** Quien mantiene el proyecto es un proveedor a efectos de cadena de suministro, aunque no haya contrato.

ISO/IEC 42001, la norma de sistemas de gestión de IA, es complementaria y no se trata aquí.

## 7. Arquitectura recomendada

El esquema que recomienda el temario (tema 09) es poner OpenTelemetry en medio:

1. Los agentes y el orquestador emiten trazas con OpenTelemetry: un tramo por llamada al modelo y por llamada a tool, con el identificador del proceso y del flow.
2. Un OpenTelemetry Collector propio las recibe. Ahí se enmascaran datos personales y secretos, se muestrea y se decide a dónde va cada cosa.
3. El Collector reenvía a la plataforma de trazas de IA (Langfuse, MLflow o la que se elija) y, si ya existe, a la plataforma de observabilidad general de la organización.

Sobre el muestreo: con procesos de 30 a 60 minutos, guarda completos todos los procesos fallidos, los que agotan un límite y los más caros, y una muestra del resto. Las métricas de coste y tokens por proceso se guardan siempre, para todos.

Qué debe llevar cada tramo de llamada al modelo para que la dimensión 04 pueda medir: modelo, tokens de entrada, de salida, de razonamiento, leídos de caché y escritos en caché, coste, duración y motivo de parada.

## 8. Si el sistema corre sobre Claude Code o el Claude Agent SDK

Claude Code exporta OpenTelemetry de forma nativa, y el Agent SDK lo hereda porque ejecuta el mismo programa. Antes de añadir otra herramienta, actívalo:

| Variable | Efecto |
| --- | --- |
| `CLAUDE_CODE_ENABLE_TELEMETRY=1` | Activa la telemetría |
| `OTEL_METRICS_EXPORTER`, `OTEL_LOGS_EXPORTER` | Exportadores de métricas y eventos |
| `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_EXPORTER_OTLP_PROTOCOL` | Destino: el Collector propio |
| `OTEL_TRACES_EXPORTER` con `CLAUDE_CODE_ENHANCED_TELEMETRY_BETA=1` | Trazas, todavía en beta |

Lo que se obtiene:

- La métrica `claude_code.token.usage` separa tokens de entrada, de salida, leídos de caché y escritos en caché; `claude_code.cost.usage` da el coste.
- El evento `claude_code.api_request` trae modelo, coste, duración y tokens de cada llamada: es la mejor fuente para el análisis por paso.
- Los eventos `tool_result` y `tool_decision` registran cada uso de tool y cada decisión de permiso.

El contenido va enmascarado por defecto: el texto de los prompts, las respuestas y los parámetros de las tools no se exportan salvo que se active con variables como `OTEL_LOG_USER_PROMPTS` u `OTEL_LOG_TOOL_DETAILS`. Para auditar coste y fiabilidad no hace falta activarlas. Las variables de exportación definidas en el `.claude/settings.json` de un repositorio se ignoran: van en el entorno o en la configuración gestionada.

Integraciones documentadas: MLflow (3.17.1 o superior) recibe esas trazas directamente; Langfuse usa un hook que lee la transcripción al terminar la sesión; Phoenix y Opik tienen complementos propios.

**ccusage** (MIT) lee los datos de uso locales y da tokens y coste por sesión, con la caché separada y un modo sin conexión. Sirve para una primera foto sin desplegar nada.

## 9. Lo que no se pudo confirmar

Compruébalo en la documentación de cada proyecto antes de decidir:

- Si Phoenix, Opik, MLflow, Laminar y OpenLIT ofrecen registros de auditoría de accesos.
- Qué protocolos de SSO admite exactamente la edición abierta de Langfuse: su página de precios dice «SSO empresarial» sin nombrarlos.
- Si la compra de promptfoo por OpenAI se ha cerrado.
- Si garak tiene sondas específicas para MCP.
- Si Cisco MCP Scanner (Apache-2.0), alternativa a Snyk Agent Scan, puede funcionar sin enviar datos a un servicio externo.
- Las funciones de evals, conjuntos de datos y anotación de cada plataforma de trazas no se han vuelto a comprobar una a una.

## 10. Plan mínimo

1. **Semana 1.** Pasa la lista del apartado 6 a la plataforma elegida y despliégala en un entorno interno con el Collector delante. Activa la telemetría en dos o tres flows representativos.
2. **Semanas 2 y 3.** Deja correr el sistema. Comprueba que el enmascaramiento funciona mirando trazas reales.
3. **Después.** Exporta a `evidencias/` las trazas de un proceso típico, uno largo, uno fallido y uno que agotó un límite, y las cifras de coste por flow. Lanza la auditoría con datos reales, empezando por la dimensión 04.

## 11. Fuentes

Consultadas el 21 de diciembre de 2026.

Trazas y observabilidad:

- Langfuse: https://langfuse.com/pricing-self-host, https://langfuse.com/self-hosting/license-key, https://langfuse.com/self-hosting y https://clickhouse.com/blog/clickhouse-acquires-langfuse-open-source-llm-observability
- MLflow: https://mlflow.org/releases/3.13.0/, https://mlflow.org/docs/latest/self-hosting/security/sso/ y https://mlflow.org/docs/latest/genai/tracing/opentelemetry.html
- Phoenix: https://raw.githubusercontent.com/Arize-ai/phoenix/main/LICENSE y https://arize.com/docs/phoenix/self-hosting/architecture
- Opik: https://www.comet.com/docs/opik/self-host/overview
- Laminar: https://laminar.sh/docs/self-hosting/overview
- SigNoz: https://signoz.io/pricing/
- Traceloop: https://www.traceloop.com/blog/traceloop-is-joining-servicenow
- Helicone: https://mintlify.com/blog/mintlify-acquires-helicone
- Procesador de redacción: https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/redactionprocessor
- Convenciones de IA generativa: https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-agent-spans/

Evaluación:

- Inspect AI: https://github.com/UKGovernmentBEIS/inspect_ai
- Inspect Scout: https://meridianlabs-ai.github.io/inspect_scout/
- promptfoo: https://openai.com/index/openai-to-acquire-promptfoo/
- DeepEval: https://github.com/confident-ai/deepeval
- Ragas: https://github.com/vibrantlabsai/ragas

Seguridad, datos personales y gateways:

- garak: https://github.com/NVIDIA/garak
- PyRIT: https://github.com/microsoft/PyRIT
- promptfoo, tratamiento de datos: https://www.promptfoo.dev/docs/red-team/troubleshooting/data-handling/
- Snyk Agent Scan: https://github.com/snyk/agent-scan
- Agentic Radar: https://github.com/splx-ai/agentic-radar
- Presidio: https://github.com/data-privacy-stack/presidio
- gitleaks y Betterleaks: https://github.com/gitleaks/gitleaks y https://github.com/betterleaks/betterleaks
- trufflehog: https://github.com/trufflesecurity/trufflehog
- LiteLLM: https://docs.litellm.ai/blog/security-update-march-2026 y https://docs.litellm.ai/blog/security-incident-oct-21-2026
- Portkey: https://www.paloaltonetworks.com/company/press/2026/palo-alto-networks-completes-acquisition-of-portkey-to-secure-ai-agents
- Agent Router: https://aaif.io/blog/agent-router-joins-aaif

Claude Code:

- Telemetría: https://code.claude.com/docs/en/monitoring-usage
- ccusage: https://github.com/ccusage/ccusage
