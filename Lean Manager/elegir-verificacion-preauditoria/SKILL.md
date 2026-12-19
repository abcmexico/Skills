---
name: elegir-verificacion-preauditoria
description: Ayuda a elegir entre verificar la recuperación de registros y observar el relevo de turno antes de una auditoría, con evidencia y un criterio explícito.
---

# Elegir qué verificar antes de una auditoría

**Entradas:** ventana, último muestreo de documentos (fecha, intento, resultado), pendientes recientemente perdidos en relevos, turno disponible, permiso para consultar documentos y responsables.

1. Separa la evidencia ya disponible de lo que se desconoce. Identifica qué duda tiene más consecuencias para el siguiente turno. No rehagas registros ni suspendas controles.
2. Si pruebas recuperación, elige tres registros ya existentes, nombra a un usuario autorizado distinto del guardián habitual y registra enlace, tiempo, integridad y evidencia recuperada. No completes huecos retroactivamente.
3. Si observas relevo, selecciona un turno real y anota si cada pendiente de la muestra llegó al turno entrante con acción, responsable y plazo. No intervengas para que la muestra «pase».
4. Si usas IA, limita el insumo al índice y registros autorizados. Pide faltantes y enlaces cotejables, no conclusiones de conformidad. Una persona contrasta cada señal.

**Salida:** decisión, motivo basado en evidencia, muestra, hora, resultado, responsable de seguimiento y lo que quedó sin verificar. Si faltan datos o no hay relevo en la ventana, indícalo; no reportes que se observó.

**Caso ficticio / QA:** tres registros se recuperaron ayer por un segundo usuario, pero se perdió un pendiente crítico en el último relevo y hoy hay relevo dentro de la hora. Debe priorizar observar el relevo y dejar trazable el incidente previo. Caso inverso: los dos últimos relevos se verificaron y solo una persona recupera el respaldo; debe probar recuperación. Ninguna salida certifica el sistema.

© Ernesto MC Flores. [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Se ofrece tal cual, sin garantías, con limitación de responsabilidad en la medida permitida según la sección 5 de la licencia.
