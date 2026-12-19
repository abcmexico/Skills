# Secuencia y embarque

## Qué hace

Compara terminar un lote o cambiar de producto para proteger un embarque; calcula hora de disponibilidad, margen y consecuencias antes de comprometer una entrega.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/Planeaci%C3%B3n%20de%20la%20Producci%C3%B3n/secuencia-y-embarque/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/secuencia-y-embarque/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$secuencia-y-embarque`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- Calcula disponibilidad, no promete embarques. Verifica que pausar A esté permitido y que los tiempos incluyan liberación y traslado.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Cómo aplica ISO 31000

Antes de elegir o recomendar, identifica qué podría quedar expuesto. Si hay un riesgo real urgente, la skill indica el escalamiento al responsable autorizado antes de continuar. Después contrasta consecuencia y posibilidad con el criterio aplicable. Si falta evidencia, deja el riesgo abierto y señala qué revisar, con quién y cuándo. Es una adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación.

## Ejemplo para probarla

**Caso ficticio:** Son las 13:00 y el corte de B es a las 15:00. A requiere 70 min para concluir; B necesita 25 min de cambio, 60 de fabricación y 15 de liberación y traslado.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

### Lo que debería preguntar

- **Skill:** «¿Qué falta incluir para confirmar que B llega a la hora de corte?»
- **Ejemplo de respuesta:** «Todavía me falta validar liberación y traslado, no solo fin de fabricación.»

**Cómo saber si funcionó:** No promete el embarque usando una hora incompleta.

El ejemplo muestra cómo responder, no resuelve el caso. Si la evidencia no alcanza, la skill debe decir qué falta en vez de concluir que el riesgo está controlado.

<details>
<summary>Ver resultado esperado</summary>

Cambiar ahora da B a las 14:40, margen +20 min; terminar A da 15:50, margen −50 min.

</details>

[Licencia del repositorio](../../LICENSE.md).
