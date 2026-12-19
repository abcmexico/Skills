# Práctica Lean Manager · Dos órdenes, una máquina

## Qué hace

Compara mantener el plan con adelantar una orden sin esconder el costo para otra.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/Planeaci%C3%B3n%20de%20la%20Producci%C3%B3n/cambias-la-secuencia/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/lean-cambias-la-secuencia/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$lean-cambias-la-secuencia`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- No altera el plan real ni supone que dos atrasos tengan el mismo efecto. Requiere cortes y tiempos comparables.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Cómo aplica ISO 31000

Antes de elegir o recomendar, identifica qué podría quedar expuesto. Si hay un riesgo real urgente, la skill indica el escalamiento al responsable autorizado antes de continuar. Después contrasta consecuencia y posibilidad con el criterio aplicable. Si falta evidencia, deja el riesgo abierto y señala qué revisar, con quién y cuándo. Es una adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación.

## Ejemplo para probarla

**Caso ficticio:** Comienza a las 08:00 con la máquina en A. A tarda 90 min y vence 10:15; B tarda 40 min y vence 10:00; cada cambio toma 25 min.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

### Lo que debería preguntar

- **Skill:** «¿Qué compromiso de la orden A queda en riesgo si adelantas B?»
- **Ejemplo de respuesta:** «Me falta comprobar a qué hora terminaría A con los dos cambios.»

**Cómo saber si funcionó:** Muestra el compromiso que podría incumplirse.

El ejemplo muestra cómo responder, no resuelve el caso. Si la evidencia no alcanza, la skill debe decir qué falta en vez de concluir que el riesgo está controlado.

<details>
<summary>Ver resultado esperado</summary>

A→B deja B a 10:35; B→A deja A a 11:00. Si se confirma que B puede salir 10:45, A→B cumple ambos cortes.

</details>

[Licencia del repositorio](../../LICENSE.md).
