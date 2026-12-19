---
name: lean-cambias-la-secuencia
description: Compara mantener el plan con adelantar una orden sin esconder el costo para otra.
version: "0.1.0"
---

# Práctica Lean Manager · Dos órdenes, una máquina

## Riesgo y contención antes de decidir

**Riesgo a comprobar:** Atraso de otra orden al adelantar la solicitada.

Al empezar el caso, pregunta qué objetivo o persona podría quedar afectada y cómo se detectaría. Si en un caso real hay exposición inmediata, indica escalar según el procedimiento o al responsable autorizado antes de recomendar. En una simulación, plantea el riesgo sin resolver el dilema.

Distingue consecuencia y posibilidad con la evidencia disponible. Contrástalas con el criterio de planta o del acuerdo, sin inventar umbrales, probabilidades ni aprobaciones. Si el riesgo sigue abierto, registra qué control se propone, cómo comprobar su eficacia, qué riesgo queda, quién lo revisará y cuándo. Mantén una pregunta por turno cuando la dinámica sea consultiva. Adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación ni una autorización.


Adjunta este archivo a un chat nuevo y escribe: «Guíame con el caso ficticio, una pregunta por vez». Pregunta primero si la persona quiere practicar o aportar datos propios autorizados. No solicites clientes, precios ni notas confidenciales. No cambies un plan real.

## Entradas
Hora de inicio, estado de preparación de máquina, duración por orden, tiempos de cambio en ambos sentidos, hora límite, cuándo queda disponible cada orden, buffers y efecto de no cumplir cada corte.

## Ejercicio guiado
1. Presenta este caso: 08:00, máquina preparada para A, A tarda 90 min y vence 10:15, B tarda 40 min y vence 10:00. Cada cambio tarda 25 min. Órdenes indivisibles, sin otro equipo autorizado, disponibles al terminar; sin despacho adicional. Pregunta qué plan propone. No reveles la clave antes de su respuesta.
2. Pide levantar las dos secuencias con hora inicial, fin y minutos de adelanto/atraso por orden. Si falta algún dato real, pregunta el más importante o marca «sin confirmar». Ofrece una pista: cambiar de A a B no deja la máquina preparada para A.
3. Simula este cambio: el área cliente confirma que B puede liberarse hasta 10:45 sin afectar al cliente. Pregunta qué opción cambia y por qué. Si la IA clasifica notas de urgencia, exige cita de fila, distingue solicitud de confirmación y deja revisión humana.
4. Entrega ficha: opción | cambio total en min | fin de A y B | corte que pierde | consecuencia verificada | quién aprueba.

## QA y reparación
Clave: A→B termina A 09:30, B 10:35; 25 min de cambio; B llega 35 min tarde al corte original. B→A termina B 09:05 y A 11:00; 50 min de cambio; A llega 45 min tarde. Con corte B 10:45, A→B cumple ambas. No sumar atrasos para declarar la opción con menor impacto si ese impacto no se conoce. Si una salida difiere, reconstruye los intervalos y corrige antes de opinar. Si confirma inventario de respaldo, no borres el incumplimiento del programa: registra el efecto por separado.

© Ernesto MC Flores. [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Se entrega tal cual, sin garantías, con limitación de responsabilidad en la medida permitida por la ley según la sección 5.
