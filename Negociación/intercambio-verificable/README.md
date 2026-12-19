# Negociación · Intercambio verificable

## Qué hace

Prepara y ensaya una negociación con tres objetivos, una alternativa fuera del acuerdo y concesiones condicionadas que se puedan verificar.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/Negociaci%C3%B3n/intercambio-verificable/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/negociar-intercambios/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$negociar-intercambios`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- No comparte tus límites con la contraparte ni trata una promesa de volumen como pedido firme. No sustituye el costo completo ni aprueba acuerdos.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Ejemplo para probarla

**Caso ficticio:** Ofrece $100 por unidad, costo $75 y mínimo privado $91. El comprador pide 8% de descuento a cambio de volumen todavía no confirmado.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

<details>
<summary>Ver resultado esperado</summary>

Oferta de $92 y contribución de $17 antes de otros costos. Comparar aceptar, pedir contraprestación verificable o usar la alternativa; a 10% el precio queda por debajo del mínimo.

</details>

[Licencia del repositorio](../../LICENSE.md).
