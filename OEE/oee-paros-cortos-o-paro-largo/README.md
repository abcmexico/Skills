# OEE: ¿paros cortos o paro largo?

## Qué hace

Prioriza una sola intervención comparando pérdida observada y recurrencia comprobada.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/OEE/oee-paros-cortos-o-paro-largo/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/oee-paros-cortos-o-paro-largo/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$oee-paros-cortos-o-paro-largo`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- Distingue disponibilidad de OEE y evita contar paros superpuestos. El paro más largo no es siempre el más prioritario.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Cómo aplica ISO 31000

Antes de elegir o recomendar, identifica qué podría quedar expuesto. Si hay un riesgo real urgente, la skill indica el escalamiento al responsable autorizado antes de continuar. Después contrasta consecuencia y posibilidad con el criterio aplicable. Si falta evidencia, deja el riesgo abierto y señala qué revisar, con quién y cuándo. Es una adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación.

## Ejemplo para probarla

**Caso ficticio:** Turno de 480 min: 12 paros distintos de 3 min y uno de 45 min. Los cortos recurren; la causa del largo se confirmó corregida.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

### Lo que debería preguntar

- **Skill:** «¿Qué dato te dice que un paro podría volver, aunque sea poco frecuente?»
- **Ejemplo de respuesta:** «Me falta comparar recurrencia y ver si se comprobó la corrección.»

**Cómo saber si funcionó:** No prioriza solo por la suma de minutos.

El ejemplo muestra cómo responder, no resuelve el caso. Si la evidencia no alcanza, la skill debe decir qué falta en vez de concluir que el riesgo está controlado.

<details>
<summary>Ver resultado esperado</summary>

36 contra 45 min, 81 min únicos, disponibilidad 83.125% si son las únicas pérdidas de disponibilidad. Investigar recurrencia, no solo magnitud.

</details>

[Licencia del repositorio](../../LICENSE.md).
