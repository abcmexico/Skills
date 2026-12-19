# Piloto de IA: del tablero al cliente

## Qué hace

Evalúa si un piloto de IA debe ampliarse comparando rendimiento local, tiempo hasta resolver, reaperturas y trabajo trasladado.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/IA%20Aplicada/piloto-de-ia-sin-mejora-al-cliente/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/piloto-de-ia-sin-mejora-al-cliente/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$piloto-de-ia-sin-mejora-al-cliente`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- Clasificar más no demuestra que el cliente reciba respuesta antes. Sin saber qué carga se desplazó ni por qué, no atribuir impacto.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Cómo aplica ISO 31000

Antes de elegir o recomendar, identifica qué podría quedar expuesto. Si hay un riesgo real urgente, la skill indica el escalamiento al responsable autorizado antes de continuar. Después contrasta consecuencia y posibilidad con el criterio aplicable. Si falta evidencia, deja el riesgo abierto y señala qué revisar, con quién y cuándo. Es una adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación.

## Ejemplo para probarla

**Caso ficticio:** Clasificación diaria sube de 70 a 91; mediana de resolución sigue en 18 h; reaperturas pasan de 5 a 7 por cada 100.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

### Lo que debería preguntar

- **Skill:** «¿Qué señal mostraría que el piloto aceleró una tarea pero perjudicó al cliente?»
- **Ejemplo de respuesta:** «Miraría reaperturas; todavía no sé en qué casos subieron.»

**Cómo saber si funcionó:** No recomienda escalar solo por más clasificaciones.

El ejemplo muestra cómo responder, no resuelve el caso. Si la evidencia no alcanza, la skill debe decir qué falta en vez de concluir que el riesgo está controlado.

<details>
<summary>Ver resultado esperado</summary>

Reportar +30% local, resolución sin cambio y +2 puntos de reaperturas. No recomendar ampliar por ese corte.

</details>

[Licencia del repositorio](../../LICENSE.md).
