# Alcance de contención

## Qué hace

Reconstruye qué material de un proceso podría estar afectado y qué evidencia pedir antes de acotar una retención; no autoriza liberaciones.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/Soluci%C3%B3n%20de%20problemas/ventana-de-contencion/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/ventana-de-contencion/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$ventana-de-contencion`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- No libera lotes ni supone que todo material retenido es defectuoso. Una revisión de otra característica no reduce esta ventana.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Ejemplo para probarla

**Caso ficticio:** Última revisión pertinente a las 08:00. A termina 09:00, B a 10:00, C a 11:00 y el defecto se detecta a las 11:05 en C, sin controles intermedios pertinentes.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

<details>
<summary>Ver resultado esperado</summary>

A, B y C entran en la ventana inicial; solo C tiene defecto conocido. Una revisión pertinente y trazable a las 10:05 permite reevaluar A y B, no liberarlos automáticamente.

</details>

[Licencia del repositorio](../../LICENSE.md).
