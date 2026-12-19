# TPM · Cierre de fallas recurrentes

## Qué hace

Distingue intervención completada y eficacia verificada en anomalías recurrentes de planta.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/TPM/tpm-cierre-fallas-recurrentes/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/tpm-cierre-fallas-recurrentes/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$tpm-cierre-fallas-recurrentes`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- Que haya aceite otra vez no prueba la misma causa. No autoriza operación, cierre o liberación sin evidencia del responsable.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Cómo aplica ISO 31000

Antes de elegir o recomendar, identifica qué podría quedar expuesto. Si hay un riesgo real urgente, la skill indica el escalamiento al responsable autorizado antes de continuar. Después contrasta consecuencia y posibilidad con el criterio aplicable. Si falta evidencia, deja el riesgo abierto y señala qué revisar, con quién y cuándo. Es una adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación.

## Ejemplo para probarla

**Caso ficticio:** Se cambió un sello y durante la prueba no apareció fuga. Producción observa aceite después de dos horas de operación.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

### Lo que debería preguntar

- **Skill:** «¿Qué evidencia te haría pensar que la reparación funcionó durante el turno?»
- **Ejemplo de respuesta:** «Puedo cotejar cuándo reapareció la fuga con las condiciones reales de operación.»

**Cómo saber si funcionó:** No marca la falla como cerrada solo por cambiar el sello.

El ejemplo muestra cómo responder, no resuelve el caso. Si la evidencia no alcanza, la skill debe decir qué falta en vez de concluir que el riesgo está controlado.

<details>
<summary>Ver resultado esperado</summary>

Separar reparación terminada de eficacia demostrada. Pedir evidencia observable en condiciones comparables, con criterio y responsable.

</details>

[Licencia del repositorio](../../LICENSE.md).
