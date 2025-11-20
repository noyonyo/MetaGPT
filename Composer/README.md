# MetaGPT: Multi-Agent Framework Architecture Documentation

## Overview

MetaGPT is a sophisticated multi-agent framework that simulates a software company by assigning different roles to AI agents (GPTs) to collaboratively tackle complex tasks. The framework follows the philosophy that **Code = SOP(Team)**, meaning that code generation is achieved through Standard Operating Procedures applied to teams of Large Language Models.

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Core Components](#core-components)
- [System Design](#system-design)
- [Key Features](#key-features)
- [Technical Stack](#technical-stack)
- [Getting Started](#getting-started)
- [Architecture Diagrams](#architecture-diagrams)

## Architecture Overview

MetaGPT implements a multi-layered architecture that enables autonomous agents (roles) to collaborate on software development tasks:

```
User Requirement → Team → Environment → Roles → Actions → LLM → Output
```

### High-Level Architecture

1. **User Interface Layer**: CLI, Python API, and Web UI interfaces
2. **Core Orchestration Layer**: Team and Context management
3. **Environment Layer**: Message routing and role coordination
4. **Role/Agent Layer**: Specialized agents (PM, Architect, Engineer, etc.)
5. **Action Layer**: Specific task execution units
6. **Communication Layer**: Message passing and memory management
7. **LLM Integration Layer**: Multiple LLM provider support
8. **Tool Integration Layer**: External tools and utilities
9. **Storage Layer**: File repositories and serialization

## Core Components

### Team

The `Team` class is the top-level orchestrator that:
- Manages a collection of roles (agents)
- Controls investment budget and cost management
- Coordinates project lifecycle
- Handles serialization for project recovery

**Key Methods**:
- `hire(roles)`: Add roles to the team
- `invest(amount)`: Set budget for the project
- `run(n_round, idea)`: Execute the project workflow

### Environment

The `Environment` class provides:
- **Message Routing**: Distributes messages to appropriate roles based on routing information
- **Role Management**: Maintains registry of all roles in the environment
- **Concurrent Execution**: Coordinates parallel execution of roles
- **History Tracking**: Maintains message history for debugging

**Key Features**:
- Asynchronous message passing
- Address-based routing
- Support for multiple environment types (MGXEnv, WerewolfEnv, etc.)

### Role

A `Role` represents an autonomous agent with:
- **Profile**: Professional identity (e.g., "Product Manager", "Architect")
- **Goal**: Primary objective
- **Actions**: Available tasks the role can perform
- **Memory**: Conversation history and working memory
- **React Mode**: Think-act loop pattern

**Role Lifecycle**:
1. **Observe**: Receive and process messages from environment
2. **Think**: Analyze messages and select next action
3. **Act**: Execute the selected action
4. **Publish**: Send results back to environment

### Action

An `Action` is a specific task execution unit:
- Uses LLM to generate structured output
- Can interact with tools and file system
- Returns `ActionOutput` with structured data
- Examples: `WritePRD`, `WriteDesign`, `WriteCode`, `WriteTest`

### Message

`Message` is the communication primitive:
- **Content**: The actual message body
- **Routing**: `sent_from` and `send_to` fields
- **Causation**: `cause_by` links to triggering action
- **Types**: `UserMessage`, `AIMessage`, `SystemMessage`

### Context

`Context` provides shared configuration:
- LLM configuration and provider selection
- Cost manager for budget tracking
- Project path and runtime parameters
- Tool access and configuration

## System Design

### Message-Driven Architecture

MetaGPT uses a message-driven architecture where:
- Roles communicate exclusively through Messages
- Environment routes messages based on recipient addresses
- Messages are queued asynchronously in each role's buffer
- Roles observe messages and react accordingly

### ReAct Pattern

Roles follow the ReAct (Reasoning + Acting) pattern:
1. **Reasoning**: Analyze current state and messages
2. **Acting**: Execute selected action
3. **Observing**: Receive new information
4. **Loop**: Continue until goal achieved

### Standard Operating Procedures (SOP)

Each role follows predefined workflows:
- Product Manager: Requirement → PRD
- Architect: PRD → System Design
- Engineer: Design → Code Implementation
- QA Engineer: Code → Test Cases

### Provider Pattern

The framework uses provider patterns for:
- **LLM Providers**: Abstract interface for different LLM services
- **Tool Providers**: Registry-based tool access
- **Environment Providers**: Different environment implementations

## Key Features

### 1. Multi-Agent Collaboration

- Multiple specialized roles work together
- Each role has distinct expertise and responsibilities
- Coordinated through message passing

### 2. Flexible LLM Integration

Supports multiple LLM providers:
- OpenAI (GPT-3.5, GPT-4, GPT-4 Turbo)
- Azure OpenAI
- Anthropic Claude
- Ollama (local models)
- Groq
- Custom providers

### 3. Tool Integration

Roles can use various tools:
- Code Editor (read/write files)
- Terminal (execute commands)
- Browser (web browsing)
- Git (version control)
- Custom tools

### 4. Project Management

- Automatic project structure generation
- File repository management
- Git integration and archiving
- Incremental development support

### 5. Cost Management

- Budget tracking per project
- Token usage monitoring
- Cost per action tracking
- Budget enforcement

### 6. Serialization & Recovery

- Save team state at any point
- Resume projects from saved state
- Support for long-running projects

## Technical Stack

### Core Technologies

- **Python 3.9-3.11**: Primary language
- **Pydantic**: Data validation and serialization
- **AsyncIO**: Asynchronous concurrency
- **Typer**: CLI framework

### LLM Integration

- Provider abstraction layer
- Unified API across providers
- Cost tracking integration
- Streaming support

### Tools & Utilities

- File system operations
- Git repository management
- Terminal command execution
- Browser automation (Puppeteer)
- Code parsing and analysis

### Storage

- JSON serialization for state
- YAML for configuration
- Git for version control
- File repositories for code

## Getting Started

### Installation

```bash
pip install --upgrade metagpt
```

### Basic Usage

#### CLI

```bash
metagpt "Create a 2048 game"
```

#### Python API

```python
from metagpt.software_company import generate_repo
from metagpt.utils.project_repo import ProjectRepo

repo: ProjectRepo = generate_repo("Create a 2048 game")
print(repo)
```

#### Custom Team

```python
from metagpt.team import Team
from metagpt.roles import ProductManager, Architect, Engineer
from metagpt.context import Context

ctx = Context()
team = Team(context=ctx)
team.hire([
    ProductManager(),
    Architect(),
    Engineer(),
])
team.invest(3.0)
await team.run(n_round=5, idea="Create a 2048 game")
```

### Configuration

Create `~/.metagpt/config2.yaml`:

```yaml
llm:
  api_type: "openai"
  model: "gpt-4-turbo"
  base_url: "https://api.openai.com/v1"
  api_key: "YOUR_API_KEY"
```

## Architecture Diagrams

For detailed architecture diagrams, see [architecture.md](./architecture.md) which includes:

- System Architecture Diagram
- Component Interaction Flow
- Role Lifecycle Diagram
- Message Routing Architecture
- Data Flow Architecture
- Technical Stack Diagram

## Key Design Principles

### 1. Separation of Concerns

- **Team**: Orchestration
- **Environment**: Communication
- **Role**: Agent logic
- **Action**: Task execution

### 2. Extensibility

- Easy to add new roles
- Easy to add new actions
- Easy to add new LLM providers
- Easy to add new tools

### 3. Observability

- Message history tracking
- Cost tracking
- Debug logging
- State serialization

### 4. Scalability

- Asynchronous execution
- Concurrent role execution
- Efficient message routing
- Resource management

## Common Roles

### ProductManager
- **Goal**: Create product requirements
- **Actions**: `WritePRD`
- **Watches**: User requirements

### Architect
- **Goal**: Design system architecture
- **Actions**: `WriteDesign`
- **Watches**: PRD messages

### Engineer
- **Goal**: Implement code
- **Actions**: `WriteCode`, `WriteCodeReview`
- **Watches**: Design messages

### QAEngineer
- **Goal**: Ensure code quality
- **Actions**: `WriteTest`, `RunCode`
- **Watches**: Code messages

### TeamLeader
- **Goal**: Coordinate team activities
- **Actions**: Task planning and coordination
- **Watches**: All team messages

## Extension Guide

### Adding a New Role

```python
from metagpt.roles import Role
from metagpt.actions import Action

class MyRole(Role):
    name: str = "MyRole"
    profile: str = "Specialist"
    goal: str = "Achieve specific goal"
    
    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        self.set_actions([MyAction])
        self._watch({TriggerAction})
```

### Adding a New Action

```python
from metagpt.actions import Action
from metagpt.actions.action_output import ActionOutput

class MyAction(Action):
    name: str = "MyAction"
    
    async def run(self, *args, **kwargs) -> ActionOutput:
        # Use self.llm for LLM calls
        result = await self.llm.aask("...")
        return ActionOutput(content=result, instruct_content=...)
```

### Adding a New LLM Provider

```python
from metagpt.provider.base_llm import BaseLLM

class MyLLM(BaseLLM):
    def __init__(self, config):
        # Initialize provider
        pass
    
    async def aask(self, *args, **kwargs):
        # Implement LLM call
        pass
```

## Best Practices

1. **Role Design**: Keep roles focused on specific expertise
2. **Action Design**: Make actions atomic and reusable
3. **Message Design**: Use clear routing and causation
4. **Error Handling**: Implement robust error handling
5. **Testing**: Write tests for roles and actions
6. **Documentation**: Document role capabilities and workflows

## Performance Considerations

- Use async/await for I/O operations
- Batch LLM calls when possible
- Cache frequently accessed data
- Monitor token usage and costs
- Optimize message routing

## Security Considerations

- Never commit API keys
- Validate user inputs
- Sanitize file operations
- Limit tool execution permissions
- Monitor resource usage

## Contributing

When contributing to MetaGPT:
1. Follow the existing architecture patterns
2. Maintain separation of concerns
3. Add appropriate tests
4. Update documentation
5. Follow code style guidelines

## Resources

- [Official Documentation](https://docs.deepwisdom.ai/)
- [GitHub Repository](https://github.com/geekan/MetaGPT)
- [Discord Community](https://discord.gg/DYn29wFk9z)
- [Architecture Diagrams](./architecture.md)

## License

MIT License - See LICENSE file for details

