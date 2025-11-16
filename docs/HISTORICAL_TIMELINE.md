# MCP Python SDK - Historical Timeline
## Evolution of the Model Context Protocol and SDK

This document maps the evolution of the MCP protocol and Python SDK, connecting each phase of our learning implementation to real-world development milestones.

---

## 📅 **Timeline: MCP Protocol & SDK Development**

### **2024 Q4: Genesis**

#### **November 2024 - Initial Release**
**Context**: Anthropic announces Model Context Protocol

**Key Features**:
- Core primitives: Tools, Resources, Prompts
- JSON-RPC 2.0 messaging
- stdio transport
- Basic client-server architecture

**SDK Impact**:
- Initial Python SDK implementation
- Low-level server API
- Basic type definitions
- stdio transport only

**Learning Phases**: Phase 1, 2, 3

---

### **2025 Q1: Stabilization**

#### **March 2025 - Protocol Version 2025-03-26**
**Context**: Default protocol version established

**Key Features**:
- Standardized capability negotiation
- Pagination support for list operations
- Progress notifications
- Resource subscriptions
- Logging framework

**SDK Changes**:
```python
# Before
class Server:
    def __init__(self, name: str):
        self.name = name

# After (2025-03-26)
class Server:
    def __init__(self, name: str):
        self.capabilities = ServerCapabilities(
            resources={"subscribe": True},
            tools={"listChanged": True},
        )
```

**Learning Phases**: Phase 3, 4

**Commits in Our Learning Path**:
- 3.1: Server capabilities
- 3.5: Initialization protocol
- 4.1: Client capability negotiation

---

#### **March 2025 - FastMCP Introduction**
**Context**: High-level API for easier server development

**Key Features**:
- Decorator-based API (@mcp.tool(), @mcp.resource())
- Automatic type introspection
- Context injection
- Built-in development tools

**SDK Changes**:
```python
# Low-level (original)
@server.call_tool()
async def handle_tool(name: str, arguments: dict) -> list[TextContent]:
    if name == "add":
        return [TextContent(text=str(arguments["a"] + arguments["b"]))]

# FastMCP (new)
@mcp.tool()
def add(a: int, b: int) -> int:
    """Add two numbers"""
    return a + b
```

**Learning Phases**: Phase 5

**Commits in Our Learning Path**:
- 5.1: FastMCP core
- 5.2: Tool decorator
- 5.3: Resource decorator
- 5.4: Context injection

---

### **2025 Q2: Advanced Features**

#### **June 2025 - Protocol Version 2025-06-18**
**Context**: Latest protocol version with structured output

**Key Features**:
- **Structured Output**: Tools can return typed, validated data
- **Output Schemas**: JSON Schema validation for tool responses
- **Backward Compatibility**: Both structured and unstructured responses

**Protocol Changes**:
```python
# Before (2025-03-26)
class Tool:
    name: str
    description: str
    inputSchema: dict  # Only input schema

# After (2025-06-18)
class Tool:
    name: str
    description: str
    inputSchema: dict
    outputSchema: dict | None  # NEW: Output validation

class CallToolResult:
    content: list[Content]
    structuredContent: dict | None  # NEW: Typed output
    isError: bool
    _meta: dict | None
```

**SDK Changes**:
```python
# Before: Unstructured only
@mcp.tool()
def get_weather(city: str) -> str:
    return f"Temperature: 22°C in {city}"

# After: Structured output
from pydantic import BaseModel

class WeatherData(BaseModel):
    temperature: float
    condition: str
    city: str

@mcp.tool()
def get_weather(city: str) -> WeatherData:
    return WeatherData(
        temperature=22.5,
        condition="sunny",
        city=city
    )
```

**Learning Phases**: Phase 5 (advanced)

**Commits in Our Learning Path**:
- 5.5: Structured output support
- 5.6: Output schema generation

---

#### **June 2025 - Transport Evolution**

**Context**: Production-ready transports beyond stdio

**Key Features**:
- **SSE (Server-Sent Events)**: HTTP-based bidirectional
- **Streamable HTTP**: Stateful and stateless modes
- **Session Management**: Resumable sessions
- **CORS Support**: Browser-based clients

**Transport Comparison**:

