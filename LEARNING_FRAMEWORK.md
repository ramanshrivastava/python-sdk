# MCP Python SDK - Learning Framework
## Reasoning-Based, Historically-Grounded Implementation Guide

> **Inspired by**: The mini-Python interpreter learning approach
> **Goal**: Understand and implement the MCP Python SDK from scratch through systematic, atomic learning steps
> **Branch**: `claude/mini-python-interpreter-design-01F26PLbZ7u86K9W7kUaBbZe`

---

## 📊 **Quick Reference**

### **What's in the Current MCP Python SDK**
- **Total Code**: ~14,300 lines of Python
- **Files**: 86 Python files
- **Main Components**: 7 (Types, Transport, Server, Client, Auth, Shared, CLI)
- **Transports**: 3 (stdio, SSE, Streamable HTTP)
- **Protocol Versions**: Multiple (2025-03-26 default, 2025-06-18 latest)
- **Type System**: Pydantic v2 models

### **What Your Mini Implementation Should Have**
- **Target Size**: 3,000-5,000 lines of Python
- **Core Transports**: 2 (stdio, simple HTTP)
- **Basic Types**: Essential MCP protocol types only
- **Server Types**: 2 (Low-level, simplified FastMCP)
- **Client**: Basic ClientSession
- **Auth**: Skip for MVP (add in Phase 2)
- **Testing**: Comprehensive unit + integration tests

---

## 🏗️ **Architecture Overview**

```
MCP Application
         ↓
    TYPE SYSTEM      (300-500 lines)
         ↓
    Protocol Messages (Request, Response, Notification)
         ↓
    TRANSPORT LAYER  (600-1,000 lines)
  ├─ stdio
  ├─ SSE (Phase 2)
  └─ Streamable HTTP (Phase 2)
         ↓
    SERVER LAYER     (1,000-1,500 lines)
  ├─ Low-level Server
  └─ FastMCP (simplified)
         ↓
    CLIENT LAYER     (800-1,200 lines)
  ├─ ClientSession
  └─ Transport Clients
         ↓
    SHARED UTILITIES (400-600 lines)
  ├─ Session Management
  ├─ Context
  └─ Message Handling
         ↓
    Results
```

---

## 📅 **Historical Timeline**

This SDK's evolution mapped to MCP protocol development:

| Date | MCP Version | Key Changes | SDK Impact |
|------|------------|-------------|------------|
| 2024-11-05 | Initial | MCP protocol conception | First SDK implementation |
| 2025-03-26 | 2025-03-26 | Default protocol version | Core protocol stabilized |
| 2025-06-18 | 2025-06-18 | Structured output support | Added structuredContent, outputSchema |
| Ongoing | Next | OAuth 2.1, auth extensions | Full authorization support |

---

## 🎯 **Phased Implementation Plan**

### **Phase 1: Type System & Protocol Messages** (Est. 5 commits, ~800 lines)

**Historical Context**: MCP protocol 2025-03-26 - Core message types

| Commit | Feature | ADR | MCP Spec Ref | Lines | Learning Focus |
|--------|---------|-----|--------------|-------|----------------|
| 1.1 | Project setup + basic types | ADR-001 | types.py:1-100 | 150 | Pydantic models, JSON-RPC basics |
| 1.2 | Request/Response/Notification base | ADR-002 | types.py:82-120 | 200 | Generic types, protocol structure |
| 1.3 | Tool, Resource, Prompt types | ADR-003 | types.py:200-500 | 250 | MCP primitives |
| 1.4 | Content types (Text, Image, Embedded) | ADR-004 | types.py:600-800 | 150 | Multimodal content |
| 1.5 | Complete protocol messages | ADR-005 | types.py:900-1350 | 250 | All message types |

**Checkpoint 1**: Create a script that validates MCP messages

---

### **Phase 2: Transport Layer - stdio** (Est. 4 commits, ~600 lines)

**Historical Context**: stdio transport - MCP's simplest transport

