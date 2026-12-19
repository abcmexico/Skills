# ¿Quién mide y quién audita?

## Qué hace

Distingue verificación en Producción, auditoría de Calidad y liberación ante un cambio de modelo.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/Calidad/autoinspeccion-y-auditoria-de-primera-pieza/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/autoinspeccion-y-auditoria-de-primera-pieza/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$autoinspeccion-y-auditoria-de-primera-pieza`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- Una cifra dentro del rango no valida una especificación obsoleta ni libera una pieza o lote. La autoridad de Calidad permanece.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Ejemplo para probarla

**Caso ficticio:** Vigente B. P01 se midió con A: 20.40 mm. P02 con B: 20.40 mm. P03 con B: 20.47 mm. Rango autorizado para B: 20.35–20.45 mm.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

<details>
<summary>Ver resultado esperado</summary>

P01 no evaluable con ese registro; P02 dentro sin autorizar liberación; P03 fuera y se escala.

</details>

[Licencia del repositorio](../../LICENSE.md).
