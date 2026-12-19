# Priorizar una hora de paro ante fallas repetidas

## Qué hace

Compara un cambio preventivo y una inspección dirigida cuando ambos compiten por la misma ventana de paro y el componente sigue funcionando.

Abre [`SKILL.md`](SKILL.md) para ver las entradas, los pasos y la salida completa.

## Instalación

**En Codex, solo para el proyecto actual**

1. Abre [Raw: descargar `SKILL.md`](https://raw.githubusercontent.com/abcmexico/Skills/main/TPM/priorizar-hora-paro-falla-repetida/SKILL.md) y guarda el texto como `SKILL.md`, no como HTML ni como `SKILL.md.txt`.
2. Colócalo en `.agents/skills/priorizar-hora-paro-falla-repetida/SKILL.md` desde la raíz del proyecto. Si Codex no puede abrir GitHub, descárgalo en el navegador, adjúntalo al chat de ese proyecto y pide que lo guarde en esa ruta.
3. En el proyecto, invoca `$priorizar-hora-paro-falla-repetida`. Si aún no aparece, inicia un chat nuevo en ese proyecto. [Documentación oficial de skills de Codex](https://developers.openai.com/codex/skills).

**En un chat de ChatGPT, sin instalar:** adjunta el archivo o pega su contenido, y usa el mensaje de prueba.

## Limitaciones

- No permite aplazar retiro obligatorio ni acortar aislamiento o verificaciones. Si ambas caben o ninguna cabe, no fuerza una elección.
- Usa solo datos autorizados o anonimizados. El resultado es un apoyo para revisar la decisión, no una aprobación ni una garantía.

## Ejemplo para probarla

**Caso ficticio:** Ventana de 60 min; cambio 50 min e inspección 45 min, tiempos completos. Después prueba inspección de 10 min.

**Mensaje de prueba:** «Guíame con este caso ficticio, una pregunta a la vez. Espera mi decisión antes de mostrar la comprobación».

<details>
<summary>Ver resultado esperado</summary>

50+45=95: no caben juntas. Con 10 min, verificar que el total de 60 incluya todos los controles antes de dejar de considerarlas excluyentes.

</details>

[Licencia del repositorio](../../LICENSE.md).
