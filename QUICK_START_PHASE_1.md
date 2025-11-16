# Quick Start: Phase 1.1 Implementation Guide
## Build Your First MCP Types in 60 Minutes

**Goal**: Implement basic Pydantic types for MCP protocol

**Prerequisites**:
- Python 3.10+ installed
- Basic understanding of Python type hints
- Familiarity with JSON

**Outcome**: Working type system that can parse MCP messages

---

## ⚡ **Step 0: Environment Setup (10 minutes)**

### **1. Create Project Structure**

```bash
# Navigate to workspace
cd /home/user

# Create mini-SDK project
mkdir -p mini-mcp-sdk/{src/mcp,tests/unit,docs/adrs,examples}
cd mini-mcp-sdk

# Initialize uv project
uv init .

# Add dependencies
uv add pydantic
uv add --dev pytest pyright ruff

# Verify installation
uv run python --version  # Should be 3.10+
uv run python -c "import pydantic; print(pydantic.__version__)"  # Should be 2.x
```

### **2. Create Initial Files**

```bash
# Create Python package
touch src/mcp/__init__.py
touch src/mcp/types.py

# Create test file
touch tests/unit/test_types.py

# Create README
touch README.md
```

Your structure should look like:
```
mini-mcp-sdk/
├── src/
│   └── mcp/
│       ├── __init__.py
│       └── types.py          # ← We'll implement this
├── tests/
│   └── unit/
│       └── test_types.py     # ← We'll write tests here
├── docs/
│   └── adrs/
│       └── (ADRs here)
├── pyproject.toml
└── README.md
```

---

## 📝 **Step 1: Implement Basic Types (20 minutes)**

### **File: `src/mcp/types.py`**

Start with the absolute minimum:

```python
"""
MCP Python SDK - Type Definitions
Phase 1.1: Basic types for JSON-RPC protocol
"""

from pydantic import BaseModel, ConfigDict, Field
from typing import Any

# Protocol version constants
LATEST_PROTOCOL_VERSION = "2025-06-18"
DEFAULT_NEGOTIATED_VERSION = "2025-03-26"

# Type aliases for common types
RequestId = int | str
ProgressToken = str | int


# ============================================================================
# BASE TYPES
# ============================================================================

class RequestParams(BaseModel):
    """Base class for request parameters."""
    model_config = ConfigDict(extra="allow")


class Request(BaseModel):
    """
    JSON-RPC 2.0 Request message.

    Example:
        {
            "jsonrpc": "2.0",
            "id": 1,
            "method": "tools/call",
            "params": {"name": "add", "arguments": {"a": 1, "b": 2}}
        }
    """
    jsonrpc: str = "2.0"
    id: RequestId
    method: str
    params: dict[str, Any] | None = None

    model_config = ConfigDict(extra="allow")


class Response(BaseModel):
    """
    JSON-RPC 2.0 Response message.

    Example:
        {
            "jsonrpc": "2.0",
            "id": 1,
            "result": {"content": [{"type": "text", "text": "3"}]}
        }
    """
    jsonrpc: str = "2.0"
    id: RequestId
    result: dict[str, Any] | None = None
    error: dict[str, Any] | None = None

    model_config = ConfigDict(extra="allow")


class Notification(BaseModel):
    """
    JSON-RPC 2.0 Notification (no id, no response expected).

    Example:
        {
            "jsonrpc": "2.0",
            "method": "notifications/progress",
            "params": {"progress": 0.5}
        }
    """
    jsonrpc: str = "2.0"
    method: str
    params: dict[str, Any] | None = None

    model_config = ConfigDict(extra="allow")


# ============================================================================
# CONTENT TYPES
# ============================================================================

class TextContent(BaseModel):
    """Plain text content."""
    type: str = "text"
    text: str

    model_config = ConfigDict(extra="allow")


# ============================================================================
# MCP PRIMITIVES (simplified for Phase 1.1)
# ============================================================================

class Tool(BaseModel):
    """
    MCP Tool definition.

    Example:
        {
            "name": "add",
            "description": "Add two numbers",
            "inputSchema": {
                "type": "object",
                "properties": {
                    "a": {"type": "number"},
                    "b": {"type": "number"}
                },
                "required": ["a", "b"]
            }
        }
    """
    name: str
    description: str | None = None
    inputSchema: dict[str, Any] = Field(
        description="JSON Schema for tool input validation"
    )

    model_config = ConfigDict(extra="allow")


# Add Resource and Prompt in future commits (Phase 1.3)
```

