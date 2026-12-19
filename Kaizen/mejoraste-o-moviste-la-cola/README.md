# Kaizen: comparar dos tamaños de envío

## Qué hace

Compara dos políticas de envío entre estaciones y comprueba si la espera se redujo o solo cambió de lugar.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/Kaizen/mejoraste-o-moviste-la-cola/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/kaizen-espera-entre-estaciones/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$kaizen-espera-entre-estaciones`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- No asigna espera cero a lotes pendientes, no suma viajes por lote si comparten vehículo y respeta el tope pactado.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Cómo aplica ISO 31000

Antes de elegir o recomendar, identifica qué podría quedar expuesto. Si hay un riesgo real urgente, la skill indica el escalamiento al responsable autorizado antes de continuar. Después contrasta consecuencia y posibilidad con el criterio aplicable. Si falta evidencia, deja el riesgo abierto y señala qué revisar, con quién y cuándo. Es una adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación.

## Ejemplo para probarla

**Caso ficticio:** Usa los seis lotes del caso integrado. Contrasta un envío agrupado con tres separados en una hora en que el máximo es dos viajes.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

### Lo que debería preguntar

- **Skill:** «¿En qué punto se acumularon los lotes después del cambio?»
- **Ejemplo de respuesta:** «La primera estación se despejó; me falta revisar la cola de la siguiente.»

**Cómo saber si funcionó:** Comprueba la espera total antes de llamar mejora al cambio.

El ejemplo muestra cómo responder, no resuelve el caso. Si la evidencia no alcanza, la skill debe decir qué falta en vez de concluir que el riesgo está controlado.

<details>
<summary>Ver resultado esperado</summary>

Reportar tiempo de listo a liberado, viajes por ID y pendientes; la política de tres viajes rebasa el límite aunque reduzca la espera del lote.

</details>

[Licencia del repositorio](../../LICENSE.md).
