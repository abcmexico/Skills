# OEE: ¿paros cortos o paro largo?

## Qué hace

Prioriza una sola intervención comparando pérdida observada y recurrencia comprobada.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/OEE/oee-paros-cortos-o-paro-largo/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/oee-paros-cortos-o-paro-largo/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$oee-paros-cortos-o-paro-largo`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- Distingue disponibilidad de OEE y evita contar paros superpuestos. El paro más largo no es siempre el más prioritario.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Ejemplo para probarla

**Caso ficticio:** Turno de 480 min: 12 paros distintos de 3 min y uno de 45 min. Los cortos recurren; la causa del largo se confirmó corregida.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

<details>
<summary>Ver resultado esperado</summary>

36 contra 45 min, 81 min únicos, disponibilidad 83.125% si son las únicas pérdidas de disponibilidad. Investigar recurrencia, no solo magnitud.

</details>

[Licencia del repositorio](../../LICENSE.md).