**What we built**:
- ✅ Basic JSON-RPC messages (Request, Response, Notification)
- ✅ Content type (TextContent)
- ✅ MCP primitive (Tool)
- ✅ Extra fields allowed everywhere
- ✅ Type hints for IDE support

**What we skipped** (for now):
- Generic types (Phase 1.2)
- Complex content types (Phase 1.4)
- Complete protocol messages (Phase 1.5)

---

## ✅ **Step 2: Write Tests (15 minutes)**

### **File: `tests/unit/test_types.py`**

```python
"""
Tests for MCP type definitions
Phase 1.1: Basic type validation
"""

import pytest
from pydantic import ValidationError

from mcp.types import (
    Request,
    Response,
    Notification,
    TextContent,
    Tool,
)


class TestBasicMessages:
    """Test JSON-RPC message parsing."""

    def test_request_valid(self):
        """Test parsing valid request."""
        data = {
            "jsonrpc": "2.0",
            "id": 1,
            "method": "tools/call",
            "params": {"name": "add", "arguments": {"a": 1, "b": 2}}
        }

        request = Request.model_validate(data)

        assert request.jsonrpc == "2.0"
        assert request.id == 1
        assert request.method == "tools/call"
        assert request.params["name"] == "add"

    def test_request_missing_required_field(self):
        """Test that missing required fields raise error."""
        data = {
            "jsonrpc": "2.0",
            # Missing "id" and "method"
        }

        with pytest.raises(ValidationError) as exc_info:
            Request.model_validate(data)

        # Check that validation caught missing fields
        errors = exc_info.value.errors()
        assert any(e["loc"] == ("id",) for e in errors)
        assert any(e["loc"] == ("method",) for e in errors)

    def test_request_extra_fields_allowed(self):
        """Test that extra fields are preserved (protocol evolution)."""
        data = {
            "jsonrpc": "2.0",
            "id": 1,
            "method": "tools/call",
            "params": {},
            "futureField": "future value"  # Extra field
        }

        request = Request.model_validate(data)

        # Extra field should not cause error
        assert request.id == 1

    def test_response_with_result(self):
        """Test parsing successful response."""
        data = {
            "jsonrpc": "2.0",
            "id": 1,
            "result": {"content": [{"type": "text", "text": "Hello"}]}
        }

        response = Response.model_validate(data)

        assert response.id == 1
        assert response.result["content"][0]["text"] == "Hello"
        assert response.error is None

    def test_response_with_error(self):
        """Test parsing error response."""
        data = {
            "jsonrpc": "2.0",
            "id": 1,
            "error": {"code": -32600, "message": "Invalid request"}
        }

        response = Response.model_validate(data)

        assert response.id == 1
        assert response.error["code"] == -32600
        assert response.result is None

    def test_notification_no_id(self):
        """Test that notifications don't have id field."""
        data = {
            "jsonrpc": "2.0",
            "method": "notifications/progress",
            "params": {"progress": 0.5}
        }

        notification = Notification.model_validate(data)

        assert notification.method == "notifications/progress"
        assert notification.params["progress"] == 0.5


class TestContentTypes:
    """Test MCP content types."""

    def test_text_content(self):
        """Test TextContent parsing."""
        data = {
            "type": "text",
            "text": "Hello, world!"
        }

        content = TextContent.model_validate(data)

        assert content.type == "text"
        assert content.text == "Hello, world!"

    def test_text_content_default_type(self):
        """Test TextContent type defaults to 'text'."""
        content = TextContent(text="Hi")

        assert content.type == "text"


class TestMCPPrimitives:
    """Test MCP primitive types."""

    def test_tool_minimal(self):
        """Test Tool with minimal required fields."""
        data = {
            "name": "add",
            "inputSchema": {
                "type": "object",
                "properties": {
                    "a": {"type": "number"},
                    "b": {"type": "number"}
                }
            }
        }

        tool = Tool.model_validate(data)

        assert tool.name == "add"
        assert tool.description is None
        assert "properties" in tool.inputSchema

    def test_tool_with_description(self):
        """Test Tool with optional description."""
        data = {
            "name": "add",
            "description": "Add two numbers",
            "inputSchema": {"type": "object"}
        }

        tool = Tool.model_validate(data)

        assert tool.name == "add"
        assert tool.description == "Add two numbers"


class TestSerialization:
    """Test JSON serialization."""

    def test_request_to_json(self):
        """Test Request serialization to JSON."""
        request = Request(
            id=1,
            method="tools/call",
            params={"name": "add"}
        )

        json_str = request.model_dump_json()

        assert '"id": 1' in json_str or '"id":1' in json_str
        assert '"method": "tools/call"' in json_str or '"method":"tools/call"' in json_str

    def test_round_trip(self):
        """Test parse JSON → Pydantic → JSON produces same data."""
        original_data = {
            "jsonrpc": "2.0",
            "id": 42,
            "method": "tools/call",
            "params": {"name": "test"}
        }

        # Parse
        request = Request.model_validate(original_data)

        # Serialize
        output_data = request.model_dump(mode="json")

        # Compare (order-independent)
        assert output_data["id"] == original_data["id"]
        assert output_data["method"] == original_data["method"]
        assert output_data["params"] == original_data["params"]


# ============================================================================
# RUN TESTS
# ============================================================================

if __name__ == "__main__":
    pytest.main([__file__, "-v"])
```

