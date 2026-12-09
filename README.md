# Rustin Partow

**Researcher · Ph.D. Economist & ML Engineer · San Francisco**

I love **decentralized markets and systems** because of how the information is spread out: each person sees only a minimal slice of it, and I find that genuinely beautiful. Part of me hopes Hayek’s conjecture about the limits of information aggregation is true, and that even as AI makes computation dramatically cheaper, decentralization stays valuable, because it is more beautiful and more democratic.

[qrunch.app](https://qrunch.app) · [Research & CV](https://rustinpartow.github.io) · [rustin@qrunch.app](mailto:rustin@qrunch.app)

---

### Current Exploration: [Qrunch](https://qrunch.app)

Every AI product cold-starts you from a blank text box or traps your taste inside an ad-driven feed. **Qrunch** is an early exploration into preference infrastructure for decentralized agentic commerce: learning a user's taste quickly and serving that understanding to any agent or application as a portable, user-revocable profile.

- **Dual-Approach Preference Engine**: Combines **True Thompson Sampling** over lazy-cached item embeddings (sampling directly from the multivariate Gaussian posterior, not adding heuristic noise) with **LLM-generated concrete scenarios** engineered for **<2-second** gut-reaction choices.
- **Information Gain Optimization**: Selects the next question by maximizing expected entropy reduction (`IG = H(before) - E[H(after)]`) across a **6,176-dimensional Dirichlet posterior**.
- **Portable Provider API**: Decouples preference learning from application logic via scoped, revocable versioned snapshots—powering **Kitchen** (pantry & meal planning) and **YES** (reciprocal matching & venues).

---

### How I Use Agents

I don't use AI as an autocomplete sidebar—I operate a **multi-model, multi-lane autonomous engineering organization** (`Claude Code`, `Codex`, `Gemini`, and `MoltyCoder`) with **Linear** as the single work queue:

| Layer | How It Works |
| :--- | :--- |
| **Management** | A **Chief of Staff** agent triages decisions into checkbox Action Cards; a **COO** agent monitors lane utilization, throughput, incidents, and routing every 15 minutes. |
| **Execution Lanes** | Cloud routines and Codex cloud lanes handle isolated implementation & PRs; a local Mac lane handles browser verification, hardware, and production deploy gates. |
| **Quality Gate** | **Cross-family independent review**—every builder PR must be reviewed by a model from a *different* family before merge. |
| **Eval Harnesses** | Built `benchmarks` (`paragraphbench`, `onepagerbench` against a shared pitfall taxonomy) and `clip-foundry` (keyboard-first human-in-the-loop scoring for generated MIDI). |

---

### Career & Research

My throughline is **matching, market design, and structural ML under private information**:

- **Independent Research & Exploration, Qrunch** *(Current)* — Active preference elicitation and adaptive modeling for decentralized agentic commerce.
- **Machine Learning Engineer, Mercor** *(Jan–Oct 2026)* — Worked across AI-powered talent matching, marketplace economics, and product engineering; helped establish a marketplace-focused team spanning pricing, incentives, matching, experimentation, and measurement science.
- **Staff Economist & ML Engineer, Instacart** *(2021–)* — Marketplace economics, paid marketing optimization, and adaptive experimentation systems.
- **Data Scientist / Economist, Uber** *(2020 – 2021)* — Dynamic structural modeling for supply-lever allocation, retention signal extraction from noisy time-series data, and Rides/Eats shared supply optimization.
- **Ph.D. Economics, UCLA** *(2020)* — Dissertation on *Matching, Reallocation, and Retention in Labor Markets* (advised by Maurizio Mazzocco & Moshe Buchinsky). Working papers: *The Inverted Job Ladder in Skilled Professions* and *Collusive Capacity in Dynamic Oligopoly*.
- **Earlier**: Economic Consultant at **Bates White LLC** *(2011–2013)* · M.A. Economics, **UT Austin** *(2013)* · Dual B.S. Mathematics & Economics, **George Washington University** *(2011)*.

---

### Interests & Side Quests

- **AI + Music Production**: [`noodle_music`](https://github.com/rustinpartow/noodle_music) (sketches to charts to mastered audio in one session) · [`ableton-mcp-claude-code-setup`](https://github.com/rustinpartow/ableton-mcp-claude-code-setup) (MCP server wiring for Ableton Live on macOS) · MIDI auditioning & human scoring (`clip-foundry`).
- **Semantic Search & Civic Tech**: [`semantic-house-search`](https://github.com/rustinpartow/semantic-house-search) (free-form natural-language real estate search) · [`brisbane-ballot-guide`](https://github.com/rustinpartow/brisbane-ballot-guide) (independent local ballot guide & voting worksheet).
- **Causal ML & Developer Tooling**: [`causalml`](https://github.com/rustinpartow/causalml) · [`xpresso`](https://github.com/rustinpartow/xpresso) · [`cursor-rules-generic`](https://github.com/rustinpartow/cursor-rules-generic).

---

*Exploring preference infrastructure for decentralized agentic commerce in San Francisco · [rustin@qrunch.app](mailto:rustin@qrunch.app)*