| Commit | Feature | ADR | SDK Ref | Lines | Learning Focus |
|--------|---------|-----|---------|-------|----------------|
| 2.1 | Stream abstractions | ADR-006 | shared/session.py:50-150 | 150 | Async streams, JSON-RPC framing |
| 2.2 | stdio transport (server) | ADR-007 | server/stdio.py | 200 | Process spawning, stdin/stdout |
| 2.3 | stdio transport (client) | ADR-008 | client/stdio/__init__.py | 150 | Client-side stdio |
| 2.4 | Message routing & handling | ADR-009 | shared/session.py:200-400 | 200 | Request/response correlation |

**Checkpoint 2**: Build echo server/client over stdio

---

### **Phase 3: Low-Level Server** (Est. 5 commits, ~1,200 lines)

**Historical Context**: Low-level server - Direct protocol control

| Commit | Feature | ADR | SDK Ref | Lines | Learning Focus |
|--------|---------|-----|---------|-------|----------------|
| 3.1 | Server base & capabilities | ADR-010 | server/lowlevel/server.py:1-200 | 250 | Capability negotiation |
| 3.2 | Request handlers & routing | ADR-011 | server/lowlevel/server.py:200-400 | 300 | Decorator pattern, routing |
| 3.3 | Tools implementation | ADR-012 | server/lowlevel/server.py:400-600 | 250 | Tool discovery, execution |
| 3.4 | Resources implementation | ADR-013 | server/lowlevel/server.py:600-750 | 200 | Resource exposure |
| 3.5 | Prompts & initialization | ADR-014 | server/lowlevel/server.py:750-900 | 200 | Prompt templates, lifecycle |

**Checkpoint 3**: Implement a working MCP server with tools and resources

---

### **Phase 4: Client Session** (Est. 4 commits, ~800 lines)

**Historical Context**: Client session - Consuming MCP servers

| Commit | Feature | ADR | SDK Ref | Lines | Learning Focus |
|--------|---------|-----|---------|-------|----------------|
| 4.1 | ClientSession base | ADR-015 | client/session.py:1-200 | 250 | Session initialization |
| 4.2 | Tool calling | ADR-016 | client/session.py:200-400 | 200 | Client-side tool invocation |
| 4.3 | Resource reading | ADR-017 | client/session.py:400-550 | 200 | Resource consumption |
| 4.4 | Sampling & elicitation | ADR-018 | client/session.py:550-700 | 150 | Model interaction |

**Checkpoint 4**: Build a client that calls tools and reads resources

---

### **Phase 5: FastMCP (Simplified)** (Est. 5 commits, ~1,000 lines)

**Historical Context**: FastMCP - High-level ergonomic API

| Commit | Feature | ADR | SDK Ref | Lines | Learning Focus |
|--------|---------|-----|---------|-------|----------------|
| 5.1 | FastMCP core & decorators | ADR-019 | server/fastmcp/server.py:1-300 | 300 | Decorator-based API |
| 5.2 | Tool decorator & metadata | ADR-020 | server/fastmcp/tools/ | 250 | Function introspection |
| 5.3 | Resource decorator & URI templates | ADR-021 | server/fastmcp/resources/ | 250 | URI routing, templates |
| 5.4 | Context injection | ADR-022 | server/fastmcp/server.py:600-900 | 200 | Dependency injection |
| 5.5 | Structured output support | ADR-023 | server/fastmcp/tools/ | 200 | Schema generation, validation |

**Checkpoint 5**: Build FastMCP server with structured output

---

### **Phase 6: Advanced Transports** (Est. 4 commits, ~800 lines)

**Historical Context**: SSE and Streamable HTTP - Production transports

| Commit | Feature | ADR | SDK Ref | Lines | Learning Focus |
|--------|---------|-----|---------|-------|----------------|
| 6.1 | SSE transport basics | ADR-024 | server/sse.py | 250 | Server-Sent Events |
| 6.2 | Streamable HTTP (stateless) | ADR-025 | server/streamable_http.py:1-400 | 300 | HTTP-based transport |
| 6.3 | Session management | ADR-026 | server/streamable_http_manager.py | 200 | Session state, resumability |
| 6.4 | Client-side HTTP transports | ADR-027 | client/streamable_http.py | 250 | HTTP client implementation |

