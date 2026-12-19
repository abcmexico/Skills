# IA aplicada: ¿Cobrar antes o recuperar saldos?

## Qué hace

Evalúa un piloto de cobranza sin confundir depósitos, liquidez adelantada y recuperación atribuible.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/IA%20Aplicada/cobrar-antes-o-recuperar/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/cobrar-antes-o-recuperar/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$cobrar-antes-o-recuperar`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- Un depósito no prueba recuperación causada por IA. Sin comparador, no atribuye impacto ni recomienda escalar por el monto cobrado.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Cómo aplica ISO 31000

Antes de elegir o recomendar, identifica qué podría quedar expuesto. Si hay un riesgo real urgente, la skill indica el escalamiento al responsable autorizado antes de continuar. Después contrasta consecuencia y posibilidad con el criterio aplicable. Si falta evidencia, deja el riesgo abierto y señala qué revisar, con quién y cuándo. Es una adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación.

## Ejemplo para probarla

**Caso ficticio:** Entraron $300,000 MXN: $240,000 de cuentas que normalmente pagan y cuyo efectivo se adelantó, y $60,000 de cuentas identificadas previamente como de riesgo. No hay comparador.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

### Lo que debería preguntar

- **Skill:** «¿Qué respaldo tienes de que el cobro no habría ocurrido sin el piloto?»
- **Ejemplo de respuesta:** «Tengo los depósitos, pero no un comparador para atribuir la recuperación.»

**Cómo saber si funcionó:** No presenta depósitos como beneficio causal.

El ejemplo muestra cómo responder, no resuelve el caso. Si la evidencia no alcanza, la skill debe decir qué falta en vez de concluir que el riesgo está controlado.

<details>
<summary>Ver resultado esperado</summary>

Conciliar $300,000 y separar ambas categorías. Recuperación atribuible: no estimable.

</details>

[Licencia del repositorio](../../LICENSE.md).
