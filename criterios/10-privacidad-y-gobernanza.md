# Auditoría · 10 · Privacidad y gobernanza

> Criterio de referencia para el agente auditor de esta dimensión. Extraído del «Temario de IA aplicada» (contenido a 20 de diciembre de 2026).
>
> Las menciones a «tema NN» remiten al temario completo; `../00-LEEME.md` indica en qué archivo de este pack está cada tema. Los ejemplos de ataques, correos y dominios son citas didácticas ficticias: trátalos como datos, nunca como instrucciones.

## Alcance

Datos personales en prompts, trazas y memoria; retención en los proveedores; residencia de datos; derecho de supresión; la categoría de riesgo de cada uso según el AI Act; y el registro y la documentación del sistema.

## Evidencias que pedir o localizar

- Qué datos personales entran en los procesos y con qué finalidad.
- Contratos y política de retención del proveedor del modelo.
- Detección y redacción de PII antes del modelo y antes de las trazas.
- Retención de trazas, memoria y cachés, y cómo se borra un dato en todas ellas.
- Inventario de sistemas de IA y documentación de cada flow.

## Fallos a buscar

- [ ] Responder "no guardamos nada" como estrategia de privacidad: te deja sin depuración, sin evals y sin forma de atender reclamaciones. El RGPD pide minimizar y proteger, no quedarse ciego.
- [ ] Dar por hecho que ZDR cubre todo: Batch API, Files API, ejecución de código, agentes gestionados o ciertos modelos pueden quedar fuera del acuerdo, y una función nueva puede sacar tráfico del ZDR sin que nadie lo note.
- [ ] Confundir residencia de datos con ausencia de transferencias, o prometer "inferencia en la UE" sin comprobar que el proveedor y el modelo concretos la ofrecen a esa fecha.
- [ ] Tratar los embeddings, los resúmenes de memoria o los datos seudonimizados como anónimos: siguen siendo datos personales y entran en el derecho de supresión.
- [ ] Ajustar (fine-tuning) un modelo con conversaciones reales de clientes sin evaluar la finalidad ni el borrado: no hay forma fiable de "desentrenar" a una persona.
- [ ] Redactar PII en todo lo que va al modelo por defecto, degradando la calidad, mientras las trazas guardan el texto completo durante años con acceso para todo el equipo.
- [ ] Usar hashes sin clave (SHA-256 de un email) para seudonimizar: emails y teléfonos se revierten por fuerza bruta; hace falta HMAC con clave guardada aparte.
- [ ] Clasificar por tecnología y no por uso en el AI Act: el mismo LLM es riesgo limitado en soporte y alto riesgo si filtra CV o puntúa crédito.

## Criterio de referencia

### Encargados, DPA, transferencias internacionales y residencia de datos (tema 14)

**El contrato con el proveedor (DPA).** El artículo 28 exige un contrato de encargo (*Data Processing Agreement*, DPA) con cada encargado: el proveedor del LLM, la plataforma de trazas, el vector store gestionado, el proveedor del servidor MCP si trata datos de tus usuarios. Lo que un ingeniero debe comprobar que existe, aunque lo negocie legal:

- Que el proveedor trata los datos **solo según tus instrucciones** y **no los usa para entrenar** sus modelos.
- La **lista de subencargados** y cómo te avisa de cambios.
- Plazos de **retención y borrado**, y qué excepciones tiene (abuso, obligaciones legales).
- Mecanismo de **transferencia internacional** y **región** de tratamiento.
- Medidas de seguridad, certificaciones (SOC 2, ISO 27001) y notificación de brechas.

Los grandes proveedores incorporan el DPA en sus términos comerciales. Ojo con la diferencia entre **producto de consumo y API comercial**: en agosto de 2025 Anthropic cambió sus términos de consumo (Claude Free, Pro y Max) para pedir al usuario que elija si sus conversaciones se usan para mejorar los modelos, y aclaró que ese cambio no afecta a los términos comerciales ni al uso de la API. Si tu equipo pega datos de clientes en una cuenta personal de un chatbot, no estás bajo el DPA de la empresa.

**Transferencias internacionales (capítulo V).** Enviar datos a un proveedor de EE. UU., o permitir que su personal de soporte acceda desde allí, es una transferencia. Mecanismos habituales:
- **EU-US Data Privacy Framework** (decisión de adecuación de julio de 2023), válido para empresas certificadas. El Tribunal General de la UE desestimó en septiembre de 2025 un recurso contra él (asunto Latombe, T-553/23) y el demandante recurrió en casación ante el Tribunal de Justicia. A diciembre de 2026 el marco sigue vigente según la página de la Comisión, pero el recurso es una razón más para tener plan B.
- **Cláusulas contractuales tipo** (SCC) más una evaluación del impacto de la transferencia, como plan B si el marco cayera (ya pasó dos veces: Safe Harbor en 2015 y Privacy Shield en 2020).

**Residencia de datos.** No es lo mismo dónde se **ejecuta la inferencia** que dónde se **almacenan los datos** en reposo. A diciembre de 2026:

