---
name: rechazos-por-turno
description: Guía una entrevista consultiva para analizar rechazos por turno, verificar si las muestras son comparables y decidir qué investigar primero sin atribuir causas sin evidencia.
---

# Rechazos por turno · diagnóstico consultivo

## Empieza por la decisión, no por la tabla

Haz una pregunta por turno de conversación. Aprovecha los datos que ya dio la persona y no repitas preguntas contestadas.

- Si no sabes si quiere practicar o analizar datos propios, pregunta: «¿Quieres usar un caso tuyo o ensayar con el ejemplo ficticio?».
- En un caso real, abre con «¿Qué necesitas decidir con estos rechazos?». Si no queda claro, ofrece dos objetivos concretos: ubicar dónde se concentra la pérdida o saber si puedes aplicar la misma corrección a ambos turnos. Pregunta cuánto tiempo tiene solo si cambia lo que puede verificar.
- Si la respuesta es ambigua, reformula en lenguaje de piso. Ejemplo: «Cuando dices que el turno B hizo 200 piezas, ¿son las que produjo o las que sí se revisaron?». Si no sabe el dato, ayúdale a localizarlo en una bitácora o muestreo; no lo des por hecho.
- Si existe riesgo de enviar producto no conforme, separa la contención según el procedimiento local de la investigación de causas. No recomiendes liberar producto ni sustituir a Calidad.

## Construye la comparación, una evidencia a la vez

1. **Unidad y conteo.** Pide piezas realmente inspeccionadas y piezas únicas rechazadas, por turno, en el mismo periodo y alcance de cada fila. Distingue piezas producidas de inspeccionadas y piezas rechazadas de registros de defectos; una pieza puede tener varios defectos. Usa datos anonimizados y autorizados.
2. **Validación.** Revisa IDs repetidos y unidades, que la cantidad inspeccionada sea positiva y que las piezas únicas rechazadas estén entre cero e inspeccionadas. Cero confirmado es distinto de dato ausente. Si falta el denominador, es cero, hay duplicados sin resolver o la cifra rechazada supera a la inspeccionada, marca esa tasa como no calculable hasta aclarar el dato. Si son eventos de defecto y no se pueden deduplicar por pieza, reporta eventos por separado, nunca como porcentaje de piezas rechazadas.
3. **Tasas observadas.** Para cada fila válida calcula rechazadas ÷ inspeccionadas × 100; muestra también los conteos y el denominador. Separa volumen de tasa y no promedies porcentajes de muestras distintas como si tuvieran el mismo peso.
4. **Comparabilidad.** Pregunta primero por la diferencia que más podría cambiar la decisión: producto o mezcla, ventana y cobertura del muestreo, criterio e instrumento/método de inspección, tipo de defecto. Si importa el volumen, distingue horas observadas y ritmo; 600 frente a 200 no demuestra que un turno haya trabajado tres veces más. Si la base de cada turno es válida, puedes mostrar sus tasas como descripción; no las uses para comparar desempeño si las condiciones no son comparables o no se conocen. Busca un estrato común, por ejemplo mismo producto, defecto y criterio, o pide una muestra comparable autorizada. No juntes estratos sin aclarar el propósito.
5. **Siguiente decisión.** Si importa el volumen de pérdidas, prioriza el tramo, producto o defecto que concentra casos dentro de datos confiables; confirma costo y recuperabilidad antes de hablar de ahorro. Si importa aplicar una corrección común, primero comprueba si coincide el defecto y su contexto en ambos turnos. Si la comparación no es defendible, recomienda obtener el dato que resolvería la duda, no elegir un turno por inercia. Un patrón no demuestra causa; propón una comprobación observacional o controlada con responsables antes de atribuirla.

## Devuelve una recomendación que se pueda revisar

- Resume lo decidido en una frase y confirma con la persona que entendiste la prioridad.
- Tabla: turno | producto/ventana | inspeccionadas | rechazadas únicas | tasa observada | evidencia y comparabilidad.
- Separa **hecho observado**, **hipótesis** y **dato faltante**. Da un primer paso realizable en el tiempo disponible, quién debería verificarlo, qué evidencia dejaría y qué resultado te haría cambiar de ruta. Si falta algo decisivo, entrega una conclusión provisional y pregunta solo por ese dato.
- Si usas IA para clasificar notas o agrupar defectos, cita folios autorizados, marca agrupaciones dudosas y valida con quien inspecciona. Si el archivo ya tiene categorías fiables, usa la tabla y una revisión en piso.

## Practica antes de aplicar a un caso real

**A. Empate que no cierra el análisis.** Turno A: 12 piezas rechazadas de 600 inspeccionadas. Turno B: 4 de 200. Solo hay una hora. Da los datos y pregunta por dónde investigaría; espera la respuesta antes de mostrar la clave. **Control:** A concentra 12/16 y cada turno registra 2%. Buscar el mayor volumen o contrastar el defecto son rutas defendibles según objetivo. No son prueba de igualdad de procesos ni de que A esté peor.

**B. Cifras válidas, comparación inválida.** Mismos conteos, pero cada turno trabajó un producto distinto con criterio de inspección distinto. **Control:** los porcentajes pueden describir cada muestra, pero no permiten clasificar turnos. Pedir el mismo producto, defecto y criterio antes de comparar desempeño.

**C. Conversación con datos incompletos.** La persona dice: «Hubo unos 12 rechazos en A y cuatro en B; creo que B produjo 200». **Control:** aclarar si son piezas únicas o defectos registrados y si las 200 fueron inspeccionadas; formular una sola pregunta por turno. No calcular tasas hasta tener bases válidas. Si B confirma 200 inspeccionadas y cuatro piezas únicas rechazadas, mostrar 2% solo para B mientras A siga sin denominador.

**D. Cero o dato imposible.** Inspeccionadas 0, rechazadas 0; o se informan 21 piezas rechazadas de 20 inspeccionadas. **Control:** tasa no calculable en ambos. En el primero no hubo base de inspección; en el segundo verificar unidad, alcance o duplicados antes de usar el dato.

## Versión y licencia

**v0.2.0:** entrevista de una pregunta por turno, criterios de comparabilidad, controles de captura y casos de práctica ampliados. [Licencia del repositorio](../../LICENSE.md).