**Run the tests**:
```bash
cd /home/user/mini-mcp-sdk

# Run tests
uv run pytest tests/unit/test_types.py -v

# Expected output:
# test_types.py::TestBasicMessages::test_request_valid PASSED
# test_types.py::TestBasicMessages::test_request_missing_required_field PASSED
# ... (all tests should pass)
```

---

## 🔍 **Step 3: Type Checking (5 minutes)**

Create `pyproject.toml` configuration:

```toml
[tool.pyright]
include = ["src"]
pythonVersion = "3.10"
typeCheckingMode = "basic"

[tool.ruff]
line-length = 120
target-version = "py310"

[tool.ruff.lint]
select = ["E", "F", "I"]
```

**Run type checker**:
```bash
# Check types
uv run pyright src/mcp/types.py

# Expected: 0 errors

# Format code
uv run ruff format src/

# Lint code
uv run ruff check src/
```

---

## 📖 **Step 4: Compare with Full SDK (5 minutes)**

Open both files side-by-side:

```bash
# Your implementation
less src/mcp/types.py

# Full SDK (reference)
less /home/user/python-sdk/src/mcp/types.py
```

**Questions to ask**:
1. What types did the full SDK add that we skipped?
2. Why did they use Generic types?
3. What additional validation do they have?
4. How do they handle the `_meta` field?

**Document findings**: `docs/comparisons/phase1-types-comparison.md`

---

## ✍️ **Step 5: Write ADR-001 (5 minutes)**

Based on template at `/home/user/python-sdk/docs/adrs/ADR-001-pydantic-type-system.md`, write your own reflection:

```markdown
# ADR-001: Pydantic Type System (My Implementation)

## What I Learned
- [Your insights here]

## Challenges
- [What was difficult]

## Decisions
- [Why I chose certain approaches]

## Next Steps
- [What to improve in Phase 1.2]
```

Save to: `docs/adrs/ADR-001-my-reflection.md`

---

## 🚀 **Step 6: Commit Your Work (5 minutes)**

