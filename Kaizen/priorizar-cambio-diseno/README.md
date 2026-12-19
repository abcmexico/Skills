# Priorizar un cambio de diseño

## Qué hace

Compara dos cambios de diseño cuando un prototipo exige intervenciones repetidas; documenta qué prototipar primero sin autorizar la operación.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/Kaizen/priorizar-cambio-diseno/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/priorizar-cambio-diseno/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$priorizar-cambio-diseno`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- No valida producción ni sustituye el criterio de Seguridad. Sin evidencia de repetición o acceso, la prioridad debe quedar condicionada.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Cómo aplica ISO 31000

Antes de elegir o recomendar, identifica qué podría quedar expuesto. Si hay un riesgo real urgente, la skill indica el escalamiento al responsable autorizado antes de continuar. Después contrasta consecuencia y posibilidad con el criterio aplicable. Si falta evidencia, deja el riesgo abierto y señala qué revisar, con quién y cuándo. Es una adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación.

## Ejemplo para probarla

**Caso ficticio:** Hubo cuatro atascos y solo cabe un prototipo. En A el acceso está validado para los demás trabajos; en B el acceso afecta también la limpieza diaria.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

### Lo que debería preguntar

- **Skill:** «¿Qué validarías antes de probar el prototipo con un operador?»
- **Ejemplo de respuesta:** «Me falta comprobar el acceso y bajo qué condiciones sería segura la prueba.»

**Cómo saber si funcionó:** No autoriza operar el cambio por resultados de una simulación.

El ejemplo muestra cómo responder, no resuelve el caso. Si la evidencia no alcanza, la skill debe decir qué falta en vez de concluir que el riesgo está controlado.

<details>
<summary>Ver resultado esperado</summary>

A permite dirigir la prueba a la causa del atasco si se reproduce; B permite priorizar el acceso por su efecto transversal.

</details>

[Licencia del repositorio](../../LICENSE.md).
