# redaccion-web-es

Skill para Claude Code que escribe, revisa y mantiene textos en español para sitios y aplicaciones web. Sirve para botones, errores, ayudas, correos, páginas y blog.

## Reglas principales

- El texto no arrastra la conversación de desarrollo.
- Lenguaje sencillo, sin tecnicismos.
- Pausas con punto y coma simple. Sin punto y coma ni rayas.
- El sistema no habla en primera persona.
- Un solo nombre para cada cosa.

## Instalación

En un proyecto:

```bash
git clone https://github.com/alejesus8/redaccion-web-es.git /tmp/redaccion-web-es
mkdir -p .claude/skills
cp -r /tmp/redaccion-web-es/redaccion-web-es .claude/skills/
```

Para todos los proyectos, copie la carpeta en `~/.claude/skills/`.

## Créditos

Redactada en español a partir de ideas de estas skills:

- [content-designer/ux-writing-skill](https://github.com/content-designer/ux-writing-skill), licencia MIT, Copyright (c) 2026 Christopher Greer
- [alexconner-79/ill-communication](https://github.com/alexconner-79/ill-communication), licencia MIT, Copyright (c) 2026 alexconner-79
- [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins), skill `ux-copy`, licencia Apache 2.0
