# ¿Quién lidera la prueba en planta?

## Qué hace

Distingue quién debe conducir una prueba de aceptación en planta y qué evidencia falta cuando el ensayo del proveedor y un turno real no son comparables.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/Lean%20Manager/prueba-de-equipo-en-planta/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/prueba-de-equipo-en-planta/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$prueba-de-equipo-en-planta`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- No equipara condiciones distintas, no autoriza arranque ni acepta el equipo por el proveedor. La autoridad designada decide.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Ejemplo para probarla

**Caso ficticio:** Criterio: 90 buenas en 60 min con mezcla P/Q y cambios incluidos. Proveedor: 98 solo de P. Planta: 76 con mezcla y dos cambios.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

<details>
<summary>Ver resultado esperado</summary>

La planta queda 14 debajo. El resultado del proveedor no demuestra el criterio de mezcla; Producción conduce la repetición con revisión técnica.

</details>

[Licencia del repositorio](../../LICENSE.md).
