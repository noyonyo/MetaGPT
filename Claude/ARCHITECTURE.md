# MetaGPT Architecture Diagram

## System Overview

MetaGPT is a multi-agent framework that implements the philosophy: **`Code = SOP(Team)`**. It materializes Standard Operating Procedures (SOPs) and applies them to teams composed of LLMs, simulating a complete software company workflow.

## High-Level Architecture

```mermaid
graph TB
    subgraph "User Interface"
        CLI[CLI Interface]
        API[Python API]
        MGX[MGX.dev Platform]
    end

    subgraph "Core Framework"
        Team[Team/Company]
        Env[Environment]
        
        subgraph "Role Layer"
            PM[Product Manager]
            Arch[Architect]
            Eng[Engineer]
            QA[QA Engineer]
            DI[Data Interpreter]
            Custom[Custom Roles]
        end
        
        subgraph "Action Layer"
            WritePRD[Write PRD]
            DesignAPI[Design API]
            WriteCode[Write Code]
            WriteTest[Write Tests]
            Research[Research]
            CustomActions[Custom Actions]
        end
        
        subgraph "Infrastructure"
            Context[Context/Config]
            Memory[Memory System]
            Msg[Message Queue]
            Plan[Planner/Strategy]
        end
    end

    subgraph "LLM Layer"
        Registry[LLM Provider Registry]
        
        subgraph "Supported Providers"
            OpenAI[OpenAI GPT-4]
            Anthropic[Anthropic Claude]
            Gemini[Google Gemini]
            Azure[Azure OpenAI]
            Bedrock[AWS Bedrock]
            Others[Ollama/Groq/etc]
        end
    end

    subgraph "Tool Ecosystem"
        Search[Web Search]
        CodeExec[Code Execution]
        Browser[Browser Automation]
        RAG[RAG/Document Store]
        Git[Git Operations]
        CustomTools[Custom Tools]
    end

    subgraph "Storage & Output"
        Workspace[Workspace]
        Repo[Project Repository]
        Docs[Documentation]
        Artifacts[Code Artifacts]
    end

    CLI --> Team
    API --> Team
    MGX --> Team
    
    Team --> Env
    Env --> PM
    Env --> Arch
    Env --> Eng
    Env --> QA
    Env --> DI
    Env --> Custom
    
    PM --> WritePRD
    Arch --> DesignAPI
    Eng --> WriteCode
    QA --> WriteTest
    DI --> Research
    Custom --> CustomActions
    
    WritePRD --> Context
    DesignAPI --> Context
    WriteCode --> Context
    WriteTest --> Context
    Research --> Context
    CustomActions --> Context
    
    Context --> Registry
    Registry --> OpenAI
    Registry --> Anthropic
    Registry --> Gemini
    Registry --> Azure
    Registry --> Bedrock
    Registry --> Others
    
    Env --> Memory
    Env --> Msg
    Team --> Plan
    
    Context --> Search
    Context --> CodeExec
    Context --> Browser
    Context --> RAG
    Context --> Git
    Context --> CustomTools
    
    Team --> Workspace
    Workspace --> Repo
    Workspace --> Docs
    Workspace --> Artifacts
```

## Detailed Component Architecture

```mermaid
graph LR
    subgraph "Role Architecture"
        R[Role Base]
        RC[Role Context]
        RM[Role Memory]
        RW[Role Watch List]
        
        R --> RC
        RC --> RM
        RC --> RW
        RC --> State[State Machine]
    end
    
    subgraph "Action Architecture"
        A[Action Base]
        AN[Action Node]
        AO[Action Output]
        
        A --> AN
        AN --> AO
    end
    
    subgraph "Message Flow"
        M[Message]
        IC[Instruct Content]
        Meta[Metadata]
        Route[Routing Info]
        
        M --> IC
        M --> Meta
        M --> Route
    end
    
    R --> A
    A --> M
    M --> R
```

## Data Flow Architecture

```mermaid
sequenceDiagram
    participant User
    participant Team
    participant Environment
    participant Role
    participant Action
    participant LLM
    participant Tools
    participant Workspace

    User->>Team: Submit requirement
    Team->>Environment: Initialize with roles
    Team->>Environment: Publish user message
    
    loop Multi-Agent Collaboration
        Environment->>Role: Observe messages
        Role->>Role: Filter by watch list
        Role->>Role: Think & plan
        Role->>Action: Execute action
        Action->>LLM: Generate response
        LLM-->>Action: LLM output
        
        alt Tool Usage Required
            Action->>Tools: Use external tools
            Tools-->>Action: Tool results
        end
        
        Action-->>Role: Action output
        Role->>Environment: Publish message
        Role->>Workspace: Write artifacts
    end
    
    Environment-->>Team: Execution history
    Team-->>User: Final deliverables
```

