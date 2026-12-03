# Design Prompt

Design Prompt is an agent skill that turns a short website brief into a detailed Markdown prompt for builders such as Lovable, Replit, and Google AI Studio. It works for a single section, a landing page, a multi-page site, a redesign, or a product interface.

## Install in Codex

Clone or download this repository. Copy the entire [`design-prompt` folder](design-prompt/) into `.agents/skills/` in your project, or into `~/.agents/skills/` to use it across projects. Keep `SKILL.md` and the `references/` folder together. Open a Codex session in the project and invoke the skill with `$design-prompt`.

```text
$design-prompt Write a prompt for a neighborhood bakery's one-page website.
The main action is to view the menu. Use my hosted video in the hero
and the storefront photo I'll attach for the About section.
```

The skill saves a `<slug>-design-prompt.md` file. Paste its contents into your website builder. The prompt specifies the page structure, copy, typography, colors, responsive layouts, motion, asset placement, and checks the builder can use to verify its work.

## Photos and videos

When the brief leaves the media source open, the skill offers three choices. You can mix them by section.

| Choice | How it works |
| --- | --- |
| **AI-generated** | The prompt includes what to generate and where to use it. If the builder lacks the required media tool, the skill supplies a prompt for a separate generator. |
| **Stock** | The prompt names a provider and gives specific search terms, or uses an asset link you already selected. |
| **Your own media** | A direct public media URL is included verbatim in the builder prompt. Files already in the project are referenced by name or path. Copying a text prompt to another builder carries the filenames, so attach any missing files there. |

## License

[MIT](LICENSE)
