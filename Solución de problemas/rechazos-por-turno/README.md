# Rechazos por turno

## Qué hace

Guía una entrevista de **una pregunta a la vez**: aclara la decisión, valida qué se inspeccionó, separa conteos y tasas, y recomienda el siguiente paso solo hasta donde alcance la evidencia.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/Soluci%C3%B3n%20de%20problemas/rechazos-por-turno/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/rechazos-por-turno/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$rechazos-por-turno`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- Las tasas iguales no prueban causas iguales. Si cambian producto, muestreo o criterio de inspección, describe cada muestra por separado; no clasifiques el desempeño del turno. Sin denominador válido, no calcules una tasa.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Ejemplo para probarla

**Caso ficticio:** Turno A: 12 rechazos de 600 inspeccionadas; B: 4 de 200. Solo tienes una hora. ¿Investigas A o comparas defectos de ambos?

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

<details>
<summary>Ver resultado esperado</summary>

2% y 2%; A concentra 12 de los 16 rechazos. Justifica la primera acción según el objetivo. Luego prueba dos variantes: productos con criterios distintos (tasas descriptivas, sin ranking de turnos) y denominador desconocido (sin tasa hasta verificar cuántas piezas se inspeccionaron).

</details>

**v0.2.0:** recorrido consultivo, validación de datos y escenarios con información incompleta.

[Licencia del repositorio](../../LICENSE.md).
