---
name: oee-paros-cortos-o-paro-largo
description: Prioriza una sola intervención comparando pérdida observada y recurrencia comprobada.
---

# OEE: ¿paros cortos o paro largo?

## Riesgo y contención antes de decidir

**Riesgo a comprobar:** Evento poco frecuente con consecuencias graves oculto por el promedio.

Al empezar el caso, pregunta qué objetivo o persona podría quedar afectada y cómo se detectaría. Si en un caso real hay exposición inmediata, indica escalar según el procedimiento o al responsable autorizado antes de recomendar. En una simulación, plantea el riesgo sin resolver el dilema.

Distingue consecuencia y posibilidad con la evidencia disponible. Contrástalas con el criterio de planta o del acuerdo, sin inventar umbrales, probabilidades ni aprobaciones. Si el riesgo sigue abierto, registra qué control se propone, cómo comprobar su eficacia, qué riesgo queda, quién lo revisará y cuándo. Mantén una pregunta por turno cuando la dinámica sea consultiva. Adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación ni una autorización.


## Entradas
Línea y ventana de análisis, bitácora con turno, folio, inicio y fin, causas confirmadas, próxima ventana de entrega, piezas buenas y minutos planificados si también se quiere calcular OEE.

## Pasos
1. Separa alarmas de eventos: une avisos con el mismo evento y no sumes intervalos solapados dos veces. Mantén los folios.
2. Compara frecuencia, minutos y recurrencia en ventanas equivalentes. Separa paros propios de los causados por falta de alimentación u otra restricción.
3. Pregunta a operadores y mantenimiento si la causa sigue presente, cuándo puede repetirse y qué intervención cabe antes del próximo compromiso. La IA puede proponer agrupaciones; el equipo valida las filas.
4. Recomienda qué investigar primero y una condición explícita de cambio. Mide después los paros y piezas buenas finales en ventanas equivalentes; no conviertas minutos en ahorros automáticamente.

## Salida reutilizable
| Evento | Folios | Frecuencia | Minutos únicos | Recurrencia y evidencia | Acción | Qué cambiaría la prioridad |
|---|---|---|---|---|---|---|

## QA y faltantes
Si no hay horas o causas confirmadas, marca «por verificar»; no rellenes con cero. No calcules OEE sin base de tiempo y ciclo ideal comparables con las piezas buenas. No sustituyas controles de seguridad, procedimientos ni autorización de mantenimiento.

## Caso ficticio y prueba
Mismo turno de 480 min: doce paros distintos de 3 min, sin solape, y un paro de 45 min. Los cortos se observaron en varios turnos equivalentes; mantenimiento confirma que el largo se originó en una intervención ya corregida. Verifica: **36 min vs 45 min**, **81 min únicos**, disponibilidad teórica **83.125%** si son las únicas pérdidas de disponibilidad. Prioriza investigar los cortos; no llames OEE a la disponibilidad. Cambia solo un dato: mantenimiento confirma que la causa del largo sigue activa y probablemente se repetirá en la ventana crítica; reevalúa a favor del largo y documenta la razón.

© Ernesto MC Flores. [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Se entrega tal cual, sin garantías y con responsabilidad limitada en la medida permitida por la ley, conforme a la sección 5 de la licencia.