| Transport | Bidirectional | Stateful | Use Case |
|-----------|--------------|----------|----------|
| stdio | Yes (pipes) | Process lifetime | Local development, CLI |
| SSE | Partial (polling) | Yes | Web apps, long-running |
| Streamable HTTP | Yes (SSE fallback) | Optional | Production, cloud |

**SDK Changes**:
```python
# stdio (Phase 2)
mcp.run(transport="stdio")

# SSE (Phase 6)
mcp.run(transport="sse", host="0.0.0.0", port=8080)

# Streamable HTTP (Phase 6)
mcp.run(transport="streamable-http", stateless_http=True)
```

**Learning Phases**: Phase 6

**Commits in Our Learning Path**:
- 6.1: SSE transport
- 6.2: Streamable HTTP (stateless)
- 6.3: Session management
- 6.4: Client-side HTTP

---

#### **June 2025 - OAuth 2.1 Authorization**

**Context**: Protected resources and enterprise deployment

**Key Features**:
- **Resource Server** role for MCP servers
- **RFC 9728** (Protected Resource Metadata) for AS discovery
- **Token Verification** protocol
- **Authorization Scopes**

**Architecture**:
```
┌─────────────────┐
│ Authorization   │
│ Server (AS)     │──┐
└─────────────────┘  │
                     │ 1. Discovery (RFC 9728)
                     │
┌─────────────────┐  │
│ MCP Client      │──┘
│                 │
│                 │  2. Get token from AS
│                 │
│                 │──┐ 3. Use token with RS
└─────────────────┘  │
                     │
┌─────────────────┐  │
│ MCP Server      │◄─┘
│ (Resource       │
│  Server - RS)   │
└─────────────────┘
```

**SDK Changes**:
```python
# Before: No auth
mcp = FastMCP("MyServer")

# After: OAuth 2.1
from mcp.server.auth import TokenVerifier, AuthSettings

mcp = FastMCP(
    "MyServer",
    token_verifier=MyTokenVerifier(),
    auth=AuthSettings(
        issuer_url="https://auth.example.com",
        resource_server_url="http://localhost:8000",
        required_scopes=["read", "write"]
    )
)
```

**Learning Phases**: Phase 8 (beyond MVP)

---

### **2025 Q3+: Future Roadmap**

#### **Planned Features**
- **Enhanced Sampling**: Multi-turn conversations, tool use in sampling
- **Resource Templates**: Dynamic resource discovery
- **Completion API**: Argument auto-completion
- **Elicitation**: User input with validation
- **Performance Optimizations**: Connection pooling, batching
- **Advanced Error Recovery**: Retry mechanisms, fallbacks

---

## 🔍 **Key Design Decisions & Their History**

### **1. Why Pydantic for Types?**

**Decision**: Use Pydantic v2 for all protocol types

**Timeline**:
- **Nov 2024**: Initial choice during SDK creation
- **Reason**: Type safety, validation, JSON Schema generation
- **Alternative Considered**: dataclasses (rejected: no validation)

**Impact on Learning**:
```python
# Phase 1.1: Learn Pydantic basics
class Request(BaseModel):
    method: str
    params: dict | None
    model_config = ConfigDict(extra="allow")

# Phase 1.3: Learn Generic types
RequestParamsT = TypeVar("RequestParamsT", bound=RequestParams)
class Request(BaseModel, Generic[RequestParamsT, MethodT]):
    method: MethodT
    params: RequestParamsT
```

**ADR**: ADR-001

---

### **2. Why JSON-RPC 2.0?**

**Decision**: Use JSON-RPC 2.0 as message protocol

**Timeline**:
- **Nov 2024**: Adopted from protocol specification
- **Reason**: Standard, simple, request-response + notifications
- **Alternative Considered**: gRPC (rejected: complexity), REST (rejected: not bidirectional)

**Protocol Structure**:
```json
// Request
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "add",
    "arguments": {"a": 1, "b": 2}
  }
}

// Response
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [{"type": "text", "text": "3"}]
  }
}

// Notification (no id)
{
  "jsonrpc": "2.0",
  "method": "notifications/progress",
  "params": {"progress": 0.5}
}
```

**ADR**: ADR-002

---

### **3. Why Multiple Transports?**

**Decision**: Support stdio, SSE, and Streamable HTTP

**Timeline**:
- **Nov 2024**: stdio only (MVP)
- **Dec 2024**: SSE added (web deployment)
- **Mar 2025**: Streamable HTTP (production)

