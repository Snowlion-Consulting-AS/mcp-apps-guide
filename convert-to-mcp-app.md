# Converting Existing Apps to MCP Apps

This prompt helps you convert an existing application into an MCP App following the official [Model Context Protocol Apps specification](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/).

## What is an MCP App?

MCP Apps = Tool + UI Resource. They enable interactive UIs (dashboards, forms, visualizations) to render directly inside MCP-compatible clients like Claude, ChatGPT, Goose, and VS Code.

## How to Use This Prompt

1. Copy the prompt below
2. Fill in the placeholders in the "My Existing App" section with details about your specific app
3. Paste into Claude Code along with your existing codebase
4. Claude will analyze your existing code and convert it to the MCP Apps structure

---

## Prompt

```
You are helping me convert an existing application into an MCP App that follows the official Model Context Protocol Apps specification.

## What is an MCP App?
MCP Apps = Tool + UI Resource. They enable interactive UIs (dashboards, forms, visualizations) to render directly inside MCP-compatible clients like Claude, ChatGPT, Goose, and VS Code.

## My Existing App
[DESCRIBE YOUR APP HERE - e.g., "A BOM extractor that takes a PDF/Excel file and extracts bill of materials data, displaying it in a table with filtering and export options"]

Current tech stack: [LIST YOUR CURRENT STACK - e.g., React, Node.js, etc.]

## Your Task
Convert this app into an MCP App with the following structure:

### 1. Project Structure
Create this folder structure:
```
my-mcp-app/
├── src/
│   ├── server.ts        # MCP server with tool + resource registration
│   └── client/
│       ├── main.ts      # Frontend entry point using App class
│       └── index.html   # UI template
├── dist/                # Build output
├── tsconfig.json        # Client TypeScript config
├── tsconfig.server.json # Server TypeScript config
├── vite.config.ts       # Bundles UI into single HTML file
└── package.json
```

### 2. Dependencies
```json
{
  "dependencies": {
    "@modelcontextprotocol/ext-apps": "^1.0.1",
    "@modelcontextprotocol/sdk": "^1.0.0",
    "express": "^4.18.0",
    "cors": "^2.8.5"
  },
  "devDependencies": {
    "typescript": "^5.0.0",
    "vite": "^5.0.0",
    "vite-plugin-singlefile": "^2.0.0"
  }
}
```

### 3. Server Implementation (server.ts)
Use this pattern to register the tool and UI resource:

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { registerAppTool, registerAppResource, RESOURCE_MIME_TYPE } from "@modelcontextprotocol/ext-apps";
import fs from "fs";
import path from "path";

const server = new McpServer({ name: "my-app", version: "1.0.0" });

// Define the resource URI that links tool to UI
const resourceUri = "ui://my-tool/mcp-app.html";

// Register the tool with UI metadata
registerAppTool(server, "my-tool-name", {
  title: "My Tool Title",
  description: "What this tool does",
  inputSchema: {
    type: "object",
    properties: {
      // Define your input parameters here
    }
  },
  _meta: {
    ui: { resourceUri }  // This links the tool to the UI
  }
}, async (args) => {
  // Your tool logic here - process the input and return data
  const result = await processData(args);
  return { data: result };
});

// Register the UI resource
registerAppResource(server, resourceUri, resourceUri,
  { mimeType: RESOURCE_MIME_TYPE },
  () => fs.readFileSync(path.join(__dirname, "../dist/mcp-app.html"), "utf-8")
);

// Start server (Streamable HTTP or stdio)
server.listen();
```

### 4. Frontend Implementation (client/main.ts)
Use the App class for host communication:

```typescript
import { App } from "@modelcontextprotocol/ext-apps";

const app = new App({
  name: "my-app",
  version: "1.0.0"
});

// Receive tool results from the host
app.ontoolresult = (result) => {
  // Render your UI with the data
  renderUI(result.data);
};

// Call other server tools from your UI (e.g., for user interactions)
async function handleUserAction(params: any) {
  const response = await app.callServerTool({
    name: "another-tool",
    arguments: params
  });
  // Handle response
}

// Update the model's context (e.g., when user makes a selection)
async function updateContext(selection: any) {
  await app.updateModelContext({
    content: [{ type: "text", text: `User selected: ${JSON.stringify(selection)}` }]
  });
}

// Connect to host
app.connect();
```

### 5. Vite Config (vite.config.ts)
Bundle everything into a single HTML file:

```typescript
import { defineConfig } from "vite";
import { viteSingleFile } from "vite-plugin-singlefile";

export default defineConfig({
  plugins: [viteSingleFile()],
  build: {
    outDir: "dist",
    rollupOptions: {
      input: "src/client/index.html"
    }
  }
});
```

### 6. Key Patterns to Follow

**Tool → UI Connection**: Always include `_meta.ui.resourceUri` in your tool definition pointing to a `ui://` resource.

**Bidirectional Communication**:
- Host → App: Use `app.ontoolresult` to receive data
- App → Host: Use `app.callServerTool()` to invoke tools, `app.updateModelContext()` to update conversation context

**Security**: UIs run in sandboxed iframes. Don't rely on direct DOM access outside your app.

**Framework Flexibility**: You can use React, Vue, Svelte, or vanilla JS for the frontend. The server code remains the same.

### 7. What to Preserve from My Existing App
- Keep all existing business logic
- Keep the UI components but wrap them with the MCP App class
- Convert any API calls to tool invocations where appropriate

Please convert my app following this structure. Start by analyzing my current implementation and then provide the converted MCP App code.
```

---

## Example: BOM Extractor

For a BOM extractor app, fill in the placeholder like this:

```
## My Existing App
A BOM (Bill of Materials) extractor that:
- Takes PDF or Excel files as input
- Extracts component lists, quantities, part numbers
- Displays results in an interactive table with filtering
- Allows export to CSV/JSON

Current tech stack: React frontend, Node.js backend, PDF.js for parsing
```

---

## Resources

- [MCP Apps Announcement Blog Post](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/)
- [GitHub: @modelcontextprotocol/ext-apps](https://github.com/modelcontextprotocol/ext-apps)
- [MCP Apps Quickstart Guide](https://modelcontextprotocol.github.io/ext-apps/api/documents/Quickstart.html)
- [MCP Apps Examples](https://github.com/modelcontextprotocol/ext-apps/tree/main/examples)
