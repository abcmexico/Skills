---
name: primera-pieza-o-salida
description: Compara arranques para saber si adelantar la primera pieza cambia la salida tras la operación limitante.
---

# TPM: ¿La primera pieza más temprano mejora la salida?

## Riesgo y contención antes de decidir

**Riesgo a comprobar:** Inventario acumulado antes de la restricción sin mejora de salida.

Al empezar el caso, pregunta qué objetivo o persona podría quedar afectada y cómo se detectaría. Si en un caso real hay exposición inmediata, indica escalar según el procedimiento o al responsable autorizado antes de recomendar. En una simulación, plantea el riesgo sin resolver el dilema.

Distingue consecuencia y posibilidad con la evidencia disponible. Contrástalas con el criterio de planta o del acuerdo, sin inventar umbrales, probabilidades ni aprobaciones. Si el riesgo sigue abierto, registra qué control se propone, cómo comprobar su eficacia, qué riesgo queda, quién lo revisará y cuándo. Mantén una pregunta por turno cuando la dinámica sea consultiva. Adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación ni una autorización.


## Entradas

Hora de primera pieza por escenario; cadencia de las piezas siguientes o confirmación de alimentación ininterrumpida; capacidad, cola inicial y horario de la operación siguiente; demanda y hora de corte. Distingue piezas conformes, probadas y embarcadas.

## Flujo

1. Trabaja en una copia o en el caso ficticio. Verifica qué relojes y qué operaciones usan los registros. Si falta la cola inicial, no presupongas cero: solicita el dato y muestra escenarios.
2. Para cada escenario, sitúa la primera pieza disponible; la operación empieza cuando tiene pieza y capacidad. Cuenta las piezas que terminan hasta el corte inclusive. Registra esperas por falta de material separadas de otros paros.
3. Compara salida, minutos sin alimentación y trabajo extra. No extrapoles una mejora local a ventas ni cambies el horario.
4. Devuelve escenario, salida al corte y primera medición recomendada. Si usas IA para ordenar notas, conserva identificadores de origen y revisa los intervalos.

## Caso ficticio y prueba

Prueba final 7:00–8:00, un ciclo por 3 min, demanda suficiente. Tras la primera pieza de cada escenario, llegan piezas conformes cada 2 min. Compara primera pieza 7:12 y 7:06. Con 5 piezas iniciales, ambas opciones terminan **20**; con 0 iniciales, **16 y 18**, respectivamente. Una pieza que termina exactamente a las 8:00 sí cuenta. Si dos registros se traslapan o son de relojes no comparables, detén la conclusión y pide reconciliación.

## Publicación de referencia

[Conversación original en LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7536403038014636032/). El caso de esta skill es ficticio.

## Licencia

© Ernesto MC Flores. [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Se entrega tal cual, sin garantías y con limitación de responsabilidad en la medida permitida por la ley, conforme a la sección 5 de la licencia.
