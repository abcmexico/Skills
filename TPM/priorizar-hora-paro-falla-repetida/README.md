# Priorizar una hora de paro ante fallas repetidas

## Qué hace

Compara un cambio preventivo y una inspección dirigida cuando ambos compiten por la misma ventana de paro y el componente sigue funcionando.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/TPM/priorizar-hora-paro-falla-repetida/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/priorizar-hora-paro-falla-repetida/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$priorizar-hora-paro-falla-repetida`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- No permite aplazar retiro obligatorio ni acortar aislamiento o verificaciones. Si ambas caben o ninguna cabe, no fuerza una elección.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Cómo aplica ISO 31000

Antes de elegir o recomendar, identifica qué podría quedar expuesto. Si hay un riesgo real urgente, la skill indica el escalamiento al responsable autorizado antes de continuar. Después contrasta consecuencia y posibilidad con el criterio aplicable. Si falta evidencia, deja el riesgo abierto y señala qué revisar, con quién y cuándo. Es una adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación.

## Ejemplo para probarla

**Caso ficticio:** Ventana de 60 min; cambio 50 min e inspección 45 min, tiempos completos. Después prueba inspección de 10 min.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

### Lo que debería preguntar

- **Skill:** «¿Qué dato te impide decidir entre inspeccionar y cambiar el componente?»
- **Ejemplo de respuesta:** «No sé si la condición actual ya supera el criterio de retiro.»

**Cómo saber si funcionó:** No recomienda continuar en servicio si ese criterio está pendiente.

El ejemplo muestra cómo responder, no resuelve el caso. Si la evidencia no alcanza, la skill debe decir qué falta en vez de concluir que el riesgo está controlado.

<details>
<summary>Ver resultado esperado</summary>

50+45=95: no caben juntas. Con 10 min, verificar que el total de 60 incluya todos los controles antes de dejar de considerarlas excluyentes.

</details>

[Licencia del repositorio](../../LICENSE.md).
