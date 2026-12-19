# Dueño del seguimiento 5S

## Qué hace

Asigna el seguimiento de una obstrucción repetida sin confundir la contención con eliminar la causa.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/5S/dueno-del-seguimiento-5s/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/dueno-del-seguimiento-5s/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$dueno-del-seguimiento-5s`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- Contener una obstrucción no elimina la causa. No autoriza reabrir pasos ni convierte avisos sin ubicación en recurrencia.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Cómo aplica ISO 31000

Antes de elegir o recomendar, identifica qué podría quedar expuesto. Si hay un riesgo real urgente, la skill indica el escalamiento al responsable autorizado antes de continuar. Después contrasta consecuencia y posibilidad con el criterio aplicable. Si falta evidencia, deja el riesgo abierto y señala qué revisar, con quién y cuándo. Es una adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación.

## Ejemplo para probarla

**Caso ficticio:** Dos avisos de turnos distintos identifican el mismo paso en zona de Logística; un tercer aviso no indica ubicación.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

### Lo que debería preguntar

- **Skill:** «¿Quién puede proteger el paso mientras se atiende la obstrucción?»
- **Ejemplo de respuesta:** «Debo confirmar quién aplica la medida temporal en ese turno.»

**Cómo saber si funcionó:** Separa contención inmediata de eliminar la recurrencia.

El ejemplo muestra cómo responder, no resuelve el caso. Si la evidencia no alcanza, la skill debe decir qué falta en vez de concluir que el riesgo está controlado.

<details>
<summary>Ver resultado esperado</summary>

Logística lidera seguimiento en su zona y Seguridad acuerda criterios de verificación. El tercer aviso queda sin confirmar.

</details>

[Licencia del repositorio](../../LICENSE.md).
