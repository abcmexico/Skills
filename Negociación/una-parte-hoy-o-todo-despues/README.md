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

## Ejemplo para probarla

**Caso ficticio:** Actúa como comprador del escenario A. Pide 100 piezas antes del mediodía; el proveedor tiene 30 listas y el saldo del viernes aún no está confirmado. Después repite con el escenario B.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

<details>
<summary>Ver resultado esperado</summary>

En A, 30 pueden servir si se confirman saldo y flete; en B no cubren el mínimo de 40. No marcar el acuerdo como cerrado.

</details>

[Licencia del repositorio](../../LICENSE.md).
