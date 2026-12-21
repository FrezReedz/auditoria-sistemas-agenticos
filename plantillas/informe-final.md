# Estructura del informe final

El informe se escribe en `hallazgos/INFORME.md` con estas secciones, en este orden.

## 1. Resumen ejecutivo

Una página como máximo, para quien decide y no va a leer el resto:

- Qué se auditó, cuándo y con qué material.
- Estado general en tres o cuatro frases.
- Recuento de hallazgos por severidad.
- Las cinco acciones recomendadas, cada una con su impacto esperado y su esfuerzo.
- Lo que no se pudo evaluar y por qué importa.

## 2. Alcance y método

- Flows y componentes incluidos y excluidos.
- Dimensiones auditadas y dimensiones que no aplican.
- Evidencias disponibles y lagunas.
- Límites: es un análisis de solo lectura hecho por agentes y verificado por muestreo; las conclusiones se validan con los responsables del sistema antes de actuar.

## 3. Hallazgos priorizados

Tabla con todos los hallazgos críticos y altos confirmados o corregidos: identificador, título, dimensión, severidad, impacto, esfuerzo, controles ISO/IEC 27001 relacionados. Debajo, el detalle de cada uno en el formato común.

## 4. Mejoras rápidas

Hallazgos de impacto alto y esfuerzo bajo, de cualquier severidad, en orden de ejecución sugerido.

## 5. Plan por horizontes

- **30 días**: riesgos críticos y mejoras rápidas.
- **60 días**: cambios de código acotados.
- **90 días**: cambios de arquitectura o de proceso.

## 6. Resumen por dimensión

Para cada dimensión: estado en dos líneas, hallazgos principales y buenas prácticas observadas.

## 7. No evaluable y evidencias que pedir

Lista de lo que no se pudo comprobar, qué material haría falta y qué dimensión lo necesita.

## Anexos

- A. Hallazgos medios y bajos (sin verificar).
- B. Hallazgos refutados en la verificación, con el motivo.
- C. Correspondencia entre identificadores fusionados.
