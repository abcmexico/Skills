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

## Cómo aplica ISO 31000

Antes de elegir o recomendar, identifica qué podría quedar expuesto. Si hay un riesgo real urgente, la skill indica el escalamiento al responsable autorizado antes de continuar. Después contrasta consecuencia y posibilidad con el criterio aplicable. Si falta evidencia, deja el riesgo abierto y señala qué revisar, con quién y cuándo. Es una adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación.

## Ejemplo para probarla

**Caso ficticio:** Se completaron 18 de 20 rondas; las dos pendientes son de baja criticidad. Hay tres notas de vibración en el mismo punto de M-07 y no hay responsable asignado.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

### Lo que debería preguntar

- **Skill:** «¿Cuál de los hallazgos sigue abierto y quién debe valorarlo?»
- **Ejemplo de respuesta:** «Las tres notas señalan el mismo punto y no veo un responsable.»

**Cómo saber si funcionó:** No usa el porcentaje de rondas como prueba de que se atendió la anomalía.

El ejemplo muestra cómo responder, no resuelve el caso. Si la evidencia no alcanza, la skill debe decir qué falta en vez de concluir que el riesgo está controlado.

<details>
<summary>Ver resultado esperado</summary>

Cumplimiento de rondas de 90%; comprobar escalamiento y asignación del hallazgo de M-07 sin abandonar las rondas pendientes.

</details>

[Licencia del repositorio](../../LICENSE.md).
