# Rechazos por turno

## Qué hace

Guía el análisis con **una pregunta a la vez** y pistas de menor a mayor ayuda. Facilita que tú compruebes los datos y formules tu decisión. No calcula la respuesta del caso, no elige turno y no revela una solución ni después de que lo intentes.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/Soluci%C3%B3n%20de%20problemas/rechazos-por-turno/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/rechazos-por-turno/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$rechazos-por-turno`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- Las tasas iguales no prueban causas iguales. Si cambian producto, muestreo o criterio de inspección, describe cada muestra por separado; no clasifiques el desempeño del turno. Sin denominador válido, no calcules una tasa.
- Usa solo datos autorizados o anonimizados. No reemplaza el procedimiento de Calidad, no autoriza liberaciones y no completa datos faltantes.

## Ejemplo para probarla

**Caso ficticio:** Turno A: 12 rechazos de 600 inspeccionadas; B: 4 de 200. Solo tienes una hora. ¿Investigas A o comparas defectos de ambos?

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Dame una pista si me atoro, pero no me digas el resultado ni elijas por mí».

**Comportamiento esperado:** primero aclara qué quieres decidir; si confundes producidas con inspeccionadas, reformula la pregunta o sugiere dónde verificar el dato. Si pides la respuesta, ofrece una pista sin calcular la tasa ni elegir turno. Al final te pide que expliques tu decisión y qué evidencia te haría cambiarla.

**v0.3.0:** pistas graduadas y cierre sin revelar respuestas.

[Licencia del repositorio](../../LICENSE.md).