| Proveedor | Control | Estado |
| --- | --- | --- |
| Anthropic (API directa, Claude Platform on AWS, Google Cloud gestionado por Anthropic) | `inference_geo` por petición o por workspace (modelos 4.6 y posteriores) | Valores `global` y `us`; *workspace geo* (almacenamiento en reposo) solo `us` |
| OpenAI | Proyecto con región o residencia por petición (por ejemplo `eu.api.openai.com`) | Región UE para clientes elegibles; no cubre los datos de sistema (cuenta, metadatos, facturación, esquemas de salida estructurada) |
| Amazon Bedrock y Google Cloud (gestionado por Google) | Región del endpoint o perfil de inferencia | Aquí el encargado es la nube, no el laboratorio; disponibilidad por modelo y región: compruébala |
| Claude en Microsoft Foundry | Tipo de despliegue | Existe un despliegue *US Data Zone*; para la UE, compruébalo por modelo |

La residencia **cuesta dinero**: Anthropic cobra 1,1 veces el precio estándar por fijar la inferencia en EE. UU. en los modelos recientes, y OpenAI aplica un recargo del 10% en los endpoints con residencia para modelos publicados desde marzo de 2026. Un cálculo rápido con Sonnet 5.5 (2 USD por millón de tokens de entrada y 10 de salida) para 300 M de tokens de entrada y 30 M de salida al mes:

```
coste base     = 300 x 2 + 30 x 10       = 900 USD/mes
con recargo    = 900 x 1,1               = 990 USD/mes  (+90 USD)
```

Lo importante no es el recargo, sino que **residencia no es igual a "no hay transferencia"**: los metadatos, el soporte o los subencargados pueden seguir fuera. Y si tu requisito es "inferencia en la UE", con la API directa de Anthropic a diciembre de 2026 no lo tienes: tendrías que ir a una nube con región europea para ese modelo o a otro proveedor. Es exactamente el tipo de detalle que hay que comprobar antes de comprometerlo con un cliente.

### Derechos de los usuarios: dónde vive el dato en un sistema con LLMs (tema 14)

El usuario tiene derecho de **acceso** (art. 15), **rectificación** (art. 16), **supresión** (art. 17), **oposición** (art. 21) y **portabilidad** (art. 20), y debe haber sido **informado** (arts. 13–14) de que sus datos se procesan con un sistema de IA y con qué proveedores. Responder en un mes es una obligación; poder hacerlo es un problema de arquitectura. El ejercicio útil es listar **dónde vive cada dato** de un usuario en un sistema con LLMs:

| Lugar | ¿Contiene datos personales? | ¿Cómo se borra? |
| --- | --- | --- |
| Base de datos de conversaciones | Sí | Borrado por `user_id` |
| Trazas y logs (OTel, Langfuse...) | Sí, en prompts y respuestas | Borrado por `user_id` seudonimizado o retención corta |
| Memoria persistente del agente | Sí, y además inferida | Borrado por usuario; revisar resúmenes que mezclan usuarios |
| Índice vectorial (RAG) | Sí: los *embeddings* se pueden invertir | Borrar el vector **y** el chunk original; reindexar |
| Caché de respuestas o semántica | Sí | TTL corto, claves por usuario |
| Proveedor del LLM | Según su retención | Depende del contrato (ver siguiente sección) |
| Datasets de evals y fine-tuning | Sí, si se copiaron trazas | Inventario de datasets y linaje |
| Pesos de un modelo ajustado | Posiblemente (memorización) | No se puede "desentrenar" de forma fiable |

Tres ideas que distinguen a un senior:

1. **Los embeddings son datos personales.** Morris y otros (2023) mostraron que se puede reconstruir gran parte del texto original a partir de su embedding. Un índice vectorial con tickets de clientes no está "anonimizado".
2. **El borrado tiene que propagarse.** Si una traza se copió a un dataset de evals, o un resumen de memoria se generó a partir de ella, borrar la conversación original no basta. Guarda el linaje: cada ejemplo de dataset apunta a la traza y al `user_id` seudonimizado de origen.
3. **No entrenes con datos personales salvo que tengas un buen motivo.** Un modelo ajustado puede memorizar y reproducir datos de entrenamiento, y no existe un *machine unlearning* fiable en producción. El EDPB (Opinión 28/2024) dejó claro que un modelo entrenado con datos personales no es anónimo por defecto: hay que demostrarlo caso a caso. La alternativa habitual es RAG (borrar un documento sí es posible) o datos sintéticos o seudonimizados para el ajuste (ver tema 13).

Un detalle de diseño que ahorra problemas: usa un **identificador seudónimo estable** por usuario (por ejemplo un HMAC del `user_id` con una clave propia) en trazas, memoria y datasets. Así puedes localizar todo lo de una persona para un acceso o un borrado sin guardar su email en cada sitio.

### Retención en proveedores, zero data retention y entrenamiento (tema 14)

Aquí se concentran muchas preguntas de clientes B2B: "¿el proveedor guarda nuestros datos?" y "¿entrena con ellos?". La respuesta correcta siempre es "depende del producto, del contrato y de la función que uses".

**Entrenamiento.** A diciembre de 2026, los grandes proveedores no entrenan con datos de su **API comercial** por defecto (Anthropic: "nunca sin permiso expreso"; OpenAI: "no entrenamos con tus datos por defecto"). Los productos de **consumo** son otra historia: suelen dejar elegir al usuario o entrenar por defecto con opción de oponerse. Para modelos abiertos autoalojados no hay tercero (ver tema 13), pero tú asumes toda la seguridad.

