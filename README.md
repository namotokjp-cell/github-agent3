# github-agent3

## Model Context Protocol (MCP)

Model Context Protocol (MCP) is an open protocol that standardizes how AI assistants connect to external tools and data sources.

### Why MCP matters

- **Standard integration layer**: One consistent way for models to call tools across different providers.
- **Safer access patterns**: Servers can define clear schemas, permissions, and boundaries.
- **Composable workflows**: You can combine file systems, APIs, databases, and custom tools in one assistant flow.

### Core pieces

- **MCP Host**: The app that runs the AI assistant.
- **MCP Client**: Connects from the host to MCP servers.
- **MCP Server**: Exposes tools/resources with JSON schemas.
- **Tools and Resources**: Structured actions and read-only data made available to the model.

### Typical flow

1. The model decides it needs external context or an action.
2. The host asks the MCP server for available capabilities.
3. The model calls a tool with schema-validated arguments.
4. The server executes and returns structured results.
5. The model uses those results to continue the task.

### Learn more

- MCP intro: https://modelcontextprotocol.io/
- Specification: https://spec.modelcontextprotocol.io/
