# Forge Workflow Builder

Complete visual workflow builder for the Daybooks Forge platform, enabling no-code automation similar to SAP Workflow or Zapier.

## Overview

The Workflow Builder provides a drag-and-drop interface for creating automated workflows that integrate with all Daybooks modules and external services.

### Key Features

- **Visual Canvas**: React Flow-based drag-and-drop canvas with zoom, pan, grid snapping, and minimap
- **21 Node Types**: Triggers, Actions, Logic, and Output nodes covering all automation needs
- **Variable System**: Support for `{{variable}}` syntax with auto-completion
- **Error Handling**: Configurable retry, fallback, and error strategies per node
- **Execution Engine**: Full synchronous and async execution with detailed logging
- **Version Control**: Built-in version history with restore capability
- **Templates**: Pre-built workflow templates for common scenarios

## Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Frontend (Next.js)                           │
├─────────────────────────────────────────────────────────────────────┤
│  apps/web/app/(dashboard)/forge/workflows/                          │
│    ├── page.tsx              # Workflow list page                   │
│    └── [id]/page.tsx         # Workflow editor page                 │
│                                                                     │
│  apps/web/components/forge/                                         │
│    ├── workflow-canvas.tsx   # React Flow canvas component          │
│    ├── workflow-nodes.tsx    # Custom node components + palette     │
│    ├── workflow-property-panel.tsx  # Node configuration panel      │
│    └── types.ts              # TypeScript type definitions          │
├─────────────────────────────────────────────────────────────────────┤
│                        Backend (Express)                            │
├─────────────────────────────────────────────────────────────────────┤
│  backend/src/routes/forge-workflows.ts    # REST API endpoints      │
│  backend/src/services/workflow-execution.ts  # Execution engine     │
├─────────────────────────────────────────────────────────────────────┤
│                        Database (Prisma)                            │
├─────────────────────────────────────────────────────────────────────┤
│  ForgeWorkflow         # Main workflow definition                   │
│  ForgeWorkflowVersion  # Version history                            │
│  ForgeWorkflowExecution # Execution records                         │
│  ForgeWorkflowLog      # Execution logs                             │
│  ForgeWorkflowTemplate # Pre-built templates                        │
└─────────────────────────────────────────────────────────────────────┘
```

## Node Types

### Triggers (4 types)
| Type | Description | Configuration |
|------|-------------|---------------|
| `trigger-manual` | Start workflow manually | None |
| `trigger-schedule` | Run on a cron schedule | `cron`, `timezone` |
| `trigger-event` | Triggered by system events | `event` name |
| `trigger-http` | Receive HTTP webhook | `method`, `path` |

### Actions (8 types)
| Type | Description | Configuration |
|------|-------------|---------------|
| `action-api` | Make HTTP API calls | `method`, `url`, `headers`, `body` |
| `action-database` | Execute database operations | `operation`, `table`, `query` |
| `action-email` | Send email notifications | `to`, `subject`, `body`, `isHtml` |
| `action-create-record` | Create a new record | `entity`, `data` |
| `action-update-record` | Update existing record | `entity`, `id`, `data` |
| `action-delete-record` | Delete a record | `entity`, `id` |
| `action-transform` | Transform data with JS | `expression` |
| `action-ai-agent` | Use AI agent for processing | `agent`, `prompt` |

### Logic (5 types)
| Type | Description | Configuration |
|------|-------------|---------------|
| `logic-decision` | Conditional branching | `condition` |
| `logic-loop` | Iterate over items | `source`, `itemVariable`, `maxIterations` |
| `logic-parallel` | Execute branches in parallel | None |
| `logic-delay` | Wait for duration | `delay` (ms) |
| `logic-error-handler` | Handle errors from nodes | `onError` |

### Outputs (4 types)
| Type | Description | Configuration |
|------|-------------|---------------|
| `output-success` | Mark successful completion | None |
| `output-failure` | Mark failed completion | `message` |
| `output-webhook` | Send result to webhook | `url`, `method` |
| `output-return` | Return workflow result | `value` |

## API Endpoints

### Workflows CRUD
```
GET    /api/forge/workflows           # List all workflows
POST   /api/forge/workflows           # Create new workflow
GET    /api/forge/workflows/:id       # Get workflow by ID
PUT    /api/forge/workflows/:id       # Update workflow
DELETE /api/forge/workflows/:id       # Delete workflow
```

### Workflow Lifecycle
```
POST   /api/forge/workflows/:id/deploy   # Deploy (activate) workflow
POST   /api/forge/workflows/:id/archive  # Archive workflow
POST   /api/forge/workflows/:id/restore/:versionNumber  # Restore version
```

### Execution
```
POST   /api/forge/workflows/:id/test     # Test run (sync)
POST   /api/forge/workflows/:id/execute  # Execute (async)
GET    /api/forge/workflows/:id/executions  # Get execution history
```

### Templates
```
GET    /api/forge/workflows/templates/list  # List available templates
POST   /api/forge/workflows/templates/:templateId/clone  # Clone template
```

### Dashboard
```
GET    /api/forge/workflows/stats/dashboard  # Get dashboard stats
```

## Variable System

Variables can be used throughout node configurations using the `{{variable}}` syntax.

### Built-in Variables
- `{{trigger}}` - Trigger payload
- `{{timestamp}}` - Execution timestamp
- `{{executionId}}` - Unique execution ID
- `{{workflowId}}` - Workflow ID

### Node Output Variables
Each node's output is available to downstream nodes:
- `{{nodeId.output}}` - Full output of a node
- `{{nodeId.output.field}}` - Specific field from output

### Example
```json
{
  "to": "{{trigger.email}}",
  "subject": "Order {{trigger.orderId}} Confirmed",
  "body": "Your order of {{action-1.output.total}} has been confirmed."
}
```

## Error Handling

Each node can configure error handling behavior:

| Strategy | Description |
|----------|-------------|
| `stop` | Stop workflow execution on error (default) |
| `continue` | Skip the error and continue to next node |
| `retry` | Retry the node with exponential backoff |
| `fallback` | Execute a fallback node instead |

### Retry Configuration
```json
{
  "errorHandling": {
    "strategy": "retry",
    "retryCount": 3,
    "retryDelay": 1000
  }
}
```

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl/Cmd + Z` | Undo |
| `Ctrl/Cmd + Shift + Z` | Redo |
| `Ctrl/Cmd + S` | Save workflow |
| `Delete / Backspace` | Delete selected node |

