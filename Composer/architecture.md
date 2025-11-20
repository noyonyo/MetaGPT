# MetaGPT Architecture & Technical Design

## System Architecture Diagram

```mermaid
graph TB
    subgraph "User Interface Layer"
        CLI[CLI Interface]
        API[Python API]
        UI[Web UI / Chainlit]
    end

    subgraph "Core Orchestration Layer"
        Team[Team<br/>- Manages Roles<br/>- Investment Budget<br/>- Project Lifecycle]
        Context[Context<br/>- Configuration<br/>- Cost Manager<br/>- Project Path]
    end

    subgraph "Environment Layer"
        Env[Environment<br/>- Message Routing<br/>- Role Coordination<br/>- History Management]
        MGXEnv[MGXEnv<br/>- Team Leader Routing<br/>- Direct Chat Support]
    end

    subgraph "Role/Agent Layer"
        PM[ProductManager<br/>- WritePRD]
        Arch[Architect<br/>- WriteDesign]
        Eng[Engineer<br/>- WriteCode]
        QA[QAEngineer<br/>- WriteTest]
        TL[TeamLeader<br/>- Task Coordination]
        DI[DataInterpreter<br/>- Code Execution]
    end

    subgraph "Action Layer"
        Actions[Actions<br/>- WritePRD<br/>- WriteDesign<br/>- WriteCode<br/>- WriteTest<br/>- RunCode<br/>- etc.]
    end

    subgraph "Communication Layer"
        Message[Message<br/>- Content<br/>- Routing<br/>- Cause By]
        Memory[Memory<br/>- Conversation History<br/>- Working Memory]
        Buffer[MessageQueue<br/>- Async Buffer]
    end

    subgraph "LLM Integration Layer"
        LLMProvider[LLM Provider Registry]
        OpenAI[OpenAI]
        Azure[Azure OpenAI]
        Anthropic[Anthropic Claude]
        Ollama[Ollama]
        Groq[Groq]
        Others[Other Providers...]
    end

    subgraph "Tool Integration Layer"
        Tools[Tools<br/>- Editor<br/>- Terminal<br/>- Browser<br/>- Git<br/>- etc.]
        ToolRegistry[Tool Registry]
    end

    subgraph "Storage Layer"
        FileRepo[File Repository<br/>- Code Files<br/>- Documents]
        Serialization[Serialization<br/>- Team State<br/>- Role State]
        GitRepo[Git Repository<br/>- Version Control<br/>- Archiving]
    end

    CLI --> Team
    API --> Team
    UI --> Team

    Team --> Context
    Team --> Env
    Env --> MGXEnv

    Env --> PM
    Env --> Arch
    Env --> Eng
    Env --> QA
    Env --> TL
    Env --> DI

    PM --> Actions
    Arch --> Actions
    Eng --> Actions
    QA --> Actions
    TL --> Actions
    DI --> Actions

    Actions --> Message
    Message --> Buffer
    Buffer --> Memory

    Env --> Message
    Message --> Env

    Actions --> LLMProvider
    LLMProvider --> OpenAI
    LLMProvider --> Azure
    LLMProvider --> Anthropic
    LLMProvider --> Ollama
    LLMProvider --> Groq
    LLMProvider --> Others

    Actions --> ToolRegistry
    ToolRegistry --> Tools

    Actions --> FileRepo
    Team --> Serialization
    FileRepo --> GitRepo

    style Team fill:#e1f5ff
    style Env fill:#fff4e1
    style Actions fill:#e8f5e9
    style LLMProvider fill:#f3e5f5
    style Tools fill:#fce4ec
```

## Component Interaction Flow