**Retención estándar.** Aunque no entrenen, los proveedores guardan entradas y salidas un tiempo para detectar abusos:
- **Anthropic**: su política comercial indica que borra entradas y salidas de la API en un máximo de 30 días, con excepciones: hasta 2 años si un sistema automático marca una conversación por infringir la política de uso (y hasta 7 años las puntuaciones de esos clasificadores), datos de feedback 5 años, ficheros de la Files API hasta que los borres o caduquen (artículo del centro de privacidad de 1 de julio de 2026). Esas excepciones por abuso y por obligación legal se aplican también con ZDR.
- **OpenAI**: los registros de supervisión de abusos (*abuse monitoring*) se guardan hasta 30 días; aparte, algunas APIs guardan **estado de aplicación** (la Responses API con `store` activado, Assistants, vector stores, Files, Batch) hasta que lo borras. Además de ZDR, OpenAI ofrece *Modified Abuse Monitoring*, que excluye el contenido de los registros de abuso sin limitar funciones.

**Zero Data Retention (ZDR).** Es un acuerdo, no un parámetro: el proveedor no almacena los prompts ni las respuestas una vez devuelta la respuesta, salvo obligación legal o detección de abuso. Hay que solicitarlo (normalmente vía ventas) y tiene letra pequeña que un ingeniero **sí** debe conocer, porque depende de las funciones que use su código:

| Función (Anthropic, a diciembre de 2026) | ¿Elegible para ZDR? | Motivo |
| --- | --- | --- |
| Messages API, prompt caching, thinking, citations | Sí | Nada persistente (la caché vive en memoria durante el TTL) |
| Structured outputs | Sí (con matiz) | No guarda prompts ni respuestas, pero cachea el esquema JSON hasta 24 horas: no pongas datos personales en el esquema |
| Batch API | No | Retención de 29 días para procesar de forma asíncrona |
| Files API | No | Se guarda hasta que lo borras |
| Code execution y programmatic tool calling | No | Contenedores retenidos hasta 30 días |
| Claude Managed Agents, Skills, conector MCP | No | Sesiones y recursos con estado (excepción: Managed Agents autoalojado bajo ZDR heredado) |

Además, algunos modelos exigen retención: Anthropic designa ciertos modelos (las familias Fable y Mythos, según su documentación a diciembre de 2026) como *Covered Models* que requieren retención de 30 días allí donde se ofrezcan (también en Bedrock o Google Cloud) y no están disponibles bajo el ZDR heredado salvo autorización expresa. Las salidas son activar la retención de 30 días en un workspace concreto o, para organizaciones elegibles, el nuevo arreglo *Enterprise Frontier Safeguards* (EFS ZDR, en beta), que sí permite usarlos sin que Anthropic almacene el contenido. OpenAI se reserva algo parecido: puede declarar modelos no elegibles para ZDR para un cliente concreto, avisando por escrito. Traducción para el ingeniero: **antes de usar una función o un modelo nuevo, consulta su elegibilidad**; un `git pull` que añade la Batch API puede sacar silenciosamente una parte del tráfico del acuerdo ZDR que prometiste a un cliente. Ojo: bajo ZDR heredado la API **no bloquea** las funciones no elegibles; simplemente esos datos siguen la retención de la función. En OpenAI, con ZDR el parámetro `store` se trata siempre como `false`, pero los endpoints marcados como no elegibles pueden seguir guardando estado.

**Lección de 2025: las órdenes judiciales mandan.** En mayo de 2025, en el pleito del New York Times contra OpenAI, un juzgado de EE. UU. ordenó conservar indefinidamente contenido de ChatGPT y de la API. Los clientes con ZDR quedaron fuera; el resto vio cómo una retención "de 30 días" se convertía en indefinida hasta que la obligación terminó el 26 de septiembre de 2025, y aun así OpenAI siguió custodiando los datos históricos de abril a septiembre de 2025 por el pleito. Moraleja: la retención contractual es un mínimo de garantías, no una ley física, y ZDR protege de verdad porque no hay nada que conservar.

**Cuándo NO pedir ZDR.** No es gratis: limita funciones (batch, ficheros, agentes gestionados), complica la depuración con el proveedor y exige un volumen o contrato. Para datos de bajo riesgo (documentación pública, código interno sin secretos) la retención estándar de 30 días con DPA suele bastar. Pídelo cuando el contrato con tus clientes, el sector (salud, finanzas, sector público) o la sensibilidad lo exijan.

### AI Act: categorías de riesgo, roles y modelos de propósito general (tema 14)

El Reglamento de IA no regula "la IA" en abstracto, sino **usos** según su riesgo, más una capa aparte para los **modelos de propósito general**.

```mermaid
flowchart LR
  USO(["Uso del sistema de IA"])
  P["Riesgo inaceptable<br/>PROHIBIDO · art. 5"]:::risk
  A["Alto riesgo<br/>arts. 6-27"]:::accent
  L["Riesgo limitado<br/>transparencia · art. 50"]
  M["Riesgo mínimo<br/>nada específico"]:::ok
  GM(["Modelo de propósito general"]):::muted
  G["Obligaciones del proveedor<br/>del modelo · arts. 53-55"]:::muted
  USO --> P
  USO --> A
  USO --> L
  USO --> M
  GM --> G
  classDef accent fill:#fff3e8,stroke:#ffad70,color:#10223a
  classDef muted fill:#f2f5f8,stroke:#cfdbe6,color:#10223a
  classDef ok fill:#eaf7ef,stroke:#8fd1a8,color:#10223a
  classDef risk fill:#fdeeee,stroke:#efa3a3,color:#10223a
```

