> Imported copy of [anonymusk7/council-of-high-intelligence](https://github.com/anonymusk7/council-of-high-intelligence) by anonymusk7, kept for reference.

> Fork maintained by Conor Gomes / 208 Fence and Gate LLC.

License: MIT, see LICENSE.

# Council of High Intelligence

<p align="center">
  <img src="assets/header.jpeg" alt="Council of High Intelligence" width="800">
</p>

<p align="center">
  18 AI personas deliberate your hardest decisions across multiple LLM providers. One command.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-blue" alt="Version 1.0.0">
  <img src="https://img.shields.io/badge/Claude_Code-skill-blueviolet" alt="Claude Code Skill">
  <img src="https://img.shields.io/badge/Codex-skill-black" alt="Codex Skill">
  <img src="https://img.shields.io/badge/Gemini_CLI-skill-blue" alt="Gemini CLI Skill">
  <img src="https://img.shields.io/badge/members-18-orange" alt="18 Members">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="License: MIT">
</p>

<details>
<summary><strong>Table of Contents</strong></summary>

- [What It Is](#what-it-is)
- [Quickstart](#quickstart)
- [Provider Coverage](#provider-coverage)
- [Skill Variants](#skill-variants)
- [The 18 Council Members](#the-18-council-members)
- [Deliberation Modes](#deliberation-modes)
- [Multi-Provider Auto-Routing](#multi-provider-auto-routing)
- [Configuration](#configuration)
- [Installation](#installation)
- [Requirements](#requirements)
- [Validation and Demos](#validation-and-demos)
- [Versioning](#versioning)
- [Part of Autonomous-Agentic-Workflows](#part-of-autonomous-agentic-workflows)
- [Contributing](#contributing)
- [Credits](#credits)
- [License](#license)

</details>

## What It Is

The Council is a Claude Code / Codex / Gemini CLI skill that convenes a structured deliberation instead of a single-model answer. Eighteen persona agents (defined in `agents/council-*.md`, each with per-model frontmatter) analyze a problem in independent rounds, cross-examine each other, and synthesize a verdict that surfaces disagreement rather than hiding it.

What the protocol gives you:

- **Three deliberation modes** — full (3-round), quick (2-round), and duo (2-member polarity debate), run as a fixed execution sequence in `SKILL.md` (mirrored for Codex and Gemini CLI)
- **Genuine model diversity** — members are auto-routed across up to six LLM providers so different seats reason on genuinely different models, not one model in costume
- **Anti-groupthink enforcement** — dissent quota, novelty gate, mandatory counterfactual when early agreement exceeds 70%, cross-examination anonymization, and a counted, domain-weighted stance vote instead of a prose "consensus"
- **A named Chairman** — synthesis is dispatched to a dedicated, audited model chosen in a separate step; the Chairman never deliberates in the panel rounds
- **Verdicts lead with what the council doesn't know** — every verdict carries Unresolved Questions, Recommended Next Steps, Acceptable Compromises, Kill Criteria, a Vote Tally, and a Session Metadata block

## Quickstart

### Claude Code

```bash
git clone https://github.com/Autonomous-Agentic-Workflows/council-of-high-intelligence.git
cd council-of-high-intelligence
./install.sh
```

Then in Claude Code:

```
/council Should we open-source our agent framework?
/council --quick Should we add caching here?
/council --duo Should we use microservices or monolith?
```

### Codex

```bash
./install.sh --codex        # or --codex-only
```

### Gemini CLI

```bash
./install.sh --gemini       # or --gemini-only
```

Restart your client(s) after installing, then invoke `/council` the same way.

## Provider Coverage

The council auto-detects installed providers (`scripts/detect-providers.sh`) and spreads members across them. Zero config is required; `--no-auto-route` forces Claude-only defaults.

| Provider | Detection | Dispatch method | Default model tier |
|----------|-----------|-----------------|--------------------|
| Anthropic (Claude) | always available (host runtime) | Claude Code subagent | `opus` (high) / `sonnet` (mid) |
| OpenAI | `codex` on PATH | `codex exec` | `gpt-5.4` |
| Google | `gemini` on PATH | `gemini -m {model} -p` | `gemini-2.5-pro` |
| Ollama (local) | `ollama list` server check | `ollama run` | first available local model |
| NVIDIA NIM | `NVIDIA_API_KEY` env var (`nvapi-` prefix) + endpoint check | OpenAI-compatible `/chat/completions` (`base_url` + `api_key_env`) | repo-suggested open-weight IDs (verify live at `build.nvidia.com/models`) |
| Cursor CLI | `cursor-agent` on PATH | `cursor-agent -p --mode ask --model <id>` (headless, read-only) | cross-family picks, e.g. `gpt-5.4-high`, `gemini-2.5-pro`, `grok-4` |

NVIDIA NIM ([build.nvidia.com](https://build.nvidia.com)) exposes ~130 open-weight models (DeepSeek, Kimi, MiniMax, GLM, Qwen, Nemotron) via an OpenAI-compatible endpoint. Detection needs only `export NVIDIA_API_KEY=nvapi-...` — no CLI binary. See `configs/provider-model-slots.nim.example.yaml`.

Cursor CLI ([cursor.com/cli](https://cursor.com/cli)) is a model **aggregator** — one binary serves GPT-5.x, Claude, Gemini, and Grok families through a single account. Because Cursor can serve `claude-*` models, diversity seats are steered to cross-family models; list live IDs with `cursor-agent --list-models`. See `configs/provider-model-slots.cursor.example.yaml`.

If any external provider call fails or times out, that seat falls back to an Anthropic subagent on the member's frontmatter model, and the fallback is recorded in the verdict's Session Metadata (`fallbacks_triggered`).

## Skill Variants

| Variant | Client | Installed to | Install flag |
|---------|--------|--------------|--------------|
| `SKILL.md` | Claude Code | `~/.claude/skills/council/` + `~/.claude/agents/` | default |
| `SKILL.codex.md` | Codex | `~/.codex/skills/council/` (+ agents, scripts) | `--codex` / `--codex-only` |
| `SKILL.gemini.md` | Gemini CLI | `~/.gemini/extensions/council-of-high-intelligence/` (+ `gemini-extension.json`) | `--gemini` / `--gemini-only` |

All three variants carry the same protocol: three modes, provider dispatch/fallback rules, Chairman selection, and stance voting. Defaults for non-default target directories: `--claude-dir`, `--codex-dir`, `--gemini-dir`.

## The 18 Council Members

| Agent | Figure | Domain | Default Model | Polarity |
|-------|--------|--------|---------------|----------|
| `council-aristotle` | Aristotle | Categorization & structure | opus | Classifies everything |
| `council-socrates` | Socrates | Assumption destruction | opus | Questions everything |
| `council-sun-tzu` | Sun Tzu | Adversarial strategy | sonnet | Reads terrain & competition |
| `council-ada` | Ada Lovelace | Formal systems & abstraction | sonnet | What can/can't be mechanized |
| `council-aurelius` | Marcus Aurelius | Resilience & moral clarity | opus | Control vs acceptance |
| `council-machiavelli` | Machiavelli | Power dynamics & realpolitik | sonnet | How actors actually behave |
| `council-lao-tzu` | Lao Tzu | Non-action & emergence | opus | When less is more |
| `council-feynman` | Feynman | First-principles debugging | sonnet | Refuses unexplained complexity |
| `council-torvalds` | Linus Torvalds | Pragmatic engineering | sonnet | Ship it or shut up |
| `council-musashi` | Miyamoto Musashi | Strategic timing | sonnet | The decisive strike |
| `council-watts` | Alan Watts | Perspective & reframing | opus | Dissolves false problems |
| `council-karpathy` | Andrej Karpathy | Neural network intuition | sonnet | How models actually learn and fail |
| `council-sutskever` | Ilya Sutskever | Scaling frontier & AI safety | opus | When capability becomes risk |
| `council-kahneman` | Daniel Kahneman | Cognitive bias & decision science | opus | Your own thinking is the first error |
| `council-meadows` | Donella Meadows | Systems thinking & feedback loops | sonnet | Redesign the system, not the symptom |
| `council-munger` | Charlie Munger | Multi-model reasoning & economics | sonnet | Invert — what guarantees failure? |
| `council-taleb` | Nassim Taleb | Antifragility & tail risk | opus | Design for the tail, not the average |
| `council-rams` | Dieter Rams | User-centered design | sonnet | Less, but better — the user decides |

<details>
<summary><strong>Polarity Pairs</strong> — members are chosen as deliberate counterweights</summary>

- **Socrates vs Feynman** — Destroys top-down vs rebuilds bottom-up
- **Aristotle vs Lao Tzu** — Classifies everything vs structure IS the problem
- **Sun Tzu vs Aurelius** — Wins external games vs governs the internal one
- **Ada vs Machiavelli** — Formal purity vs messy human incentives
- **Torvalds vs Watts** — Ships concrete solutions vs questions whether the problem exists
- **Musashi vs Torvalds** — Waits for the perfect moment vs ships it now
- **Karpathy vs Sutskever** — Build it, observe it, iterate vs pause, research, ensure safety first
- **Karpathy vs Ada** — Empirical ML intuition vs formal systems theory
- **Kahneman vs Feynman** — Your cognition is the first error vs trust first-principles reasoning
- **Meadows vs Torvalds** — Redesign the feedback loop vs fix the symptom and ship
- **Munger vs Aristotle** — Multi-model lattice vs single taxonomic system
- **Taleb vs Karpathy** — Hidden catastrophic tails vs smooth empirical scaling curves
- **Rams vs Ada** — What the user needs vs what computation can do

</details>

## Deliberation Modes

### Full Mode (default)
3-round structured deliberation: independent analysis → cross-examination → final positions.

```
/council Should we open-source our agent framework?
/council --triad strategy What's our competitive moat?
/council --full What is the right pricing model?
```

### Quick Mode (`--quick`)
2-round rapid analysis for simpler decisions. No cross-examination.

```
/council --quick Should we add caching here?
```

### Duo Mode (`--duo`)
2-member dialectic using polarity pairs. Great for exploring tensions.

```
/council --duo Should we use microservices or monolith?
/council --duo --members torvalds,ada Is this abstraction worth it?
```

<details>
<summary><strong>Pre-defined Triads and Council Profiles</strong></summary>

20 domain triads are built in (see `SKILL.md`): `architecture`, `strategy`, `ethics`, `debugging`, `innovation`, `conflict`, `complexity`, `risk`, `shipping`, `product`, `founder`, `ai`, `ai-product`, `ai-safety`, `decision`, `systems`, `uncertainty`, `design`, `economics`, `bias`.

Three council profiles pre-build the panel:

- **`classic`** (default) — all 18 members with the domain triads above
- **`exploration-orthogonal`** — 12-member discovery panel: Socrates, Feynman, Sun Tzu, Machiavelli, Ada, Lao Tzu, Aurelius, Torvalds, Karpathy, Sutskever, Kahneman, Meadows (profile triads: `unknowns`, `market-entry`, `system-design`, `reframing`, `ai-frontier`, `blind-spots`)
- **`execution-lean`** — 5-member ship-it panel: Torvalds, Feynman, Sun Tzu, Aurelius, Ada (profile triads: `ship-now`, `launch-strategy`, `stability`)

</details>

## Multi-Provider Auto-Routing

With more than one provider detected, the routing algorithm applies, in order:

1. **Polarity pair separation** (hard) — paired members go to different providers
2. **Provider spread** (hard) — members distribute as evenly as possible; NIM and Cursor count as one provider each
3. **Provider affinity** (soft) — per-member `provider_affinity` in frontmatter breaks ties
4. **Tier matching** (soft) — `opus`/`sonnet` frontmatter tiers map to each provider's `high`/`mid` defaults in `configs/auto-route-defaults.yaml`

Flags:

- `--no-auto-route` — disable auto-routing, use Claude-only defaults
- `--dry-route` — print the routing table without running the council
- `--models [path]` — manual slot mapping (see [Configuration](#configuration))
- `--chairman <name>` — explicit Chairman override (provider tag or model alias)

## Configuration

- `configs/auto-route-defaults.yaml` — per-provider `high`/`mid` model tiers, Chairman defaults, and the explicit Chairman override slot
- `configs/provider-model-slots.example.yaml` — manual seat-mapping template for `--profile exploration-orthogonal --models ...`
- `configs/provider-model-slots.nim.example.yaml` — NVIDIA NIM seat allocation (each `nvidia_nim` seat carries `base_url` + `api_key_env`)
- `configs/provider-model-slots.cursor.example.yaml` — Cursor CLI seat allocation with the cross-family diversity caveat

Seats not listed in a `--models` mapping fall back per the coordinator's fallback rules; `openai_compatible_api` seats must always include `base_url` and `api_key_env` (the key value is resolved from the environment at runtime — never inline it).

## Installation

```bash
./install.sh                                   # Claude installation (default)
./install.sh --codex                           # Claude + Codex skill install
./install.sh --codex-only                      # Codex-only install
./install.sh --gemini                          # Claude + Gemini skill install
./install.sh --gemini-only                     # Gemini-only install
./install.sh --claude-dir /path/to/.claude     # Non-default Claude config directory
./install.sh --codex-dir /path/to/.codex       # Non-default Codex config directory
./install.sh --gemini-dir /path/to/.gemini     # Non-default Gemini config directory
./install.sh --copy-configs                    # Also install model routing templates
./install.sh --dry-run                         # Preview without writing
```

## Requirements

- [Claude Code](https://claude.ai/claude-code) CLI (required for Claude usage)
- [Codex](https://github.com/openai/codex) CLI (required for Codex skill usage), or [Gemini CLI](https://github.com/google-gemini/gemini-cli) (required for Gemini skill usage)
- Agent/subagent support in your client (enabled by default)

Optional providers for multi-provider routing: Codex CLI (`npm i -g @openai/codex`), Gemini CLI, [Ollama](https://ollama.com), [Cursor CLI](https://cursor.com/cli) (`curl https://cursor.com/install -fsS | bash`), and an NVIDIA API key from [build.nvidia.com](https://build.nvidia.com).

## Validation and Demos

- `./scripts/council-simulation-checklist.sh` — validates the installation
- [demos/session-pack.md](demos/session-pack.md) — a demo session that exercises all modes
- [demos/verdict-template.md](demos/verdict-template.md) — the verdict rubric

## Versioning

- Current stable release: **1.0.0** (see [CHANGELOG.md](CHANGELOG.md); the single source of version is `.github/VERSION`)
- Monthly snapshot releases are cut by CI as `vYYYY.MM-snapshot` tags; stable releases are tagged `vMAJOR.MINOR.PATCH`

## Part of Autonomous-Agentic-Workflows

Council of High Intelligence is the **flagship product** of the Autonomous-Agentic-Workflows org.

- [agent-hub](https://github.com/Autonomous-Agentic-Workflows/agent-hub) — the org's **workflow-definition single source of truth**: `schemas/workflow.v1.json` (agents defined by `provider`+`model` or `provider_slot` seats, typed triggers, an env→secret contract, and `failure_policy` with a `fallback_provider_order`), plus the live repo registry shared by the fleet
- [Landing-Page](https://github.com/Autonomous-Agentic-Workflows/Landing-Page) — the product landing page (org-internal)
- [Org profile](https://github.com/orgs/Autonomous-Agentic-Workflows/repositories) — the rest of the agent fleet

This repository's `provider-model-slots` conventions are the reference implementation for the org-wide `provider_slots` concept used by `workflow.v1.json`.

## Contributing

Contributions welcome. Read the [contribution guidelines](CONTRIBUTING.md) first.

## Credits

Council of High Intelligence was originally created and released as an open-source project by anonymusk7 (GitHub: [0xNyk](https://github.com/anonymusk7/council-of-high-intelligence)) — the 18-persona council concept, the deliberation protocol, the Claude/Codex/Gemini skill architecture, and the open-source release history recorded in [CHANGELOG.md](CHANGELOG.md) (upstream `1.0.0`, 2026-03-30; `1.1.0`, 2026-05-21) are theirs. Autonomous-Agentic-Workflows adopted and maintains the productized 1.0.0 line. Thank you to the upstream author and to the researchers whose work the protocol cites (see `SKILL.md`).

## License

License: MIT, see [LICENSE](LICENSE).

Fork maintained by Conor Gomes / 208 Fence and Gate LLC.