**Checkpoint 6**: Run server over HTTP, connect with client

---

### **Phase 7: Integration & Polish** (Est. 3 commits, ~500 lines)

**Historical Context**: CLI tools and utilities

| Commit | Feature | ADR | SDK Ref | Lines | Learning Focus |
|--------|---------|-----|---------|-------|----------------|
| 7.1 | CLI framework | ADR-028 | cli/cli.py | 200 | Click CLI, commands |
| 7.2 | Inspector & dev tools | ADR-029 | cli/ | 200 | Development workflow |
| 7.3 | Error handling & logging | ADR-030 | shared/ | 150 | Production-ready error handling |

**Checkpoint 7**: Complete SDK with CLI tools

---

## 📝 **Architecture Decision Record (ADR) Template**

Each commit includes an ADR following this format:

```markdown
# ADR-XXX: [Decision Title]

**Status**: Accepted
**Date**: 2025-01-XX
**Commit**: [hash]
**MCP SDK Reference**: [file:line]
**MCP Spec Reference**: [spec section]

## Context
What problem are we solving? What constraints exist?

## Decision
What approach did we choose?

### Code Example
```python
# Our mini-SDK implementation
[code snippet]
```

## Rationale

### Why This Approach?
1. Reason 1
2. Reason 2

### Alternatives Considered
- **Alternative A**: [why rejected]
- **Alternative B**: [why rejected]

## MCP SDK Comparison

### What Full SDK Does
[Explanation + file references]

### What We're Doing Differently
[Simplifications + rationale]

## Historical Evolution
- **MCP 2025-03-26**: [original approach]
- **MCP 2025-06-18**: [modern approach]

## Trade-offs

### Benefits
✅ Benefit 1
✅ Benefit 2

### Limitations
❌ Limitation 1
❌ Limitation 2

## Learning Outcomes
After this commit, you should understand:
1. [Concept 1]
2. [Concept 2]
3. [Concept 3]

## References
- **MCP SDK**: /home/user/python-sdk/src/mcp/[file]:[lines]
- **MCP Spec**: https://modelcontextprotocol.io/specification/[version]/[section]
- **PEP**: [if applicable]

## Exercises
1. [Hands-on exercise]
2. [Extension challenge]
3. [Debugging task]
```

---

## 🎓 **Learning Checkpoint Template**

```markdown
# Phase X Checkpoint: [Phase Name]

## Self-Assessment Quiz

### Conceptual Understanding
1. **Question**: Why did we choose [design decision]?
   - **Answer**: [expected answer]
   - **Reference**: ADR-XXX

### Code Comprehension
1. **Question**: What does this code do?
   ```python
   [code snippet]
   ```
   - **Answer**: [explanation]

## Hands-On Exercises

### Exercise 1: Extend the Feature
- **Task**: Add support for [new feature]
- **Difficulty**: ⭐⭐☆☆☆
- **Estimated Time**: 30 minutes
- **Learning Goal**: Understand [concept]
- **Hints**:
  - Consider how MCP SDK does this in [file:line]
  - You'll need to modify [files]

### Exercise 2: Debug the Code
- **Task**: We've introduced a bug in [component]. Find and fix it.
- **Difficulty**: ⭐⭐⭐☆☆
- **Bug Description**: [what breaks]

## Comparative Analysis

### Mini-SDK vs Full SDK

| Aspect | Mini-SDK | Full SDK | Why Different? |
|--------|----------|----------|----------------|
| Lines of code | 500 | 1,350 | We skip pagination, advanced features |
| Transports | stdio | stdio, SSE, HTTP | Focus on core transport |

## Performance Benchmark
Run `pytest benchmarks/phase-X` and compare results:
- **Expectation**: [what should happen]
- **Bottleneck**: [where is it slow]
- **Full SDK's Solution**: [how they optimize]

## Next Steps
Before moving to Phase X+1, ensure you can:
- [ ] Explain [concept] to someone else
- [ ] Modify the code to add [feature]
- [ ] Identify the performance bottleneck
- [ ] Read the equivalent SDK code comfortably
```

---

## 📚 **Project Structure**

