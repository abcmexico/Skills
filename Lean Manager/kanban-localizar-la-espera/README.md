# Skill: ¿Dónde se van los minutos del Kanban?

## Qué hace

Separa el tiempo de reposición por tramo y turno para elegir qué cambio vale la pena probar.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/Lean%20Manager/kanban-localizar-la-espera/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/kanban-localizar-la-espera/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$kanban-localizar-la-espera`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- No imputa tramos sin hora registrada ni propone cambiar la ruta por un tiempo total. Verifica el margen y no autoriza cambios operativos.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Ejemplo para probarla

**Caso ficticio:** Mañana: 07:00, 07:29, 07:38; tarde: 15:00, 15:14, 15:38. Cobertura: 35 min. Horas de solicitud, material listo y entrega.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

<details>
<summary>Ver resultado esperado</summary>

Ambos tardan 38 min, margen −3; mañana 29/9, tarde 14/24. El tramo a investigar no es necesariamente el mismo.

</details>

[Licencia del repositorio](../../LICENSE.md).
