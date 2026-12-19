# Recuperar dos horas de capacidad

## Qué hace

Calcula una brecha de producción a partir de horas efectivas y compara recuperar tiempo de cambio con transferir carga.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/Planeaci%C3%B3n%20de%20la%20Producci%C3%B3n/dos-horas-de-capacidad/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/dos-horas-de-capacidad/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$dos-horas-de-capacidad`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- No confunde jornada laboral con disponibilidad real de máquina, no cambia horarios ni omite controles. No cuenta capacidad dos veces.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Cómo aplica ISO 31000

Antes de elegir o recomendar, identifica qué podría quedar expuesto. Si hay un riesgo real urgente, la skill indica el escalamiento al responsable autorizado antes de continuar. Después contrasta consecuencia y posibilidad con el criterio aplicable. Si falta evidencia, deja el riesgo abierto y señala qué revisar, con quién y cuándo. Es una adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación.

## Ejemplo para probarla

**Caso ficticio:** Demanda de 4,800 y capacidad de 46 h efectivas a 100 buenas/h. Prueba cuatro cambios con ahorro de 30 min, luego 20 min por cambio.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

### Lo que debería preguntar

- **Skill:** «¿Qué debe confirmar el área que recibiría la carga?»
- **Ejemplo de respuesta:** «Que tiene horas efectivas y los controles de calidad disponibles.»

**Cómo saber si funcionó:** No trata capacidad nominal como capacidad autorizada.

El ejemplo muestra cómo responder, no resuelve el caso. Si la evidencia no alcanza, la skill debe decir qué falta en vez de concluir que el riesgo está controlado.

<details>
<summary>Ver resultado esperado</summary>

La brecha es 200. A 30 min se recuperan 200 piezas potenciales; a 20 min, 133 piezas enteras y quedan 67.

</details>

[Licencia del repositorio](../../LICENSE.md).
