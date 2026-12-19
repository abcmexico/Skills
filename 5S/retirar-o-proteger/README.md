# Skill 5S · ¿Retiras el útil o lo proteges?

## Qué hace

Distingue entre baja frecuencia de uso y criticidad al decidir el destino de un útil durante una revisión 5S.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/5S/retirar-o-proteger/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/5s-retirar-o-proteger/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$5s-retirar-o-proteger`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- La frecuencia de uso no basta para retirar un útil crítico. No autoriza moverlo, desecharlo ni obstruir el paso.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Cómo aplica ISO 31000

Antes de elegir o recomendar, identifica qué podría quedar expuesto. Si hay un riesgo real urgente, la skill indica el escalamiento al responsable autorizado antes de continuar. Después contrasta consecuencia y posibilidad con el criterio aplicable. Si falta evidencia, deja el riesgo abierto y señala qué revisar, con quién y cuándo. Es una adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación.

## Ejemplo para probarla

**Caso ficticio:** Tolerancia tras una falla: 20 min; recuperación: 3 min en zona protegida cercana, 12 min en almacén de día y 45 de noche.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

### Lo que debería preguntar

- **Skill:** «¿Qué perdería el turno de noche si el útil se manda al almacén?»
- **Ejemplo de respuesta:** «Si falla la línea, no he confirmado quién puede recuperar el útil a tiempo.»

**Cómo saber si funcionó:** Compara disponibilidad contra la tolerancia de recuperación.

El ejemplo muestra cómo responder, no resuelve el caso. Si la evidencia no alcanza, la skill debe decir qué falta en vez de concluir que el riesgo está controlado.

<details>
<summary>Ver resultado esperado</summary>

El almacén no cumple en la noche con los datos actuales. Si se verifican 15 min nocturnos, volver a evaluar sin dar por autorizado el traslado.

</details>

[Licencia del repositorio](../../LICENSE.md).