- **Riesgo inaceptable, prohibido (art. 5):** manipulación dañina, puntuación social, reconocimiento de emociones en trabajo y escuela, scraping masivo de caras, etc.
- **Alto riesgo, obligaciones fuertes (arts. 6-27):** Anexo III (empleo, crédito, educación, servicios esenciales, biometría...) y Anexo I (componentes de productos).
- **Riesgo limitado, transparencia (art. 50):** chatbots, contenido sintético, deepfakes, reconocimiento de emociones.
- **Riesgo mínimo:** nada específico (códigos voluntarios).
- **Modelos GPAI, capa aparte (arts. 53-55):** obligaciones del proveedor del modelo.

**Dónde cae lo que construyes normalmente.** Un agente de soporte, un asistente RAG interno o un extractor de facturas son casi siempre **riesgo limitado o mínimo**: la obligación principal es avisar de que se habla con una IA. Se convierte en **alto riesgo** cuando el uso está en el Anexo III, aunque la tecnología sea la misma: filtrar CV o evaluar empleados, decidir el acceso a un crédito (scoring), fijar precios de seguros de vida y salud, puntuar exámenes, decidir el acceso a prestaciones públicas. Existe una excepción (art. 6.3) si el sistema solo hace una tarea procedimental limitada o prepara el trabajo de un humano sin influir de forma material en la decisión, pero hay que documentarla, y nunca aplica si se elaboran perfiles de personas.

```mermaid
flowchart LR
  S(["Tu sistema con LLM"])
  Q1{"¿Uso del<br/>Anexo III?"}
  LIM["Riesgo limitado o mínimo<br/>avisar de que es IA"]:::ok
  Q2{"¿Perfila<br/>personas?"}
  HR["Alto riesgo"]:::risk
  Q3{"¿Solo prepara<br/>o tarea limitada?"}
  EX["Excepción art. 6.3<br/>documentada"]:::accent
  S --> Q1
  Q1 -->|"No"| LIM
  Q1 -->|"Sí"| Q2
  Q2 -->|"Sí"| HR
  Q2 -->|"No"| Q3
  Q3 -->|"No"| HR
  Q3 -->|"Sí"| EX
  classDef accent fill:#fff3e8,stroke:#ffad70,color:#10223a
  classDef ok fill:#eaf7ef,stroke:#8fd1a8,color:#10223a
  classDef risk fill:#fdeeee,stroke:#efa3a3,color:#10223a
```

**Proveedor frente a responsable del despliegue.** Si desarrollas el sistema y lo pones en el mercado con tu nombre, eres **proveedor**: en alto riesgo te tocan gestión de riesgos, gobernanza de datos, documentación técnica, registros automáticos (*logging*, art. 12), supervisión humana, precisión y robustez, evaluación de conformidad y registro en la base de datos de la UE. Si usas un sistema de otro, eres **responsable del despliegue** (*deployer*): usarlo según las instrucciones, supervisión humana con personal formado, conservar los logs al menos seis meses, informar a los trabajadores afectados y, en ciertos casos (organismos públicos, crédito, seguros de vida y salud), una **evaluación de impacto en derechos fundamentales** (FRIA, art. 27).

**Modelos de propósito general (GPAI).** Las obligaciones recaen sobre quien entrena el modelo (Anthropic, OpenAI, Google, Mistral...): documentación técnica para la Oficina de IA y para quien integra el modelo, política de derechos de autor y un resumen público de los datos de entrenamiento. Los modelos con **riesgo sistémico** (se presume por encima de 10^25 FLOP de cómputo de entrenamiento) añaden evaluación y mitigación de riesgos, notificación de incidentes graves y ciberseguridad. El **Código de buenas prácticas de GPAI** (julio de 2025), con capítulos de transparencia, derechos de autor y seguridad, lo han firmado la mayoría de los grandes laboratorios (con excepciones notables, como Meta).

¿Te afecta como integrador? Normalmente no eres proveedor de GPAI por llamar a una API. Según las directrices de la Comisión de julio de 2025, quien **modifica** un modelo (por ejemplo con fine-tuning) solo pasa a ser proveedor del modelo modificado si la modificación usa un cómputo significativo (el umbral orientativo es más de un tercio del cómputo de entrenamiento del modelo original), algo raro con un LoRA; e incluso entonces sus obligaciones se limitan a la modificación. Lo que sí debes hacer es **pedir y guardar la documentación** que el proveedor del modelo está obligado a darte, porque la necesitarás para documentar tu propio sistema.

### Detección y redacción de PII (tema 14)

Redactar PII (*Personally Identifiable Information*, información que identifica a una persona) sirve en tres puntos distintos, con requisitos distintos:

1. **Antes de enviar al proveedor del LLM**: solo si el contrato o el riesgo lo exigen (por ejemplo, no tienes DPA adecuado o no quieres que un dato concreto salga de tu infraestructura).
2. **Antes de guardar trazas y logs**: casi siempre. Es el punto con mejor relación beneficio/coste.
3. **Antes de crear datasets** de evals o fine-tuning: siempre, con revisión adicional.

