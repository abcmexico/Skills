# TPM · ¿Quién revisa?

## Qué hace

Decide si una revisión visual básica corresponde al operador o a Mantenimiento y deja evidencia para comprobar esa asignación.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/TPM/quien-revisa/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/quien-revisa/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$quien-revisa`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- No autoriza abrir guardas, intervenir ni transferir diagnóstico. Se requiere una referencia visual aprobada e interpretación consistente.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Cómo aplica ISO 31000

Antes de elegir o recomendar, identifica qué podría quedar expuesto. Si hay un riesgo real urgente, la skill indica el escalamiento al responsable autorizado antes de continuar. Después contrasta consecuencia y posibilidad con el criterio aplicable. Si falta evidencia, deja el riesgo abierto y señala qué revisar, con quién y cuándo. Es una adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación.

## Ejemplo para probarla

**Caso ficticio:** Operador disponible a las 07:00; Mantenimiento a las 07:45. La tarjeta aprobada permite ver desde fuera un nivel por debajo de la marca.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

### Lo que debería preguntar

- **Skill:** «¿Qué señal puede reportar el operador sin intervenir el equipo?»
- **Ejemplo de respuesta:** «Puede ver el nivel desde fuera, pero no le toca diagnosticar la causa.»

**Cómo saber si funcionó:** Distingue observar, escalar e intervenir.

El ejemplo muestra cómo responder, no resuelve el caso. Si la evidencia no alcanza, la skill debe decir qué falta en vez de concluir que el riesgo está controlado.

<details>
<summary>Ver resultado esperado</summary>

Detección potencial 45 min antes, no reparación 45 min antes. El operador observa, registra y avisa; Mantenimiento diagnostica.

</details>

[Licencia del repositorio](../../LICENSE.md).
