# Skill OEE · ¿Peor OEE o menor salida?

## Qué hace

Guía una decisión de mejora entre dos estaciones usando OEE, piezas liberadas y bitácora de pérdidas.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/OEE/peor-oee-o-menor-salida/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/oee-peor-oee-o-menor-salida/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$oee-peor-oee-o-menor-salida`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- El OEE más bajo no identifica por sí solo el cuello de botella. No confunde piezas potenciales con salida liberada real.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Ejemplo para probarla

**Caso ficticio:** En el caso integrado, prueba B1: recuperar 36 min de paro propio en B; luego B2: recuperar 24 min de falta de alimentación mediante A. Ritmo de B: 1.2 min/pieza.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

<details>
<summary>Ver resultado esperado</summary>

B1: 30 buenas adicionales potenciales, 390 finales; B2: 20 adicionales, 380 finales. Las alternativas no se suman.

</details>

[Licencia del repositorio](../../LICENSE.md).