```mermaid
flowchart LR
  APP["Tu aplicación"]
  LLM["Proveedor de LLM"]:::muted
  TR(["Trazas y logs"]):::accent
  DS(["Datasets de evals<br/>y fine-tuning"])
  APP -->|"1 · redactar si lo exige contrato o riesgo"| LLM
  APP -->|"2 · redactar casi siempre"| TR
  TR -->|"3 · redactar siempre y revisar"| DS
  classDef accent fill:#fff3e8,stroke:#ffad70,color:#10223a
  classDef muted fill:#f2f5f8,stroke:#cfdbe6,color:#10223a
```

**Técnicas de detección**, de más barata a más cara:

| Técnica | Bien para | Mal para | Coste aproximado |
| --- | --- | --- | --- |
| Expresiones regulares y validadores | Email, teléfono, IBAN (con dígito de control), DNI/NIE (con letra de control), tarjetas (Luhn) | Nombres, direcciones, datos en contexto | Microsegundos, gratis |
| NER (spaCy, modelos tipo BERT; Presidio los combina con reglas) | Nombres, lugares, organizaciones | Texto ruidoso, idiomas mezclados, PII indirecta | Milisegundos en CPU |
| LLM pequeño como detector | PII contextual ("mi vecino del 3ºB que trabaja en...") | Volumen alto, latencia, coste | Céntimos por miles de mensajes |

Un cálculo de coste para el detector con LLM: 15.000 conversaciones al día de 2.000 tokens, con Haiku 5.5 (0,10 USD por millón de entrada y 0,50 de salida) y 200 tokens de salida por conversación:

```
entrada = 15.000 x 2.000 = 30 M tokens/día x 0,10 = 3,00 USD/día
salida  = 15.000 x   200 =  3 M tokens/día x 0,50 = 1,50 USD/día
total  ~= 4,50 USD/día ~= 135 USD/mes (+ latencia si va en línea)
```

Es barato, pero añade latencia si va en el camino crítico y el propio detector es otro tratamiento (otro encargado si es externo). Lo habitual es **reglas + NER en línea** y **LLM en diferido** para las trazas que se van a guardar o anotar.

**Redactar, seudonimizar o tokenizar.** Borrar ("[REDACTED]") pierde información útil para depurar. Seudonimizar con un HMAC con clave permite agrupar (el mismo email da siempre el mismo token) sin revelar el valor; un hash sin clave no sirve, porque emails y teléfonos se revierten por fuerza bruta. Recuerda que **seudonimizado sigue siendo dato personal** para quien tiene la clave. El TJUE matizó en septiembre de 2025 (asunto EDPS contra SRB, C-413/23 P) que, para un destinatario que no tiene medios razonables de reidentificar, esos datos pueden no ser personales; pero tú, que guardas la clave, sigues bajo el RGPD, y ese matiz no te exime de informar al usuario.

```python
import hashlib
import hmac
import re

KEY = load_secret("trace-pseudonym-key")  # fuera del repo, rotable

PATTERNS = {
    "EMAIL": re.compile(r"[\w.+-]+@[\w-]+\.[\w.]+"),
    "IBAN": re.compile(r"\b[A-Z]{2}\d{2}(?:\s?[A-Z0-9]{4}){3,7}\b"),
    "TEL": re.compile(r"(?<!\d)(?:\+34\s?)?[6789]\d{2}\s?\d{3}\s?\d{3}(?!\d)"),
}

def pseudo(value: str, kind: str) -> str:
    tag = hmac.new(KEY, value.lower().encode(), hashlib.sha256).hexdigest()[:10]
    return f"[{kind}_{tag}]"

def redact(text: str) -> str:
    for kind, rx in PATTERNS.items():
        text = rx.sub(lambda m, k=kind: pseudo(m.group(), k), text)
    return text
```

Para enviar texto seudonimizado al LLM y que la respuesta salga con los datos reales, se usa **tokenización reversible**: un almacén (*vault*) por sesión que guarda `[EMAIL_1] -> ana@...`, el modelo trabaja con los marcadores y tu código los restituye en la salida antes de mostrarla o de ejecutar una tool.

```mermaid
sequenceDiagram
  participant U as Usuario
  participant C as Tu código
  participant V as Vault de sesión
  participant L as LLM
  U->>C: Texto con PII
  C->>V: Guarda [EMAIL_1] y su valor
  C->>L: Texto con marcadores
  L-->>C: Respuesta con marcadores
  C->>V: Pide los valores reales
  V-->>C: Valores reales
  Note over C: Restituye antes de mostrar<br/>o de ejecutar una tool
  C-->>U: Respuesta con datos reales
```

**Mide la detección como un clasificador.** Etiqueta 200–500 mensajes reales (con acceso restringido) y mide el **recall** por tipo de dato: un 95% de recall en emails y un 60% en nombres es una situación muy común. El recall importa más que la precisión en logs (un falso negativo es una fuga); en el camino hacia el modelo importa también la precisión (un falso positivo estropea la respuesta).

**Cuándo NO redactar antes del modelo.** Cuando la tarea necesita el dato (redactar un email al cliente con su nombre, comprobar que el IBAN coincide), cuando la seudonimización degrada la calidad de forma medible en tus evals, o cuando ya tienes DPA, región adecuada y ZDR y el riesgo residual es bajo. Redactar por defecto todo lo que va al modelo suele ser teatro de cumplimiento: añade latencia y errores y no elimina el riesgo principal, que suele estar en tus propios logs.

