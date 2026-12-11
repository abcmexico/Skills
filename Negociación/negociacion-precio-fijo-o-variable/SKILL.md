---
name: negociacion-precio-fijo-o-variable
description: Compara un precio fijo con un ajuste indexado y documenta la cláusula que protege el presupuesto.
---

# Negociación: $104 fijos o $100 variables

## Entradas
Precio fijo y base variable, volumen por periodo, moneda, índice verificable, fecha base y fecha de corte, regla de ajuste, topes de subida y bajada si existen, límite de presupuesto y condiciones comparables de calidad, entrega y pago.

## Pasos
1. Confirma que el alcance y el volumen sean iguales. Con precio variable, aplica el índice solo al componente que el contrato especifique.
2. Calcula costo fijo, costo variable y diferencia variable menos fijo para escenarios de baja, estabilidad y subida. Si hay lotes con cortes distintos, calcula cada uno.
3. Determina el ajuste de equilibrio y contrasta el peor escenario considerado con el presupuesto. La IA puede extraer diferencias de cláusulas autorizadas; pide cita de la cláusula y verifica a mano.
4. Recomienda fijo, variable o contrapropuesta. Escribe la condición que llevarías a negociación y quién asume el riesgo residual. No apruebes ni firmes ningún acuerdo.

## Salida reutilizable
| Escenario | Ajuste | Total fijo | Total variable | Variable − fijo | ¿Cabe en presupuesto? |
|---|---:|---:|---:|---:|---|

Añade punto de equilibrio y cláusula pendiente: fuente del índice, periodicidad, simetría, tope y fecha de corte.

## QA y faltantes
No supongas que las bajas se trasladan o que hay tope. Si la cláusula no define índice, moneda, calendario o base de aplicación, marca «condición no verificable» y deja sin aprobar. No introduzcas datos confidenciales en herramientas no autorizadas.

## Caso ficticio y prueba
10,000 piezas, MXN $104 fijos o $100 base con ajuste completo al único lote. Cambios supuestos −6%, 0%, +4%, +6%. El fijo total es **$1,040,000**; el variable da **$940,000, $1,000,000, $1,040,000, $1,060,000**. Punto de equilibrio **+4%**. Con techo de $1,040,000 y sin protección ante +6%, el fijo cabe; un variable con subida máxima de 4%, baja aplicable y sin cargos adicionales también cabe. Verifica que un dato faltante no aparezca como «ajuste 0%».

© Ernesto MC Flores. [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Se entrega tal cual, sin garantías y con responsabilidad limitada en la medida permitida por la ley, conforme a la sección 5 de la licencia.