## Context & Configuration Flow

```mermaid
graph TB
    subgraph "Configuration Layer"
        Config[Config2.yaml]
        Vault[Vault.yaml]
        Models[Models Config]
        
        Config --> LLMConfig[LLM Config]
        Config --> ProjectConfig[Project Config]
        Vault --> Secrets[API Keys/Secrets]
    end
    
    subgraph "Context Management"
        Ctx[Context]
        CM[Cost Manager]
        LLMInst[LLM Instance]
        
        Ctx --> CM
        Ctx --> LLMInst
    end
    
    subgraph "Runtime"
        Team2[Team]
        Env2[Environment]
        Role2[Roles]
        
        Team2 --> Env2
        Env2 --> Role2
    end
    
    Config --> Ctx
    Vault --> Ctx
    Models --> Ctx
    
    Ctx --> Team2
    Ctx --> Env2
    Ctx --> Role2
```

## Memory & Storage Architecture

```mermaid
graph TB
    subgraph "Memory System"
        STM[Short-Term Memory]
        WM[Working Memory]
        IMP[Important Memory]
        Hist[History]
        
        STM --> Actions[Action-based Filtering]
        WM --> Current[Current Context]
        IMP --> Watch[Watch-based Selection]
        Hist --> Full[Full Conversation]
    end
    
    subgraph "Document Store"
        FS[File System]
        RAGStore[RAG Store]
        ChromaDB[ChromaDB]
        Faiss[Faiss]
        
        FS --> Docs2[Documents]
        RAGStore --> ChromaDB
        RAGStore --> Faiss
    end
    
    subgraph "Serialization"
        Ser[Serialization Mixin]
        JSON[JSON Storage]
        Recovery[Recovery System]
        
        Ser --> JSON
        JSON --> Recovery
    end
    
    Memory --> STM
    Memory --> WM
    Memory --> IMP
    Memory --> Hist
    
    DocStore[Document Store] --> FS
    DocStore --> RAGStore
    
    Role3[Roles] --> Memory
    Role3 --> Ser
    Team3[Team] --> Ser
```

## LLM Provider Architecture

```mermaid
graph TB
    subgraph "Provider Registry"
        Reg[LLM Provider Registry]
        Factory[Provider Factory]
    end
    
    subgraph "Base Provider"
        Base[BaseLLM]
        Cost[Cost Manager]
        Retry[Retry Logic]
        Stream[Streaming Support]
        
        Base --> Cost
        Base --> Retry
        Base --> Stream
    end
    
    subgraph "Concrete Providers"
        OAI[OpenAI API]
        ANT[Anthropic API]
        GEM[Gemini API]
        AZ[Azure OpenAI]
        BR[Bedrock]
        OLL[Ollama]
        GROQ[Groq]
        HUMAN[Human Provider]
        
        OAI --> Base
        ANT --> Base
        GEM --> Base
        AZ --> Base
        BR --> Base
        OLL --> Base
        GROQ --> Base
        HUMAN --> Base
    end
    
    Reg --> Factory
    Factory --> Base
    
    Context2[Context] --> Reg
    Action2[Actions] --> Context2
    Role4[Roles] --> Context2
```

## Tool Integration Architecture

```mermaid
graph TB
    subgraph "Tool Registry"
        TR[Tool Registry]
        ToolDef[Tool Definitions]
    end
    
    subgraph "Built-in Tools"
        Search2[Search Engine]
        WebScrape[Web Scraping]
        CodeRun[Code Runner]
        GitOps[Git Operations]
        FileOps[File Operations]
    end
    
    subgraph "Advanced Tools"
        Browser2[Browser Automation]
        DALL_E[DALL-E Integration]
        OCR[OCR Tools]
        DataViz[Data Visualization]
    end
    
    subgraph "Custom Tools"
        SDK[Tool SDK]
        CustomImpl[Custom Implementations]
    end
    
    TR --> ToolDef
    ToolDef --> Search2
    ToolDef --> WebScrape
    ToolDef --> CodeRun
    ToolDef --> GitOps
    ToolDef --> FileOps
    ToolDef --> Browser2
    ToolDef --> DALL_E
    ToolDef --> OCR
    ToolDef --> DataViz
    
    SDK --> CustomImpl
    CustomImpl --> TR
    
    ActionLayer[Action Layer] --> TR
```

