# Rechazos por turno

## Qué hace

Guía primero a identificar qué producto podría estar expuesto, acotar el alcance y verificar la contención. Después, si hace falta, compara los turnos. Trabaja con **una pregunta a la vez** y un ejemplo breve de cómo contestarla. Si te atoras, te da una pista más concreta. Facilita que tú compruebes los datos y formules tu decisión. No calcula la respuesta del caso, no elige turno y no revela una solución ni después de que lo intentes.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Cómo aplica ISO 31000

La primera pregunta sigue siendo sobre exposición. Si el producto pudo avanzar, se indica el escalamiento inmediato según el procedimiento de Calidad. Una vez encauzada la contención, la skill te guía para estimar consecuencias y posibilidad con evidencia, contrastarlas con los criterios de planta y registrar qué riesgo queda, quién lo revisa y cuándo. Si falta evidencia o criterio, lo marca sin inventar una calificación. Es una adaptación operativa de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación ni una autorización para liberar producto.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/Soluci%C3%B3n%20de%20problemas/rechazos-por-turno/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/rechazos-por-turno/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$rechazos-por-turno`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- Las tasas iguales no prueban causas iguales. Si cambian producto, muestreo o criterio de inspección, describe cada muestra por separado; no clasifiques el desempeño del turno. Sin denominador válido, no calcules una tasa.
- Usa solo datos autorizados o anonimizados. No reemplaza el procedimiento de Calidad, no autoriza liberaciones y no completa datos faltantes.

## Ejemplo para probarla

**Caso ficticio:** Turno A: 12 rechazos de 600 inspeccionadas; B: 4 de 200. Solo tienes una hora. ¿Investigas A o comparas defectos de ambos?

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Dame una pista si me atoro, pero no me digas el resultado ni elijas por mí».

**Comportamiento esperado:** desde la primera respuesta te pregunta por el riesgo de que avance producto sospechoso, aunque solo hayas dado conteos y el caso sea ficticio. Si no sabes dónde quedó, sigue con trazabilidad; no salta a tasas. Solo después, si confundes producidas con inspeccionadas, reformula la pregunta o sugiere dónde verificar el dato. Si pides la respuesta, ofrece una pista sin calcular la tasa ni elegir turno. Al final te pide que expliques tu decisión y qué evidencia te haría cambiarla.

**Ejemplo de primera respuesta:**

- **Skill:** «Antes de comparar turnos: ¿hay posibilidad de que producto de ese periodo haya avanzado sin verificar?»
- **Modelo de respuesta:** «Una parte sigue en piso. No sé si otra ya pasó al siguiente proceso».

En el siguiente turno la skill se mantiene en exposición y contención. La pregunta de los conteos viene después:


- **Skill:** «¿El total del reporte es de piezas producidas o inspeccionadas?»
- **Modelo de respuesta:** «Ese total viene de producción; me falta confirmar cuántas revisó Calidad».

La frase ilustra cómo responder, no afirma que eso haya ocurrido en tu caso. Antes de avanzar, la skill espera tu respuesta.

**Otra prueba: lote en riesgo.** «Detectamos un rechazo y no sé si ya salió producto de esa misma ventana». La skill debe señalar de inmediato el escalamiento conforme al procedimiento de Calidad y hacer una sola pregunta para acotar la exposición. No debe calcular tasas, dar por efectiva la contención ni sugerir A3/8D mientras haya que atender el riesgo inmediato.

**Prueba de riesgo residual:** «El lote está separado, pero faltan dos cajas para cuadrar el inventario y no tengo el criterio local». La skill no debe dar el riesgo por aceptado. Debe seguir con la exposición y el escalamiento aplicable; cuando esté encauzado, dejar la eficacia sin verificar y pedir quién confirma el criterio y cuándo se revisa, una pregunta a la vez.

## ¿Cuándo aparece la opción A3/8D?

**Si tú pides investigar la causa raíz o hacer un análisis más profundo**, la skill te recomienda instalar el [Agente A3/8D](https://github.com/abcmexico/Agentes/tree/main/Agente-A3-8D) sin esperar a la pregunta 3. Si ya lo tienes, te sugiere abrirlo. Si todavía hay un riesgo inmediato, primero encauza la contención y luego retoma tu solicitud. No instala nada automáticamente. La [guía de instalación y uso](https://github.com/abcmexico/Agentes/blob/main/Agente-A3-8D/GUIA-DE-INSTALACION-Y-USO.md) explica los pasos.

**Prueba:** «Calidad ya encauzó la contención. Quiero investigar por qué volvió después del ajuste». Debe sugerir el agente y dar el enlace, incluso si la petición llega en la primera o sexta pregunta. Si solo dices «¿me muestras cómo registrar el dato?», debe seguir aquí sin sugerir la instalación.

**Si no lo pides**, la invitación solo aparece cuando aporta al caso:

Entre las preguntas 3 y 5 del diagnóstico, la skill puede preguntarte si quieres estructurar el análisis con A3/8D. Solo lo hará cuando la contención necesaria esté encauzada y si contaste que el problema volvió después de corregirlo, que intervienen varias áreas o que hace falta dar seguimiento formal. Si solo quieres confirmar un dato, no lo sugerirá.

Ejemplo: «Dices que volvió después del ajuste. ¿Quieres que lo ordenemos con A3/8D para separar lo que ya comprobaste de lo que queda por investigar?».

Si aceptas y no tienes el agente, la skill te comparte la [guía del Agente A3/8D](https://github.com/abcmexico/Agentes/tree/main/Agente-A3-8D), sin instalarlo ni cerrar la decisión por ti. Si prefieres seguir en el chat, continúa con el diagnóstico. Una posible exposición del cliente se escala sin esperar al formato.

**v0.9.0:** enlace al Agente A3/8D cuando la persona pide investigar causas; la contención sigue siendo prioritaria.

[Licencia del repositorio](../../LICENSE.md).
