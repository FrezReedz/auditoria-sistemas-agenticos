# Guía: auditar un sistema agéntico con Claude

Cómo usar esta carpeta para que Claude audite los flows de un sistema agéntico en producción (orquestador, tools, servidores MCP, hooks) y entregue un informe priorizado de fallos y mejoras. Pensada para una organización sujeta a ISO/IEC 27001.

Versión de 21 de diciembre de 2026. La sintaxis de Claude Code está contrastada con su documentación oficial en esa fecha; lo que no se pudo confirmar va marcado con «comprueba».

## 1. El método en una página

La auditoría la hace una sesión de Claude Code que coordina varios agentes. Nadie toca el sistema: todo es lectura, y lo único que se escribe es la carpeta `hallazgos/`.

| Fase | Qué ocurre | Quién | Resultado |
| --- | --- | --- | --- |
| Preparación | Autorización, copia del sistema sin secretos, evidencias | Tú | Carpeta lista |
| 0. Inventario | Un agente describe el sistema: flows, agentes, tools, MCP, hooks, permisos, telemetría | Claude, y tú lo revisas | `hallazgos/00-inventario.md` |
| 1. Auditoría | Un agente por dimensión, en paralelo, cada uno con su archivo de `criterios/` | Claude | Un archivo de hallazgos por dimensión |
| 2. Verificación | Un agente distinto intenta refutar cada hallazgo crítico o alto | Claude | `hallazgos/verificacion-…` |
| 3. Consolidación | Se fusionan duplicados, se prioriza y se escribe el informe | Claude | `hallazgos/INFORME.md` |
| Revisión | Validas el informe con los responsables del sistema antes de actuar | Tú | Plan de acción |

Por qué así:

- **Un agente por dimensión.** Cada criterio ocupa entre 8k y 19k tokens. Un agente con un solo criterio conserva casi todo su contexto para leer el sistema, y no mezcla reglas de seguridad con reglas de coste.
- **Inventario antes de repartir.** Es lo único que comparten todos los agentes. Si está mal, se equivocan los once a la vez; por eso lo revisa una persona.
- **Verificación independiente.** Un auditor automático puede citar una línea que no dice lo que afirma o pasar por alto un control que está en otro archivo. Un segundo agente que solo busca refutar reduce los falsos positivos en lo que más importa.
- **Solo lectura impuesta por configuración.** Que el prompt diga «no modifiques nada» no basta: lo impiden las reglas de permisos de la sesión.

## 2. Antes de empezar: lo que exige ISO/IEC 27001

Auditar con un modelo significa enviar a un proveedor externo la configuración, los prompts y las trazas del sistema. En una organización certificada eso tiene que estar autorizado y controlado. Esta tabla es orientativa: valídala con el responsable del SGSI.

| Requisito | Qué hacer | Controles del Anexo A (2022) |
| --- | --- | --- |
| Autorización y alcance | Acuerda por escrito con la dirección responsable qué se audita, cuándo y con qué accesos. Las pruebas de auditoría sobre sistemas en operación se planifican y se acuerdan. | 8.34, 5.35 |
| Acceso a Claude aprobado | Usa el acceso que la organización tenga contratado: plan Team o Enterprise, API con condiciones comerciales, o Claude a través de Amazon Bedrock, Google Cloud o Microsoft Foundry. No uses una cuenta personal. | 5.19 a 5.23 |
| Condiciones de datos | Con condiciones comerciales Anthropic no entrena con el código ni los prompts; la retención estándar es de 30 días, y la retención cero se concede a cuentas Enterprise cualificadas. Confirma qué aplica a vuestro contrato. | 5.20, 5.23, 5.34 |
| Clasificación del material | Decide qué información puede salir según su clasificación. Quita secretos y enmascara datos personales de las trazas antes de copiarlas a `evidencias/`. | 5.12, 5.14, 5.17, 8.11 |
| Solo lectura y sin producción | Audita una copia del repositorio en un commit fijo, sin credenciales de producción y sin conectar con los servidores MCP reales. | 8.2, 8.3, 8.4, 8.31 |
| Registro de la auditoría | Conserva la versión de esta carpeta, los prompts usados, la fecha, el modelo y los archivos de `hallazgos/`. | 5.28, 5.33, 8.15 |
| Custodia del resultado | El informe describe vulnerabilidades: trátalo como información confidencial. Las transcripciones locales de Claude Code también contienen material del sistema. | 5.12, 8.8, 8.10 |
| Tratamiento de los hallazgos | Lleva los hallazgos aceptados al proceso de tratamiento de riesgos y de acciones correctivas del SGSI. | Cláusulas 6.1.3 y 10.2 |

