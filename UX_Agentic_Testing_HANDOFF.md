# UX_Agentic_Testing — handoff brief

Hand this file to a fresh Claude Code session started in
`C:\Users\Richard\Desktop\UX_Agentic_Testing` (Windows, user's own PC, Figma connector available).
It captures everything decided in the planning session so the new session can start building without re-deriving it.

**First message to give the new session:**
> Read UX_Agentic_Testing_HANDOFF.md fully, then do section 10 ("First actions"). Ask me before anything outward-facing (GitHub, pushing, overwriting files).

---

## 1. Who and what

- The user is a **UX designer for games**. They want full control over the look and feel of UI, and they test the *feel* of prototypes themselves ("internal testing"): does the experience match what they intend as a designer?
- The idea comes from a talk at **GDA CZ** by **Tom Tramita**, "Beyond the Interface" (slides "Sub-Agents" and "Skills"). The user also has notes from the talk: a Midjourney `/Imagine` workshop, and "after `/Document` → into Figma".
- Goal: build this as a **reusable template/base** that the user copies for every future game project. The project/folder name is **UX_Agentic_Testing**.

## 2. What the slides show (transcribed)

**Slide "Sub-Agents"** — `Idea → Map →` a big box owned by the **UX Governance Sub-Agent** containing:
Styles Library (appears twice on the slide — probably a typo or two different things, e.g. visual style vs UI style), Tone of Voice, Art Direction Pillars, …, **Components Library**, **Patterns Library**, UX Flows & Interactions, Data Design, Life Cycles, …
Below it, a box "+ Code Base Knowledge" owned by the **Code Base Sub-Agent**.

Arrows: the Map feeds the Styles / Components / Patterns libraries. Those three feed the **Prototyping Sub-Agent** (`Core Prototype → Feature Prototype`). The prototype output goes to the **Documentarist Sub-Agent**, whose two arrows point back into the Components Library and Patterns Library. So the libraries grow from what was actually built.

**Slide "Skills"** — a **Design Harness Agent (Orchestrator)** with four sub-agents:

| Sub-agent | Slash skills |
|---|---|
| UX Governance | `/Rule`, `/Component`, `/Pattern` |
| Code Base | `/Check` |
| Prototyping | `/Imagine`, `/Play`, `/Remember` |
| Documentarist | `/Start`, `/Update`, `/Document` |

The slides name the skills but do not define them. Section 8 is **my interpretation** — the user should correct it from their talk notes.

## 3. Decisions already made with the user

- **Figma is required**, not optional. It is where the user shapes visuals and positions. Markdown alone is not acceptable; markdown is only a thin rules layer agents can read.
- **No Midjourney.** The user doesn't have it. `/Imagine` should generate playable HTML variants directly (image generation only for art assets, if at all).
- **Round trip is the core:** HTML prototype → pushed 1:1 to Figma → user tweaks look/position/shape → changes pulled back into the HTML → user plays again.
- Figma is source of truth for **look and layout**. Code is source of truth for **behavior**.
- Local git repo (not synced by OneDrive). User chose `C:\Users\Richard\Desktop\UX_Agentic_Testing`. If that path turns out to be OneDrive-synced, warn the user: `.git` and `node_modules` inside a synced folder cause conflicts.
- It is a **template**: reusable parts must stay free of project-specific values (no game name, no Figma file key inside agents/skills).
- **Scope: native HTML + Figma only.** The purpose is to prototype and test UX/UI in HTML and Figma. The game engine is irrelevant here: nothing in this template depends on, asks about, or checks against an engine.
- Do **not** create a GitHub repo, push, or open PRs unless the user explicitly asks. Don't commit unless asked.

## 4. The loop

```
Idea → Map → libraries (styles/components/patterns in Figma + thin rules in project/*.md)
      → /Imagine  (playable HTML variants, library tokens only)
      → /Push     (HTML → Figma, static snapshot per state)
      → user tweaks in Figma
      → /Pull     (Figma diff → patch existing HTML, never regenerate)
      → /Play     (user tests feel)  → /Remember (decisions)
      → /Document (proven component/pattern → library in Figma + md)
      → repeat
```

`/Push` and `/Pull` are **not on the slides**. They are additions required by the user's workflow.

## 5. Figma connector facts (from the tool descriptions — not yet tested end to end)

The Figma MCP server's own rules (follow them):
- Once the file key is known, call `create_session` (file key + short task description) **before** other file tools; reuse the returned UUID as `sessionId`.
- Load the matching skill before these tools: `figma-use` before `use_figma`; `figma-design-to-code` before `get_design_context`; `figma-create-new-file` before `create_new_file`.
- Generate one fresh `promptId` UUID per user prompt that imports code into Figma and pass it to every import call for that prompt.

| Direction | Tool | Behavior | Catches |
|---|---|---|---|
| HTML → Figma | `html_to_figma` | Converts a **self-contained** HTML document into pixel-accurate editable layers. POST the HTML to the returned single-use URL (`Content-Type: text/html`); the response has the file URL and created node IDs. `cssSelector` makes each matched element its own frame (max 20 per call). Max 50 MB. | Plain layers only — **no design-system components or variables linked**. Does **not** run the app: static snapshots only. External resources are not fetched: inline CSS, images as base64. Only `/design/` files. |
| Figma → HTML | `get_design_context` (+ `get_variable_defs`, `get_metadata`, `get_screenshot`) | Returns reference code, screenshot and metadata for a node; `get_variable_defs` returns variables (color, spacing, font). | It is **reference code to adapt**, not an export. |
| Write/edit in Figma | `use_figma`, `search_design_system`, `create_new_file` | Create/modify nodes, bind variables, build components. | Needs the `figma-use` skill loaded first. |

`send_code_to_figma` imports a runnable app into a Figma Code layer / Make file — **not** editable native layers, so it does **not** fit the tweak-in-Figma workflow. Don't use it for this.

## 6. Round-trip rules (write these into `conventions/roundtrip.md`)

1. **Patch, don't regenerate.** On `/Pull`, read the Figma node, compare with the existing HTML/CSS, and change only the properties that differ (position, size, color, radius, text). Preserve all JS/behavior.
2. **Stable identity.** Every HTML element that can be edited gets `data-id="hud/health-bar"`, equal to the Figma layer name. Keep `project/idmap.json` mapping `data-id` ↔ Figma node ID (the node IDs come back from `html_to_figma`). If the user renames layers, use the map instead of guessing.
3. **Tokens.** After the first push, bind colors/spacing/type to Figma variables (via `use_figma`), because `html_to_figma` does not link them. Mirror them as CSS custom properties; `get_variable_defs` is the bridge.
4. **Layout model.** Figma auto layout ↔ flexbox/grid. Absolute elements ↔ `position:absolute` with an **anchor convention** (top-left, bottom-center, etc.) inside a **fixed design frame** (e.g. 1920×1080, to be confirmed). Nudges in Figma become anchored offsets, not resolution-specific pixels.
5. **States are frames.** Each UI state (full health, low health, menu open…) is its own static HTML snapshot → its own Figma frame. Keep the state list in `project/states.md`. Behavior/animation stays in HTML.
6. **Expect drift** in blur, glow, gradients, filters and fonts. The pilot must record exactly what drifts, and `roundtrip.md` should list "safe" vs "risky" CSS.

## 7. Template layout

```
UX_Agentic_Testing/
├── CLAUDE.md                  # orchestrator instructions + pointer to conventions (reusable)
├── .claude/
│   ├── agents/                # ux-governance, codebase, prototyper, documentarist (reusable)
│   └── skills/                # Rule, Component, Pattern, Check, Imagine, Play, Remember,
│                              # Start, Update, Document, Push, Pull (reusable)
├── conventions/
│   └── roundtrip.md           # section 6 above (reusable)
├── project/                   # filled in per project
│   ├── map.md  tone.md  art-pillars.md  flows.md  states.md  decisions.md
│   ├── figma.json             # Figma file key, page names, variable ↔ CSS token map
│   └── idmap.json             # data-id ↔ Figma node ID
├── prototypes/                # HTML prototypes
└── exports/                   # screenshots, test notes (optional)
```

Template rule: agents/skills read `project/` and `figma.json`; they never contain project-specific values.
Suggested Figma base file per project (duplicated for each project): pages **Styles**, **Components**, **Patterns**, **Screens**.

## 8. Draft skill specs (my interpretation — to be confirmed by the user)

| Skill | Owner | What it does |
|---|---|---|
| `/Start` | Documentarist | Initialise a project from the template: ask game name, genre, input/screen type (e.g. PC, mobile, controller), design resolution, Figma file; fill `project/*` and `figma.json`. |
| `/Update` | Documentarist | Sync docs after changes: refresh `project/*.md`, `idmap.json`, `states.md` from the current prototype and Figma. |
| `/Document` | Documentarist | Promote a proven component/pattern: write its spec (purpose, anatomy, states, variants, tokens, do/don't, source prototype) to the md library **and** build it in the Figma Components/Patterns page via `use_figma`. |
| `/Rule` | UX Governance | Add/change a rule (style, tone, art pillar, flow) with rationale; flag conflicts with existing rules. |
| `/Component` | UX Governance | Define or look up a component in the library. |
| `/Pattern` | UX Governance | Define or look up a pattern (composition of components, e.g. reward popup). |
| `/Check` | Code Base | Verify a prototype against the prototype codebase (the native HTML/CSS/JS) and the rules: reuse of existing components, unique `data-id`s, token usage, round-trip conventions. Report violations. |
| `/Imagine` | Prototyping | From the Map + libraries + a feature request, produce 2–3 playable HTML variants using only library tokens/components. No Midjourney. |
| `/Play` | Prototyping | Open the prototype for a test round and capture the user's feel notes in a structured way (timing, spacing, hierarchy, readability). |
| `/Remember` | Prototyping | Log decisions and findings to `project/decisions.md` (date, version, what changed, why) so rejected ideas aren't repeated. |
| `/Push` *(addition)* | Prototyping, verified by Code Base | HTML snapshots → Figma via `html_to_figma`; record node IDs in `idmap.json`; bind tokens. |
| `/Pull` *(addition)* | Prototyping, verified by Code Base | Read Figma changes and patch the existing HTML per section 6. |

## 9. Pilot (do this before polishing the agents)

Pick **one screen** (HUD or inventory) and run one full round trip:
1. `/Start` with minimal tokens.
2. `/Imagine` → one HTML prototype with `data-id`s.
3. `/Push` → Figma; compare screenshot vs. HTML and note what didn't come across.
4. User tweaks in Figma (move, recolor, resize, edit text).
5. `/Pull` → patch the HTML.
6. User plays it.
7. Write the **drift list** (what changed that shouldn't have, what didn't change that should have) into `conventions/roundtrip.md`.

Success = changed properties applied exactly, JS behavior intact, untouched properties untouched, drift list written.

## 10. First actions for the new session

1. Confirm the working directory is `C:\Users\Richard\Desktop\UX_Agentic_Testing` and whether it sits inside a OneDrive-synced location. `git init` only if it isn't already a repo.
2. Check Figma access (e.g. `whoami`) and which Figma skills/tools are available in this environment.
3. Ask the user the open questions in section 11.
4. Scaffold the tree from section 7 (empty-but-documented files; write `CLAUDE.md` and `conventions/roundtrip.md` first).
5. Run the pilot from section 9.

## 11. Open questions for the user

- Design frame size, and input/screen type (PC, mobile, controller)? (The game engine is out of scope.)
- A Figma **design** file URL (`/design/…`) to push into, or create a new one?
- Fonts to use (they must be embeddable/available for the Figma import to look right).
- The user's notes from the talk — especially what the slide skills actually do, and what the duplicate "Styles Library" means.
- Template distribution later: GitHub template repo (private), user-level `~/.claude` install, or a plugin? **Do not create anything on GitHub until the user asks.**
