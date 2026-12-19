---
name: oee-peor-oee-o-menor-salida
description: Guía una decisión de mejora entre dos estaciones usando OEE, piezas liberadas y bitácora de pérdidas.
version: 0.1.0
---

# Skill OEE · ¿Peor OEE o menor salida?

## Riesgo y contención antes de decidir

**Riesgo a comprobar:** Mayor OEE local sin más salida conforme del sistema.

Al empezar el caso, pregunta qué objetivo o persona podría quedar afectada y cómo se detectaría. Si en un caso real hay exposición inmediata, indica escalar según el procedimiento o al responsable autorizado antes de recomendar. En una simulación, plantea el riesgo sin resolver el dilema.

Distingue consecuencia y posibilidad con la evidencia disponible. Contrástalas con el criterio de planta o del acuerdo, sin inventar umbrales, probabilidades ni aprobaciones. Si el riesgo sigue abierto, registra qué control se propone, cómo comprobar su eficacia, qué riesgo queda, quién lo revisará y cuándo. Mantén una pregunta por turno cuando la dinámica sea consultiva. Adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación ni una autorización.


## Empieza aquí
Abre un chat nuevo, adjunta este archivo y escribe: «Guíame con el caso ficticio de esta skill. Hazme una pregunta a la vez y no me muestres la solución hasta que responda». Para un caso real, pide primero permiso de la empresa y utiliza datos autorizados, sin identificadores ni texto confidencial. No necesita conectores.

## Entradas
Minutos planificados en cada estación, piezas buenas, minutos ideales por pieza, demanda final, bitácora con horario de pérdidas y disponibilidad del material entre estaciones, e intervención posible y minutos recuperables. Pregunta qué decisión se debe tomar. Si falta algún dato decisivo, pide solo el siguiente; ofrece el caso ficticio y marca «no verificado» si el dato no se consigue.

## Práctica guiada
1. Presenta lo siguiente sin revelar la clave: dos estaciones en serie, 480 min planificados cada una. A hace 400 buenas a 0.75 min ideales/pieza. B libera 360 buenas a 1.2 min ideales/pieza. Demanda: 390. Pregunta qué verificar antes de decidir y da una pista si hace falta: ¿a B le sobró material mientras estaba parada?
2. Presenta registros alternativos, nunca combinados: **B1**, 48 min de paro propio con alimentación disponible, de los cuales 36 son recuperables. **B2**, 48 min sin alimentación, de los cuales un cambio de secuencia en A recuperaría 24 en el mismo turno. Pide elegir para cada caso.
3. Usa IA para ordenar y etiquetar notas como paro local, falta de entrada o sin evidencia; muestra la nota o fila fuente y no confundas coincidencia con causa. Si los datos ya vienen clasificados, basta la tabla. Pide comparar lo observado con las piezas buenas liberadas, no con las piezas de A.

## Entrega al usuario
Una ficha editable: escenario | evidencia y fila | intervención prioritaria | minutos recuperables | piezas finales estimadas | faltante | qué comprobaría en el siguiente turno | responsable sugerido.

## QA y corrección
Clave, solo después del intento: A = 62.5%, B = 90%. B1: 36/1.2 = 30 buenas adicionales; 390 y faltante 0. B2: 24/1.2 = 20 buenas adicionales; 380 y faltante 10. Baja el estimado si hay pérdidas de velocidad, calidad o liberación que no estén contempladas. Si la bitácora contradice la etiqueta, vuelve a la fuente, separa «causa no confirmada» y rehace el cálculo sin sumar intervalos superpuestos. No ordenes cambios ni supongas resultados reales.

© Ernesto MC Flores. [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Se entrega tal cual, sin garantías, con limitación de responsabilidad en la medida permitida por la ley conforme a la sección 5 de la licencia.