Dos avisos:

- El informe de los agentes es un insumo para la persona que audita, no una conclusión de auditoría. Quien firma sigue siendo una persona.
- Claude Code guarda las transcripciones de cada sesión en texto plano en `~/.claude/projects/` durante 30 días por defecto (ajuste `cleanupPeriodDays`). Si eso no encaja con vuestra política, acorta ese plazo o borra la carpeta de la sesión al terminar.

## 3. Preparar el material

1. **Copia del sistema.** Clona o exporta el repositorio en un commit concreto a una carpeta aparte, por ejemplo `C:\auditoria\sistema`. Elimina de la copia los archivos `.env` y cualquier otro archivo con credenciales: es más fiable que intentar bloquearlos con reglas. Anota el commit.
2. **Evidencias.** Copia a `evidencias/` lo que no está en el repositorio, siguiendo `evidencias/LEEME.md`. Lo más valioso son las trazas completas de cuatro procesos: uno típico, uno largo, uno fallido y uno que agotó algún límite, con los tokens de entrada, salida, razonamiento y caché de cada paso.
3. **Volumen.** Ten a mano cuántos procesos se lanzan al día y, si puede ser, el coste mensual. Sin esas cifras los agentes no pueden cuantificar el impacto.
4. **Contexto del equipo.** Una nota breve en `evidencias/contexto/` con lo que hace cada flow, lo que preocupa y lo que ya se ha intentado ahorra mucho trabajo a los agentes.

Si no hay trazas con uso de tokens por paso, la dimensión de coste solo podrá analizar el diseño. En ese caso conviene instrumentar el sistema una o dos semanas antes; `HERRAMIENTAS-open-source-ISO27001.pdf` explica con qué.

## 4. Preparar la sesión de Claude Code

### Dónde se abre la sesión

Abre la sesión en esta carpeta de auditoría y añade la copia del sistema como directorio adicional. No abras la sesión dentro del repositorio del sistema.

El motivo es de seguridad. Claude Code carga la configuración del directorio en el que arranca: los hooks de su `.claude/settings.json`, sus servidores MCP de `.mcp.json`, sus skills y su `CLAUDE.md`. Si arrancas dentro del sistema auditado, sus hooks se ejecutarían y sus servidores MCP se conectarían. De un directorio añadido con `--add-dir`, en cambio, no se cargan hooks ni `CLAUDE.md`; sí se cargarían sus skills, comandos y sub-agentes, y eso se evita con `--setting-sources user`.

### Orden de arranque

Desde esta carpeta:

```
claude --add-dir "C:\auditoria\sistema" --setting-sources user --settings config/audit-settings.json --strict-mcp-config --mcp-config config/mcp-vacio.json --model opus --effort high
```

| Opción | Para qué |
| --- | --- |
| `--add-dir` | Da acceso de lectura a la copia del sistema sin cargar sus hooks ni su `CLAUDE.md`. |
| `--setting-sources user` | Ignora la configuración de proyecto y local, y con ella las skills y sub-agentes del sistema auditado. |
| `--settings config/audit-settings.json` | Aplica la política de la auditoría (abajo). Tiene prioridad sobre los archivos de proyecto. |
| `--strict-mcp-config --mcp-config config/mcp-vacio.json` | Carga solo los servidores MCP del archivo indicado, que no declara ninguno. Así la sesión no hereda tus conectores personales. Comprueba con `/mcp` que no hay ninguno conectado: no está confirmado que se acepte una configuración vacía. |
| `--model`, `--effort` | Usa el modelo más capaz que tengáis aprobado (cambia `opus` por su alias) y esfuerzo alto. En una auditoría un hallazgo equivocado cuesta más que los tokens. |

