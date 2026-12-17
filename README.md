# Skills + Prompts

The skills, plugins, mods and connectors I use with Claude Code (desktop app, macOS), as of December 2026, with a link to where each one came from. This repo holds the list and a few short prompts; the skills themselves live at their sources.

## Folder layout

```
Skills-Prompts/
├── README.md        this list
├── LICENSE
└── prompts/         short prompts to paste into any chat
```

## How I use them

1. **Before a big task:** `interview-me` turns a vague request into a brief, then `full-spec-first` runs it as one complete spec.
2. **Design work:** `design-check` for purpose, `design-taste-frontend` or `impeccable` for the build, the awwwards kit and `extract-taste` for references, genjutsu for motion.
3. **Code:** `ponytail` keeps changes small, `vibe-security` and the built-in `/code-review` check them.
4. **Writing and research:** `no-ai-slop` for drafts, `last30days` and `deep-research` for research, `watch` for videos.
5. **Keeping the setup lean:** `detox` audits it, `make-skill-from-this` turns a good chat into a new skill, tokeneconomizer and the token-saving mods cut token use.

## Skills

### Design and front end

| Skill | What I use it for | Source |
|---|---|---|
| design-taste-frontend | Building and reviewing web pages | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) |
| cook | Long visual builds matched to reference images | [Leonxlnx/cook](https://github.com/Leonxlnx/cook) |
| impeccable (+ 4 agents) | Design direction and finish review | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) |
| cast, paint, bunshin (genjutsu) | Motion, visual systems, full-site builds | [AThevon/genjutsu](https://github.com/AThevon/genjutsu) |
| stageshow | Faux product UI and cursor demos | [benjitaylor/skills](https://github.com/benjitaylor/skills) |
| scrollytelling | Scroll-driven story pages | [doodledood/claude-code-plugins](https://github.com/doodledood/claude-code-plugins) |
| stitch | Google Stitch designs from code | Google Stitch ([google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)) |
| awwwards kit (7 skills + MCP) | Design references, motion study, site recreation | [INSANE0777/Awwwards-mcp](https://github.com/INSANE0777/Awwwards-mcp) |
| extract-taste | Turning a reference site into a style canvas | [ibelick/skills](https://github.com/ibelick/skills) |
| firecrawl-website-design-clone | Rebuilding a page from a reference | [firecrawl/firecrawl-workflows](https://github.com/firecrawl/firecrawl-workflows) |
| design-check | Checks a screen or plan against 4 questions: why open it, how it is used, what comes next, what to leave out | source not found |

### Research, writing and code

| Skill | What I use it for | Source |
|---|---|---|
| no-ai-slop | Editing drafts to sound less AI-written | [petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop) |
| last30days | Research on the last 30 days of a topic | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) |
| watch | Analysing a video's cuts, pacing and transcript | [taoufik123-collab/claude-watch](https://github.com/taoufik123-collab/claude-watch) |
| scrapling-official | Web scraping | [D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling) |
| vibe-security | Security audit of AI-written code | [raroque/vibe-security-skill](https://github.com/raroque/vibe-security-skill) |

### Working style and setup

| Skill | What I use it for | Source |
|---|---|---|
| interview-me | Clarifying questions, one at a time, until a vague request becomes a brief | source not found |
| full-spec-first | Works from one complete task spec instead of small steps | source not found |
| make-skill-from-this | Turns the workflow in the current chat into a reusable skill | source not found |
| detox | Audits skills, plugins, memory and connectors, and reports what to remove | source not found |
| find-skills | Finding new skills | [vercel-labs/skills](https://github.com/vercel-labs/skills) |

## Plugins and mods

| Plugin | What I use it for | Source |
|---|---|---|
| ponytail | Smallest complete code change, plus review and audit commands | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| tokeneconomizer | Learns repo facts and trims unused tools to save tokens | [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) |
| token-saving-mods (9) | input-router, cache-clock, handoff, research-router and others | Ben AI ([benai.co](https://www.benai.co)) |
| secret-box | Puts API keys into .env without them entering the chat | [ray-amjad/claude-code-mods](https://github.com/ray-amjad/claude-code-mods) |
| time-machine | Session history | [midudev/better-claude](https://github.com/midudev/better-claude) |
| cloudflare | Deploying sites (off by default) | [cloudflare/skills](https://github.com/cloudflare/skills) |
| progress-bar | Progress bar with a time estimate for long commands | source not found |
| prompt-enhancer | Enhance button next to Send that rewrites the prompt | source not found |

## Connectors

Google Docs, Sheets, Slides and Drive, Excalidraw, Supadata (video transcripts), Claude Docs, Awwwards MCP, VoiceStudio (local audio).

## Built into Claude

Also used, no install needed: `/code-review`, `/security-review`, `/simplify`, `/loop`, `/schedule`, docs, docx, pdf, pptx, xlsx, deep-research, dataviz, skill-creator.

## Prompts (`prompts/`)

| Prompt | What it does |
|---|---|
| stupidity-checker | Editor review of a draft: facts, credibility, gaps, and "Ready to go" if nothing is wrong |
| prompt-creator | Rewrites a rough prompt into a structured one |
| rubric-creator | Has the model score its own answer against a rubric before replying |

## Licence

MIT for the prompts in this repo. Everything linked above keeps its own licence at its source.