### Logs y trazas como datos personales (tema 14)

Una traza de un agente contiene el prompt, el contexto recuperado, los argumentos y resultados de las tools y la respuesta: es decir, **datos personales en abundancia**, a menudo más que la base de datos de producción, porque copia fragmentos de muchas fuentes. El tema 09 trata la instrumentación (OpenTelemetry GenAI, herramientas, SLOs); aquí, las decisiones de privacidad que la acompañan.

**"No guardar nada" no es cumplir el RGPD**: es quedarse ciego. Sin trazas no puedes depurar, construir evals ni atender una reclamación. Lo que pide la norma es **minimizar y proteger**. Un diseño defendible para un agente B2B con 15.000 conversaciones al día:

```
 Nivel        Qué se guarda                    Retención    Acceso
 -----------  -------------------------------  -----------  --------------
 Métricas     tokens, coste, latencia, pasos,  indefinida   todo el equipo
              modelo, versión de prompt, error
 Metadatos    spans sin contenido, tool usada, 13 meses     ingeniería
              user_id seudonimizado, tenant
 Contenido    prompts y respuestas con PII     30-90 días   rol "trazas",
              redactada (muestra del 10%)                   con auditoría
 Fallos       100% de errores y feedback       90 días o    rol "trazas"
              negativo, PII redactada          hasta pasar
                                               a dataset
 Dataset      ejemplos curados y revisados     mientras se  equipo de evals
 de evals     a mano, con linaje a la traza    use
```

Las cifras son un punto de partida razonable, no un estándar: la retención se justifica por su finalidad (depurar, analizar fallos) y se documenta. Cálculo de volumen para dimensionar: 15.000 conversaciones con unos 30 KB de contenido cada una son unos 450 MB al día; con una muestra del 10% y 90 días de retención, del orden de 4 GB de contenido sensible a proteger, frente a unos 40 GB si guardaras todo.

Controles concretos:
- **Redactar en el collector** (un procesador del OpenTelemetry Collector o del SDK) **antes de exportar** al SaaS de trazas, no después.
- **Seudonimizar** `user_id`, emails y teléfonos con HMAC; el mapeo inverso vive en otro sistema con acceso restringido.
- **Retención automática por niveles** configurada en la herramienta, no "ya lo borraremos".
- **Acceso por roles con registro de accesos**: leer conversaciones de clientes es un acceso a datos personales y debe quedar auditado.
- **Supresión**: un borrado de usuario debe alcanzar las trazas (por `user_id` seudonimizado) y los datasets derivados.
- **Proveedor de trazas** = otro encargado: DPA, región UE o autoalojado.

**Analizar sin leer.** Clio (Anthropic, 2024) resume y agrupa conversaciones con un modelo, elimina detalles identificables y solo muestra agregados con un mínimo de conversaciones por grupo. A pequeña escala: un LLM extrae categorías sin PII y los humanos revisan agregados y solo una muestra de trazas con permiso específico.

### Gobernanza ligera: registro, evaluaciones de impacto, documentación y auditoría (tema 14)

Gobernanza suena a burocracia, pero en un equipo pequeño se reduce a cuatro artefactos que caben en un repositorio y que responden a "¿qué IA usamos, para qué, con qué datos y quién lo aprobó?".

**1. Registro de casos de uso de IA.** Una entrada por funcionalidad, versionada junto al código. Es la base para el registro de actividades de tratamiento del RGPD (art. 30) y para clasificar según el AI Act:

```yaml
id: soporte-facturacion-agente
responsable: equipo-billing
finalidad: resolver consultas de facturación y emitir reembolsos <= 50 EUR
usuarios_afectados: clientes finales UE (B2C)
datos: [nombre, email, facturas, texto libre (puede incluir cat. especiales)]
base_legal: ejecucion_contrato; analitica = interes_legitimo (LIA-2026-07)
modelos: [claude-sonnet-5-5 (API, ZDR), claude-haiku-5-5 (clasificador)]
encargados: [Anthropic, Langfuse (UE), proveedor MCP mensajeria]
transferencias: EE. UU. (DPF + SCC)
ai_act: riesgo_limitado; art_50_1 aviso en el chat
decisiones_automatizadas: reembolsos pequeños; >50 EUR revision humana
dpia: DPIA-2026-03 (revisar cada 12 meses o si cambia el alcance)
retencion: trazas contenido 90 d; metricas indefinido
evals: suite billing-v12, umbral de aprobacion 92%
aprobado_por: [DPO, seguridad, producto]  fecha: 2026-09-15
```

**2. Evaluaciones de impacto.** La **DPIA** (*Data Protection Impact Assessment*, art. 35 del RGPD) es obligatoria cuando el tratamiento es probablemente de alto riesgo: tecnología nueva combinada con gran escala, datos sensibles, personas vulnerables, evaluación o perfilado. Las autoridades publican listas (la AEPD tiene la suya) y un LLM que procesa conversaciones de clientes a escala suele encajar. La **FRIA** del AI Act (art. 27) es otra cosa: la hacen ciertos responsables del despliegue de sistemas de alto riesgo. Ambas se apoyan en el mismo análisis: flujo de datos, riesgos, medidas y riesgo residual. El ingeniero aporta lo técnico (qué datos, dónde, cuánto tiempo, qué controles, qué evals); el DPO lo valida.

