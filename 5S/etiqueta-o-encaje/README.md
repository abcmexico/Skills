# 5S: ¿Etiqueta o encaje?

## Qué hace

Guía una prueba práctica de 5S para decidir entre etiquetas claras y alojamientos que evitan confundir calibradores. Úsala para evaluar elección y devolución de una herramienta por turno.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/5S/etiqueta-o-encaje/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/etiqueta-o-encaje/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$etiqueta-o-encaje`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- Una ronda no demuestra que el cambio causó la mejora ni que esta se sostendrá. La verificación del código sigue siendo obligatoria.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Cómo aplica ISO 31000

Antes de elegir o recomendar, identifica qué podría quedar expuesto. Si hay un riesgo real urgente, la skill indica el escalamiento al responsable autorizado antes de continuar. Después contrasta consecuencia y posibilidad con el criterio aplicable. Si falta evidencia, deja el riesgo abierto y señala qué revisar, con quién y cuándo. Es una adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación.

## Ejemplo para probarla

**Caso ficticio:** Con etiquetas, hubo 9/10 tomas correctas al primer intento y 10/10 devoluciones; con alojamientos distintos, 10/10 en ambas.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

### Lo que debería preguntar

- **Skill:** «¿Cómo detectarías que el útil elegido no corresponde a la pieza?»
- **Ejemplo de respuesta:** «En la prueba pediría comprobar el código antes de usarlo.»

**Cómo saber si funcionó:** Mantiene la verificación aunque los alojamientos eviten confusiones.

El ejemplo muestra cómo responder, no resuelve el caso. Si la evidencia no alcanza, la skill debe decir qué falta en vez de concluir que el riesgo está controlado.

<details>
<summary>Ver resultado esperado</summary>

El primer diseño no alcanza el criterio en toma; el segundo lo cumple en el piloto. No contar una autocorrección como primer intento correcto.

</details>

[Licencia del repositorio](../../LICENSE.md).
