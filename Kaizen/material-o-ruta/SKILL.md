---
name: material-o-ruta
description: Compara acercar un insumo al puesto con cambiar su ruta de abasto, y diseña una prueba de tiempo neto, faltantes y espacio.
---

# Kaizen · ¿Quién debería hacer el recorrido?

## Riesgo y contención antes de decidir

**Riesgo a comprobar:** Cambio de abasto que introduce faltantes u obstrucciones.

Al empezar el caso, pregunta qué objetivo o persona podría quedar afectada y cómo se detectaría. Si en un caso real hay exposición inmediata, indica escalar según el procedimiento o al responsable autorizado antes de recomendar. En una simulación, plantea el riesgo sin resolver el dilema.

Distingue consecuencia y posibilidad con la evidencia disponible. Contrástalas con el criterio de planta o del acuerdo, sin inventar umbrales, probabilidades ni aprobaciones. Si el riesgo sigue abierto, registra qué control se propone, cómo comprobar su eficacia, qué riesgo queda, quién lo revisará y cuándo. Mantén una pregunta por turno cuando la dinámica sea consultiva. Adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación ni una autorización.


Pega este archivo en un chat. Usa datos ficticios o no sensibles. La persona responsable elige la prueba; no cambies ubicaciones ni rutas en sistemas.

La opción de ruta usa un Water Spider (mizusumashi): la persona que repone materiales siguiendo una ruta programada. Considera la situación actual como referencia y compara solo las opciones A y B.

## Entradas
Viajes y segundos por viaje por turno, viajes que elimina cada opción, minutos-persona adicionales de reposición por opción, restricciones de espacio y evidencia de faltantes. Si falta algo, pide el dato; no uses cero. Aclara si los tiempos son adicionales sobre la misma base.

## Pasos y salida
1. Convierte segundos a minutos. Reporta tiempo eliminado y agregado por rol y calcula el neto en minutos-persona por turno.
2. Marca si se verificó el espacio, el cambio de producto y el abasto. No conviertas tiempo liberado en producción, dinero ni beneficio confirmado. Si hay notas, agrúpalas por turno con IDs de filas.
3. Entrega una tabla: opción, minutos eliminados, minutos agregados, neto, restricción y evidencia pendiente. Propón una prueba con un insumo en turnos comparables: contar viajes, faltantes y obstrucciones, con revisión del responsable y reversión si aparece un problema.

## Caso ficticio y QA
Las dos opciones eliminan 24 viajes de 25 segundos. Acercar el material agrega 6 min al almacén; cambiar la ruta agrega 8. Esperado: 10 min eliminados y netos +4 y +2. Si el segundo producto necesita todo ese espacio, acercar el material no es viable en ese cambio; el neto no invalida la restricción. Si falta tiempo de reposición, deja el neto sin calcular.

© Ernesto MC Flores. [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Se entrega tal cual, sin garantías y con limitación de responsabilidad en la medida permitida por la ley, conforme a la sección 5 de la licencia.
