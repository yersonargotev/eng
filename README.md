# eng

## Skill `start`: la puerta de entrada al flujo de Matt Pocock

[`skills/start`](skills/start/SKILL.md) guía a alguien que nunca ha usado las [skills de Matt Pocock](https://github.com/mattpocock/skills) desde "quiero crear una app" hasta el flujo completo:

1. Revisa el terreno: repo git, remoto, skills instaladas, setup hecho, trabajo a medias.
2. Arregla lo que falte, pidiendo permiso: instalar las skills, `git init` con commit inicial, crear el repo en GitHub, correr `/setup-matt-pocock-skills`.
3. Retoma un mapa de Wayfinder o una spec con tickets abiertos, si los hay.
4. Elige el on-ramp en lenguaje llano: `/grill-with-docs` por defecto, `/wayfinder` solo para esfuerzos difusos de muchas sesiones, `/diagnosing-bugs` o `/triage`.
5. Tras un sí, lanza el on-ramp él mismo y ofrece cada paso siguiente: prototipos, `/to-spec`, `/to-tickets`, `/implement`, `/retro`.

Es model-invoked: el agente la usa solo cuando el usuario pide construir o arreglar algo. Para las skills de Matt que son user-invoked, el sí del usuario cuenta como invocación y el agente lee su `SKILL.md` y la sigue.

### Instalar con Packy

`start` vive en el Pack `argote` del [catálogo de Packy](https://github.com/yersonargotev/packy-catalog), junto a las skills de Matt en el Pack `matty`:

```bash
packy catalog refresh
packy install matty --surface claude --dry-run   # o --surface agents
packy install matty --surface claude
packy install argote --surface claude --resource skill:start
```

### Instalar sin Packy

Primero las skills de Matt (ver [INSTALL.md](skills/start/INSTALL.md) para cada agente). Luego esta:

```bash
npx skills@latest add yersonargotev/eng -a <agente>   # claude-code, codex, pi, cursor...
```

En Claude Code también como plugin: `/plugin marketplace add yersonargotev/eng` y `/plugin install start@yersonargotev`.

Más contexto: [investigación](docs/investigacion-harness.md) y [prueba con una app de lavandería](docs/prueba-lavanderia.md).

Opcional: pega [templates/agents-block.md](templates/agents-block.md) en el `CLAUDE.md` o `AGENTS.md` del proyecto para que el agente la use siempre al empezar trabajo.
