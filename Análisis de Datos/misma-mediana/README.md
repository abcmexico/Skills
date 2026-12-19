# Misma mediana. Distinto riesgo.

## Qué hace

Compara el tiempo típico y los lotes que rebasan un plazo con dos muestras comparables, sin confundir mediana con riesgo de demora.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/An%C3%A1lisis%20de%20Datos/misma-mediana/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/misma-mediana/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$misma-mediana`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- No infiere significancia, causa ni garantía de plazo. Los lotes que llegan exactamente al límite cuentan a tiempo.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Ejemplo para probarla

**Caso ficticio:** Usa las dos muestras de diez lotes del caso integrado. Calcula medianas y lotes que superan estrictamente 12 min. Cambia después el umbral a 14 min.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

<details>
<summary>Ver resultado esperado</summary>

Ambas medianas son 10 min. Para 12 min hay 0/10 y 4/10 fuera; para 14 min, 0/10 y 2/10.

</details>

[Licencia del repositorio](../../LICENSE.md).