```mermaid
sequenceDiagram
    participant User
    participant Team
    participant Environment
    participant ProductManager
    participant Architect
    participant Engineer
    participant Actions
    participant LLM
    participant Tools

    User->>Team: generate_repo("Create a 2048 game")
    Team->>Team: invest($3.0)
    Team->>Environment: publish_message(idea)
    
    Environment->>ProductManager: route_message(idea)
    ProductManager->>ProductManager: observe()
    ProductManager->>ProductManager: think()
    ProductManager->>Actions: WritePRD.run()
    Actions->>LLM: generate_prd(idea)
    LLM-->>Actions: PRD content
    Actions-->>ProductManager: ActionOutput(PRD)
    ProductManager->>Environment: publish_message(PRD)
    
    Environment->>Architect: route_message(PRD)
    Architect->>Architect: observe()
    Architect->>Architect: think()
    Architect->>Actions: WriteDesign.run(PRD)
    Actions->>LLM: generate_design(PRD)
    LLM-->>Actions: Design content
    Actions->>FileRepo: save_design()
    Actions-->>Architect: ActionOutput(Design)
    Architect->>Environment: publish_message(Design)
    
    Environment->>Engineer: route_message(Design)
    Engineer->>Engineer: observe()
    Engineer->>Engineer: think()
    Engineer->>Actions: WriteCode.run(Design)
    Actions->>LLM: generate_code(Design)
    LLM-->>Actions: Code content
    Actions->>Tools: Editor.write(code)
    Tools-->>Actions: success
    Actions->>FileRepo: save_code()
    Actions-->>Engineer: ActionOutput(Code)
    Engineer->>Environment: publish_message(Code)
    
    Environment->>Team: all_roles_idle()
    Team->>GitRepo: archive()
    Team-->>User: ProjectRepo
```

## Role Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Idle: Role Created
    Idle --> Observing: Environment.run()
    Observing --> Thinking: Messages Received
    Thinking --> Acting: Action Selected
    Acting --> Executing: Action.run()
    Executing --> Publishing: Action Complete
    Publishing --> Observing: Message Published
    Observing --> Idle: No More Actions
    Idle --> [*]: Team Complete
    
    note right of Thinking
        Role uses LLM to:
        - Analyze messages
        - Select next action
        - Plan execution
    end note
    
    note right of Executing
        Action may:
        - Call LLM
        - Use Tools
        - Read/Write Files
        - Execute Code
    end note
```

## Message Routing Architecture

```mermaid
graph LR
    subgraph "Message Routing"
        M1[Message Created<br/>sent_from: RoleA<br/>send_to: RoleB]
        M2[Environment.publish_message]
        M3{Check Recipients}
        M4[Role.put_message]
        M5[MessageQueue.push]
        M6[Role.observe]
        M7[Role.react]
    end

    M1 --> M2
    M2 --> M3
    M3 -->|Match Address| M4
    M3 -->|No Match| Warn[Warning: No Recipients]
    M4 --> M5
    M5 --> M6
    M6 --> M7

    style M1 fill:#e3f2fd
    style M2 fill:#fff3e0
    style M3 fill:#f1f8e9
    style M4 fill:#fce4ec
```

## Data Flow Architecture

```mermaid
graph TB
    subgraph "Input"
        Idea[User Requirement<br/>"Create a 2048 game"]
    end

    subgraph "Processing Pipeline"
        PRD[Product Requirements<br/>Document]
        Design[System Design<br/>Document]
        Tasks[Task Breakdown]
        Code[Source Code]
        Tests[Test Code]
    end

    subgraph "Output"
        Repo[Project Repository<br/>- Complete Codebase<br/>- Documentation<br/>- Tests]
    end

    Idea --> PRD
    PRD --> Design
    Design --> Tasks
    Tasks --> Code
    Code --> Tests
    Tests --> Repo

    style Idea fill:#e1f5ff
    style Repo fill:#c8e6c9
