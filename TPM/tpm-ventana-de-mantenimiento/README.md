# Ventana de mantenimiento

## Qué hace

Compara una intervención de mantenimiento hoy con una ventana programada; calcula cobertura y faltante sin sustituir criterios de seguridad ni autorizar operación.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/TPM/tpm-ventana-de-mantenimiento/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/tpm-ventana-de-mantenimiento/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$tpm-ventana-de-mantenimiento`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- No autoriza operar ni esperar ante una condición insegura. El procedimiento del sitio puede descartar una opción antes de comparar cobertura.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Cómo aplica ISO 31000

Antes de elegir o recomendar, identifica qué podría quedar expuesto. Si hay un riesgo real urgente, la skill indica el escalamiento al responsable autorizado antes de continuar. Después contrasta consecuencia y posibilidad con el criterio aplicable. Si falta evidencia, deja el riesgo abierto y señala qué revisar, con quién y cuándo. Es una adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación.

## Ejemplo para probarla

**Caso ficticio:** Intervenir hoy toma 35 min con cobertura de 55. Mañana hay una ventana de 45 min, pero aún no se sabe si es seguro esperar.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

### Lo que debería preguntar

- **Skill:** «¿Qué criterio del sitio permite esperar hasta mañana?»
- **Ejemplo de respuesta:** «El tiempo de la ventana me alcanza, pero desconozco el criterio de retiro.»

**Cómo saber si funcionó:** No presenta seguir operando como opción segura sin ese criterio.

El ejemplo muestra cómo responder, no resuelve el caso. Si la evidencia no alcanza, la skill debe decir qué falta en vez de concluir que el riesgo está controlado.

<details>
<summary>Ver resultado esperado</summary>

Hoy deja 20 min de margen; si la cobertura baja a 20 min, faltan 15. Si se exige parar, esperar a mañana no es opción.

</details>

[Licencia del repositorio](../../LICENSE.md).
