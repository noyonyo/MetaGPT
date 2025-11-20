# MetaGPT Architecture Companion

This document summarizes how the MetaGPT repository is organized, which components drive the multi-agent workflow, and how to extend or run it locally. Pair it with the Mermaid diagram in `GPT/architecture.mmd` for a visual map of the system.

## Overview
- **Purpose**: orchestrate role-playing LLM agents (product, architect, engineering, QA, analyst) that turn a plain-language request into a complete software repo, document set, or experiment.
- **Core runtime**: the `metagpt` package; CLI entrypoints live in `metagpt/software_company.py`.
- **Key ideas**: Standard Operating Procedures (SOPs) encoded as `Action`s, reusable `Role`s with persistent `Memory`, pluggable `Environment`s, and configurable multi-provider LLM backends.

## Architecture at a Glance
- See `GPT/architecture.mmd` for the Mermaid graph depicting the main subsystems and data flows.
- Runtime loop:
  1. The Typer CLI or Python API (`metagpt/software_company.generate_repo`) instantiates a shared `Context`.
  2. The `Context` loads `config/config2.yaml`, sets up the `CostManager`, and builds LLM providers through `metagpt/provider/llm_provider_registry.py`.
  3. A `Team` (`metagpt/team.py`) hires predefined `Role`s and binds them to an `Environment` (default `MGXEnv`).
  4. `Environment` (`metagpt/environment/*`) acts as the message bus plus execution sandbox, persisting history into `metagpt/memory`.
  5. Each `Role` (`metagpt/roles/*`) executes ordered `Action`s (`metagpt/actions/*`) that encapsulate SOP prompts, tools, and code execution.
  6. Actions call out to `SkillManager` (`metagpt/management/skill_manager.py`), `metagpt/tools/*`, retrieval engines (`metagpt/rag/*`), or document stores (`metagpt/document_store/*`) as needed, then emit artifacts into the project workspace.

## Core Packages

| Path | Responsibility | Highlights |
| --- | --- | --- |
| `metagpt/software_company.py` | CLI + programmatic entry | wraps Typer CLI, wires configs, spins up teams, handles resume/archive flows. |
| `metagpt/context.py` | Execution context | centralizes config, cost tracking, and LLM instantiation via provider registry. |
| `metagpt/team.py` | Company orchestrator | injects `Environment`, hires roles, invests budget, runs async rounds, archives workspace. |
| `metagpt/environment/*` | Messaging & task world | `Environment` delivers messages, tracks history; `mgx/mgx_env.py` routes via TeamLeader and supports multimodal I/O; additional folders integrate Minecraft, Android, Werewolf, and Stanford Town sims. |
| `metagpt/roles/*` | Agent personas | `Role` base class manages state machines, watches, planner integration, and binds SOP actions for Product Managers, Architects, Engineers, QA, Data Analysts, etc. |
| `metagpt/actions/*` | SOP implementations | Each `Action` (requirement analysis, PRD drafting, API design, coding, testing, debugging, RAG search, etc.) wraps prompts, optional structured `ActionNode`s, and tool invocations. |
| `metagpt/memory/*` | Short/long-term memory | Message stores, long-term recall, role-zero memory; each role plus environment history persists here. |
| `metagpt/document_store/*` | Vector storage | Chroma, FAISS, LanceDB, Milvus, and Qdrant backends that feed skills & RAG pipelines. |
| `metagpt/rag/*` | Retrieval-Augmented Generation | Engines, retrievers, rankers, and parsers powering knowledge-grounded workflows. |
| `metagpt/management/skill_manager.py` | Skill indexing | Registers `Action`s as skills, embeds descriptions into Chroma for similarity search. |
| `metagpt/tools/*` | Tool adapters | Browser, search, git, editors, speech, deployment, SWE-agent command shims, etc. |
| `metagpt/ext/*` | Environment extensions | Integrations for Stanford Town, Werewolf, SPO, CR, and AFLOW research artifacts. |
| `config/` | Config templates | Sample `config2.yaml`, provider-specific YAMLs, puppeteer configs, and vault templates. |
| `examples/` | Turnkey workflows | Ready-made scripts for debates, DI (Data Interpreter), RAG pipelines, AFLOW, Android assistant, search utilities, etc. |
| `docs/` | Official documentation | Multi-language READMEs, install guides, tutorials, roadmap, FAQ, academic refs, and scripts for generating class/function catalogs. |
| `tests/` | Automated coverage | Pytest suites covering config loading, role behaviors, workflows, and regression fixtures. |
| `Dockerfile`, `requirements.txt`, `setup.py` | Packaging | Provide containerized runtime and pip install metadata. |

## Configuration & Extensibility
- Copy `config/config2.example.yaml` to `~/.metagpt/config2.yaml` or run `metagpt --init-config`.
- Override CLI parameters (`--project_name`, `--project_path`, `--investment`, `--recover_path`, etc.) to resume runs or adjust budgets.
- Add or customize roles by extending classes under `metagpt/roles`, then register them in your team composition before calling `Team.hire`.
- Actions can target alternative models by setting `llm_name_or_type` (see `metagpt/actions/action.py`); provider definitions live under `metagpt/configs/models_config.py`.
- Register bespoke tools or skills by dropping adapters into `metagpt/tools` and indexing them through `SkillManager`.
- Configure retrievers and vector databases by editing RAG factory YAMLs under `metagpt/rag`.

## Usage Recipes
1. **CLI**  
   ```bash
   pip install --upgrade -e .
   metagpt "Create a 2048 game"
   ```
   The run will emit a full repo under `workspace/<project_name>` and store serialized state under `storage/team`.

2. **Python API**  
   ```python
   from metagpt.software_company import generate_repo
   repo_path = generate_repo("Draft a PRD for a travel planner", investment=5.0, n_round=6)
   print(repo_path)
   ```

3. **Role-specific workflows**  
   - Use `examples/di/` for Data Interpreter notebooks.
   - Launch debate, research, or RAG tasks via scripts in `examples/debate.py`, `examples/rag/`, etc.
   - For custom environments (Android, Werewolf, Minecraft), explore `metagpt/environment/<env>` plus matching `examples`.

## Development Notes
- **Testing**: run `pytest` (root-level `pytest.ini` sets up fixtures).  
- **Linting**: `ruff` is configured via `ruff.toml`.  
- **Type hints**: Pydantic models are widely used; respect validators when extending schemas.  
- **Docker**: the root `Dockerfile` installs dependencies and the CLI, suitable for reproducible agents.

## Resources
- Official docs: `docs/` or https://docs.deepwisdom.ai/main/en/ .
- Academic work, FAQ, roadmap: see the respective files inside `docs/`.
- Example configs for Anthropic, Bedrock, Gemini, Groq, Spark, etc. live in `config/examples/`.

---
_Last updated by GPT-5.1 Codex._ 

