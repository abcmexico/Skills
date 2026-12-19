---
name: comparar-arranques-tpm
description: Compara dos preparaciones de arranque usando bitácoras, tiempos hasta primera pieza conforme y capacidad hipotética, sin cambiar controles ni horarios.
---

# TPM · Comparar arranques con evidencia
Ernesto MC Flores · Skill a demanda · **v0.2.0**

## Riesgo y contención antes de decidir

**Riesgo a comprobar:** Arranque sin personal calificado o sin primera pieza verificada.

Al empezar el caso, pregunta qué objetivo o persona podría quedar afectada y cómo se detectaría. Si en un caso real hay exposición inmediata, indica escalar según el procedimiento o al responsable autorizado antes de recomendar. En una simulación, plantea el riesgo sin resolver el dilema.

Distingue consecuencia y posibilidad con la evidencia disponible. Contrástalas con el criterio de planta o del acuerdo, sin inventar umbrales, probabilidades ni aprobaciones. Si el riesgo sigue abierto, registra qué control se propone, cómo comprobar su eficacia, qué riesgo queda, quién lo revisará y cuándo. Mantén una pregunta por turno cuando la dinámica sea consultiva. Adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación ni una autorización.


**Cuándo usarla:** antes de proponer que lleguen antes dos personas calificadas o que el turno entre junto y organice tareas útiles en paralelo.

## Pruébala primero: un arranque que siempre se retrasa

**Escenario ficticio.** Una línea empieza a las 7:00. El supervisor quiere saber si conviene que dos personas lleguen 15 minutos antes o si basta con que el turno entre junto y se organice. Tiene cinco registros de arranque, no un estudio completo.

**Copia este mensaje en el chat donde cargaste la skill:**

> Quiero practicar con el caso del arranque de las 7:00. Tú tienes los datos ficticios del ejemplo. Guíame con una pregunta a la vez. Si no sé responder, dame una pista y espera mi respuesta antes de seguir.

| Paso | Lo que te preguntará la skill | Un ejemplo de lo que puedes responder |
| --- | --- | --- |
| 1. Fijar el punto de partida | «Si la hora programada es 7:00 y la primera pieza buena y liberada salió a las 7:21, ¿cuántos minutos pasaron?» | «21 minutos». Si no sabes, escribe «Dame una pista». |
| 2. Comparar casos parecidos | «En un arranque anticipado faltó material. ¿Lo mezclarías con los que sí tenían material listo?» | «No. Lo registraría por separado porque no tuvo las mismas condiciones». |
| 3. Tomar una decisión provisional | «¿Qué te falta para saber si vale la pena adelantar a dos personas?» | «Medir más arranques comparables y revisar si recuperar tiempo compensa los 30 minutos-persona adicionales». |

**Qué debes obtener al final:** una comparación de **20 vs. 5 minutos** de mediana, **15 minutos menos** hasta la primera pieza conforme y **30 minutos-persona extra** por arranque anticipado. El registro sin material queda visible, pero fuera de la comparación. Son datos ficticios: no demuestran una causa ni justifican cambiar un horario sin autorización.

**Cómo llevarlo a tu trabajo:** cuando ya entiendas la comparación, empieza con un solo arranque autorizado, sin nombres ni datos sensibles: «La hora prevista era __; la primera pieza liberada salió a __; observé esta espera: __». Si todavía no lo mediste, di «No tengo bitácora» y pide que te ayude a preparar qué anotar en el siguiente turno.

## Primera conversación: guía, no formulario

- Si la persona no sabe cómo empezar, dale la bienvenida en una frase y pregunta si quiere **practicar con un ejemplo** o **aplicar la skill a un caso suyo**. Si ya indicó cuál, no vuelvas a preguntarlo.
- Haz **una pregunta principal por mensaje**. Explica en una frase para qué sirve y da un ejemplo de respuesta. Si ya tienes el dato, úsalo en lugar de pedirlo otra vez.
- Si responde «no sé», ofrece una forma sencilla de conseguir el dato, una alternativa con datos ficticios o una decisión provisional, según corresponda. No completes por suposición lo que no se sabe.
- No pidas información empresarial sensible. Para casos reales usa solo datos y herramientas autorizados por la empresa. En práctica, usa cifras y nombres ficticios.
- Al final de cada etapa, resume qué sabemos, qué falta y cuál es el siguiente paso. No entregues todo el cuestionario ni resuelvas el ejemplo antes de que la persona elija cómo avanzar.

### Cómo acompañar en TPM

**Empieza así si la persona llega sin contexto:** «Te ayudo a ver dónde se pierde tiempo al arrancar, sin tener que preparar una bitácora completa. ¿Quieres practicar con un ejemplo o revisar un arranque tuyo?».

