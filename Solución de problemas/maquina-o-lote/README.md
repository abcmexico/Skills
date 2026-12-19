# Solución de problemas: ¿La máquina o el lote?

## Qué hace

Guía una investigación inicial de defectos que separa efectos de máquina y lote con comparaciones trazables, contención y un próximo paso verificable.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/Soluci%C3%B3n%20de%20problemas/maquina-o-lote/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/maquina-o-lote/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$maquina-o-lote`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- Una asociación entre lote y defectos no confirma causa ni permite liberar material. No sustituye la contención local.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Ejemplo para probarla

**Caso ficticio:** A con lote nuevo: 8/100; B con lote anterior: 1/100. Agrega A con lote anterior: 1/100, y B con lote nuevo: 7/100, con el mismo criterio de inspección.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

<details>
<summary>Ver resultado esperado</summary>

Primero falta comparación cruzada. Luego, lote nuevo 15/200 y anterior 2/200: conviene investigar el lote, sin declarar causa.

</details>

[Licencia del repositorio](../../LICENSE.md).
