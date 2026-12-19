---
name: kaizen-espera-entre-estaciones
description: Compara dos políticas de envío entre estaciones y comprueba si la espera se redujo o solo cambió de lugar.
---

# Kaizen: comparar dos tamaños de envío

## Riesgo y contención antes de decidir

**Riesgo a comprobar:** Cola o inventario trasladado a la estación siguiente.

Al empezar el caso, pregunta qué objetivo o persona podría quedar afectada y cómo se detectaría. Si en un caso real hay exposición inmediata, indica escalar según el procedimiento o al responsable autorizado antes de recomendar. En una simulación, plantea el riesgo sin resolver el dilema.

Distingue consecuencia y posibilidad con la evidencia disponible. Contrástalas con el criterio de planta o del acuerdo, sin inventar umbrales, probabilidades ni aprobaciones. Si el riesgo sigue abierto, registra qué control se propone, cómo comprobar su eficacia, qué riesgo queda, quién lo revisará y cuándo. Mantén una pregunta por turno cuando la dinámica sea consultiva. Adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación ni una autorización.


## Entrada

Lotes comparables con folio, cantidad, hora y fecha de listos, llegada a la siguiente estación y liberación; ID de viaje; ventana de observación; notas opcionales; límite operativo de viajes acordado antes de la prueba. Usa un caso ficticio o datos anonimizados con autorización. No incluyas nombres, precios ni notas sensibles.

## Guía en ChatGPT

Copia este archivo y escribe **«Practicar con el ejemplo»** o **«Evaluar una prueba propia»**. En modo propio pide primero el flujo y el límite acordado. Haz una pregunta a la vez si faltan datos.

1. Separa la espera hasta llegar a Inspección del tiempo entre llegada y liberación: este segundo tramo incluye cualquier espera más el proceso, salvo que también registres cuándo inició la inspección.
2. Calcula minutos entre listo y liberado por lote y cuenta viajes por ID distinto. Reporta lotes liberados y pendientes por ventana. Para lotes pendientes, informa cuántos son y cuánto llevan esperando al corte; no les asignes cero ni compares solo las piezas que ya salieron.
3. Si hay notas libres, propone categorías provisionales con folio y extracto fuente. No conviertas una anotación en causa demostrada. Valida las categorías con el usuario; si bastan reglas simples, no uses IA para los cálculos.
4. Contrasta el tiempo total con el límite de viajes que acordó el equipo. Propón continuar la prueba, ajustar el tamaño de envío o volver al método anterior. No cambies el estándar por tu cuenta.

## Salida reutilizable

Tabla: «variante | lotes comparables | liberados / pendientes | mediana de listo a liberado | viajes | límite | decisión y condición». Separa hipótesis, observaciones y datos faltantes.

## Caso ficticio y prueba

Ventana de 09:00 a 10:00. Todos los lotes son del mismo tamaño. Límite pactado: **máximo 2 viajes por hora**. Horas: listo / llegada / liberado.

| Variante | Lote | Horas | Viaje |
| --- | --- | --- | --- |
| A agrupado | A1 | 09:00 / 09:21 / 09:31 | A0 |
| A agrupado | A2 | 09:10 / 09:21 / 09:36 | A0 |
| A agrupado | A3 | 09:20 / 09:21 / 09:41 | A0 |
| B separado | B1 | 09:00 / 09:05 / 09:15 | Bx |
| B separado | B2 | 09:10 / 09:15 / 09:25 | By |
| B separado | B3 | 09:20 / 09:25 / 09:35 | Bz |

**Prueba esperada:** ambas variantes liberan 3 lotes. Mediana A = 26 min y 1 viaje; mediana B = 15 min y 3 viajes. B mejora el tiempo observado, pero no cumple el límite; probar una variante intermedia, no estandarizar B. Si falta la liberación de B3, muestra 2 liberados y 1 pendiente, no una comparación equivalente.

## QA y recuperación

Detecta folios duplicados y marcas fuera de orden. Verifica volumen, tamaño de lote, carga inicial y duración de ventanas. Si difieren, explica qué impide atribuir el cambio y solicita un dato o prueba comparable. El ejemplo no demuestra un efecto sostenido ni justifica omitir controles.

© Ernesto MC Flores. [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Se entrega tal cual, sin garantías y con limitación de responsabilidad en la medida permitida por la ley, conforme a la sección 5 de la licencia.