```
mini-mcp-sdk/
├── README.md                      # Project overview
├── LEARNING_GUIDE.md              # How to use this project
├── HISTORICAL_TIMELINE.md         # MCP protocol evolution
│
├── docs/
│   ├── adrs/                      # Architecture Decision Records
│   │   ├── 001-pydantic-models.md
│   │   ├── 002-jsonrpc-protocol.md
│   │   └── ...
│   │
│   ├── comparisons/               # Mini vs Full SDK
│   │   ├── types-comparison.md
│   │   ├── server-comparison.md
│   │   └── ...
│   │
│   ├── diagrams/                  # Visual architecture
│   │   ├── message-flow.svg
│   │   ├── server-architecture.svg
│   │   └── ...
│   │
│   ├── checkpoints/               # Learning checkpoints
│   │   ├── phase1-checkpoint.md
│   │   ├── phase2-checkpoint.md
│   │   └── ...
│   │
│   └── references/                # MCP references
│       ├── spec-sections.md
│       ├── sdk-commits.md
│       └── related-protocols.md
│
├── src/
│   ├── mcp/                       # Main package
│   │   ├── __init__.py
│   │   ├── types.py               # Phase 1: Type system
│   │   │
│   │   ├── shared/                # Phase 2: Shared utilities
│   │   │   ├── session.py
│   │   │   ├── context.py
│   │   │   └── README.md
│   │   │
│   │   ├── server/                # Phase 3: Server
│   │   │   ├── lowlevel/
│   │   │   │   ├── server.py
│   │   │   │   └── README.md
│   │   │   ├── fastmcp/           # Phase 5: FastMCP
│   │   │   │   ├── server.py
│   │   │   │   ├── tools/
│   │   │   │   └── resources/
│   │   │   ├── stdio.py           # Phase 2: stdio transport
│   │   │   ├── sse.py             # Phase 6: SSE transport
│   │   │   └── streamable_http.py # Phase 6: HTTP transport
│   │   │
│   │   └── client/                # Phase 4: Client
│   │       ├── session.py
│   │       ├── stdio/
│   │       └── streamable_http.py
│   │
├── tests/
│   ├── unit/                      # Unit tests per module
│   ├── integration/               # End-to-end tests
│   ├── benchmarks/                # Performance tests
│   └── exercises/                 # Learning exercises
│
├── examples/                      # Example servers/clients
│   ├── 01-echo-server.py
│   ├── 02-calculator-server.py
│   ├── 03-resource-server.py
│   └── ...
│
└── tools/                         # Development tools
    ├── inspector/                 # MCP inspector
    ├── visualizer/                # Message visualizer
    └── profiler/                  # Performance profiler
```

---

## 🎯 **Commit Message Format**

```
[Phase X.Y] Title - Historical Context

Brief description of what this commit implements.

MCP SDK Reference: src/mcp/[file]:[lines]
MCP Spec Reference: [section]
Historical Note: This mirrors MCP [version]'s [feature]

Design Decisions:
- Decision 1: [rationale]
- Decision 2: [rationale]

Trade-offs:
- We simplified [X] because [Y]
- We kept [A] to preserve [B]

Learning Outcomes:
1. Understand [concept]
2. See how [feature] works
3. Compare [approach A] vs [approach B]

See docs/adrs/ADR-XXX.md for full decision record.
```

---

## 🚀 **Getting Started**

### **Step 1: Understand the Full SDK**
```bash
# Explore the reference implementation
cd /home/user/python-sdk
uv run --frozen pytest  # Run tests
uv run --frozen pyright # Type check

# Read key files in order:
# 1. src/mcp/types.py - Protocol types
# 2. src/mcp/shared/session.py - Session management
# 3. src/mcp/server/lowlevel/server.py - Low-level server
# 4. src/mcp/client/session.py - Client session
# 5. src/mcp/server/fastmcp/server.py - FastMCP
```

### **Step 2: Set Up Mini-SDK Project**
```bash
# Create project structure
mkdir -p mini-mcp-sdk/{src/mcp,tests,docs/adrs,examples,tools}
cd mini-mcp-sdk
uv init .
uv add pydantic anyio httpx pytest
```