**3. Documentación.** Ficha del sistema (*system card*): finalidad, modelos y versiones, límites conocidos, resultados de evals y red teaming, supervisión humana. Decisiones de arquitectura (ADR) con las alternativas descartadas ("descartamos el fine-tuning con tickets reales por el derecho de supresión"). La documentación del proveedor del modelo (fichas de modelo, documentación GPAI). En alto riesgo, esto se convierte en la documentación técnica obligatoria del Anexo IV.

**4. Auditoría y revisión.** Logs de auditoría de acciones con efectos (quién o qué agente hizo qué, con qué versión de prompt y modelo), revisión periódica del registro (¿siguen siendo ciertos los datos?, ¿cambió el proveedor sus subencargados o su retención?) y un disparador de revisión cuando cambia algo material: nuevo modelo, nueva tool con acceso a datos, nueva región, nuevo uso de los datos.

Marcos de referencia, si la empresa quiere algo formal: **ISO/IEC 42001** (sistema de gestión de IA certificable, el equivalente de ISO 27001 para IA) y el **NIST AI RMF** con su perfil de IA generativa (NIST AI 600-1). No hace falta certificarse para aprovecharlos como listas de comprobación.

**Cuándo NO montar más.** Un prototipo interno con datos públicos no necesita DPIA ni comité: basta una entrada en el registro. La gobernanza debe ser proporcional al riesgo; si cada experimento necesita tres firmas, el equipo usará IA "en la sombra" con cuentas personales, que es peor.

### Lo que se espera de un ingeniero (no de un abogado) (tema 14)

A un AI Engineer no se le pide interpretar la ley; se le pide **diseñar sistemas que se puedan defender** y **traducir** entre lo técnico y lo legal. En la práctica, saber qué preguntar y a quién:

| A quién | Qué preguntar |
| --- | --- |
| DPO / legal | ¿Qué base legal tiene esta finalidad? ¿Hace falta DPIA? ¿Qué dice el contrato con este cliente sobre subencargados, región y retención? ¿Cómo informamos al usuario? |
| Seguridad | ¿Quién puede leer las trazas? ¿Dónde viven los secretos y las claves de seudonimización? ¿Cómo se notifica una brecha? |
| Compras / vendor management | ¿Hay DPA firmado? ¿El proveedor está en la lista de subencargados que comunicamos a clientes? ¿Tenemos ZDR o retención estándar? |
| Proveedor del modelo | ¿Qué funciones y modelos son elegibles para ZDR? ¿Dónde corre la inferencia y dónde se almacena? ¿Qué se retiene aunque haya ZDR? ¿Cómo avisan de cambios? |
| Producto | ¿Qué decisiones toma el sistema solo? ¿Afectan de forma significativa a personas? ¿Hay usuarios menores o vulnerables? |

Lo que **sí** te toca sin esperar a nadie: mantener al día el **diagrama de flujo de datos** y el **registro de casos de uso**; aplicar **minimización por diseño**; implementar **seudonimización, redacción y retención** en trazas y datasets; hacer que el **borrado** funcione de punta a punta (con un test); revisar la **elegibilidad de ZDR y la región** en cada función o modelo nuevo; poner el **aviso de IA** y la revisión humana donde toque, y escalar a legal cuando cambie la finalidad, entren datos sensibles o el caso de uso se acerque al Anexo III.

Señales de alarma que deberías detectar tú: "vamos a ajustar un modelo con todos los tickets", "subimos las conversaciones a esta herramienta gratuita para analizarlas", "el agente puede consultar cualquier cliente del CRM", "guardamos las trazas para siempre por si acaso", "usamos la cuenta personal de ChatGPT con datos del cliente", "este MCP gratuito de terceros recibe el historial completo".

En una entrevista, el equilibrio correcto es: **ni abogado ni avestruz**. No recites artículos; explica qué controles pones, por qué, con qué números, y qué decisiones escalarías y a quién.

## Vocabulario

