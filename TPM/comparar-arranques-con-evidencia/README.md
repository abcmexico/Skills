# TPM · Comparar arranques con evidencia

## Qué hace

Compara dos preparaciones de arranque usando bitácoras, tiempos hasta primera pieza conforme y capacidad hipotética, sin cambiar controles ni horarios.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/TPM/comparar-arranques-con-evidencia/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/comparar-arranques-tpm/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$comparar-arranques-tpm`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- No atribuye la diferencia a la preparación si cambian material, turno o condiciones; no autoriza anticipar la entrada del personal.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Cómo aplica ISO 31000

Antes de elegir o recomendar, identifica qué podría quedar expuesto. Si hay un riesgo real urgente, la skill indica el escalamiento al responsable autorizado antes de continuar. Después contrasta consecuencia y posibilidad con el criterio aplicable. Si falta evidencia, deja el riesgo abierto y señala qué revisar, con quién y cuándo. Es una adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación.

## Ejemplo para probarla

**Caso ficticio:** Arranque base 07:00. Juntos: primera pieza liberada 07:21 y 07:19. Con dos personas anticipadas 15 min: 07:05 dos veces. Agrega una corrida a 07:35 sin material disponible.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

### Lo que debería preguntar

- **Skill:** «¿Las dos formas de arrancar conservaron la misma verificación de primera pieza?»
- **Ejemplo de respuesta:** «Todavía no confirmo si el turno anticipado usó el mismo criterio de liberación.»

**Cómo saber si funcionó:** No compara como equivalentes corridas con controles distintos.

El ejemplo muestra cómo responder, no resuelve el caso. Si la evidencia no alcanza, la skill debe decir qué falta en vez de concluir que el riesgo está controlado.

<details>
<summary>Ver resultado esperado</summary>

Medianas de 20 y 5 min y diferencia de 15; excluir la corrida sin material de la comparación. Separar los 30 minutos-persona de costo por arranque.

</details>

[Licencia del repositorio](../../LICENSE.md).
