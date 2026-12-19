# Seguimiento de etiquetas 5S

## Qué hace

Convierte etiquetas rojas 5S en decisiones y movimientos verificables sin presumir que un objeto sin registro no se usa.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/5S/etiquetas-5s-decision-ejecucion-verificacion/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/etiquetas-5s-decision-ejecucion-verificacion/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$etiquetas-5s-decision-ejecucion-verificacion`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- Una decisión aprobada no equivale a movimiento o verificación. No mover sin aprobación ni deducir que un objeto es inútil.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Cómo aplica ISO 31000

Antes de elegir o recomendar, identifica qué podría quedar expuesto. Si hay un riesgo real urgente, la skill indica el escalamiento al responsable autorizado antes de continuar. Después contrasta consecuencia y posibilidad con el criterio aplicable. Si falta evidencia, deja el riesgo abierto y señala qué revisar, con quién y cuándo. Es una adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación.

## Ejemplo para probarla

**Caso ficticio:** Al cierre del 15 dic: R01 decisión vencida sin aprobar; R02 ejecución vencida; R03 ejecutada sin verificar; R04 vence hoy.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

### Lo que debería preguntar

- **Skill:** «¿Qué podrías afectar si mueves el objeto antes de validar su uso?»
- **Ejemplo de respuesta:** «Todavía no sé si el mantenimiento nocturno lo necesita.»

**Cómo saber si funcionó:** Distingue etiqueta, autorización, movimiento y verificación.

El ejemplo muestra cómo responder, no resuelve el caso. Si la evidencia no alcanza, la skill debe decir qué falta en vez de concluir que el riesgo está controlado.

<details>
<summary>Ver resultado esperado</summary>

Separar decisión, ejecución y verificación. El indicador de verificados es 0/4; R04 solo pasa a vencida al día siguiente si sigue abierta.

</details>

[Licencia del repositorio](../../LICENSE.md).