```

## Technical Stack

```mermaid
graph TB
    subgraph "Language & Framework"
        Python[Python 3.9-3.11]
        Pydantic[Pydantic<br/>Data Validation]
        AsyncIO[AsyncIO<br/>Concurrency]
    end

    subgraph "LLM Providers"
        OpenAI_API[OpenAI API]
        Azure_API[Azure OpenAI]
        Anthropic_API[Anthropic API]
        Ollama_Local[Ollama Local]
        Groq_API[Groq API]
        Custom[Custom Providers]
    end

    subgraph "Tools & Integrations"
        FileSystem[File System]
        Git[Git]
        Terminal[Terminal]
        Browser[Browser/Puppeteer]
        Editor[Code Editor]
    end

    subgraph "Storage"
        JSON[JSON Serialization]
        YAML[YAML Config]
        GitStorage[Git Repository]
    end

    Python --> Pydantic
    Python --> AsyncIO
    Python --> OpenAI_API
    Python --> Azure_API
    Python --> Anthropic_API
    Python --> Ollama_Local
    Python --> Groq_API
    Python --> Custom
    Python --> FileSystem
    Python --> Git
    Python --> Terminal
    Python --> Browser
    Python --> Editor
    Python --> JSON
    Python --> YAML
    Python --> GitStorage

    style Python fill:#3776ab,color:#fff
    style Pydantic fill:#e92063,color:#fff
```

## Key Design Patterns

### 1. ReAct Pattern (Reasoning + Acting)
Roles follow a think-act loop:
- **Think**: Analyze messages, select action
- **Act**: Execute action, produce output
- **Observe**: Receive new messages
- Repeat until goal achieved

### 2. Message-Driven Architecture
- Roles communicate via Messages
- Environment routes messages to recipients
- Asynchronous message queue for concurrency

### 3. Standard Operating Procedures (SOP)
- Each role follows predefined workflows
- Actions are composable and reusable
- `Code = SOP(Team)` philosophy

### 4. Provider Pattern
- LLM providers abstracted via BaseLLM
- Tool providers abstracted via Tool Registry
- Easy to add new providers

### 5. Serialization & Recovery
- Team state can be serialized
- Supports project recovery
- Enables incremental development

## Core Components

### Team
- **Purpose**: Top-level orchestrator
- **Responsibilities**:
  - Manage roles and their lifecycle
  - Control investment budget
  - Coordinate project execution
  - Handle serialization/deserialization

### Environment
- **Purpose**: Message routing and coordination
- **Responsibilities**:
  - Route messages between roles
  - Manage role registry
  - Track message history
  - Coordinate concurrent execution

### Role
- **Purpose**: Autonomous agent with specific expertise
- **Key Attributes**:
  - `name`: Role identifier
  - `profile`: Role description
  - `goal`: Role objective
  - `actions`: Available actions
  - `memory`: Conversation history
- **Lifecycle**: Observe → Think → Act → Publish

### Action
- **Purpose**: Specific task execution unit
- **Pattern**: Uses LLM to generate output
- **Output**: Structured ActionOutput
- **Examples**: WritePRD, WriteDesign, WriteCode

### Message
- **Purpose**: Communication between roles
- **Attributes**:
  - `content`: Message body
  - `sent_from`: Sender role
  - `send_to`: Recipient roles
  - `cause_by`: Triggering action

### Context
- **Purpose**: Shared configuration and state
- **Components**:
  - LLM configuration
  - Cost manager
  - Project path
  - Runtime parameters

## Extension Points

### Adding New Roles
1. Inherit from `Role` class
2. Define profile, goal, constraints
3. Specify actions and watch patterns
4. Implement role-specific logic

### Adding New Actions
1. Inherit from `Action` class
2. Implement `run()` method
3. Use LLM for generation
4. Return `ActionOutput`

### Adding New LLM Providers
1. Implement `BaseLLM` interface
2. Register in `llm_provider_registry`
3. Add configuration support
4. Implement cost tracking

### Adding New Tools
1. Create tool class
2. Register in `tool_registry`
3. Expose via role's `tools` attribute
4. Implement tool execution logic