**Rationale**:
- **stdio**: Local development, simplest
- **SSE**: Web apps, browser support
- **Streamable HTTP**: Production, stateless/stateful, resumable

**Transport Evolution**:
```python
# Phase 2: stdio only
async with stdio_server() as (read, write):
    await server.run(read, write)

# Phase 6: Multiple transports
# Choose based on deployment
if deployment == "local":
    mcp.run(transport="stdio")
elif deployment == "web":
    mcp.run(transport="sse")
elif deployment == "production":
    mcp.run(transport="streamable-http", stateless_http=True)
```

**ADR**: ADR-007, ADR-024, ADR-025

---

### **4. Why Two Server APIs (Low-level + FastMCP)?**

**Decision**: Provide both low-level control and high-level ergonomics

**Timeline**:
- **Nov 2024**: Low-level server only
- **Mar 2025**: FastMCP added

**Comparison**:

| Aspect | Low-Level | FastMCP |
|--------|-----------|---------|
| **Control** | Full protocol access | Abstracted |
| **Verbosity** | High | Low |
| **Use Case** | Advanced, custom | Quick development |
| **Learning Curve** | Steep | Gentle |

**Example**:
```python
# Low-level: Full control, verbose
@server.list_tools()
async def list_tools() -> list[Tool]:
    return [Tool(name="add", inputSchema={...})]

@server.call_tool()
async def call_tool(name: str, args: dict) -> CallToolResult:
    if name == "add":
        result = args["a"] + args["b"]
        return CallToolResult(content=[TextContent(text=str(result))])

# FastMCP: Automatic, concise
@mcp.tool()
def add(a: int, b: int) -> int:
    """Add two numbers"""
    return a + b
```

**ADR**: ADR-010, ADR-019

---

## 🎯 **Mapping Learning Phases to Historical Milestones**

| Learning Phase | MCP Timeline | Key Milestone |
|----------------|--------------|---------------|
| **Phase 1**: Types | Nov 2024 | Initial protocol design |
| **Phase 2**: stdio Transport | Nov 2024 | First working transport |
| **Phase 3**: Low-level Server | Nov-Dec 2024 | Core server implementation |
| **Phase 4**: Client | Dec 2024 | Client SDK |
| **Phase 5**: FastMCP | Mar 2025 | High-level API |
| **Phase 6**: HTTP Transports | Mar-Jun 2025 | Production deployments |
| **Phase 7**: CLI Tools | Jun 2025 | Developer experience |
| **Phase 8**: OAuth (Future) | Jun 2025+ | Enterprise features |

---

## 📚 **Historical References**

### **MCP Specification Versions**
- [2025-03-26 (Default)](https://modelcontextprotocol.io/specification/2025-03-26)
- [2025-06-18 (Latest)](https://modelcontextprotocol.io/specification/2025-06-18)

### **SDK Repository History**
- [Initial Commit](https://github.com/modelcontextprotocol/python-sdk/commits/main)
- [FastMCP Introduction](https://github.com/modelcontextprotocol/python-sdk) (search for "FastMCP")
- [Structured Output PR](https://github.com/modelcontextprotocol/python-sdk) (search for "structuredContent")

### **Related Protocols**
- [JSON-RPC 2.0](https://www.jsonrpc.org/specification) (2010)
- [OAuth 2.1](https://oauth.net/2.1/) (Draft)
- [RFC 9728 - Protected Resource Metadata](https://www.rfc-editor.org/rfc/rfc9728.html) (2024)

---

## 🔮 **Future Evolution (Speculative)**

Based on current trends and community needs:

### **2025 Q4**
- **Multi-modal Resources**: Audio, video support
- **Streaming Responses**: Chunked tool outputs
- **Batch Operations**: Multiple tools in one request

### **2026 Q1**
- **Resource Caching**: Client-side resource cache
- **Tool Chaining**: Automatic multi-tool workflows
- **Enhanced Sampling**: Agents with tool use

### **2026 Q2+**
- **Federation**: Multiple MCP servers cooperating
- **Plugin System**: Extend protocol dynamically
- **GraphQL Transport**: Alternative to JSON-RPC

---

**This timeline will be updated as the MCP protocol and SDK evolve.**

**Last Updated**: 2025-11-16