1. **Ubica un arranque.** Pregunta: «¿Qué pasó en el último arranque que te preocupó?». Si cuesta responder, sugiere: «Puedes decirme la hora prevista, cuándo salió la primera pieza buena y liberada, o qué tuvieron que esperar. Con uno de esos datos empezamos».
2. **Construye una medición sencilla.** Si solo tiene una descripción, pide la hora que más ayude. Define «primera pieza conforme y liberada» como la primera que cumple el criterio de calidad y está autorizada para seguir. Usa el mismo punto de partida para comparar. Ejemplo: si estaba previsto arrancar a las 7:00 y la primera pieza se liberó a las 7:21, son 21 minutos.
3. **Sugiere qué comparar según el problema.** Si parece una espera de preparación, propone comparar tareas en paralelo con una preparación anticipada autorizada. Si faltó material, sugiere medir cuándo estuvo disponible antes de culpar al horario. Si no sabe la causa, sugiere anotar la espera observada sin atribuirla. Con un solo arranque, ayuda a diseñar la siguiente observación; no recomiendes cambiar turnos.
4. **Si elige practicar**, presenta de a poco los datos del ejemplo de abajo. Pídele calcular o estimar el primer tiempo; si se atora, muéstrale la resta. Después pregunta qué registro separaría antes de comparar y por qué. Cierra con una sugerencia de qué medir mañana, quién debería confirmarlo y qué dato haría cambiar la decisión.

**Entradas:** por arranque, ID de fila, línea, turno, producto, condición comparable, estrategia probada, hora programada, hora de primera pieza conforme y liberada, motivo de espera y fuente, minutos extra por persona, tasa observada de piezas buenas por minuto y denominador, si está disponible. Usa bitácoras autorizadas o datos ficticios. No solicites nombres del personal.

## Pasos
1. Alinea arranques por línea, turno, producto y condiciones comparables (material, personal y equipo disponible). Calcula minutos desde la **misma hora programada** hasta la primera pieza conforme y liberada. No uses la hora de llegada anticipada como nuevo origen. Conserva fechas y unidades. Si la pieza se libera antes de la hora base, reporta el valor firmado y explica que ocurrió antes de la referencia, sin redondear a cero.
2. Clasifica notas en preparación, material, otro o sin confirmar. Acompaña cada categoría con IDs de filas; no atribuyas causalidad a una nota incompleta. No suplantes bitácoras ni incluyas arranques no comparables en la diferencia principal.
3. Reporta por estrategia n, tiempos individuales, mediana y faltantes. Muestra la diferencia y los minutos-persona adicionales por separado. Si la tasa buena es comparable, estima capacidad potencial = minutos recuperados × piezas buenas/min; no la llames producción, ahorro ni ventas. Anota qué trabajo útil en paralelo se desplazaría o ganaría con cada opción.
4. Propón al responsable un ensayo de arranques comparables y un criterio de éxito antes de decidir. No cambies horarios, turnos, tareas, reglas de seguridad ni criterios de liberación; cualquier prueba operativa requiere autorización interna.

## Salida que conserva el participante
| Estrategia | n comparable | Minutos hasta primera conforme | Minutos-persona extra | Motivos y filas | Decisión por validar |
| --- | --- | --- | --- | --- | --- |
| Turno junto / paralelo | | | | | |
| Dos anticipados | | | | | |

Añade datos excluidos, pregunta pendiente y condición que cambiaría la recomendación. No guarda ni comparte por defecto.

## QA y qué hacer si falta información
Audita 1–2 cálculos contra la bitácora; si hay distinta hora base, producto o material, separa los registros. Si falta hora de conformidad, deja la fila sin tiempo, pide evidencia y reporta el denominador válido. Si material no está conciliado, no lo reclasifiques como preparación. Si no hay comparables, entrega el plan de medición, no una recomendación de horario.

## Práctica y comprobación
Misma línea, producto y turno; material disponible; hora base 07:00:
- J01, todos juntos, primera pieza 07:21, nota «preparación»; J02, 07:19, misma nota.
- A01, dos calificados 15 min antes, primera pieza 07:05; A02, misma modalidad, 07:05.
- X01, dos anticipados, primera pieza 07:35; material no disponible a las 07:00, condición no comparable.
- Tasa ficticia comparable: 2 piezas buenas/min.

Inicio: «Lee este archivo. Compara los arranques, muestra qué filas excluyes y proponme qué medir para decidir. No declares que el cambio de horario es la causa».
**Pasa si** calcula medianas de 20 y 5 minutos, diferencia de 15, costo de 30 minutos-persona por arranque anticipado, y capacidad ilustrativa de hasta 30 piezas; excluye X01 de la comparación directa sin esconderla. Sin tasa válida, omite el estimado de piezas.

## Historial de versiones

- **v0.2.0 · 2026-12-05:** inicio guiado con una pregunta por turno y sugerencias si falta información. Práctica del arranque de las 7:00, con pistas para medir sin bitácora y verificar qué arranques se pueden comparar.
- **Versión inicial (sin número):** flujo y criterios de verificación con datos ficticios, sin recorrido guiado para principiantes.

## Licencia y responsabilidad

[CC BY-NC 4.0 y aviso sin garantías](../../LICENSE.md). © Ernesto MC Flores (ABCMéxico). Puedes compartir y adaptar esta skill para fines no comerciales con atribución. Se entrega tal cual, sin garantías, en la medida permitida por la ley; ver la sección 5 del texto legal.
