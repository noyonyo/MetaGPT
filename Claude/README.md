# MetaGPT: Technical Architecture & Design Documentation

> **Created by**: Claude (Anthropic)  
> **Repository**: MetaGPT - The Multi-Agent Framework  
> **Philosophy**: `Code = SOP(Team)` - Materializing SOPs and applying them to teams of LLMs

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Core Philosophy & Design Principles](#core-philosophy--design-principles)
3. [System Architecture](#system-architecture)
4. [Core Components](#core-components)
5. [Multi-Agent Collaboration](#multi-agent-collaboration)
6. [Technical Deep Dive](#technical-deep-dive)
7. [Extension & Customization](#extension--customization)
8. [Best Practices](#best-practices)
9. [Performance & Scalability](#performance--scalability)
10. [Future Roadmap](#future-roadmap)

---

## Executive Summary

MetaGPT is a sophisticated multi-agent framework that revolutionizes how LLMs collaborate to solve complex tasks. By simulating a complete software company with specialized roles (Product Managers, Architects, Engineers, QA), MetaGPT transforms a single-line requirement into complete software projects with documentation, code, and tests.

### Key Highlights

- 🏢 **Software Company Simulation**: Roles mimic real software development teams
- 🔄 **SOP-Driven**: Standardized workflows ensure consistent, high-quality outputs
- 🤖 **Multi-Agent**: Specialized agents collaborate asynchronously via message passing
- 🔌 **LLM Agnostic**: Supports OpenAI, Anthropic, Google, AWS, and more
- 🛠️ **Extensible**: Easy to add custom roles, actions, and tools
- 📊 **Production Ready**: Used by thousands of developers worldwide

### Quick Stats

- **13,000+ stars** on GitHub
- **Production deployments** at scale
- **Active community** with continuous contributions
- **Research-backed** with ICLR 2025 acceptance (oral presentation, top 1.8%)

---

## Core Philosophy & Design Principles

### The `Code = SOP(Team)` Philosophy

MetaGPT's core innovation is materializing Standard Operating Procedures (SOPs) and applying them to teams composed of LLMs. This philosophy manifests in:

1. **Role Specialization**: Each agent has a specific job (like in a real company)
2. **Process-Driven**: Agents follow established workflows and procedures
3. **Communication Protocols**: Structured message passing between agents
4. **Quality Gates**: Reviews and validations at each step
5. **Iterative Refinement**: Feedback loops for continuous improvement

### Design Principles

#### 1. **Modularity**
Every component is self-contained and composable:
- Roles can be mixed and matched
- Actions can be reused across roles
- Tools are pluggable and independent

#### 2. **Asynchronicity**
Built for concurrent execution:
- Non-blocking message passing
- Async/await throughout
- Parallel agent execution

#### 3. **Observability**
Full visibility into agent behavior:
- Complete conversation history
- Cost tracking per LLM call
- Serialization for debugging and recovery

#### 4. **Flexibility**
Multiple execution strategies:
- **REACT**: Observe → Think → Act loop
- **BY_ORDER**: Sequential action execution
- **PLAN_AND_ACT**: Dynamic planning with execution

#### 5. **Reliability**
Production-grade features:
- Retry logic with exponential backoff
- Error handling and recovery
- State serialization and recovery
- Cost budget management

---

## System Architecture

### High-Level Architecture

MetaGPT follows a layered architecture:

```
┌─────────────────────────────────────────────┐
│          User Interface Layer               │
│  (CLI, Python API, MGX.dev Platform)       │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│          Orchestration Layer                │
│         (Team, Environment)                 │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│           Agent Layer                       │
│  (Roles: PM, Architect, Engineer, QA)      │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│           Action Layer                      │
│  (Actions: WritePRD, DesignAPI, WriteCode) │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│           Infrastructure Layer              │
│  (Context, Memory, Messages, Planner)      │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│            LLM Provider Layer               │
│  (OpenAI, Anthropic, Gemini, Bedrock, ...) │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│            Tool Ecosystem                   │
│  (Search, CodeExec, Browser, RAG, Git)     │
└─────────────────────────────────────────────┘
```

### Component Relationships

1. **Team** manages multiple **Roles** within an **Environment**
2. **Environment** facilitates message passing and role coordination
3. **Roles** execute **Actions** based on observed messages
4. **Actions** interact with **LLMs** and **Tools** to generate outputs
5. **Context** provides shared configuration and state management
6. **Memory** stores conversation history and important information

---

## Core Components

### 1. Team

The `Team` class represents a company or project team.

**Key Responsibilities:**
- Hiring and managing roles
- Investment/budget management
- Project lifecycle management
- Orchestrating multi-round execution

**Key Features:**
```python
class Team:
    - env: Environment              # Shared environment
    - investment: float            # Budget for LLM usage
    - idea: str                    # Project goal
    - use_mgx: bool               # Use MGX environment
    
    - hire(roles)                 # Add roles to team
    - invest(amount)              # Set budget
    - run_project(idea)           # Start project
    - run(n_round)                # Execute for N rounds
```

**Usage Pattern:**
```python
from metagpt.team import Team
from metagpt.roles import ProductManager, Architect, Engineer

team = Team()
team.hire([ProductManager(), Architect(), Engineer()])
team.invest(10.0)
await team.run(idea="Create a 2048 game")
```

### 2. Environment

The `Environment` class is the message broker and execution context.

**Key Responsibilities:**
- Hosting roles and managing their lifecycle
- Message routing between roles
- Maintaining conversation history
- Providing shared context

**Key Features:**
```python
class Environment:
    - roles: dict[str, Role]       # All roles in environment
    - history: Memory              # Full conversation history
    - context: Context             # Shared configuration
    
    - add_roles(roles)            # Register roles
    - publish_message(msg)        # Broadcast message
    - run()                       # Execute one round
    - is_idle                     # Check if all done
```

**Message Flow:**
1. User publishes initial requirement
2. Environment broadcasts to all roles
3. Roles observe and filter by watch list
4. Roles execute actions and publish results
5. Cycle continues until completion

### 3. Role

The `Role` class is the base for all agents.

**Key Responsibilities:**
- Observing relevant messages
- Thinking and planning next action
- Executing actions via LLMs
- Publishing results to environment

**Key Features:**
```python
class Role:
    - name: str                    # Role identifier
    - profile: str                 # Role type (e.g., "Engineer")
    - goal: str                    # Role objective
    - actions: list[Action]        # Available actions
    - rc: RoleContext             # Runtime context
    
    - _observe()                  # Watch for messages
    - _think()                    # Plan next action
    - _act()                      # Execute action
    - _react()                    # Full observe-think-act cycle
```

**Built-in Roles:**

| Role | Responsibility | Key Actions |
|------|---------------|-------------|
| **ProductManager** | Requirements analysis | WritePRD, WritePRDReview |
| **Architect** | System design | DesignAPI, WriteDesign |
| **ProjectManager** | Task breakdown | ProjectManagement |
| **Engineer** | Implementation | WriteCode, WriteCodeReview |
| **QAEngineer** | Quality assurance | WriteTest, RunTest |
| **DataInterpreter** | Data analysis | WritePlan, WriteCode, ExecuteCode |
| **Researcher** | Information gathering | Research, WebSearch |

### 4. Action

The `Action` class represents atomic operations.

**Key Responsibilities:**
- Encapsulating single operations
- Interacting with LLMs
- Processing inputs and outputs
- Managing action-specific context

**Key Features:**
```python
class Action:
    - name: str                    # Action identifier
    - i_context: dict              # Input context
    - node: ActionNode            # Structured I/O
    - llm_name_or_type: str       # Specific LLM to use
    
    - run(*args)                  # Execute action
    - _aask(prompt)               # Ask LLM
```

**Action Examples:**

1. **WritePRD**: Product Manager creates Product Requirements Document
2. **DesignAPI**: Architect designs API specifications
3. **WriteCode**: Engineer implements features
4. **WriteTest**: QA Engineer writes test cases
5. **ExecuteCode**: Data Interpreter runs code and analyzes results

### 5. Message

The `Message` class handles all inter-agent communication.

**Key Responsibilities:**
- Carrying content between roles
- Routing information
- Metadata management
- Serialization/deserialization

**Key Features:**
```python
class Message:
    - id: str                      # Unique identifier
    - content: str                 # Natural language content
    - instruct_content: BaseModel  # Structured data
    - role: str                    # sender role
    - cause_by: str                # triggering action
    - sent_from: str               # sender name
    - send_to: set[str]            # recipients
    - metadata: dict               # additional info
```

**Routing Mechanisms:**
- **Broadcast**: Send to all roles (default)
- **Direct**: Send to specific role(s)
- **Self**: Send to self for chaining actions
- **Watch-based**: Roles filter by `cause_by` field

### 6. Context

The `Context` class provides shared configuration.

**Key Responsibilities:**
- Configuration management
- LLM instance creation
- Cost tracking
- Environment variables

**Key Features:**
```python
class Context:
    - config: Config               # Global configuration
    - cost_manager: CostManager    # Track LLM costs
    - kwargs: AttrDict            # Custom attributes
    
    - llm()                       # Get LLM instance
    - new_environ()               # Create environment copy
```

**Configuration Sources:**
1. `~/.metagpt/config2.yaml` - Main configuration
2. `~/.metagpt/vault.yaml` - Secrets (API keys)
3. Environment variables
4. Programmatic overrides

### 7. Memory

The `Memory` class stores conversation history.

**Key Responsibilities:**
- Storing messages
- Filtering by actions
- Managing context window
- Supporting retrieval

**Key Features:**
```python
class Memory:
    - storage: list[Message]       # All messages
    - index: dict                  # Fast lookup
    
    - add(msg)                    # Store message
    - get()                       # Retrieve all
    - get_by_actions(actions)     # Filter by action
    - clear()                     # Reset memory
```

**Memory Types:**
- **Short-term**: Recent conversation (in RoleContext)
- **Working**: Current task context
- **Important**: Key messages (filtered by watch list)
- **History**: Full conversation (in Environment)

### 8. LLM Providers

MetaGPT supports multiple LLM providers through a registry pattern.

**Supported Providers:**
- OpenAI (GPT-3.5, GPT-4, GPT-4-Turbo)
- Anthropic (Claude 3 Opus, Sonnet, Haiku)
- Google (Gemini Pro, Ultra)
- Azure OpenAI
- AWS Bedrock
- Groq
- Ollama (local models)
- LlamaAPI
- Custom providers

**Provider Architecture:**
```python
class BaseLLM:
    - acompletion(messages)       # Chat completion
    - aask(msg, system_msgs)      # Ask with system prompt
    - cost_manager                # Track costs
    - _achat_completion()         # Internal implementation
```

**Configuration Example:**
```yaml
# config2.yaml
llm:
  api_type: "anthropic"
  model: "claude-3-5-sonnet-20241022"
  base_url: "https://api.anthropic.com"
  api_key: "YOUR_API_KEY"
  max_tokens: 4096
  temperature: 0.7
```

---

## Multi-Agent Collaboration

### Message Passing Protocol

MetaGPT uses a pub-sub pattern for agent communication:

1. **Publishing**: Role publishes message to environment
2. **Broadcasting**: Environment sends to all roles
3. **Observing**: Roles check message buffer
4. **Filtering**: Roles filter by watch list
5. **Acting**: Relevant roles process and respond

### Watch Lists

Roles subscribe to specific actions using watch lists:

```python
class ProductManager(Role):
    def __init__(self):
        super().__init__()
        self._watch([UserRequirement])  # Only watch user inputs
```

### Execution Flow

#### Standard Software Development Flow

```
User Requirement
    ↓
Product Manager (WritePRD)
    ↓
Architect (DesignAPI)
    ↓
Project Manager (ProjectManagement)
    ↓
Engineer (WriteCode)
    ↓
QA Engineer (WriteTest)
    ↓
Complete
```

Each arrow represents:
- Message publication by sender
- Observation by receiver
- Action execution
- Result publication

### Coordination Strategies

#### 1. Sequential Execution (BY_ORDER)

Roles execute actions in a predefined sequence:

```python
role = Engineer(react_mode=RoleReactMode.BY_ORDER)
role.set_actions([WriteCode, WriteCodeReview, RefactorCode])
```

#### 2. Reactive Execution (REACT)

Roles observe → think → act in a loop:

```python
role = DataInterpreter(react_mode=RoleReactMode.REACT)
# Automatically observes, analyzes, and acts
```

#### 3. Plan-and-Act (PLAN_AND_ACT)

Roles create plans and execute tasks:

```python
role = SWEAgent(react_mode=RoleReactMode.PLAN_AND_ACT)
# Creates task plan, executes, replans as needed
```

### State Management

Each role maintains state through:

1. **RoleContext**: Current state, todo action, memory
2. **State Machine**: State transitions based on messages
3. **Working Memory**: Context for current task
4. **Message Buffer**: Unprocessed messages

---

## Technical Deep Dive

### 1. Asynchronous Architecture

MetaGPT is built on Python's asyncio:

**Benefits:**
- Non-blocking LLM calls
- Concurrent agent execution
- Efficient resource utilization
- Scalable to many agents

**Implementation:**
```python
async def run(self):
    # All major methods are async
    await self._observe()
    await self._think()
    msg = await self._act()
    return msg
```

### 2. Pydantic Models

All core classes use Pydantic v2:

**Benefits:**
- Type safety and validation
- Automatic serialization
- Configuration management
- Clear data contracts

**Example:**
```python
class Message(BaseModel):
    id: str = Field(default="", validate_default=True)
    content: str
    role: str = "user"
    # Automatic validation and serialization
```

### 3. Serialization & Recovery

MetaGPT supports complete state serialization:

**Use Cases:**
- Debugging agent behavior
- Recovering from failures
- Analyzing execution traces
- Checkpointing long runs

**Implementation:**
```python
# Serialize team state
team.serialize(stg_path="./checkpoint")

# Recover from checkpoint
team = Team.deserialize(stg_path="./checkpoint")
await team.run(n_round=5)
```

### 4. Cost Management

Built-in cost tracking per LLM call:

**Features:**
- Token counting
- Cost calculation per provider
- Budget enforcement
- Cost reporting

**Usage:**
```python
team.invest(10.0)  # $10 budget
await team.run(idea="Create app")

# Check costs
print(f"Total cost: ${team.cost_manager.total_cost}")
print(f"Remaining: ${team.cost_manager.max_budget - team.cost_manager.total_cost}")
```

### 5. Action Node System

Structured I/O for actions using ActionNode:

**Benefits:**
- Type-safe action inputs/outputs
- LLM output parsing
- Validation and error handling
- Composable action chains

**Example:**
```python
from metagpt.actions.action_node import ActionNode

class WriteCode(Action):
    def __init__(self):
        node = ActionNode(
            key="code",
            expected_type=str,
            instruction="Write Python code",
            example="def hello(): return 'world'"
        )
        super().__init__(node=node)
```

### 6. Tool Integration

MetaGPT integrates various tools:

**Search Tools:**
- Google Search
- DuckDuckGo
- Serper API
- Custom search engines

**Code Execution:**
- Jupyter notebook execution
- Python subprocess
- Sandboxed environments

**Browser Automation:**
- Puppeteer integration
- Web scraping
- Screenshot capture

**RAG/Document Store:**
- ChromaDB
- Faiss
- File system storage

**Example:**
```python
from metagpt.tools import SearchEngineType

role = Researcher()
role.search_engine = SearchEngineType.GOOGLE
result = await role.run("Research AI frameworks")
```

### 7. RAG Support

Retrieval-Augmented Generation for document-based tasks:

**Components:**
- Document loaders (PDF, DOCX, TXT, etc.)
- Embedding generation
- Vector stores (ChromaDB, Faiss)
- Similarity search
- Context injection

**Usage:**
```python
from metagpt.rag import RAGPipeline

rag = RAGPipeline()
await rag.add_documents(["docs/file1.pdf", "docs/file2.md"])
result = await rag.query("What is the architecture?")
```

---

## Extension & Customization

### Creating Custom Roles

```python
from metagpt.roles import Role
from metagpt.actions import Action

class MyCustomAction(Action):
    async def run(self, context: str):
        prompt = f"Process this: {context}"
        result = await self._aask(prompt)
        return result

class MyCustomRole(Role):
    def __init__(self):
        super().__init__(
            name="CustomAgent",
            profile="Custom Agent",
            goal="Perform custom task",
        )
        self.set_actions([MyCustomAction])
        self._watch([UserRequirement])

# Use in a team
team = Team()
team.hire([MyCustomRole()])
await team.run(idea="Do custom work")
```

### Creating Custom Actions

```python
from metagpt.actions import Action

class TranslateText(Action):
    async def run(self, text: str, target_lang: str):
        prompt = f"Translate to {target_lang}: {text}"
        translation = await self._aask(prompt)
        return translation

# Use in existing role
engineer = Engineer()
engineer.set_actions([TranslateText, WriteCode])
```

### Creating Custom Tools

```python
from metagpt.tools.tool_registry import register_tool

@register_tool
def my_custom_tool(input: str) -> str:
    """My custom tool description"""
    # Tool implementation
    return f"Processed: {input}"

# Tool is now available to all actions
```

### Creating Custom Environments

```python
from metagpt.environment import Environment

class CustomEnvironment(Environment):
    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        # Custom initialization
    
    async def run(self):
        # Custom execution logic
        await super().run()
```

### Creating Custom LLM Providers

```python
from metagpt.provider.base_llm import BaseLLM

class MyCustomProvider(BaseLLM):
    async def _achat_completion(self, messages, **kwargs):
        # Implement API call
        response = await my_api_call(messages)
        return response
    
    async def acompletion_text(self, messages, **kwargs):
        # Implement text completion
        pass

# Register provider
from metagpt.provider.llm_provider_registry import register_provider

register_provider("my_provider", MyCustomProvider)
```

---

## Best Practices

### 1. Role Design

**DO:**
- ✅ Give roles clear, focused responsibilities
- ✅ Use descriptive names and profiles
- ✅ Set specific goals
- ✅ Limit actions to role's domain

**DON'T:**
- ❌ Create god-roles that do everything
- ❌ Overlap responsibilities between roles
- ❌ Use generic names
- ❌ Mix unrelated actions

### 2. Action Design

**DO:**
- ✅ Keep actions atomic and focused
- ✅ Use ActionNode for structured I/O
- ✅ Handle errors gracefully
- ✅ Return consistent output formats

**DON'T:**
- ❌ Create complex, multi-step actions
- ❌ Mix concerns in single action
- ❌ Ignore error cases
- ❌ Return inconsistent formats

### 3. Message Design

**DO:**
- ✅ Use clear, descriptive content
- ✅ Include structured data in instruct_content
- ✅ Set appropriate routing (send_to)
- ✅ Add relevant metadata

**DON'T:**
- ❌ Put too much in single message
- ❌ Use unclear content
- ❌ Over-broadcast messages
- ❌ Lose context in message chain

### 4. Memory Management

**DO:**
- ✅ Clear memory when appropriate
- ✅ Use working memory for task context
- ✅ Filter important messages
- ✅ Consider context window limits

**DON'T:**
- ❌ Store everything forever
- ❌ Ignore memory growth
- ❌ Forget to clean up
- ❌ Exceed LLM context limits

### 5. Cost Optimization

**DO:**
- ✅ Set budgets with invest()
- ✅ Monitor cost_manager
- ✅ Use appropriate models (GPT-3.5 vs GPT-4)
- ✅ Cache repeated queries

**DON'T:**
- ❌ Use expensive models unnecessarily
- ❌ Make redundant LLM calls
- ❌ Ignore cost tracking
- ❌ Skip budget enforcement

### 6. Error Handling

**DO:**
- ✅ Use try-except in actions
- ✅ Log errors comprehensively
- ✅ Implement retry logic
- ✅ Fail gracefully

**DON'T:**
- ❌ Silently ignore errors
- ❌ Let exceptions crash agents
- ❌ Skip error logging
- ❌ Retry indefinitely

### 7. Testing

**DO:**
- ✅ Unit test actions independently
- ✅ Integration test role interactions
- ✅ Mock LLM responses
- ✅ Test error cases

**DON'T:**
- ❌ Test only happy paths
- ❌ Skip mocking (expensive!)
- ❌ Ignore edge cases
- ❌ Forget to test serialization

---

## Performance & Scalability

### Performance Optimization

#### 1. Parallel Execution

Run independent agents in parallel:

```python
import asyncio

async def run_parallel():
    agents = [Agent1(), Agent2(), Agent3()]
    results = await asyncio.gather(*[a.run() for a in agents])
    return results
```

#### 2. Caching

Cache repeated LLM calls:

```python
from functools import lru_cache

@lru_cache(maxsize=100)
def get_llm_response(prompt):
    # Cached responses
    pass
```

#### 3. Model Selection

Use appropriate models for tasks:

| Task | Recommended Model |
|------|------------------|
| Simple classification | GPT-3.5-Turbo |
| Code generation | GPT-4, Claude Sonnet |
| Complex reasoning | GPT-4, Claude Opus |
| Long context | Claude 3 (200K), GPT-4-Turbo (128K) |
| Cost-sensitive | Gemini Pro, Llama 3 (Groq) |

#### 4. Streaming

Use streaming for long outputs:

```python
async for chunk in llm.astream_completion(messages):
    print(chunk, end='')
```

### Scalability Considerations

#### 1. Agent Count

- **Small teams** (2-5 agents): Works well, low overhead
- **Medium teams** (5-15 agents): Monitor message volume
- **Large teams** (15+ agents): Consider hierarchical structures

#### 2. Message Volume

- Implement message filtering aggressively
- Use direct routing instead of broadcast
- Clean up old messages regularly

#### 3. Memory Management

- Limit memory size per role
- Use external storage for long-term memory
- Implement sliding window for context

#### 4. Cost at Scale

- Set per-agent budgets
- Use cheaper models for routine tasks
- Implement request batching

---

## Future Roadmap

### Upcoming Features

#### 1. Enhanced Planning

- More sophisticated planners
- Dynamic replanning based on outcomes
- Multi-level planning (strategic + tactical)

#### 2. Better Tool Use

- More built-in tools
- Tool discovery and selection
- Multi-tool workflows

#### 3. Improved RAG

- Better document processing
- Hybrid search (keyword + semantic)
- Citation and source tracking

#### 4. Multi-Modal Support

- Image understanding (GPT-4V, Claude 3)
- Image generation (DALL-E, Midjourney)
- Audio processing

#### 5. Advanced Collaboration

- Negotiation protocols
- Consensus mechanisms
- Conflict resolution

### Research Directions

1. **Automated SOP Discovery**: Learn optimal workflows from data
2. **Agent Specialization**: Fine-tune agents for specific domains
3. **Human-in-the-Loop**: Seamless human collaboration
4. **Explainability**: Better understanding of agent decisions
5. **Benchmark Suite**: Standardized evaluation metrics

---

## Appendix

### A. Configuration Reference

#### config2.yaml Structure

```yaml
# LLM Configuration
llm:
  api_type: "openai"  # or anthropic, gemini, etc.
  model: "gpt-4-turbo"
  base_url: "https://api.openai.com/v1"
  api_key: "${OPENAI_API_KEY}"  # or from vault.yaml
  max_tokens: 4096
  temperature: 0.7
  timeout: 60

# Project Configuration
project:
  name: "MyProject"
  path: "./workspace"

# Search Configuration
search:
  api_type: "google"  # or serper, duckduckgo
  api_key: "${GOOGLE_API_KEY}"

# Browser Configuration
browser:
  engine: "playwright"  # or puppeteer
  headless: true

# RAG Configuration
rag:
  vector_store: "chromadb"  # or faiss
  embedding_model: "openai"
  chunk_size: 500
  chunk_overlap: 50

# Cost Configuration
cost:
  max_budget: 100.0  # dollars
  currency: "USD"
```

### B. API Reference

#### Core Classes

- `Team`: Manages multi-agent teams
- `Environment`: Message broker and execution context
- `Role`: Base class for agents
- `Action`: Base class for actions
- `Message`: Inter-agent communication
- `Context`: Shared configuration
- `Memory`: Conversation storage

#### Key Methods

**Team:**
- `hire(roles)`: Add roles to team
- `invest(amount)`: Set budget
- `run(n_round, idea)`: Execute project

**Role:**
- `set_actions(actions)`: Set available actions
- `_watch(actions)`: Subscribe to actions
- `run()`: Execute role logic

**Action:**
- `run(*args, **kwargs)`: Execute action
- `_aask(prompt)`: Query LLM

**Environment:**
- `add_roles(roles)`: Register roles
- `publish_message(msg)`: Broadcast message
- `run()`: Execute one round

### C. Troubleshooting

#### Common Issues

**1. API Key Errors**
```
Error: Invalid API key

Solution: Check config2.yaml or vault.yaml, ensure correct format
```

**2. Budget Exceeded**
```
NoMoneyException: Insufficient funds

Solution: Increase budget with team.invest(amount)
```

**3. Import Errors**
```
ModuleNotFoundError: No module named 'metagpt'

Solution: pip install --upgrade metagpt
```

**4. Serialization Errors**
```
Serialization failed

Solution: Ensure all custom classes are Pydantic models
```

**5. LLM Timeout**
```
TimeoutError: LLM request timed out

Solution: Increase timeout in config, or reduce prompt size
```

### D. Resources

#### Official Links

- **GitHub**: https://github.com/geekan/MetaGPT
- **Documentation**: https://docs.deepwisdom.ai
- **Discord**: https://discord.gg/DYn29wFk9z
- **Twitter**: https://twitter.com/MetaGPT_
- **MGX Platform**: https://mgx.dev

#### Papers

1. **MetaGPT: Meta Programming for A Multi-Agent Collaborative Framework**
   - ICLR 2024
   - https://openreview.net/forum?id=VtmBAGCN7o

2. **AFlow: Automating Agentic Workflow Generation**
   - ICLR 2025 (Oral, Top 1.8%)
   - https://openreview.net/forum?id=z5uVAKwmjf

3. **SPO & AOT Papers**
   - February 2025
   - Check examples/ directory

#### Community

- **Issues**: Report bugs on GitHub
- **Discussions**: Ask questions on Discord
- **Contributions**: PRs welcome!
- **Examples**: Check examples/ directory

---

## Conclusion

MetaGPT represents a paradigm shift in how we build with LLMs. By applying proven organizational principles (SOPs, role specialization, structured communication) to multi-agent AI systems, it enables solutions to complex tasks that would be intractable for single-agent approaches.

The framework's flexibility, extensibility, and production-readiness make it suitable for everything from research experiments to production deployments. Whether you're building a software company simulation, a data analysis pipeline, or a custom multi-agent workflow, MetaGPT provides the foundation.

**Key Takeaways:**

1. 🏢 **Think in Teams**: Decompose problems into roles
2. 🔄 **Follow SOPs**: Structure beats ad-hoc
3. 🤖 **Specialize Agents**: Focused roles perform better
4. 📨 **Message Carefully**: Clear communication is key
5. 🔌 **Extend Freely**: Framework is highly customizable
6. 💰 **Manage Costs**: Budget and monitor usage
7. 🧪 **Test Thoroughly**: Mock LLMs, test edge cases

**Next Steps:**

1. Try the examples in `examples/` directory
2. Build a custom role for your domain
3. Experiment with different LLM providers
4. Join the community and share your experience
5. Contribute improvements back to the project

---

**Document Version**: 1.0  
**Last Updated**: November 2025  
**Created By**: Claude (Anthropic)  
**License**: MIT (same as MetaGPT)

For questions or feedback about this documentation, please open an issue on GitHub or ask in the Discord community.

