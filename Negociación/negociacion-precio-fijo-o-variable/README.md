# Negociación: $104 fijos o $100 variables

## Qué hace

Compara un precio fijo con un ajuste indexado y documenta la cláusula que protege el presupuesto.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/Negociaci%C3%B3n/negociacion-precio-fijo-o-variable/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/negociacion-precio-fijo-o-variable/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$negociacion-precio-fijo-o-variable`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- No pronostica el índice ni aprueba una cláusula. Usa la misma moneda y alcance y valida cómo se aplica el ajuste.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Ejemplo para probarla

**Caso ficticio:** Para 10,000 piezas, compara $104 fijos frente a $100 ajustables. Prueba cambios de −6%, 0%, +4% y +6%.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

<details>
<summary>Ver resultado esperado</summary>

Punto de equilibrio +4%. Con +6%, el variable cuesta $1,060,000 frente a $1,040,000 del fijo.

</details>

[Licencia del repositorio](../../LICENSE.md).
