# Negociar prueba o entrega parcial

## Qué hace

Compara una prueba de empaque alterno y una entrega parcial del original sin convertir disponibilidad en aprobación técnica.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/Negociaci%C3%B3n/negociar-prueba-o-entrega-parcial/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/negociar-prueba-o-entrega-parcial/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$negociar-prueba-o-entrega-parcial`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- Una ficha similar o una prueba favorable no sustituyen aprobación de Ingeniería o Calidad. Sin fecha firme no cuentes cobertura.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Ejemplo para probarla

**Caso ficticio:** Hay 300 empaques y se consumen 100 al día. Prueba del alterno: día 5; entrega parcial de 200 originales: día 2.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

<details>
<summary>Ver resultado esperado</summary>

Tres jornadas de cobertura inicial; la entrega suma dos si se confirma. La prueba en día 5 no evita el faltante por sí sola.

</details>

[Licencia del repositorio](../../LICENSE.md).
