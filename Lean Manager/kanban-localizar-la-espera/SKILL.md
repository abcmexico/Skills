---
name: kanban-localizar-la-espera
description: Separa el tiempo de reposición por tramo y turno para elegir qué cambio vale la pena probar.
---

# Skill: ¿Dónde se van los minutos del Kanban?

## Riesgo y contención antes de decidir

**Riesgo a comprobar:** Espera desplazada entre preparación, traslado y entrega.

Al empezar el caso, pregunta qué objetivo o persona podría quedar afectada y cómo se detectaría. Si en un caso real hay exposición inmediata, indica escalar según el procedimiento o al responsable autorizado antes de recomendar. En una simulación, plantea el riesgo sin resolver el dilema.

Distingue consecuencia y posibilidad con la evidencia disponible. Contrástalas con el criterio de planta o del acuerdo, sin inventar umbrales, probabilidades ni aprobaciones. Si el riesgo sigue abierto, registra qué control se propone, cómo comprobar su eficacia, qué riesgo queda, quién lo revisará y cuándo. Mantén una pregunta por turno cuando la dinámica sea consultiva. Adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación ni una autorización.


Adjunta este archivo a un chat y escribe «Guíame con el caso ficticio, una pregunta a la vez».

## Entradas
Por evento: ID anónimo, turno, SKU o familia comparable, hora de aviso, hora de material listo, hora de llegada al punto de uso, minutos de cobertura al emitir el aviso y, si existe, hora de inicio de preparación. Pide también qué recursos y restricciones tiene cada turno. No pidas nombres ni datos de clientes.

## Procedimiento
1. Comprueba secuencia, unidad, fecha y cruce de medianoche. Si falta una marca, deja el tramo sin medir y pide el dato; no reconstruyas a partir de notas.
2. Calcula señal→listo, listo→entregado y total. Si existe inicio, separa cola de preparación. Calcula margen = cobertura menos total; margen negativo indica minutos de riesgo de quedarse sin material bajo esos supuestos, no un paro comprobado.
3. Compara por turno solo condiciones semejantes. Etiqueta las hipótesis que sugiera la IA a partir de notas, y conserva los IDs que las respaldan. No infieras causalidad ni tomes una observación como tendencia.
4. Propón una prueba del tramo más prometedor y el criterio que cambiaría tu recomendación. Mantén protecciones vigentes. Especifica qué medir antes y después, cuántos ciclos comparables registrar y quién decide.

## Salida copiable
| Turno | Aviso → listo | Listo → entrega | Total | Cobertura | Margen | Prueba propuesta | Evidencia faltante |
|---|---:|---:|---:|---:|---:|---|---|

## Caso ficticio y prueba
- Mañana: 07:00, 07:29 y 07:38; cobertura 35 min. Resultado: 29 + 9 = 38; margen −3.
- Tarde: 15:00, 15:14 y 15:38; misma cobertura. Resultado: 14 + 24 = 38; margen −3.
- Propuesta inicial: comprobar cola/alistamiento en la mañana y traslado/esperas en ruta en la tarde. Recuperar 3 minutos deja cero margen; más de 3 deja margen positivo si todo lo demás se mantiene. Quita la marca de material listo del segundo turno y verifica que puedas calcular el total, pero no adjudicar el atraso a un tramo.
- Control de calidad: confirmar que el total coincida con la suma solo cuando se conocen ambos tramos. Aclarar que los resultados son del ejercicio y no autorizan cambios operativos.

© Ernesto MC Flores. [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Entregado tal cual, sin garantías y con limitación de responsabilidad en la medida permitida por la ley, conforme a la sección 5 de la licencia.
