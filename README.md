# Design Skills

A single bundle of 13 design skills for coding assistants that read `SKILL.md` skills: UI/UX intelligence, front-end design direction, styling, design systems, branding, slides, banners, diagrams and UI review.

Version 1.1.0 (see `CHANGELOG.md`). Site: https://lance6x5.github.io/design-skills/

| Skill | What it does |
|---|---|
| `ui-ux-pro-max` | Searchable UI/UX data: 80 styles, 194 palettes, 74 font pairings, 25 chart types, 23 stacks |
| `ui-styling` | shadcn/ui, Tailwind CSS, dark mode, accessible components |
| `design` | Logos, corporate identity mockups, icons, slides, banners, social images |
| `design-system` | Design tokens (primitive, semantic, component), component specs |
| `brand` | Brand voice, visual identity, messaging, asset checks |
| `slides` | HTML presentations with Chart.js |
| `banner-design` | Banners for social, ads, web heroes and print |
| `frontend-design` | Anthropic's skill for distinctive, non-generic front-end design |
| `impeccable` | Design vocabulary to shape, critique, audit, polish and animate a frontend |
| `taste-skill` | Art direction, reference images and a browser check (with `taste-copywriting` for copy) |
| `taste-copywriting` | Copy that matches the taste-skill direction |
| `diagram-design` | Editorial diagram design |
| `web-design-guidelines` | Reviews UI code against Vercel's Web Interface Guidelines, including accessibility |

## Install

Copy the folders you want into your skills directory:

```bash
git clone https://github.com/lance6x5/design-skills
cp -r design-skills/skills/* ~/.claude/skills/
```

Start a new session so the skills are picked up. Some skills cross-reference each other, so installing the whole set is simplest. `taste-skill` is about 112 MB of reference images, so copy only the folders you want if disk space matters.

`ui-ux-pro-max` needs Python 3 for its local search script:

```bash
python ~/.claude/skills/ui-ux-pro-max/scripts/search.py "fintech dashboard dark" --domain style -n 2
```

The logo and icon generators in `design` call outside image APIs only if you supply your own API keys. `impeccable` downloads its engine binary from its GitHub releases the first time it runs and can offer to install hooks, so read its `SKILL.md` before first use.

## Credits and license

Every skill here was written by someone else and keeps its own license: MIT, or Apache-2.0 for `frontend-design` and `impeccable`. See `NOTICE.md` for authors and sources, and `licenses/` for the license texts.
