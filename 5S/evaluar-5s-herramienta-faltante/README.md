# Evaluar 5S cuando falta una herramienta

## Qué hace

Compara instructor y líder de otro turno como evaluadores 5S usando la misma práctica observable y separando asistencia de competencia.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/5S/evaluar-5s-herramienta-faltante/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/evaluar-5s-herramienta-faltante/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$evaluar-5s-herramienta-faltante`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- Asistencia no demuestra competencia. Si el criterio no está acordado o los evaluadores discrepan, recalibra; no promedies para aprobar.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Cómo aplica ISO 31000

Antes de elegir o recomendar, identifica qué podría quedar expuesto. Si hay un riesgo real urgente, la skill indica el escalamiento al responsable autorizado antes de continuar. Después contrasta consecuencia y posibilidad con el criterio aplicable. Si falta evidencia, deja el riesgo abierto y señala qué revisar, con quién y cuándo. Es una adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación.

## Ejemplo para probarla

**Caso ficticio:** En una simulación falta una llave. Una persona reporta y sigue el préstamo; otra repone desde otra estación sin registrar. Evalúan instructor y líder calibrado.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

### Lo que debería preguntar

- **Skill:** «¿Qué tendría que hacer la persona sin ayuda para demostrar competencia?»
- **Ejemplo de respuesta:** «Reportar la falta y completar el préstamo siguiendo el estándar.»

**Cómo saber si funcionó:** No usa asistencia ni una sola observación como autorización.

El ejemplo muestra cómo responder, no resuelve el caso. Si la evidencia no alcanza, la skill debe decir qué falta en vez de concluir que el riesgo está controlado.

<details>
<summary>Ver resultado esperado</summary>

Si el estándar exige registro, la segunda persona no demuestra ese criterio. Escalar discrepancias a evidencia observable.

</details>

[Licencia del repositorio](../../LICENSE.md).
