# Design Skills

A single bundle of seven design skills for coding assistants that read `SKILL.md` skills: UI/UX intelligence, styling, design systems, branding, slides and banners.

Site: https://lance6x5.github.io/design-skills/

| Skill | What it does |
|---|---|
| `ui-ux-pro-max` | Searchable UI/UX data: 80 styles, 194 palettes, 74 font pairings, 25 chart types, 23 stacks |
| `ui-styling` | shadcn/ui, Tailwind CSS, dark mode, accessible components |
| `design` | Logos, corporate identity mockups, icons, slides, banners, social images |
| `design-system` | Design tokens (primitive, semantic, component), component specs |
| `brand` | Brand voice, visual identity, messaging, asset checks |
| `slides` | HTML presentations with Chart.js |
| `banner-design` | Banners for social, ads, web heroes and print |

## Install

Copy the folders you want into your skills directory:

```bash
git clone https://github.com/lance6x5/design-skills
cp -r design-skills/skills/* ~/.claude/skills/
```

Start a new session so the skills are picked up. The skills cross-reference each other, so installing all seven is simplest.

`ui-ux-pro-max` needs Python 3 for its local search script:

```bash
python ~/.claude/skills/ui-ux-pro-max/scripts/search.py "fintech dashboard dark" --domain style -n 2
```

The logo and icon generators in `design` call outside image APIs only if you supply your own API keys.

## Credits and license

These skills were created by Next Level Builder: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill. MIT licensed, see `LICENSE` and `NOTICE.md`.