Si la organización usa Claude a través de un proveedor de nube, antes de arrancar se define `CLAUDE_CODE_USE_BEDROCK=1`, `CLAUDE_CODE_USE_VERTEX=1` o `CLAUDE_CODE_USE_FOUNDRY=1` con las variables de región y proyecto de cada uno.

### La política de la sesión

`config/audit-settings.json`:

<!-- include: config/audit-settings.json -->

- `dontAsk` deniega todo lo que habría pedido confirmación. Solo se ejecuta lo que está en `allow`.
- Leer, buscar y lanzar sub-agentes está permitido. Escribir solo se permite dentro de `hallazgos/`: las reglas `Edit(...)` valen para todas las herramientas de edición de archivos, también para Write.
- Sin Bash, sin acceso web y sin cuadernos. Negar Bash es lo que hace real el «solo lectura»: una regla de lectura no impide que un comando de shell lea o modifique archivos. Además, en Windows nativo el sandbox de Bash no está disponible.
- `disableAllHooks` desactiva también tus propios hooks de usuario durante la auditoría. Los hooks impuestos por la organización mediante ajustes gestionados no se pueden desactivar así, y es correcto que sigan activos.
- Los sub-agentes heredan estas reglas de permisos.

El modo plan no sirve como garantía: limita las ediciones con las herramientas de archivos, pero no los comandos de shell.

### Comprobaciones antes de lanzar

- [ ] `/mcp` no muestra ningún servidor conectado.
- [ ] Pide a Claude que cree un archivo fuera de `hallazgos/`: debe denegarse.
- [ ] Pide a Claude que ejecute un comando de shell: debe denegarse.
- [ ] Pide a Claude que lea un archivo de la copia del sistema: debe funcionar.
- [ ] La copia del sistema no contiene archivos `.env` ni credenciales.

## 5. Lanzar la auditoría

Abre `prompts/1-orquestador.md`, rellena el bloque «Datos de esta auditoría» (ruta de la copia, procesos al día, dimensiones que no aplican, preguntas del negocio) y pega el archivo entero como primer mensaje.

<!-- include: prompts/1-orquestador.md -->

### Qué revisar en la parada tras el inventario

La sesión se detiene después de la fase 0. Antes de dar el visto bueno:

- ¿Están todos los flows? Compara con lo que sabe el equipo.
- ¿La lista de tools y servidores MCP por agente es completa?
- ¿Ha encontrado los hooks y la configuración de permisos?
- ¿Qué lagunas de evidencia señala? Si falta algo que puedes conseguir en un día, consíguelo antes de seguir: es más barato que repetir la fase 1.
- ¿Aplican las dimensiones 09 y 11?

Corrige el inventario en la propia conversación («falta el flow X, está en tal ruta») y solo entonces di que continúe.

### Empezar por un piloto

La primera vez, pide solo la fase 0 y una dimensión, por ejemplo la 02 (tools y MCP) o la 04 (coste). Así ves la calidad de los hallazgos y lo que consume antes de lanzar las once. El consumo depende del tamaño del sistema y no se puede anticipar desde aquí.

## 6. Revisar el resultado

El informe no se aplica tal cual. Antes de llevarlo al equipo:

- [ ] Abre la evidencia de cada hallazgo crítico y alto y comprueba que dice lo que el informe afirma.
- [ ] Revisa las cuentas de impacto: de dónde sale cada número y si el volumen diario está bien aplicado.
- [ ] Lee el anexo de hallazgos refutados: indica en qué se equivocan los auditores con este sistema.
- [ ] Repasa la lista «No evaluable»: suele señalar la evidencia que más compensa conseguir.
- [ ] Valida los hallazgos con quien mantiene cada flow. Puede haber un control fuera del repositorio que los agentes no han visto.
- [ ] Comprueba que el informe no reproduce secretos ni datos personales.

Los modelos no son deterministas. Si una dimensión es decisiva, repite su fase 1 en una sesión nueva y compara: los hallazgos que aparecen las dos veces son los más sólidos.

## 7. Después de la auditoría

