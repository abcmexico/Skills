# Skill: negocia el compromiso, no solo el precio

## Qué hace

Compara un descuento condicionado a volumen mínimo con una compra flexible y prepara una contrapropuesta.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/Negociaci%C3%B3n/negociar-minimo-o-flexibilidad/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/negociar-minimo-o-flexibilidad/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$negociar-minimo-o-flexibilidad`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- El punto de equilibrio solo aplica si disponibilidad, valor residual y otros costos son equivalentes. No promete ahorro con demanda incierta.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Cómo aplica ISO 31000

Antes de elegir o recomendar, identifica qué podría quedar expuesto. Si hay un riesgo real urgente, la skill indica el escalamiento al responsable autorizado antes de continuar. Después contrasta consecuencia y posibilidad con el criterio aplicable. Si falta evidencia, deja el riesgo abierto y señala qué revisar, con quién y cuándo. Es una adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación.

## Ejemplo para probarla

**Caso ficticio:** Compara 1,200 × $94 con comprar lo consumido a $100. Prueba consumos de 900, 1,128 y 1,200.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

### Lo que debería preguntar

- **Skill:** «¿Cuánto inventario podría quedarse sin uso si aceptas el mínimo?»
- **Ejemplo de respuesta:** «Quiero comparar el compromiso con el consumo real, no solo con el precio por pieza.»

**Cómo saber si funcionó:** Incluye excedente y costo del compromiso.

El ejemplo muestra cómo responder, no resuelve el caso. Si la evidencia no alcanza, la skill debe decir qué falta en vez de concluir que el riesgo está controlado.

<details>
<summary>Ver resultado esperado</summary>

En 1,128 empatan a $112,800. A 900 conviene flexible bajo los supuestos; a 1,200 el compromiso cuesta $7,200 menos.

</details>

[Licencia del repositorio](../../LICENSE.md).
