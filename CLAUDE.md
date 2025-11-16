# CLAUDE.md - ADK-Java Project Documentation

**Last Updated:** November 16, 2025
**Status:** Early-stage (v0.1.0) - Pre-GA feature, subject to breaking changes
**Primary Language:** Java 17+
**Build Tool:** Maven 3.x

---

## Project Overview

**Agent Development Kit (ADK) for Java** is Google's open-source, code-first toolkit for building, evaluating, and deploying sophisticated AI agents. This is the Java implementation that mirrors the Python ADK and provides deep integration with Google Cloud services and LLM providers like Claude (via Anthropic) and Gemini (via Google AI).

### Key Characteristics
- **Early Stage**: v0.1.0, Pre-GA offering subject to "Pre-GA Offerings Terms"
- **License**: Apache 2.0
- **Repository**: [google/adk-java](https://github.com/google/adk-java)
- **Java Requirements**: Java 17+ (tested on 17 and 21)
- **Code Size**: ~22,500 lines across 91+ source files in core, 4+ in dev
- **Test Coverage**: 28 test files with JUnit 5, Mockito, Truth assertions

---

## Repository Structure

```
adk-java/
├── core/                          # Main ADK library (production code)
│   ├── src/main/java/com/google/adk/
│   │   ├── agents/                # Agent framework (BaseAgent, LlmAgent, LoopAgent, etc.)
│   │   ├── flows/llmflows/        # LLM flow orchestration and conversation management
│   │   ├── tools/                 # Tool system (BaseTool, FunctionTool, MCP support)
│   │   ├── models/                # LLM integrations (Claude, Gemini, LlmRegistry)
│   │   ├── events/                # Event system and event streaming
│   │   ├── sessions/              # Session management (InMemory, VertexAI, API-based)
│   │   ├── artifacts/             # Artifact handling and storage
│   │   ├── runner/                # Agent execution engine
│   │   ├── exceptions/            # Custom exception hierarchy
│   │   └── utils/                 # Utility functions and helpers
│   ├── src/test/java/             # Unit tests (28 test files)
│   └── pom.xml                    # Core module Maven configuration
│
├── dev/                           # Development utilities and web server
│   ├── src/main/java/com/google/adk/web/
│   │   └── config/                # Spring Boot web server configuration
│   ├── browser/                   # Pre-built development UI (React/JavaScript)
│   └── pom.xml                    # Dev module Maven configuration
│
├── .github/workflows/
│   └── validation.yml             # CI/CD pipeline for compilation validation
├── README.md                       # Main project documentation
├── CONTRIBUTING.md                # Contribution guidelines (requires Google CLA)
├── LICENSE                        # Apache 2.0 license
└── java.header                    # License header template for new files
```

---

## Technology Stack

### Core Dependencies
- **AI/LLM Models:**
  - `anthropic-java` (v1.4.0) - Claude API integration
  - `anthropic-java-vertex` (v1.4.0) - Vertex AI integration for Claude
  - `google-genai` (v1.0.0) - Google Gemini API
  - `google-auth-library-oauth2-http` - Authentication

- **Web & Networking:**
  - `spring-boot` (v3.4.1) - REST server and web framework (dev module)
  - `Java-WebSocket` (v1.6.0) - WebSocket support
  - `okhttp` (v4.12.0) - HTTP client

- **Data Processing:**
  - `jackson` (v2.19.0) - JSON serialization/deserialization
  - `protobuf` (v4.31.0-RC1) - Protocol Buffers

- **Tooling & Protocols:**
  - `mcp` (v0.10.0) - Model Context Protocol support
  - `google-cloud-speech` - Speech recognition
  - `google-cloud-storage` (v2.28.0) - Cloud storage integration

- **Observability:**
  - `opentelemetry` (v1.49.0) - Distributed tracing and metrics
  - OpenTelemetry SDK, SDK Logs, SDK Trace, OTLP Exporter

- **Testing:**
  - JUnit 5 (v5.11.4) - Test framework
  - Mockito (v5.17.0) - Mocking framework
  - Truth (v1.4.4) - Fluent assertion library
  - WireMock (v2.35.1) - HTTP mocking

- **Build & Quality:**
  - Error Prone (v2.38.0) - Static analysis and bug detection
  - JaCoCo (v0.8.12) - Code coverage reporting
  - Auto-Value (v1.11.0) - Auto-generation of immutable value classes
  - Maven 3.x with artifact registry support

---

## Key Features Implemented

### 1. **Agent Framework** (`agents/` package)
- **BaseAgent**: Abstract base for all agent types
- **LlmAgent**: Direct integration with LLM providers (Claude, Gemini)
- **LoopAgent**: Agent that loops and iterates with context awareness
- **ParallelAgent**: Executes multiple agents concurrently
- **SequentialAgent**: Executes agents in sequence
- Agent configuration via builders with fluent API
- Integration with execution runners and context management

### 2. **Tool System** (`tools/` package)
- **BaseTool**: Foundation for custom tools
- **FunctionTool**: Wraps Java methods as callable tools for agents
- **AgentTool**: Enables agent-to-agent communication
- **MCP (Model Context Protocol)** support for standardized tool definitions
- **Retrieval Tools**: Information retrieval and search capabilities
- Tool context for handling credentials, auth, and memory
- Tool call validation and response processing

### 3. **LLM Flow Orchestration** (`flows/llmflows/` package)
- **BaseLlmFlow**: Base orchestration logic
- **AutoFlow**: Automatic flow generation from agent definitions
- **Contents**: Conversation message management and history
- **Functions**: LLM function call handling and orchestration
- Event-based flow control
- Streaming support for real-time LLM interactions

### 4. **LLM Model Integration** (`models/` package)
- **Claude**: Native integration with Anthropic Claude models
- **Gemini**: Native integration with Google Gemini models
- **LlmRegistry**: Service discovery and model registry
- Unified interface for different LLM providers
- Configuration and parameter management

### 5. **Session Management** (`sessions/` package)
- **InMemorySessionService**: Lightweight in-memory session storage
- **VertexAiSessionService**: Integration with Google Cloud Vertex AI
- **ApiClient**: HTTP API client for remote session management
- Session persistence and history tracking
- Event-based session updates

### 6. **Event System** (`events/` package)
- **Event**: Core event data structure
- **EventActions**: Action specifications triggered by events
- **StreamingEventProcessor**: Async streaming event handling
- Integration with observability and logging

### 7. **Development UI** (`dev/` module)
- Built-in web server using Spring Boot (v3.4.1)
- Pre-built React-based development interface
- Real-time agent testing and debugging
- WebSocket support for bi-directional communication
- OAuth integration for authentication
- Browser-based agent interaction

### 8. **Observability & Monitoring**
- OpenTelemetry integration for distributed tracing
- Event logging and structured logging
- Error tracking with custom exception hierarchy
- Code coverage via JaCoCo
- Static analysis via Error Prone

---

## What's Working Well

✅ **Core Framework**
- Agent architecture with multiple agent types (LlmAgent, LoopAgent, ParallelAgent, SequentialAgent)
- Clean separation of concerns across packages
- Fluent builder patterns for configuration
- Type-safe Java implementation with proper encapsulation

✅ **LLM Integration**
- Claude (Anthropic) integration is stable and tested
- Gemini (Google) integration is available
- Model registry and provider abstraction layer
- Support for model-specific features and configurations

✅ **Tool System**
- Flexible tool framework with multiple tool types
- MCP protocol support for standardized tools
- Tool context and credential handling foundation
- Function wrapping for Java methods

✅ **Testing Infrastructure**
- 28 test files with comprehensive coverage
- Mock-based testing with Mockito and WireMock
- Proper test utilities and helpers
- JUnit 5 setup with Truth assertions

✅ **Build & Deployment**
- Maven configuration with proper module structure
- CI/CD validation pipeline (GitHub Actions)
- Java 17/21 compatibility testing
- License header enforcement

✅ **Documentation**
- README with feature highlights and examples
- Contributing guidelines with CLA requirements
- Package-level Javadoc (standard)
- Community links (r/agentdevelopmentkit)

---

## Known Issues & Limitations

### ⚠️ **Known TODOs** (37+ identified)

**High Priority:**
- **Tool Authentication** (`tools/ToolContext.java:57-67`)
  - Credential request logic not implemented (b/414678311)
  - Auth response retrieval logic not implemented
  - Search memory logic not implemented

- **Streaming API** (`models/Claude.java:79`)
  - Claude model uses non-streaming API by default
  - TODO to switch to streaming API for better performance

- **Parallel Function Calls** (`flows/llmflows/Contents.java:191`, two tests ignored)
  - Cannot handle multiple function calls within same event
  - Related to b/412663475 - impacts concurrent tool invocation

**Medium Priority:**
- **Session Management**
  - VertexAI session service incomplete (b/414263934)
  - Append event error handling needs improvement
  - Event branch and grounding metadata missing for Python parity
  - Stateless execution not implemented (`runner/Runner.java:336`)

- **MCP (Model Context Protocol)**
  - Auth support missing (`tools/mcp/McpTool.java`)
  - McpSessionManager not implemented (`tools/mcp/McpSessionManager.java:37`)

- **Agent Validation**
  - Required field validation needs implementation (b/410859954)
  - Applies to LoopAgent and SequentialAgent

**Low Priority:**
- **Code Quality**
  - Module replacement in JavaTimeModule (`JsonBaseModel.java:38`)
  - Test deprecations (`TestUtils.java:162-167`)
  - Event actions mutability issues (`ExitLoopTool.java:24`)
  - JSON wire format (camelCase vs snake_case) (`EventActions.java:29`)

### 🔴 **Build Issues**
- **Maven Dependency Resolution**: Network-dependent, requires Maven Central access
- **Pre-GA Status**: API subject to breaking changes, not suitable for production
- **Pre-built UI**: Browser assets are compiled/minified, not easily customizable

### 📋 **Missing Features**
- **Evaluation Framework** (README mentions "Coming soon...")
- **A2A Integration**: Agent-to-agent communication examples not yet provided
- **Advanced Session Features**: Transaction support, session recovery
- **Artifact Service**: Only InMemory implementation (database backend planned)
- **Cloud Integration**: Speech recognition tools need proper setup
- **Documentation**: In-code documentation is minimal; external docs at https://google.github.io/adk-docs/ (requires access)

---

## Recent Changes (Last 30 commits)

The repository has been in steady development with consistent updates:

**Latest Commits (7619db9 - 646d113):**
- Browser asset updates (UI bundling)
- Core dependency version management
- POM configuration refinements
- Model and runner utilities
- Most commits are generic "ADK changes" with focused POM/asset modifications

**Notable Recent Commits:**
- `bc7f26f`: Runconfig.Builder to accept Iterable instead of ImmutableList (better flexibility)
- `3a285ab`: Utility class for ConcurrentHashMap creation
- `a9b872e`: Fix UI file staging
- `89d5a9e`: OAuth fix for dev UI

**Commit Pattern**: Most changes are automated via PiperOrigin-RevId (Google's internal system), making it difficult to track specific feature development from commit messages alone.

---

## Testing & Quality

### Test Statistics
- **Test Files**: 28 unit test classes
- **Test Framework**: JUnit 5 with Mockito and Truth
- **Mocking**: WireMock for HTTP endpoints
- **Code Coverage**: JaCoCo configured but metrics not visible in this environment

### Test Categories
1. **Agent Tests**: LlmAgent, LoopAgent, agent flow testing
2. **Tool Tests**: BaseTool, FunctionTool, tool context validation
3. **Flow Tests**: LLM flow orchestration, content management
4. **Session Tests**: Session service implementations
5. **Utility Tests**: JSON parsing, model registry, event handling

### Build Validation
- **CI Pipeline**: GitHub Actions workflow validates Java 17 and 21 compatibility
- **Compilation**: Clean compile on both core and dev modules
- **Installation**: Core module builds and installs to local Maven repository

---

## Development Workflow

### Building the Project

```bash
# Compile core module
cd core
mvn clean compile

# Run tests (requires Maven Central access)
mvn test

# Install to local repository
mvn install

# Compile dev module
cd ../dev
mvn clean compile
```

### Development Server

The `dev` module provides a Spring Boot web server:
```bash
cd dev
mvn spring-boot:run
```

This starts an HTTP server with:
- REST API endpoints for agent invocation
- WebSocket support for real-time communication
- React-based development UI in browser
- OAuth-secured access

### Contributing

1. **Sign Google CLA** at https://cla.developers.google.com/
2. **Follow Community Guidelines**: https://opensource.google/conduct/
3. **Create Pull Requests**: All changes require peer review
4. **Code Standards**:
   - Apache 2.0 license headers on all files
   - Java 17+ compatibility
   - Maven build compatibility
   - Unit tests for new features

---

## Next Steps & Roadmap

### Immediate Priorities

1. **Complete Tool Authentication System** (HIGH)
   - Implement credential request logic
   - Implement auth response retrieval
   - Complete search memory functionality
   - Estimated effort: 2-3 days

2. **Switch Claude to Streaming API** (HIGH)
   - Replace current non-streaming Claude implementation
   - Improve response latency
   - Enable real-time token streaming
   - Estimated effort: 1-2 days

3. **Implement Parallel Function Call Handling** (HIGH)
   - Support multiple simultaneous tool invocations
   - Handle concurrent execution safely
   - Update event processing logic
   - Estimated effort: 2-3 days

4. **Complete MCP Protocol Support** (MEDIUM)
   - Implement McpSessionManager
   - Add authentication support to McpTool
   - Full protocol compliance
   - Estimated effort: 2-3 days

5. **Enhance VertexAI Session Service** (MEDIUM)
   - Improve error handling
   - Add event branch and grounding metadata
   - Achieve Python parity
   - Estimated effort: 1-2 days

### Medium-term Goals

6. **Evaluation Framework**
   - Build agent evaluation system
   - Performance metrics and benchmarking
   - Comparison tools
   - Estimated effort: 3-5 days

7. **Enhanced Artifact Service**
   - Implement database backend (GCS, BigTable, etc.)
   - Transaction support
   - Artifact versioning
   - Estimated effort: 2-3 days

8. **Session Recovery & Persistence**
   - Implement persistent session storage
   - Session recovery after failures
   - State machine validation
   - Estimated effort: 2-3 days

9. **A2A Integration Examples**
   - Document agent-to-agent communication
   - Provide working examples
   - Performance guidance
   - Estimated effort: 1-2 days

10. **Comprehensive Documentation**
    - Expand Javadoc coverage
    - Add architectural diagrams
    - Create developer guides
    - Provide more examples
    - Estimated effort: 3-5 days

### Longer-term Vision

- Full evaluation suite matching Python ADK
- Cloud deployment templates and guides
- Integration with additional LLM providers
- Advanced multi-agent orchestration patterns
- Production-ready session management
- Enterprise features (audit, compliance, monitoring)

---

## Key Files to Know

### Core Implementation
- `agents/BaseAgent.java` - Base agent class (193+ lines)
- `agents/LlmAgent.java` - Main LLM agent implementation
- `models/Claude.java` - Claude/Anthropic integration
- `tools/BaseTool.java` - Tool framework foundation
- `flows/llmflows/Contents.java` - Conversation management
- `sessions/InMemorySessionService.java` - Local session storage
- `runner/Runner.java` - Agent execution engine

### Web & Server
- `dev/AdkWebServer.java` - Spring Boot server configuration
- `dev/browser/` - Pre-built React UI assets

### Testing
- `testing/TestUtils.java` - Test utilities and helpers
- `*Test.java` - Individual test classes

---

## Useful Resources

- **Official Documentation**: https://google.github.io/adk-docs/
- **Sample Projects**: https://github.com/google/adk-samples
- **Python ADK**: https://github.com/google/adk-python (reference implementation)
- **Model Context Protocol**: https://github.com/modelcontextprotocol/specification
- **Community**: r/agentdevelopmentkit

---

## Notes for Claude Code Users

This repository is ideal for:
- ✅ Adding new tool implementations
- ✅ Implementing missing TODOs (especially auth and streaming)
- ✅ Writing comprehensive tests
- ✅ Enhancing documentation
- ✅ Fixing known issues (parallel function calls, validation)
- ✅ Contributing to evaluation framework
- ✅ Integrating new LLM providers

**Pre-commit Checks**:
- Ensure Java 17+ compatibility
- Update `CLAUDE.md` with any architectural changes
- Add license headers to new files
- Write tests for new features
- Run `mvn clean compile` before committing

**Network Considerations**:
- Maven requires internet access to download dependencies
- Tests may fail without Maven Central access
- Pre-built UI assets cannot be rebuilt without Node.js/npm setup

---

## Summary

ADK-Java is a **well-structured, production-grade AI agent framework** in early development (v0.1.0). It provides comprehensive agent orchestration, flexible tool integration, and tight Google Cloud integration. While core functionality is solid, several features remain incomplete (notably auth, streaming, and parallel function handling). The roadmap is clear, with well-identified TODOs and a structured development path. The project is ideal for contributions and is actively maintained by Google's team.
