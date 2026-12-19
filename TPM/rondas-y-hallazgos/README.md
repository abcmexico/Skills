# Práctica TPM · De la ronda a la verificación

## Qué hace

Separa cumplimiento de rondas y seguimiento de hallazgos sin confundir reportes con fallas.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/TPM/rondas-y-hallazgos/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/tpm-rondas-y-hallazgos/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$tpm-rondas-y-hallazgos`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- Tres avisos no equivalen a tres fallas. No diagnostica con la bitácora ni aplaza un escalamiento obligatorio.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Ejemplo para probarla

**Caso ficticio:** Se completaron 18 de 20 rondas; las dos pendientes son de baja criticidad. Hay tres notas de vibración en el mismo punto de M-07 y no hay responsable asignado.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

<details>
<summary>Ver resultado esperado</summary>

Cumplimiento de rondas de 90%; comprobar escalamiento y asignación del hallazgo de M-07 sin abandonar las rondas pendientes.

</details>

[Licencia del repositorio](../../LICENSE.md).
