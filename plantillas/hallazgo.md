# Formato común de hallazgo

Todos los auditores usan este formato para que los resultados se puedan fusionar.

```
### H-<n.º de dimensión>-<n.º>: <título en una línea>
- Severidad: crítica | alta | media | baja
- Flows afectados:
- Evidencia: ruta:línea, identificador de traza o fragmento de configuración
- Criterio: sección de tu archivo de criterios que se incumple
- Impacto: qué cuesta o qué riesgo crea, con números (por proceso × procesos al día)
- Recomendación: el cambio concreto
- Esfuerzo: bajo | medio | alto
- Confianza: alta | media | baja, y qué faltaría comprobar
```

## Escala de severidad

- **Crítica**: puede causar daño irreversible, fuga de datos o gasto sin control.
- **Alta**: afecta a la mayoría de los procesos, multiplica el coste o deja fallos sin detectar.
- **Media**: ineficiencia o riesgo acotado, con una mejora clara.
- **Baja**: mejora de mantenimiento o de claridad.

## Esfuerzo

- **Bajo**: un cambio de configuración o de prompt; horas.
- **Medio**: un cambio de código acotado, con pruebas; días.
- **Alto**: un cambio de arquitectura o de proceso; semanas.

## Reglas del formato

- Un hallazgo, una causa. Si dos problemas tienen arreglos distintos, son dos hallazgos.
- La evidencia tiene que poder abrirse: una ruta con línea, un identificador de traza o un fragmento literal breve.
- No copies secretos ni datos personales en la evidencia: indica dónde están.
- En «Impacto», distingue lo medido de lo estimado y enseña la cuenta.
