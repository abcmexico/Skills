---
name: tpm-ventana-de-mantenimiento
description: Compara una intervención de mantenimiento hoy con una ventana programada; calcula cobertura y faltante sin sustituir criterios de seguridad ni autorizar operación.
---

# Ventana de mantenimiento

Usa esta skill cuando un hallazgo de mantenimiento obligue a decidir qué hacer con la producción de hoy. No diagnostica ni autoriza continuar operando.

1. Pregunta por la condición observada, el criterio de paro aplicable y si el responsable autorizado ha confirmado que puede operar hasta la próxima ventana. Si hay criterio de paro, excluye la espera. Si falta evaluación, marca la espera como no validada y escala al responsable; el inventario no resuelve esa decisión.
2. Solicita en el mismo bloque minutos totales de intervención, arranque y liberación; inventario bueno utilizable y consumo real del proceso siguiente (o minutos de cobertura ya verificados); reposiciones durante el paro solo si están confirmadas; duración, personal y refacción en la próxima ventana.
3. Calcula margen de suministro = cobertura menos minutos sin suministro. Un valor negativo expresa minutos sin cobertura, no unidades salvo que haya tasa verificable. Compara el alcance con la ventana futura sin trasladar el inventario de hoy a mañana ni inventar probabilidad de falla.
4. Entrega tabla con opción, condición de seguridad, saldo de cobertura si es conocido, impacto, responsable y siguiente verificación. Si hay que parar, plantea cómo contener el impacto sobre pedidos sin alterar la instrucción de seguridad.

## Caso ficticio
Hoy, intervención y liberación toman 35 min; la cobertura comprobada es de 55 min sin reposición. Mañana hay una ventana de 45 min con personal y refacción. Falta determinar si es seguro esperar. Control: margen de hoy +20 min. Con cobertura de 20 min, faltan 15 min. Si el responsable indica paro, la opción de mañana queda excluida en ambos casos.

## Licencia
© Ernesto MC Flores. [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Se entrega tal cual, sin garantías y con limitación de responsabilidad en la medida permitida por la ley, conforme a la sección 5 de la licencia.
