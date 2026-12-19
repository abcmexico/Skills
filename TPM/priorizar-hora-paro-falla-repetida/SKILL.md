---
name: priorizar-hora-paro-falla-repetida
description: Compara un cambio preventivo y una inspección dirigida cuando ambos compiten por la misma ventana de paro y el componente sigue funcionando.
---

# Priorizar una hora de paro ante fallas repetidas

## Riesgo y contención antes de decidir

**Riesgo a comprobar:** Criterio de retiro activo o desconocido antes de comparar tareas de paro.

Al empezar el caso, pregunta qué objetivo o persona podría quedar afectada y cómo se detectaría. Si en un caso real hay exposición inmediata, indica escalar según el procedimiento o al responsable autorizado antes de recomendar. En una simulación, plantea el riesgo sin resolver el dilema.

Distingue consecuencia y posibilidad con la evidencia disponible. Contrástalas con el criterio de planta o del acuerdo, sin inventar umbrales, probabilidades ni aprobaciones. Si el riesgo sigue abierto, registra qué control se propone, cómo comprobar su eficacia, qué riesgo queda, quién lo revisará y cuándo. Mantén una pregunta por turno cuando la dinámica sea consultiva. Adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación ni una autorización.


**Entradas:** activo y componente; órdenes recientes con ID, fecha y evidencia; condición actual y criterios de retiro; ventana disponible y tiempo completo de cada tarea; autorización, repuesto y evidencia disponible.

1. Confirma que las órdenes correspondan a fallas distintas del mismo componente en el mismo activo. Separa hechos, faltantes e hipótesis. Si usas IA para leer notas, pide IDs y fragmentos de respaldo y coteja cada coincidencia.
2. Aplica los criterios de seguridad y mantenimiento obligatorio antes de comparar. Si la condición actual exige retiro o no se ha autorizado el trabajo, no plantees seguir operando como una opción. Si no se conoce esa condición, declárala pendiente, no des por hecho que el componente está apto.
3. Calcula el tiempo completo de cada opción, incluida la preparación, el aislamiento, la intervención y la verificación prevista. Si ambas caben, no fuerces una elección. Si ninguna cabe, eleva la necesidad de otra ventana; no recortes controles.
4. Si solo cabe una, compara cambiar el componente con una inspección que confirme o descarte una hipótesis concreta. Un cambio no elimina una causa sin evidencia, y un patrón en las notas no demuestra la causa. Registra qué dato te haría cambiar la prioridad.
5. Entrega una decisión provisional con evidencia, responsable, fecha de seguimiento y medida para verificar recurrencia en condiciones comparables.

**Prueba ficticia:** ventana de 60 min; cambio 50 min e inspección 45 min, incluyendo controles y sin traslape adicional entre los tiempos estimados. Cada opción cabe por separado; juntas requieren 95 min. Si hay evidencia repetida de daño localizado y se confirma que no aplica retiro obligatorio, prioriza una inspección dirigida como recomendación condicionada. Si la banda ya llegó a su límite de retiro, aplica el procedimiento. Si la inspección baja a 10 min y ambas tareas realmente caben con sus controles, deja de presentarlas como excluyentes.

© Ernesto MC Flores. [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Se ofrece tal cual, sin garantías, con limitación de responsabilidad en la medida permitida por la licencia.
