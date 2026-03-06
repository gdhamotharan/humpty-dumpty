# Forge Visual Builder - Complete Implementation Guide

## Overview

The Forge Visual Builder is a comprehensive drag-and-drop application builder similar to Bubble.io, Retool, or Appsmith. It enables users to create full-stack web applications without writing code.

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Visual Builder                          │
├─────────────┬─────────────────────────────┬────────────────────┤
│   Left      │         Canvas              │      Right         │
│   Panel     │                             │      Panel         │
├─────────────┼─────────────────────────────┼────────────────────┤
│ • Components│ • Drop Zones                │ • Properties       │
│ • Pages     │ • Nested Components         │ • State Manager    │
│ • Layers    │ • Resize Handles            │ • Data Sources     │
│             │ • Grid Snapping             │ • Actions          │
└─────────────┴─────────────────────────────┴────────────────────┘
```

## Features

### 1. Component Palette (`component-palette.tsx`)

45+ draggable components organized into 6 categories:

| Category | Components |
|----------|------------|
| **Layout** | Container, Row, Column, Grid, Tabs, Accordion, Modal, Drawer |
| **Display** | Text, Heading, Image, Icon, Badge, Avatar, Divider, Card |
| **Input** | Text Input, Number, Email, Password, Textarea, Select, Multiselect, Checkbox, Radio, Toggle, Slider, Date Picker, Time Picker, File Upload |
| **Data** | Table, List, Bar Chart, Line Chart, Pie Chart, Area Chart, Stat, Progress, Kanban, Calendar, Timeline |
| **Business** | Inventory Card, Order Card, Invoice Card, Product Card, Customer Card |
| **Actions** | Button, Button Group, Link, Menu |

### 2. Canvas (`builder-canvas.tsx`)

- **Drop Zones**: Accept components from palette or canvas moves
- **Nested Dropping**: Components inside containers
- **Resize Handles**: Drag corners/edges to resize
- **Keyboard Shortcuts**:
  - `Delete` - Remove selected component
  - `Arrow keys` - Move by 10px (with Shift: 1px)
  - `Ctrl+D` - Duplicate
- **Responsive Preview**: Desktop (1280x800), Tablet (768x1024), Mobile (375x812)
- **Grid Overlay**: Toggle snap-to-grid

### 3. Property Panel (`builder-property-panel.tsx`)

Four tabs for component configuration:

#### General Tab
- Component ID (read-only)
- Label/Name
- Type-specific props (content, text, placeholder, title, description, src, href, value)

#### Style Tab
- Colors: Background, Text
- Typography: Font size, weight, alignment
- Spacing: Padding, Margin
- Border: Radius, Width, Color
- Shadow: None → XL presets

#### Data Tab
- **Data Bindings**: Map component properties to data sources or state
- **Validation Rules**: Required, Min/Max, Pattern, Custom

#### Events Tab
- Event handlers: onClick, onChange, onFocus, onBlur, onSubmit, onLoad
- Visibility conditions: Show If, Disable If
- Lock/Hide controls

### 4. State Manager (`builder-state-manager.tsx`)

#### Variables
- Types: String, Number, Boolean, Object, Array
- Scopes: App (global), Page, Component
- Persistence: localStorage option
- URL Params: Sync with query strings

#### Computed Variables
- Expression-based derived values
- Auto-detected dependencies
- Reference syntax: `state.variableName`

### 5. Data Source Manager (`builder-data-source-manager.tsx`)

#### Supported Types
| Type | Features |
|------|----------|
| **REST API** | Method, URL, Headers, Params, Body |
| **GraphQL** | Endpoint, Query, Variables |
| **Static JSON** | Inline JSON data |
| **Daybooks Module** | CRM, Finance, HCM, SCM, Commerce, PLM, EHS, Treasury |

#### Behavior Settings
- Refresh Mode: Manual, On Load, Interval, On Event
- Caching: Enable/Disable with TTL
- Transform: JavaScript transformation function

### 6. Page Manager (`builder-page-manager.tsx`)

- Page CRUD with path routing
- Home page designation
- Layouts: Default, Blank, Sidebar, Dashboard
- SEO: Title, Description
- Auth: Require login, role restrictions, redirect URL
- Visibility: Hide from navigation
- Lock: Prevent accidental edits

### 7. Main Builder Page (`forge/builder/v2/page.tsx`)

Unified interface integrating all components:

#### Toolbar
- App name (editable)
- Save status indicator
- View modes: Design, Preview, Code
- Device preview toggle
- Undo/Redo
- AI Assistant toggle
- Save/Preview/Publish buttons

#### Resizable Panels
- Left: Components, Pages, Layers
- Center: Canvas with toolbar
- Right: Properties, State, Data

#### AI Assistant
- Natural language commands
- Component suggestions
- Data binding help
- Workflow creation

### 8. Public App Renderer (`(public)/apps/[id]/page.tsx`)

Runtime renderer for published apps:

- Dynamic component rendering
- State management
- Data binding resolution
- Event handling
- Navigation
- Theme application
- Dark mode support
- Responsive layout

## Database Schema

```prisma
model ForgeBuilderApp {
  id              String    @id @default(cuid())
  tenantId        String
  name            String
  description     String?
  slug            String?   @unique
  status          String    @default("draft")
  
  // App content
  pages           Json      @default("[]")
  components      Json      @default("[]")
  state           Json      @default("{}")
  dataSources     Json      @default("[]")
  actions         Json      @default("[]")
  theme           Json      @default("{}")
  settings        Json      @default("{}")
  
  // Publishing
  publishedAt     DateTime?
  publicUrl       String?   @unique
  
  // Version control
  version         Int       @default(1)
  
  // Collaboration
  lockedBy        String?
  lockedAt        DateTime?
  
  createdAt       DateTime  @default(now())
  updatedAt       DateTime  @updatedAt
  
  versions        ForgeBuilderAppVersion[]
}

