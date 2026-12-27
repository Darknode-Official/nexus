# Changelog

## Unreleased (after 2.2.0)

October 2026:
- Twelve subsystems under `src/`: tokensave, codegraph, sectools, perf, patch, lsp,
  retrieval, refactor, testintel, repomap, editformat and shellplan. All are exported
  from `index.js` and covered by `npm test`.
- Terminal design system in `src/ui/`, with an environment matrix and committed
  render evidence.
- Hard budget limits, command allowlist with a destructive-action gate, loop
  detection, cost ledger, interruption states and local-model preflight.
- Autocorrect module: an optional prompt cleanup that spends no tokens.
- Measurement harnesses in `bench/` and a claim audit in `CLAIMS.md`; the flat cost
  saver figure was withdrawn.
- Exact list prices per model.

September 2026:
- Darknode AI as a local engine. The Codex parser no longer counts cached input
  tokens twice.

## 2.2.0 — 2026-09-07
- Security knowledge base, threat modeler, vulnerability scanner, attack planner,
  CTF assistant, report generator and compliance modules.
- Learning engine and the Darknode AI layer.

## 2.1.0 — 2026-09-07
- Project pipelines, NXP (Nexus Extension Protocol), 3D modeler, thought stream,
  ghost agents and time travel.

## 2.0.0 — The Agentic Platform Release

### Revolutionary Systems
- **Metacognition Engine** — confidence estimation, stuck detection, cognitive load monitoring, knowledge boundary awareness
- **Skill Forge** — emergent tool creation from successful action sequences (based on Voyager research)
- **World Model** — simulate changes before executing, impact prediction, counterfactual reasoning
- **Deep Memory** — three-tier cognitive architecture (working + episodic + semantic), Ebbinghaus decay, memory consolidation
- **Verification Engine** — the key research finding: external verification beats self-assessment, always

### AI Intelligence
- **Prompt Intelligence Engine** — attention-optimal structuring (primacy/recency zones), 5 CoT strategies, tool description optimization, context window packing, hierarchical compression
- **MCP Bridge** — full JSON-RPC 2.0 client implementing the 2025-06-18 MCP spec
- **Intent Router** — classifies user messages, routes to optimal handler
- **Reasoning Engine** — 4 structured thinking modes (analyze, debug, design, decide)
- **Adaptive Learner** — per-project pattern learning, correction tracking, style detection

### Planning & Execution
- **Agentic Planner** — dependency-aware task graphs with parallel execution
- **Multi-Agent Orchestrator** — fan-out, debate, pipeline, review-loop patterns
- **Cowork Engine** — intelligent model delegation (easy→cheap, hard→strong)
- **Workspace Intelligence** — auto-detect language, framework, test runner, conventions
- **Secure Sandbox** — command validation, blocked patterns, audit trail
- **Codemod Engine** — rename symbols, update imports, extract functions, rollback

### Quality & Ops
- **Self-Evaluation** — grades output against quality criteria, auto-retries
- **Error Recovery** — classify errors → escalate through retry strategies
- **Code Actions** — doc gen, dead code, security scan, complexity analysis, API endpoints
- **Git Intelligence** — ownership, velocity, merge risk, semantic commits
- **Agent Telemetry** — performance tracking across engines and intents
- **Plugin System** — custom tools, commands, hooks, intents, templates

### Infrastructure
- 8 AI engines: Claude, Gemini, Codex, OpenCode, Aider, Ollama, any OpenAI-compat, Anthropic API
- 25+ MCP servers, 6 bundled by default
- Comprehensive test suite (93 tests across 14 suites)
- CI pipeline (GitHub Actions, Node 18/20/22)
- Unified API surface (index.js)

### Stats
- 46 modules, 7,387 lines
- 93 tests, 0 failures
- Research grounding: 30+ papers (Reflexion, LATS, Voyager, MemGPT, Generative Agents, LLMLingua, and more)

## 1.0.0 — Initial Engine
- Engine registry (Claude, Gemini, Codex, OpenCode, Aider, Ollama)
- Local Ollama tool loop
- MCP catalog (25 servers)
- Memory, tools, loop, parsers, pricing, codestats, deps, envaudit, todos, changelog, costsave, bgjobs, review