## Software Company Workflow (SOP)

```mermaid
stateDiagram-v2
    [*] --> UserRequirement
    
    UserRequirement --> ProductManager: Analyze Requirements
    
    ProductManager --> Architect: PRD Created
    note right of ProductManager
        Outputs:
        - Product Requirements
        - User Stories
        - Competitive Analysis
    end note
    
    Architect --> ProjectManager: Design Complete
    note right of Architect
        Outputs:
        - System Design
        - API Specifications
        - Data Structures
    end note
    
    ProjectManager --> Engineer: Tasks Assigned
    note right of ProjectManager
        Outputs:
        - Task Breakdown
        - Dependencies
        - Timeline
    end note
    
    Engineer --> QAEngineer: Code Written
    note right of Engineer
        Outputs:
        - Implementation
        - Documentation
        - Unit Tests
    end note
    
    QAEngineer --> Review: Tests Pass?
    note right of QAEngineer
        Outputs:
        - Test Results
        - Bug Reports
        - Quality Metrics
    end note
    
    Review --> Engineer: Tests Fail
    Review --> Complete: Tests Pass
    
    Complete --> [*]
```

## Execution Strategies

```mermaid
graph TB
    subgraph "Role React Modes"
        React[REACT Mode]
        ByOrder[BY_ORDER Mode]
        PlanAct[PLAN_AND_ACT Mode]
    end
    
    subgraph "REACT Mode"
        Observe1[Observe]
        Think1[Think]
        Act1[Act]
        
        Observe1 --> Think1
        Think1 --> Act1
        Act1 --> Observe1
    end
    
    subgraph "BY_ORDER Mode"
        Action1[Action 1]
        Action2[Action 2]
        ActionN[Action N]
        
        Action1 --> Action2
        Action2 --> ActionN
    end
    
    subgraph "PLAN_AND_ACT Mode"
        Plan2[Create Plan]
        Task1[Execute Task 1]
        Task2[Execute Task 2]
        Replan[Replan if needed]
        
        Plan2 --> Task1
        Task1 --> Task2
        Task2 --> Replan
        Replan --> Task1
    end
    
    Strategy[Role Strategy] --> React
    Strategy --> ByOrder
    Strategy --> PlanAct
```

## Key Design Patterns

### 1. **Observer Pattern**
- Roles observe messages from the environment
- Watch lists filter relevant messages
- Async message queue for non-blocking communication

### 2. **Action Pattern**
- Actions are composable atomic operations
- Each action has context, input, and output
- Actions can be chained and orchestrated

### 3. **Strategy Pattern**
- Different execution strategies (REACT, BY_ORDER, PLAN_AND_ACT)
- Pluggable planner implementations
- Customizable role behaviors

### 4. **Factory Pattern**
- LLM provider registry and factory
- Dynamic provider instantiation
- Configuration-driven provider selection

### 5. **Pub-Sub Pattern**
- Environment acts as message broker
- Roles publish and subscribe to messages
- Routing based on message metadata

## Extension Points

```mermaid
graph LR
    subgraph "Extensibility"
        CustomRole[Custom Roles]
        CustomAction[Custom Actions]
        CustomTool[Custom Tools]
        CustomEnv[Custom Environments]
        CustomProvider[Custom LLM Providers]
    end
    
    subgraph "Base Classes"
        RoleBase[Role Base Class]
        ActionBase[Action Base Class]
        ToolBase[Tool Registry]
        EnvBase[Environment Base]
        ProviderBase[BaseLLM]
    end
    
    CustomRole --> RoleBase
    CustomAction --> ActionBase
    CustomTool --> ToolBase
    CustomEnv --> EnvBase
    CustomProvider --> ProviderBase
    
    RoleBase --> Framework[MetaGPT Framework]
    ActionBase --> Framework
    ToolBase --> Framework
    EnvBase --> Framework
    ProviderBase --> Framework
```

## Technology Stack

- **Core**: Python 3.9+, Pydantic v2, AsyncIO
- **LLM Integration**: OpenAI, Anthropic, Google, AWS APIs
- **Vector Stores**: ChromaDB, Faiss
- **Tools**: Puppeteer (Browser), Various Python libraries
- **Storage**: File system, JSON serialization
- **Testing**: Pytest, Mock frameworks