model ForgeBuilderAppVersion {
  id        String   @id @default(cuid())
  appId     String
  version   Int
  snapshot  Json
  diff      Json?
  message   String?
  createdBy String
  createdAt DateTime @default(now())
  
  app       ForgeBuilderApp @relation(fields: [appId], references: [id])
}

model ForgeBuilderTemplate {
  id          String   @id @default(cuid())
  name        String
  description String?
  category    String
  thumbnail   String?
  content     Json
  tags        String[] @default([])
  isPublic    Boolean  @default(true)
  usageCount  Int      @default(0)
  rating      Float?
  createdBy   String?
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}
```

## API Endpoints

### Apps
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/forge/builder/apps` | Create app |
| GET | `/api/v1/forge/builder/apps` | List apps |
| GET | `/api/v1/forge/builder/apps/:id` | Get app |
| PUT | `/api/v1/forge/builder/apps/:id` | Update app |
| DELETE | `/api/v1/forge/builder/apps/:id` | Delete app |

### Publishing
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/forge/builder/apps/:id/publish` | Publish app |
| POST | `/api/v1/forge/builder/apps/:id/unpublish` | Unpublish app |
| GET | `/api/v1/forge/builder/public/:slug` | Get public app |

### Versions
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/forge/builder/apps/:id/versions` | List versions |
| POST | `/api/v1/forge/builder/apps/:id/restore/:version` | Restore version |

### Collaboration
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/forge/builder/apps/:id/lock` | Lock for editing |
| POST | `/api/v1/forge/builder/apps/:id/unlock` | Unlock app |

### Templates
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/forge/builder/templates` | List templates |
| GET | `/api/v1/forge/builder/templates/:id` | Get template |

### Import/Export
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/forge/builder/apps/:id/export` | Export app JSON |
| POST | `/api/v1/forge/builder/apps/import` | Import app JSON |
| POST | `/api/v1/forge/builder/apps/:id/duplicate` | Duplicate app |

## Usage Examples

### Creating a Simple Form

1. **Add Components**
   - Drag `Container` to canvas
   - Add `Text Input` components for name, email
   - Add `Button` for submit

2. **Configure Properties**
   - Set labels and placeholders
   - Add validation rules (required, email pattern)

3. **Set Up State**
   - Create `formData` variable (Object type)
   - Bind inputs to `state.formData.name`, `state.formData.email`

4. **Add Data Source**
   - Create REST API data source for submission endpoint
   - Configure POST method with body

5. **Wire Events**
   - Button onClick → Call API action
   - Show success notification

### Creating a Dashboard

1. **Set Up Data Sources**
   - Add Daybooks Module data sources for required data
   - Configure refresh on load

2. **Build Layout**
   - Add `Row` with `Stat` components for KPIs
   - Add `Table` bound to data source
   - Add `Chart` components for visualizations

3. **Add Interactivity**
   - Create filter state variables
   - Bind table/charts to filtered data
   - Add input controls to update filters

## File Structure

```
apps/web/
├── app/
│   ├── (dashboard)/forge/builder/
│   │   └── v2/page.tsx              # Main builder interface
│   └── (public)/apps/[id]/
│       └── page.tsx                  # Public app renderer
├── components/forge/
│   ├── component-palette.tsx         # Draggable components
│   ├── builder-canvas.tsx            # Drop zone canvas
│   ├── builder-property-panel.tsx    # Component properties
│   ├── builder-state-manager.tsx     # State variables
│   ├── builder-data-source-manager.tsx # Data sources
│   └── builder-page-manager.tsx      # Page management

backend/
├── prisma/schema.prisma             # Database models
└── src/routes/
    └── forge-builder.routes.ts      # API endpoints
```

## Implementation Statistics

| Component | Lines of Code | Features |
|-----------|---------------|----------|
| Component Palette | ~700 | 45+ components, search, categories |
| Canvas | ~650 | Drop zones, resize, shortcuts |
| Property Panel | ~1,100 | 4 tabs, bindings, validation |
| State Manager | ~800 | Variables, computed, persistence |
| Data Source Manager | ~900 | REST, GraphQL, Daybooks modules |
| Page Manager | ~600 | CRUD, auth, SEO |
| Main Builder | ~1,000 | Unified interface, AI, undo/redo |
| Public Renderer | ~600 | Runtime, theming, navigation |
| API Routes | ~750 | Full CRUD, versions, templates |
| **Total** | **~7,100** | |

## Competitive Comparison

| Feature | Forge Builder | Bubble.io | Retool | Appsmith |
|---------|---------------|-----------|--------|----------|
| No-code UI | ✅ | ✅ | ✅ | ✅ |
| ERP Integration | ✅ Native | ❌ | Plugins | Plugins |
| AI Assistant | ✅ | ❌ | ✅ | ❌ |
| Self-hosted | ✅ | ❌ | ✅ | ✅ |
| Version Control | ✅ | ✅ | ✅ | ✅ |
| Multi-tenant | ✅ | ❌ | ❌ | ❌ |
| Offline Support | ✅ Planned | ❌ | ❌ | ❌ |

## Next Steps

1. **Phase 1 Enhancements**
   - Layer tree view
   - Copy/paste across pages
   - Keyboard shortcuts expansion
   - Real-time collaboration

2. **Phase 2 Features**
   - Custom component creation
   - Code export (React/Vue)
   - Mobile app generation
   - Workflow automation

3. **Phase 3 Advanced**
   - Marketplace for components
   - White-label support
   - API designer
   - Database designer