```bash
# Initialize git (if not already)
git init
git checkout -b claude/mini-python-interpreter-design-01F26PLbZ7u86K9W7kUaBbZe

# Stage files
git add .

# Commit with detailed message
git commit -m "[Phase 1.1] Project setup + basic Pydantic types

Implements foundational MCP protocol types using Pydantic v2.

MCP SDK Reference: /home/user/python-sdk/src/mcp/types.py:1-100
MCP Spec: https://modelcontextprotocol.io/specification/2025-06-18

Design Decisions:
- Use Pydantic v2 for type safety and validation
- Allow extra fields for protocol evolution
- Start with simple types, add generics in Phase 1.2
- Minimal implementation: Request, Response, Notification, Tool

Learning Outcomes:
1. Understand Pydantic BaseModel basics
2. Learn JSON-RPC 2.0 message structure
3. See importance of extra fields for compatibility
4. Practice test-driven development

Tests: All 12 tests passing
Type Check: 0 errors (pyright)
Coverage: Basic message types, content types, MCP primitives

Next: Phase 1.2 - Add Generic types for type safety
See: docs/adrs/ADR-001-my-reflection.md"

# Push to remote
git remote add origin <your-repo-url>
git push -u origin claude/mini-python-interpreter-design-01F26PLbZ7u86K9W7kUaBbZe
```

---

## ✅ **Verification Checklist**

Before moving to Phase 1.2, verify:

- [ ] All tests pass: `uv run pytest`
- [ ] Type checking passes: `uv run pyright src/`
- [ ] Code formatted: `uv run ruff format src/`
- [ ] No lint errors: `uv run ruff check src/`
- [ ] Commit created with detailed message
- [ ] ADR-001 reflection written
- [ ] Can explain why Pydantic over dataclasses
- [ ] Understand extra fields purpose

---

## 🎯 **What You Built**

In 60 minutes, you:

✅ Set up a Python project with uv
✅ Installed Pydantic and dev tools
✅ Implemented basic MCP types
✅ Wrote comprehensive tests
✅ Verified with type checker
✅ Compared with full SDK
✅ Committed your work

**You now have**:
- Working type system for MCP
- Test suite to prevent regressions
- Understanding of Pydantic validation
- Foundation for Phase 1.2 (Generic types)

---

## 🚀 **Next Steps: Phase 1.2**

**Goal**: Add Generic types for type safety

**Preview**:
```python
from typing import Generic, TypeVar, Literal

RequestParamsT = TypeVar("RequestParamsT", bound=RequestParams)
MethodT = TypeVar("MethodT", bound=str)

class Request(BaseModel, Generic[RequestParamsT, MethodT]):
    method: MethodT
    params: RequestParamsT

# Type-safe usage
class CallToolParams(BaseModel):
    name: str
    arguments: dict

request: Request[CallToolParams, Literal["tools/call"]]
# IDE now knows request.params.name exists!
```

**Time Estimate**: 45 minutes
**Difficulty**: ⭐⭐⭐☆☆

**Read Before Starting**:
- [Python Generic Types](https://docs.python.org/3/library/typing.html#generics)
- [Pydantic Generic Models](https://docs.pydantic.dev/latest/concepts/models/#generic-models)
- Full SDK: `/home/user/python-sdk/src/mcp/types.py:77-100`

---

## 🆘 **Troubleshooting**

### **Tests Fail with Import Error**
```bash
# Error: ModuleNotFoundError: No module named 'mcp'

# Solution: Install package in development mode
uv pip install -e .
```

### **Pyright Shows Errors**
```bash
# Error: Type "dict[str, Any]" is not assignable to "RequestParams"

# Solution: Check model_config = ConfigDict(extra="allow")
# Make sure all BaseModel classes have this config
```

### **Tests Pass But Coverage Is Low**
```bash
# Install coverage tool
uv add --dev pytest-cov

# Run tests with coverage
uv run pytest --cov=src/mcp --cov-report=html

# Open htmlcov/index.html to see what's not covered
```

---

## 📚 **Resources**

- **Pydantic Docs**: https://docs.pydantic.dev/latest/
- **MCP Specification**: https://modelcontextprotocol.io/specification/2025-06-18
- **Full SDK Reference**: /home/user/python-sdk/src/mcp/types.py
- **Learning Framework**: /home/user/python-sdk/LEARNING_FRAMEWORK.md
- **ADR Template**: /home/user/python-sdk/docs/adrs/ADR-001-pydantic-type-system.md

---

**Happy coding! 🎉**

**Questions?** Review the learning framework or inspect the full SDK implementation.