### **Step 3: Start Phase 1, Commit 1.1**
```bash
# Create first ADR
vim docs/adrs/001-pydantic-models.md

# Implement basic types
vim src/mcp/types.py

# Write tests
vim tests/test_types.py

# Commit
git add .
git commit -m "[Phase 1.1] Project setup + basic Pydantic types

Implements foundational Pydantic models for MCP protocol.

MCP SDK Reference: src/mcp/types.py:1-100
MCP Spec Reference: Basic message types

Design Decisions:
- Use Pydantic v2 for validation
- Allow extra fields (ConfigDict(extra='allow'))
- Generic types for Request/Response

Learning Outcomes:
1. Understand JSON-RPC message structure
2. See how Pydantic models work
3. Learn MCP protocol basics

See docs/adrs/ADR-001.md for details."
```

---

## 📊 **What's New in This Approach?**

| Enhancement | Benefit |
|-------------|---------|
| **Architecture Decision Records** | Understand **why** not just **what** |
| **Historical Timeline** | See MCP protocol evolution |
| **Learning Checkpoints** | Active learning, not passive reading |
| **Comparative Analysis** | Explicit mini vs full SDK differences |
| **MCP Spec References** | Learn protocol design rationale |
| **Performance Benchmarks** | Understand optimization trade-offs |
| **Hands-on Exercises** | Apply knowledge, extend code |
| **Phased Implementation** | Atomic, testable commits |

---

## 🎓 **Learning Principles**

1. **One Concept Per Commit**: Each commit introduces exactly one new concept
2. **Always Working Code**: Every commit should pass all tests
3. **Compare Don't Copy**: Understand full SDK, implement your way
4. **Test First When Possible**: Write tests to understand requirements
5. **Document Decisions**: Every "why" matters more than "how"
6. **Incremental Complexity**: Simple → Complex, never the reverse
7. **Real-World Usage**: Each phase ends with working example

---

## 📖 **Recommended Reading Order**

### **Week 1: Understanding MCP**
1. [MCP Specification](https://modelcontextprotocol.io/specification/2025-06-18)
2. `/home/user/python-sdk/README.md` - Overview
3. `/home/user/python-sdk/src/mcp/types.py` - Protocol types
4. Create ADR-001 through ADR-005

### **Week 2-3: Core Implementation**
5. Implement Phase 1 (Types)
6. Implement Phase 2 (stdio transport)
7. Implement Phase 3 (Low-level server)
8. Complete Checkpoints 1-3

### **Week 4-5: Client & High-Level API**
9. Implement Phase 4 (Client)
10. Implement Phase 5 (FastMCP)
11. Complete Checkpoints 4-5

### **Week 6+: Advanced Features**
12. Implement Phase 6 (HTTP transports)
13. Implement Phase 7 (CLI tools)
14. Complete Checkpoints 6-7
15. Build your own MCP server!

---

## ✅ **Success Criteria**

By the end, you should be able to:

- [ ] Explain the MCP protocol message flow
- [ ] Implement a working MCP server from scratch
- [ ] Build a client that connects to any MCP server
- [ ] Add new tools, resources, and prompts easily
- [ ] Understand trade-offs in transport design
- [ ] Debug MCP protocol issues
- [ ] Read and contribute to the full SDK codebase
- [ ] Design your own protocol extensions

---

## 🔗 **References**

### **MCP Resources**
- [MCP Specification](https://modelcontextprotocol.io/specification/latest)
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)
- [MCP Servers Repository](https://github.com/modelcontextprotocol/servers)

### **Protocol & Standards**
- [JSON-RPC 2.0](https://www.jsonrpc.org/specification)
- [OAuth 2.1](https://oauth.net/2.1/)
- [Server-Sent Events](https://html.spec.whatwg.org/multipage/server-sent-events.html)

### **Python Libraries**
- [Pydantic v2](https://docs.pydantic.dev/)
- [anyio](https://anyio.readthedocs.io/)
- [httpx](https://www.python-httpx.org/)

---

**Ready to start building? Let's implement Phase 1, Commit 1.1! 🚀**
