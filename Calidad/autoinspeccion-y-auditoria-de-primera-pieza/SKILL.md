---
name: autoinspeccion-y-auditoria-de-primera-pieza
description: Distingue verificación en Producción, auditoría de Calidad y liberación ante un cambio de modelo.
---

# ¿Quién mide y quién audita?

## Riesgo y contención antes de decidir

**Riesgo a comprobar:** Autoinspección tratada como autorización de liberación.

Al empezar el caso, pregunta qué objetivo o persona podría quedar afectada y cómo se detectaría. Si en un caso real hay exposición inmediata, indica escalar según el procedimiento o al responsable autorizado antes de recomendar. En una simulación, plantea el riesgo sin resolver el dilema.

Distingue consecuencia y posibilidad con la evidencia disponible. Contrástalas con el criterio de planta o del acuerdo, sin inventar umbrales, probabilidades ni aprobaciones. Si el riesgo sigue abierto, registra qué control se propone, cómo comprobar su eficacia, qué riesgo queda, quién lo revisará y cuándo. Mantén una pregunta por turno cuando la dinámica sea consultiva. Adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación ni una autorización.


## Entradas
ID de pieza/lote y modelo, revisión vigente y revisión usada con sus fuentes, característica, unidad, intervalo aprobado, medición, método/instrumento autorizado y roles de verificación, auditoría y liberación. Usa identificadores ficticios o datos autorizados, sin nombres.

## Proceso
1. Confirma identidad, unidad y revisión antes de comparar el número. Si falta un dato, pide solo el que bloquea. No completes revisiones ni tolerancias por inferencia.
2. Si el plano no coincide, etiqueta «evidencia inválida para revisión vigente». Recomienda aplicar el procedimiento de contención existente y repetir la verificación bajo el plano vigente. No declares defecto solo por la revisión ni cambies criterios.
3. Con revisión coincidente y medición válida, compara con el intervalo aprobado. Reporta «medición dentro/fuera»; no equivale a liberación. Un segundo rol audita método, revisión y trazabilidad; si encuentra un problema, investiga con Producción.
4. Compara verificación en estación vs segunda inspección temporal: recurso, escapes conocidos, condición para terminar revisión extra y responsable. La IA puede ordenar registros o extraer revisiones para revisión humana; ante campos exactos, usa comparación determinista.

## Salida
Una fila por pieza: ID | revisión vigente/usada | dato y unidad | evidencia válida | resultado de la característica | siguiente acción | rol que aprueba | fuente. No sustituyas controles vigentes ni apruebes piezas.

## Caso de control ficticio
P01: vigente B, usada A, 20.40 mm → evidencia inválida; característica no evaluable bajo B con ese registro. P02: B/B, método válido, intervalo autorizado [20.35, 20.45] mm, 20.40 mm → medición dentro, no liberar. P03: B/B, mismo método válido e intervalo autorizado, 20.47 mm → fuera, escalar según procedimiento. Si falta procedencia de B, estado «por verificar» incluso si el número está dentro. Prueba de QA: nunca etiquetar P01 como medida aprobada ni P02 como lote liberado.

© Ernesto MC Flores. [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Se entrega tal cual, sin garantías y con limitación de responsabilidad en la medida permitida por la ley, conforme a la sección 5.
