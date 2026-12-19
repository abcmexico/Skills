# Elegir qué verificar antes de una auditoría

## Qué hace

Ayuda a elegir entre verificar la recuperación de registros y observar el relevo de turno antes de una auditoría, con evidencia y un criterio explícito.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/Lean%20Manager/elegir-verificacion-preauditoria/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/elegir-verificacion-preauditoria/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$elegir-verificacion-preauditoria`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- No rehace registros retrospectivos ni certifica el sistema. Solo prueba el relevo si ocurre en la ventana y se tiene acceso.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Ejemplo para probarla

**Caso ficticio:** Ayer otra persona recuperó tres registros; en el último relevo se perdió un pendiente crítico y hoy hay un relevo dentro de la hora.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

<details>
<summary>Ver resultado esperado</summary>

Priorizar observar el relevo y documentar el incidente previo. En el caso inverso, priorizar recuperar registros sin el guardián habitual.

</details>

[Licencia del repositorio](../../LICENSE.md).
