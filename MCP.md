# Model Context Protocol (MCP)
### Understanding the Protocol Connecting AI Models with External Tools, Data and Applications

**Category:** Artificial Intelligence | AI Engineering | Backend Engineering | Distributed Systems

---

## 1. What Is MCP?

**Model Context Protocol (MCP)** is an open protocol that standardizes how AI applications communicate with external tools, data sources and services.

It was introduced by Anthropic in November 2024.

Traditionally, connecting an AI application to multiple external services requires developers to build separate integrations for each service.

MCP provides a standardized communication interface through which AI applications can discover and interact with compatible external capabilities.

Think of MCP as a common communication standard between AI applications and external systems.

### Simple analogy

Consider USB.

Before standardized connectors became widespread, different devices often required different connection methods.

USB introduced a common interface for connecting different devices.

Similarly, MCP provides a common protocol for connecting AI applications with external capabilities.

**Important:** MCP does not make an AI model intelligent by itself. It provides a standardized way for AI applications to access external capabilities.

---

## 2. Why Was MCP Needed?

Imagine building an AI assistant that needs to:

- Read files from your computer.
- Query a PostgreSQL database.
- Search the internet.
- Access GitHub repositories.
- Interact with external APIs.
- Retrieve information from business applications.

Without a common protocol, developers might need to implement and maintain individual integrations for each service.

This creates several challenges:

1. Integration complexity.
2. Repeated development work.
3. Different communication formats.
4. Difficult maintenance.
5. Poor interoperability between applications.

MCP addresses these problems by standardizing communication between AI applications and external services.

---

## 3. MCP Architecture

MCP follows a client-server architecture.

Its three fundamental components are:

### A. MCP Host

The host is the AI application that manages the overall interaction.

Examples include AI-powered IDEs and desktop assistants.

Responsibilities:

- Manages the AI interaction.
- Coordinates MCP clients.
- Controls access to connected servers.
- Manages user permissions and context.

### B. MCP Client

The client is the component inside the host that establishes and maintains communication with an MCP server.

Responsibilities:

- Establishes connections.
- Handles protocol communication.
- Sends requests.
- Receives responses.
- Manages protocol capabilities.

### C. MCP Server

An MCP server exposes external capabilities to an MCP client.

It can provide access to:

- Filesystems.
- Databases.
- APIs.
- Development tools.
- Search systems.
- Business applications.

An MCP server does not necessarily need to run on a remote cloud machine. It can also run locally.

### Architecture diagram

```text
              USER
                |
                v
        +----------------+
        |   MCP HOST     |
        |                |
        |  AI Application|
        +----------------+
                |
                v
        +----------------+
        |   MCP CLIENT   |
        |                |
        | Protocol Layer |
        +----------------+
                |
          MCP Protocol
                |
        +----------------+
        |   MCP SERVER   |
        |                |
        | Tools          |
        | Resources      |
        | Prompts        |
        +----------------+
                |
        +-------+--------+
        |       |        |
        v       v        v
      Files   Database  External API
```

---

## 4. Three Main MCP Server Capabilities

MCP servers can expose three important primitives.

### 4.1 Tools

Tools are executable functions that an AI application can discover and invoke.

Examples:

- Execute a database query.
- Create a GitHub issue.
- Send an API request.
- Perform a calculation.
- Search a filesystem.

Example conceptual tool:

```python
def calculate_sum(a, b):
    return a + b
```

An MCP server can expose this function as a tool with a defined name, description and input schema.

The AI application can then decide when to invoke it.

### 4.2 Resources

Resources provide contextual data to an AI application.

Examples:

- Database records.
- Documentation.
- Configuration files.
- Project files.
- Application logs.

Resources are generally identified using URIs.

Example:

```text
file:///project/README.md
```

A resource provides information rather than directly performing an action.

### 4.3 Prompts

Prompts are reusable prompt templates exposed by an MCP server.

They help standardize common interactions.

Examples:

- Generate a code review.
- Analyze a database schema.
- Summarize project documentation.
- Investigate application errors.

### Comparison

| Primitive | Primary purpose | Example |
|---|---|---|
| Tools | Perform actions | Create GitHub issue |
| Resources | Provide information | Read documentation |
| Prompts | Provide reusable templates | Code review prompt |

---

## 5. How Does MCP Work?

Consider an AI assistant connected to a PostgreSQL database through an MCP server.

A simplified workflow:

1. The user asks the AI to retrieve customer information.
2. The AI application receives the request.
3. The MCP client communicates with the database MCP server.
4. The server advertises its available tools.
5. The AI application selects an appropriate tool.
6. The MCP client sends a tool invocation request.
7. The MCP server validates and executes the operation.
8. The server returns the result.
9. The AI model interprets the returned information.
10. The assistant presents the answer.

### Important distinction

The AI model does not automatically gain direct access to your database.

The host, client, server and underlying permissions determine what operations are available.

---

## 6. MCP Communication Protocol

MCP uses JSON-RPC 2.0 as its message format.

JSON-RPC is a lightweight remote procedure call protocol that allows software components to communicate through structured messages.

Example request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/list",
  "params": {}
}
```

Example response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "tools": [
      {
        "name": "calculate_sum",
        "description": "Adds two numbers"
      }
    ]
  }
}
```

These examples illustrate the message structure. Actual MCP tool definitions also include input schemas and other protocol metadata.

### Transport mechanisms

MCP supports standardized communication transports, including:

**1. STDIO (Standard Input/Output)**

- Commonly used for local MCP servers.
- The host launches a local server process.
- Communication happens through standard input and output streams.

**2. Streamable HTTP**

- Used for communication with remote MCP servers.
- Supports HTTP-based request and response communication.
- Can support server-to-client streaming.

---

## 7. MCP vs Traditional API Integration

MCP does not replace APIs.

Instead, it standardizes how AI applications discover and interact with capabilities exposed through MCP servers.

| Feature | Traditional API Integration | MCP |
|---|---|---|
| Communication | API-specific | Standardized protocol |
| Tool discovery | Usually custom | Standardized discovery |
| AI integration | Requires application-specific logic | Designed for AI application integration |
| Data exchange | Depends on API | JSON-RPC-based protocol |
| Interoperability | Depends on implementation | Common protocol |
| Function execution | API endpoints | MCP tools |

An MCP server can itself communicate with an existing REST API.

For example:

```text
AI Application
      |
      v
  MCP Client
      |
      v
  MCP Server
      |
      v
  REST API
      |
      v
External Application
```

MCP and REST APIs therefore solve different but complementary problems.

---

## 8. Practical Applications of MCP

### Software Development

An AI coding assistant could:

- Read source code.
- Inspect project structures.
- Search documentation.
- Run approved tests.
- Create GitHub issues.
- Assist with debugging.

### Database Engineering

An AI
