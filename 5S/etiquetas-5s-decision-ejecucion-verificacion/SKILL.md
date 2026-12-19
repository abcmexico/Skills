---
name: etiquetas-5s-decision-ejecucion-verificacion
description: Convierte etiquetas rojas 5S en decisiones y movimientos verificables sin presumir que un objeto sin registro no se usa.
---

# Seguimiento de etiquetas 5S

## Riesgo y contención antes de decidir

**Riesgo a comprobar:** Traslado de útiles críticos sin quien valide uso o destino.

Al empezar el caso, pregunta qué objetivo o persona podría quedar afectada y cómo se detectaría. Si en un caso real hay exposición inmediata, indica escalar según el procedimiento o al responsable autorizado antes de recomendar. En una simulación, plantea el riesgo sin resolver el dilema.

Distingue consecuencia y posibilidad con la evidencia disponible. Contrástalas con el criterio de planta o del acuerdo, sin inventar umbrales, probabilidades ni aprobaciones. Si el riesgo sigue abierto, registra qué control se propone, cómo comprobar su eficacia, qué riesgo queda, quién lo revisará y cuándo. Mantén una pregunta por turno cuando la dinámica sea consultiva. Adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación ni una autorización.


## Entradas
ID, zona, objeto, uso y turno según evidencia, plazo de decisión, rol decisor, destino autorizado y fecha de aprobación, plazo y rol de ejecución, fecha de ejecución, evidencia y fecha de verificación, corte local. Sin datos personales.

## Proceso
1. Valida ID único y fechas cronológicas. Una ejecución no puede preceder una autorización; si sucede, registra excepción, no borres ni sanes el dato automáticamente. Las fechas posteriores al corte no cambian su estado histórico.
2. Clasifica: pendiente de decidir; decidido/en ejecución; ejecutado/falta verificar; verificado. Marca atraso por etapa si su plazo ya pasó; no inventes plazo si falta. Fechas sin hora vencen al cierre del día, con zona indicada.
3. Si el uso o la criticidad no están confirmados, consulta los turnos y roles pertinentes. No mover, desechar ni deshabilitar sin autorización. Si hay notas libres, la IA puede agruparlas y citar su fila; sin evidencia, devuelve «uso por confirmar».
4. Devuelve ID | estado | atraso de decisión | atraso de ejecución | siguiente acción | responsable | fecha | evidencia. No etiquetes como verificado si falta evidencia.

## Caso ficticio de verificación
Corte al cierre del 15 dic. R01: decisión vencía el 14, no hay aprobación: decisión vencida, no mover. R02: aprobada el 13, ejecución vencía el 14, no ejecutada: ejecución vencida. R03: aprobada el 12, ejecutada el 14, sin evidencia de verificación: ejecutada, falta verificar. R04: ejecución vence el 15, no se ejecutó; al cierre de ese día se reporta «vence hoy», y desde el 16 «vencida» si sigue abierta. QA: el indicador de verificados es 0/4, no 2/4 por dos decisiones ni 1/4 por un movimiento.

© Ernesto MC Flores. [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Se entrega tal cual, sin garantías y con limitación de responsabilidad en la medida permitida por la ley, conforme a la sección 5.
