# Kaizen · ¿Quién debería hacer el recorrido?

## Qué hace

Compara acercar un insumo al puesto con cambiar su ruta de abasto, y diseña una prueba de tiempo neto, faltantes y espacio.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/Kaizen/material-o-ruta/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/material-o-ruta/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$material-o-ruta`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- No oculta carga nueva en almacén, faltantes ni restricciones de espacio. Sin tiempo de reposición no reporta tiempo neto.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Cómo aplica ISO 31000

Antes de elegir o recomendar, identifica qué podría quedar expuesto. Si hay un riesgo real urgente, la skill indica el escalamiento al responsable autorizado antes de continuar. Después contrasta consecuencia y posibilidad con el criterio aplicable. Si falta evidencia, deja el riesgo abierto y señala qué revisar, con quién y cuándo. Es una adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación.

## Ejemplo para probarla

**Caso ficticio:** Cada opción evita 24 viajes de 25 s. Acercar material añade 6 min al almacén; cambiar la ruta añade 8.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

### Lo que debería preguntar

- **Skill:** «¿Qué verificarías para que acercar material no cree otro problema?»
- **Ejemplo de respuesta:** «Validaría si el espacio invade el paso y mediría faltantes en el siguiente turno.»

**Cómo saber si funcionó:** No presenta el ahorro local como mejora neta sin comprobar sus efectos.

El ejemplo muestra cómo responder, no resuelve el caso. Si la evidencia no alcanza, la skill debe decir qué falta en vez de concluir que el riesgo está controlado.

<details>
<summary>Ver resultado esperado</summary>

10 min brutos evitados; ahorros netos de 4 y 2 min, respectivamente. Volver a evaluar si el espacio deja de estar disponible.

</details>

[Licencia del repositorio](../../LICENSE.md).
