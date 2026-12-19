---
name: ventana-de-contencion
description: Reconstruye qué material de un proceso podría estar afectado y qué evidencia pedir antes de acotar una retención; no autoriza liberaciones.
---

# Alcance de contención

## Riesgo y contención antes de decidir

**Riesgo a comprobar:** Exclusión de material sin trazabilidad; si pudo avanzar, escala de inmediato.

Al empezar el caso, pregunta qué objetivo o persona podría quedar afectada y cómo se detectaría. Si en un caso real hay exposición inmediata, indica escalar según el procedimiento o al responsable autorizado antes de recomendar. En una simulación, plantea el riesgo sin resolver el dilema.

Distingue consecuencia y posibilidad con la evidencia disponible. Contrástalas con el criterio de planta o del acuerdo, sin inventar umbrales, probabilidades ni aprobaciones. Si el riesgo sigue abierto, registra qué control se propone, cómo comprobar su eficacia, qué riesgo queda, quién lo revisará y cuándo. Mantén una pregunta por turno cuando la dinámica sea consultiva. Adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación ni una autorización.


## Entradas
Hora y característica de la última inspección conforme pertinente, hora de detección, registros de lote/unidad/ubicación, cambios de ajuste y trazabilidad física, procedimiento y autoridad.

## Procedimiento
1. Verifica que la última revisión conforme corresponde a la misma característica, línea y condición. Registra el alcance y marca horas o lotes dudosos; no inventes la última verificación.
2. Ordena intervalos de fabricación y cambios con zona horaria y fuente. Define inicio y fin documentados; si un lote cruza el límite o falta trazabilidad, no lo excluyas sin evidencia.
3. Distingue alcance conservador inicial de una alternativa más estrecha y de la disposición final. Explica qué evidencia sería suficiente para recomendar exclusión según el procedimiento; el usuario o Calidad autorizados deciden.
4. Si usas IA, solicita una fila fuente para cada hora y hecho. Contrasta con etiquetas físicas; no rellenes vacíos.

## Salida
Tabla: lote | intervalo | ubicación | evidencia | incluir, investigar o candidato a excluir | quién revisa. Resume faltantes y próximo paso. No escribas en ERP ni envíes órdenes.

## Caso ficticio y prueba
Última revisión conforme pertinente, 08:00. Lotes A 08:10–09:00, B 09:10–10:00, C 10:10–11:00. Defecto detectado 11:05 en C. A y B no tienen verificaciones intermedias y no hay registro confiable de cambio. Resultado: A/B/C dentro de la ventana inicial; C es el lote con defecto conocido, no los tres. Si aparece una verificación válida a las 10:05, soportada para la misma característica, y trazabilidad que separa B de C, propone revisar si A/B pueden excluirse; no los marques liberados. Si la verificación de 10:05 corresponde a otra característica, no acotes.

© Ernesto MC Flores. [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Se entrega tal cual, sin garantías y con limitación de responsabilidad en la medida permitida por la ley, conforme a la sección 5.