- Lleva los hallazgos aceptados al tratamiento de riesgos y a las acciones correctivas del SGSI, con responsable y fecha.
- Guarda el informe, el inventario, el commit auditado y la versión de esta carpeta como registro.
- Fija una línea base con cuatro o cinco números (coste por proceso, pasos por proceso, tasa de acierto de caché, tasa de procesos fallidos, duración) para medir si los cambios mejoran algo.
- Repite la auditoría de las dimensiones afectadas después de cambios grandes: modelo nuevo, servidor MCP nuevo, cambio de orquestador.

## 8. Variantes

**Una sesión por dimensión, sin sub-agentes.** Si prefieres controlar cada dimensión a mano, haz la fase 0 en una sesión y abre después una sesión nueva por dimensión con `prompts/2-auditor-dimension.md` y sus marcadores sustituidos. Es más lento, pero ves cada agente trabajar.

**Workflows.** Claude Code tiene una función de workflows que orquesta muchos sub-agentes con un guion; se activa escribiendo `ultracode` en el prompt o pidiendo expresamente un workflow. Consume más tokens y se puede desactivar con `disableWorkflows`. Para una auditoría de once agentes con una parada humana en medio, los sub-agentes del orquestador bastan.

**Sin intervención (`claude -p`).** Sirve para repetir una fase de forma programada. Dos precauciones: no lo ejecutes nunca con el directorio de trabajo dentro del repositorio auditado, porque en ese modo no hay diálogo de confianza y los hooks y servidores MCP del proyecto se cargan sin preguntar; y pasa `--permission-mode dontAsk` de forma explícita junto con las mismas opciones de arriba. Puedes añadir `--max-turns` y `--max-budget-usd` como topes.

## 9. Límites del método

- Es un análisis estático más las evidencias que aportes. No sustituye a las pruebas dinámicas: red teaming, pruebas de carga, evals. La dimensión de seguridad detecta defectos de diseño, no demuestra que un ataque funcione.
- Sin trazas reales, el coste y la fiabilidad se juzgan por el diseño, no por lo que ocurre.
- Los agentes pueden equivocarse aun con verificación. La revisión humana de críticos y altos es parte del método, no un trámite.
- El material del sistema es contenido no confiable para el auditor: un prompt o una descripción de tool podrían contener instrucciones. Por eso la sesión no tiene shell, red ni conectores, y solo puede escribir en `hallazgos/`.
- El criterio refleja el estado del arte a 20 de diciembre de 2026. Revisa el apartado «Qué ha cambiado» de cada criterio si lo usas mucho después.

## Anexo A. Los demás prompts

El orquestador entrega estos archivos a los sub-agentes. Se incluyen aquí para revisarlos; la versión que se usa es la de `prompts/`.

<!-- include: prompts/0-inventario.md -->

<!-- include: prompts/2-auditor-dimension.md -->

<!-- include: prompts/3-verificador.md -->

<!-- include: prompts/4-consolidador.md -->

## Anexo B. Fuentes

Documentación oficial de Claude Code consultada el 21 de diciembre de 2026:

- Sub-agentes: https://code.claude.com/docs/en/sub-agents
- Permisos y modos de permiso: https://code.claude.com/docs/en/permissions y https://code.claude.com/docs/en/permission-modes
- Configuración y directorios adicionales: https://code.claude.com/docs/en/settings
- Referencia de la línea de órdenes y modo sin intervención: https://code.claude.com/docs/en/cli-reference y https://code.claude.com/docs/en/headless
- Hooks: https://code.claude.com/docs/en/hooks
- Workflows: https://code.claude.com/docs/en/workflows
- Uso de datos y retención: https://code.claude.com/docs/en/data-usage
- Sesiones y transcripciones: https://code.claude.com/docs/en/sessions
- Proveedores de nube: https://code.claude.com/docs/en/amazon-bedrock, https://code.claude.com/docs/en/google-vertex-ai y https://code.claude.com/docs/en/microsoft-foundry

Los números de control corresponden al Anexo A de ISO/IEC 27001:2022. La correspondencia con cada requisito es una propuesta de esta guía, no parte de la norma.