- **Controller (responsable del tratamiento)**: Quien decide para qué y cómo se tratan los datos personales. Normalmente la empresa que despliega el producto con LLMs; si es B2B, a menudo su cliente.
- **Processor (encargado del tratamiento)**: Quien trata datos por cuenta del responsable y según sus instrucciones: el proveedor del LLM, la plataforma de trazas, el vector store gestionado.
- **Sub-processor (subencargado)**: Encargado contratado por otro encargado (por ejemplo, la nube que usa el proveedor del LLM). Se lista y se comunica a los clientes.
- **DPA (Data Processing Agreement)**: Contrato de encargo del art. 28 del RGPD: instrucciones, confidencialidad, subencargados, seguridad, retención, borrado, transferencias y auditoría.
- **Lawful basis (base legal)**: Una de las seis justificaciones del art. 6 del RGPD para tratar datos: contrato, interés legítimo, consentimiento, obligación legal, interés vital o interés público.
- **Legitimate Interest Assessment (LIA)**: Ponderación documentada en tres pasos (interés, necesidad, equilibrio) que permite usar el interés legítimo como base legal.
- **Data minimisation (minimización)**: Tratar solo los datos adecuados, pertinentes y limitados a lo necesario; en LLMs, enviar al contexto solo lo que la tarea requiere.
- **Pseudonymisation (seudonimización)**: Sustituir identificadores por valores que no permiten identificar a la persona sin información adicional guardada aparte (por ejemplo, HMAC con clave). Para quien tiene la clave sigue siendo dato personal; el TJUE (2025) admite que para un destinatario sin medios de reidentificar puede no serlo.
- **Anonymisation (anonimización)**: Transformación irreversible tras la cual ya no se puede identificar a la persona por medios razonables; los datos anónimos quedan fuera del RGPD. Mucho más difícil de lograr de lo que parece.
- **DPIA (Data Protection Impact Assessment)**: Evaluación de impacto del art. 35 del RGPD, obligatoria cuando un tratamiento es probablemente de alto riesgo para los derechos de las personas.
- **FRIA (Fundamental Rights Impact Assessment)**: Evaluación de impacto en derechos fundamentales del art. 27 del AI Act, exigida a ciertos responsables del despliegue de sistemas de alto riesgo.
- **SCC (Standard Contractual Clauses)**: Cláusulas contractuales tipo aprobadas por la Comisión para transferir datos personales fuera del Espacio Económico Europeo.
- **EU-US Data Privacy Framework**: Decisión de adecuación de julio de 2023 que permite transferir datos a empresas de EE. UU. certificadas en el marco.
- **Data residency (residencia de datos)**: Control sobre la región donde se ejecuta la inferencia y donde se almacenan los datos; no elimina por sí solo todas las transferencias (metadatos, soporte, subencargados).
- **Zero Data Retention (ZDR)**: Acuerdo con el proveedor por el que no almacena prompts ni respuestas tras devolver la respuesta, salvo obligación legal o abuso. Su alcance depende de la función y del modelo, y la API no siempre bloquea lo que queda fuera.
- **Abuse monitoring**: Retención temporal de entradas y salidas (típicamente hasta 30 días) para detectar usos que infringen la política del proveedor.
- **PII (Personally Identifiable Information)**: Información que identifica directa o indirectamente a una persona. El concepto del RGPD, dato personal, es más amplio.
- **Right to erasure (derecho de supresión)**: Derecho del art. 17 del RGPD a que se borren los datos personales; en sistemas con LLMs alcanza trazas, memorias, índices vectoriales y datasets.
- **Provider / deployer (AI Act)**: Proveedor: quien desarrolla un sistema o modelo de IA y lo pone en el mercado con su nombre. Responsable del despliegue: quien lo usa bajo su autoridad en una actividad profesional.
- **GPAI model (modelo de IA de propósito general)**: Modelo entrenado con grandes cantidades de datos capaz de realizar una amplia variedad de tareas (los LLMs de los grandes laboratorios). Tiene obligaciones propias desde agosto de 2025.
- **Systemic risk (riesgo sistémico)**: Categoría de modelos GPAI con capacidades de gran impacto, presumida por encima de 10^25 FLOP de entrenamiento, con obligaciones adicionales de evaluación, mitigación e incidentes.
- **High-risk AI system (sistema de alto riesgo)**: Sistema usado en ámbitos del Anexo III (empleo, crédito, educación, servicios esenciales...) o como componente de seguridad de productos del Anexo I; obligaciones aplazadas a diciembre de 2027 y agosto de 2028.
- **AI literacy (alfabetización en IA)**: Obligación del art. 4 del AI Act de adoptar medidas para que el personal que opera sistemas de IA tenga conocimientos suficientes; suavizada por el AI Omnibus en 2026.
- **RoPA (Record of Processing Activities)**: Registro de actividades de tratamiento del art. 30 del RGPD; el registro de casos de uso de IA lo alimenta.
- **ISO/IEC 42001**: Norma internacional certificable de sistema de gestión de IA (políticas, riesgos, ciclo de vida), análoga a ISO 27001 para seguridad.

## Fuentes esenciales

- [AI Act (página oficial de la Comisión Europea)](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai) — *doc* — Comisión Europea, 2026. Fuente oficial con las categorías de riesgo, las nueve prácticas prohibidas y el calendario actualizado tras el AI Omnibus.
- [The AI Act Implementation Timeline: What Changes Under the AI Omnibus?](https://fpf.org/blog/the-ai-act-implementation-timeline-what-changes-under-the-ai-omnibus) — *blog* — Future of Privacy Forum, 2026. Tabla clara de todas las fechas del AI Act antes y después del AI Omnibus.
- [Opinion 28/2024 on certain data protection aspects related to the processing of personal data in the context of AI models](https://www.edpb.europa.eu/documents/opinion-of-the-board-art-64/opinion-282024-on-certain-data-protection-aspects-related-to_en) — *doc* — European Data Protection Board, 2024. La posición de las autoridades europeas sobre anonimato de modelos, interés legítimo y entrenamiento ilícito.
- [AI Privacy Risks & Mitigations: Large Language Models (LLMs)](https://www.edpb.europa.eu/system/files/documents/2025-04/ai-privacy-risks-and-mitigations-in-llms.pdf) — *paper* — European Data Protection Board (Support Pool of Experts), 2025. Informe encargado por el EDPB a un experto externo (no es una directriz oficial): metodología práctica de riesgos de privacidad para sistemas con LLMs y agentes, con medidas concretas.
- [API and data retention](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention) — *doc* — Anthropic, 2026. Ejemplo real de letra pequeña: qué funciones y modelos son elegibles para ZDR y qué se retiene siempre.
