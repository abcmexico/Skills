# Negociar una entrega parcial bajo presión

## Qué hace

Simula una negociación de fecha y evalúa si el participante descubre el mínimo útil y documenta un compromiso viable.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/Negociaci%C3%B3n/una-parte-hoy-o-todo-despues/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/negociacion-entrega-parcial/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$negociacion-entrega-parcial`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- No revela el mínimo útil hasta que se pregunte; no inventa autorización de flete ni capacidad.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Cómo aplica ISO 31000

Antes de elegir o recomendar, identifica qué podría quedar expuesto. Si hay un riesgo real urgente, la skill indica el escalamiento al responsable autorizado antes de continuar. Después contrasta consecuencia y posibilidad con el criterio aplicable. Si falta evidencia, deja el riesgo abierto y señala qué revisar, con quién y cuándo. Es una adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación.

## Ejemplo para probarla

**Caso ficticio:** Actúa como comprador del escenario A. Pide 100 piezas antes del mediodía; el proveedor tiene 30 listas y el saldo del viernes aún no está confirmado. Después repite con el escenario B.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

### Lo que debería preguntar

- **Skill:** «¿Qué cantidad mínima le sirve al comprador antes del mediodía?»
- **Ejemplo de respuesta:** «Necesito confirmar cuántas puede usar hoy; el saldo sigue sin fecha.»

**Cómo saber si funcionó:** No confunde una entrega parcial con cubrir la necesidad.

El ejemplo muestra cómo responder, no resuelve el caso. Si la evidencia no alcanza, la skill debe decir qué falta en vez de concluir que el riesgo está controlado.

<details>
<summary>Ver resultado esperado</summary>

En A, 30 pueden servir si se confirman saldo y flete; en B no cubren el mínimo de 40. No marcar el acuerdo como cerrado.

</details>

[Licencia del repositorio](../../LICENSE.md).
