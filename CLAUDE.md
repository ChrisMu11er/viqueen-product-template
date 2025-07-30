# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Developer Personas

This project includes developer personas in `PERSONAS.md` that define specialized roles for different aspects of development. When asking for help, you can specify which persona should handle your request:

- **Frontend Engineer**: React/TypeScript UI development only
- **API Engineer**: Protocol Buffer API design and contracts
- **Backend Engineer**: Go implementation of API handlers
- **Full Stack Engineer**: End-to-end feature implementation

Example: "As a Frontend Engineer, help me create a new task list component"

## Changelog Management

When committing changes, always create a changelog entry:

1. **Directory**: All changelog entries go in `_changelog/`
2. **Naming**: Use format `XXX-task-headline.md` where XXX is a zero-padded counter (e.g., 001, 002, 003)
3. **Content**: Include a summary of all changes made during the task
4. **Process**: Before committing, check existing entries to determine the next counter

### Changelog Entry Format
```markdown
# XXX: Task Headline

## Summary
Brief description of what was accomplished

## Changes
- List of specific changes made
- File modifications or additions
- Configuration updates

## Impact
- How these changes affect the project
- Any breaking changes or considerations
```

## Project Overview

This is a full-stack application template using Buf for API schema management, Go with Connect RPC for the backend, and React with TypeScript for the frontend. The project demonstrates a complete todo application with proper API codegen, database integration, and monitoring.

## Architecture

- **Schema-first development**: Protocol Buffers definitions in `_schema/protos/` generate both Go and TypeScript SDKs
- **Backend**: Go server using Connect RPC framework, PostgreSQL database with GORM for ORM
- **Frontend**: React + TypeScript app consuming the generated web SDK
- **Monitoring**: Prometheus + Grafana stack for observability
- **Workspace structure**: NPM workspaces for frontend + web SDK, Go workspace for backend + Go SDK

## Development Commands

### Environment Setup
```bash
# Install dependencies
nvm install
npm ci

# Start monitoring stack (Grafana at :3000, Prometheus at :9090)
npm run harness start-monitoring

# Start database and services
npm run harness start-stack
```

### Code Generation
```bash
# Generate API SDKs from protobuf schemas
npm run schema codegen
```

### Development Servers
```bash
# Start backend server with hot reload (modd)
npm run backend start

# Start frontend development server
npm run frontend dev

# Start backend in debug mode
npm run backend debug
```

### Build and Quality
```bash
# Build all workspaces
npm run build

# Lint all workspaces
npm run lint

# Format frontend code
npm run format

# Lint Go backend
npm run backend lint

# Auto-fix Go linting issues
npm run backend lint:fix
```

### Stopping Services
```bash
# Stop monitoring stack
npm run harness stop-monitoring

# Stop database and services
npm run harness stop-stack
```

## Key Files and Directories

- `_schema/`: Protocol buffer definitions and buf configuration
- `api/`: Generated SDKs (go-sdk and web-sdk)
- `backend/`: Go server with Connect RPC handlers and database layer
- `frontend/`: React application
- `_harness/`: Docker compose files for local development services

## Database Integration

The project uses PostgreSQL with GORM for ORM. Database connection is configured via environment variables in `backend/internal/config/config.go`. The database service runs in Docker via `npm run harness start-stack`.

## API Development Workflow

1. Define services in `_schema/protos/`
2. Run `npm run schema codegen` to generate SDKs
3. Implement handlers in `backend/internal/api-*/`
4. Use generated types in frontend via web SDK imports from `@labset/product-template-web-sdk`

## Connect RPC Handler Pattern

Backend handlers follow this pattern:
```go
func (s *Service) MethodName(
    ctx context.Context,
    req *connect.Request[protov1.MethodRequest],
) (*connect.Response[protov1.MethodResponse], error) {
    // Implementation
}
```

## Frontend API Client Usage

The project uses a React Context Provider pattern for API client access:

### Context Provider Setup
The API clients are configured in `frontend/src/context-providers/connect-api/`:
```typescript
import { createConnectTransport } from "@connectrpc/connect-web";
import { createClient } from "@connectrpc/connect";
import { TodoV1TodoService } from "@labset/product-template-api-web-sdk";

const transport = createConnectTransport({
  baseUrl: "http://localhost:8080",
});

const todoClient = createClient(TodoV1TodoService.TodoService, transport);
```

### Using API Clients in Components
Access API clients via the `useConnectApi` hook:
```typescript
import { useConnectApi } from "../../context-providers";

const Component = () => {
  const { todoClient } = useConnectApi();
  
  const fetchTodos = async () => {
    const response = await todoClient.listTodos({
      pageLimit: 50,
      pageOffset: 0,
    });
    // Handle response
  };
};
```

### Import Paths
- Service types: `import { TodoV1TodoService } from "@labset/product-template-api-web-sdk"`
- Model types: `import { TodoV1TodoModel } from "@labset/product-template-api-web-sdk"`
- Connect utilities: `import { createConnectTransport, createClient } from "@connectrpc/connect-web"`

## Frontend Architecture

The frontend is built with React 19 and TypeScript, using Vite as the build tool and Mantine UI for components.

### Directory Structure
```
frontend/
├── src/
│   ├── components/      # Reusable UI components
│   │   ├── app-layout/  # Application shell and navigation
│   │   └── ui/          # Shared UI components
│   ├── pages/           # Route-level page components
│   ├── context-providers/ # React Context providers
│   └── utils/           # Helper functions and utilities
```

### Technology Stack
- **Build Tool**: Vite v7 with React plugin
- **UI Framework**: Mantine v8.2.1 with automatic dark mode support
- **Routing**: React Router v7.7.0 with BrowserRouter
- **Icons**: Tabler Icons React
- **TypeScript**: v5.8.3 with strict mode enabled

### State Management
The app uses React Context API for state management:
- `ConnectApiProvider` wraps the app and provides API clients
- Components access API clients via `useConnectApi()` hook
- Local component state managed with React hooks (useState, useEffect)

### Component Patterns
- **Functional Components**: All components use function syntax with TypeScript
- **File Organization**: Each component in its own folder with index.tsx
- **Barrel Exports**: Clean imports via index.ts files
- **Naming Convention**: kebab-case folders, PascalCase component exports

### API Integration Pattern
```typescript
// In a component
const { todoClient } = useConnectApi();

const handleSubmit = async () => {
  try {
    setLoading(true);
    const response = await todoClient.createTodo({ title, description });
    // Handle success
  } catch (error) {
    // Handle error
  } finally {
    setLoading(false);
  }
};
```

### Development Workflow
1. Components import types from generated SDK (`@labset/product-template-api-web-sdk`)
2. Use `useConnectApi()` hook to access type-safe API clients
3. Handle loading and error states explicitly
4. Forms use controlled components with local state

### Key Architectural Decisions
- **Schema-First**: All API types come from generated protobuf definitions
- **Provider Pattern**: Cross-cutting concerns handled via React Context
- **Type Safety**: Full TypeScript coverage with strict checking
- **Simple Routing**: Flat route structure for easy navigation
- **Error Boundaries**: User-friendly error handling throughout the app