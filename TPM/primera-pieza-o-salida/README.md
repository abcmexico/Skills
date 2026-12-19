# TPM: ¿La primera pieza más temprano mejora la salida?

## Qué hace

Compara arranques para saber si adelantar la primera pieza cambia la salida tras la operación limitante.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/TPM/primera-pieza-o-salida/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/primera-pieza-o-salida/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$primera-pieza-o-salida`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- Adelantar la primera pieza no demuestra aumentar la salida. Hay que reconciliar relojes y revisar la restricción, cola y demanda.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Cómo aplica ISO 31000

Antes de elegir o recomendar, identifica qué podría quedar expuesto. Si hay un riesgo real urgente, la skill indica el escalamiento al responsable autorizado antes de continuar. Después contrasta consecuencia y posibilidad con el criterio aplicable. Si falta evidencia, deja el riesgo abierto y señala qué revisar, con quién y cuándo. Es una adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación.

## Ejemplo para probarla

**Caso ficticio:** Prueba final de 07:00 a 08:00 a 3 min por pieza; suministro aguas arriba cada 2 min. Compara primer ingreso a 07:12 y 07:06 con 5 piezas iniciales y luego con 0.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

### Lo que debería preguntar

- **Skill:** «¿Cuándo podría no servir de nada adelantar la primera pieza?»
- **Ejemplo de respuesta:** «Si la operación limitante ya tiene piezas suficientes por delante.»

**Cómo saber si funcionó:** Distingue empezar antes de producir más piezas conformes.

El ejemplo muestra cómo responder, no resuelve el caso. Si la evidencia no alcanza, la skill debe decir qué falta en vez de concluir que el riesgo está controlado.

<details>
<summary>Ver resultado esperado</summary>

Con 5 iniciales salen 20 en ambos casos; con 0, salen 16 y 18. Cuenta la que termina justo a las 08:00.

</details>

[Licencia del repositorio](../../LICENSE.md).
