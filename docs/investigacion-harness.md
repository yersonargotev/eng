# Investigación: harness para el flujo de Matt Pocock

Diciembre de 2026. Informe completo: [Harness GPUI + Pi con el flujo de las skills de Matt Pocock](https://claude.ai/artifact/WXDYuQFVS1Qe3Hhbu2NKXv).

## Opciones

| Criterio | A: app GPUI + Pi | B: skill de entrada portable |
| --- | --- | --- |
| Esfuerzo inicial | Meses: app Rust, cliente RPC de Pi, extensiones TS | Días: una skill y un bloque de `AGENTS.md` |
| Agentes | Solo Pi | Claude Code, Codex, Copilot, Cursor, Gemini CLI, Pi |
| Experiencia | Mapa visual, tarjetas de grilling, botones de fase | Texto en el chat del agente |
| Riesgo | Alto: GPUI y Pi son jóvenes | Bajo |

**Decisión:** B primero ([`skills/start`](../skills/start/SKILL.md)). Su lógica es la misma que necesitaría A más adelante.

## Datos clave

- Las skills de Matt ([mattpocock/skills](https://github.com/mattpocock/skills)) definen un flujo idea → `/grill-with-docs` → `/prototype` → `/to-spec` → `/to-tickets` → `/implement` (con `/tdd` y `/code-review`) → `/retro`, con `/wayfinder` para esfuerzos grandes y difusos.
- La mayoría son user-invoked (`disable-model-invocation: true`): el modelo no las ve en su lista. `start` resuelve esto tomando el sí del usuario como invocación y leyendo el `SKILL.md`.
- Pi ([earendil-works/pi](https://github.com/earendil-works/pi)) se controla por RPC JSONL, carga skills `SKILL.md` y no trae subagentes; las skills de Matt sí los usan.
- GPUI salió a su propio repo ([zed-industries/gpui](https://github.com/zed-industries/gpui)) el 9 de diciembre de 2026, sin garantías de API.
