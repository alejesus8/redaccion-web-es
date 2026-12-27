# redaccion-web-es

Skill para Claude que escribe, revisa y mantiene textos en español para sitios y aplicaciones web.

## Qué hace

Ayuda a que el usuario final entienda cada mensaje. Sirve para:

- Botones, menús, títulos y formularios.
- Errores, avisos, confirmaciones y pantallas vacías.
- Ayudas y descripciones de funciones.
- Correos del sistema, páginas y blog.
- Auditar los textos de un proyecto que ya existe.

Corrige problemas comunes, como mensajes que parecen la continuación de un chat, palabras técnicas, cambios de trato entre pantallas y puntuación rara.

| Antes | Después |
|---|---|
| "¡Listo! He guardado tus cambios." | "Cambios guardados" |
| "Ahora puedes filtrar por fecha como pediste." | "Filtre por fecha." |
| "Fecha inválida" | "La fecha debe ser posterior a hoy." |

## Cómo lo hace

Claude carga la skill cuando la tarea incluye un texto que verá un usuario. Puede ser porque usted lo pide o porque está creando una vista, una validación o un archivo de idioma.

Sigue cinco pasos:

1. Identifica quién lee el texto, dónde y qué intenta hacer.
2. Verifica en el código qué pasa en realidad.
3. Escribe con el patrón que corresponde (error, botón, ayuda y otros).
4. Quita las palabras que sobran.
5. Revisa el resultado con una lista de control.

### Reglas principales

- El texto se entiende sin haber visto la conversación de desarrollo.
- Lenguaje sencillo y una idea por frase.
- Pausas con punto y coma simple. Sin punto y coma ni rayas.
- El sistema no habla en primera persona.
- Trato de usted, que se puede cambiar a tú.
- Un solo nombre para cada cosa.
- No inventa causas, plazos ni funciones.

### Contenido

| Archivo en `redaccion-web-es/` | Contenido |
|---|---|
| `SKILL.md` | Reglas, flujo de trabajo y patrones rápidos |
| `references/interfaz.md` | Botones, errores, formularios y avisos |
| `references/paginas-blog-correos.md` | Páginas, blog, correos y buscadores |
| `references/lenguaje-sencillo.md` | Reemplazo de palabras y formatos de Colombia |
| `references/frases-artificiales.md` | Frases que suenan a chat o a IA |
| `references/accesibilidad-y-legal.md` | Accesibilidad y textos regulados |
| `references/voz-y-tono.md` | Trato, personalidad y glosario |
| `references/revision.md` | Cómo auditar un proyecto |

Claude lee primero `SKILL.md` y abre las referencias solo cuando las necesita.

## Cómo instalarla

### En la aplicación de Claude (web o escritorio)

1. Descargue `redaccion-web-es.zip` de este repositorio.
2. Active la opción de ejecutar código y crear archivos en **Settings > Capabilities**.
3. Entre en **Plugins** en la barra lateral, o en [claude.ai/plugins](https://claude.ai/plugins).
4. Elija **Add** y luego **Upload plugin**.
5. Suba el archivo ZIP y compruebe que la skill quede activada.

Si su menú muestra **Customize**, entre en **Customize > Skills**, pulse **+**, elija **Create skill** y luego **Upload a skill**.

En cuentas de equipo o empresa, un administrador debe permitirlo. Más información en la [guía oficial](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### En Claude Code

Para un solo proyecto:

```bash
git clone https://github.com/alejesus8/redaccion-web-es.git /tmp/redaccion-web-es
mkdir -p .claude/skills
cp -r /tmp/redaccion-web-es/redaccion-web-es .claude/skills/
```

Para todos sus proyectos, copie la carpeta en `~/.claude/skills/`. Después escriba `/skills` para comprobar que aparece.

## Cómo usarla

Pida lo que necesita con sus palabras:

- "Revisa los mensajes de error de este módulo."
- "Escribe los textos de la pantalla de clientes."
- "Audita los textos de `lang/es` y entrégame un informe."

Antes de usarla en un proyecto, complete la ficha y el glosario en `references/voz-y-tono.md`.

## Créditos

Redactada en español a partir de ideas de estas skills:

- [content-designer/ux-writing-skill](https://github.com/content-designer/ux-writing-skill), licencia MIT, Copyright (c) 2026 Christopher Greer
- [alexconner-79/ill-communication](https://github.com/alexconner-79/ill-communication), licencia MIT, Copyright (c) 2026 alexconner-79
- [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins), skill `ux-copy`, licencia Apache 2.0

## Licencia

MIT. Puede usarla, cambiarla y compartirla. Vea el archivo [LICENSE](LICENSE).