## Database Schema

### ForgeWorkflow
```prisma
model ForgeWorkflow {
  id              String   @id @default(cuid())
  tenantId        String
  name            String
  description     String?
  category        String?
  trigger         Json     // WorkflowTrigger
  nodes           Json     // WorkflowNode[]
  connections     Json     // WorkflowConnection[]
  variables       Json     // WorkflowVariable[]
  status          String   @default("draft") // draft, active, paused, archived
  currentVersion  Int      @default(1)
  // ... stats, timestamps
}
```

### ForgeWorkflowExecution
```prisma
model ForgeWorkflowExecution {
  id            String   @id @default(cuid())
  workflowId    String
  status        String   // pending, running, completed, failed, cancelled
  triggeredBy   String
  context       Json     // Input context
  nodeResults   Json     // Record<nodeId, NodeResult>
  // ... timestamps
}
```

## Usage Examples

### Creating a Lead Notification Workflow

1. Drag **Event Trigger** to canvas
2. Configure event: `lead.created`
3. Drag **Send Email** action
4. Configure:
   - To: `sales@company.com`
   - Subject: `New Lead: {{trigger.name}}`
   - Body: `A new lead from {{trigger.company}}`
5. Connect trigger → email
6. Add **Success** output node
7. Connect email → success
8. Click **Save** then **Deploy**

### Order Fulfillment with Error Handling

```
[HTTP Trigger] → [Create Order] → [Decision: inventory > 0?]
                                         ├── Yes → [Reserve Inventory] → [Send Confirmation] → [Success]
                                         └── No → [Add to Backorder] → [Send Backorder Notice] → [Success]
```

## Best Practices

1. **Start Simple**: Begin with simple workflows and add complexity gradually
2. **Use Variables**: Leverage the variable system for dynamic content
3. **Handle Errors**: Configure error handling for critical operations
4. **Test First**: Always use test run before deploying
5. **Version Control**: Save versions before major changes
6. **Document**: Add descriptions to workflows and nodes
7. **Monitor**: Check execution history regularly for failures

## Competitive Comparison

| Feature | Daybooks Forge | SAP Workflow | Zapier |
|---------|-------------|--------------|--------|
| Visual Builder | ✅ | ✅ | ✅ |
| 21+ Node Types | ✅ | ❌ | ❌ |
| AI Agent Integration | ✅ | ❌ | ❌ |
| Error Handling | ✅ | ✅ | Limited |
| Version Control | ✅ | ✅ | ❌ |
| Custom Code | ✅ | Limited | Limited |
| Self-Hosted | ✅ | ❌ | ❌ |
| Pricing | $99/mo | $10K+/year | $199/mo |

## Support

For issues or feature requests, contact:
- Email: support@daybooks.com
- Documentation: https://docs.daybooks.com/forge/workflows
