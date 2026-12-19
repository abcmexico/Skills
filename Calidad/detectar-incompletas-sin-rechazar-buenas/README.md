# Detectar incompletas sin rechazar buenas

## Qué hace

Compara dos ajustes de un detector binario por pieza de referencia sin ocultar falsos pases ni rechazos y sin autorizar liberaciones.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/Calidad/detectar-incompletas-sin-rechazar-buenas/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/detectar-incompletas-sin-rechazar-buenas/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$detectar-incompletas-sin-rechazar-buenas`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- Una ronda y cero errores observados no garantizan riesgo cero ni sustituyen la autorización de Calidad.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Cómo aplica ISO 31000

Antes de elegir o recomendar, identifica qué podría quedar expuesto. Si hay un riesgo real urgente, la skill indica el escalamiento al responsable autorizado antes de continuar. Después contrasta consecuencia y posibilidad con el criterio aplicable. Si falta evidencia, deja el riesgo abierto y señala qué revisar, con quién y cuándo. Es una adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación.

## Ejemplo para probarla

**Caso ficticio:** 40 referencias por ajuste: 20 completas y 20 incompletas. A deja pasar una incompleta; B rechaza cuatro completas y no deja pasar incompletas.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

### Lo que debería preguntar

- **Skill:** «¿Qué pasaría si una pieza incompleta supera este ajuste?»
- **Ejemplo de respuesta:** «Podría llegar al cliente; falta comprobar el límite autorizado de falsos pases.»

**Cómo saber si funcionó:** No recomienda liberar piezas de la prueba.

El ejemplo muestra cómo responder, no resuelve el caso. Si la evidencia no alcanza, la skill debe decir qué falta en vez de concluir que el riesgo está controlado.

<details>
<summary>Ver resultado esperado</summary>

A: 5% de falsos pases y 0% de falsos rechazos; B: 0% y 20%, respectivamente. Considerar contención y otra prueba.

</details>

[Licencia del repositorio](../../LICENSE.md).
