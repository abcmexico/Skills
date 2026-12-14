---
name: ventana-de-contencion
description: Reconstruye qué material de un proceso podría estar afectado y qué evidencia pedir antes de acotar una retención; no autoriza liberaciones.
---

# Alcance de contención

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
