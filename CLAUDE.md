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

**CRITICAL**: Always follow this changelog workflow:

### Session Startup
**ALWAYS** start each new coding session by reading all changelog entries in `_changelog/` to understand recent project changes and context.

### When Committing Changes
**ALWAYS** create a changelog entry first:

1. **Directory**: All changelog entries go in `_changelog/`
2. **Naming**: Use format `XXX-task-headline.md` where XXX is a zero-padded counter (e.g., 001, 002, 003)
3. **Content**: Include a summary of all changes made during the task
4. **Process**: Before committing code changes, check existing entries to determine the next counter and create the changelog entry
5. **Git Workflow**: Add both the changelog entry AND code changes to the same commit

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

### Adding New Database Models and Repositories

To add a new database model and repository, follow this pattern:

1. **Define the Model** in `backend/internal/store/models.go`:
```go
type NewModel struct {
    ID          uuid.UUID `gorm:"type:uuid;primaryKey"   json:"id"`
    Name        string    `gorm:"type:varchar(255);not null" json:"name"`
    Description string    `gorm:"type:text"              json:"description"`
    CreatedAt   time.Time `gorm:"autoCreateTime"         json:"created_at"`
    UpdatedAt   time.Time `gorm:"autoUpdateTime"         json:"updated_at"`
}

func (NewModel) TableName() string {
    return "new_model"
}
```

2. **Implement Repository** in the same file:
```go
type newModelRepository struct {
    db *gorm.DB
}

func NewNewModelRepository(db *gorm.DB) Repository[NewModel] {
    return &newModelRepository{db: db}
}

func (r *newModelRepository) Create(ctx context.Context, model *NewModel) error {
    return r.db.WithContext(ctx).Create(model).Error
}

func (r *newModelRepository) Update(ctx context.Context, model *NewModel) error {
    return r.db.WithContext(ctx).Save(model).Error
}

func (r *newModelRepository) Delete(ctx context.Context, id uuid.UUID) error {
    return r.db.WithContext(ctx).Delete(&NewModel{}, "id = ?", id).Error
}

func (r *newModelRepository) GetByID(ctx context.Context, id uuid.UUID) (*NewModel, error) {
    var model NewModel
    err := r.db.WithContext(ctx).First(&model, "id = ?", id).Error
    if err != nil {
        return nil, err
    }
    return &model, nil
}

func (r *newModelRepository) List(ctx context.Context, opts ListOptions) ([]*NewModel, error) {
    var models []*NewModel
    err := r.db.WithContext(ctx).Limit(int(opts.Limit)).Offset(int(opts.Offset)).Find(&models).Error
    return models, err
}
```

3. **Add to Database Migration** in `backend/internal/store/init_store.go`:
```go
// Add to the AutoMigrate call
err = db.AutoMigrate(&Todo{}, &NewModel{})
```

4. **Wire into Service** in `backend/cmd/server/main.go`:
```go
// Add repository initialization
newModelRepo := store.NewNewModelRepository(db)

// Pass to service constructor if needed
// newModelService := apiNewModelV1.NewNewModelService(newModelRepo)
```

### Repository Interface

All repositories implement the generic `Repository[T]` interface defined in `backend/internal/store/repository.go`:

```go
type Repository[T any] interface {
    Create(ctx context.Context, entity *T) error
    Update(ctx context.Context, entity *T) error
    Delete(ctx context.Context, id uuid.UUID) error
    GetByID(ctx context.Context, id uuid.UUID) (*T, error)
    List(ctx context.Context, opts ListOptions) ([]*T, error)
}
```

### Database Best Practices

- **UUID Primary Keys**: Use `uuid.UUID` for all primary keys with GORM tag `gorm:"type:uuid;primaryKey"`
- **Context Support**: Always use `WithContext(ctx)` for database operations
- **Error Handling**: Return GORM errors directly; API layers handle error mapping
- **Table Names**: Implement `TableName()` method for explicit table naming
- **Auto Migration**: Add new models to the `AutoMigrate` call in `init_store.go`
- **Repository Pattern**: Use the generic `Repository[T]` interface for consistent CRUD operations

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

### Adding New Context Providers

To introduce new context providers, follow this established pattern:

1. **Create Provider Directory**: `frontend/src/context-providers/new-provider/`

2. **Context Definition** (`new-provider-context.ts`):
```typescript
import { createContext } from "react";

export interface NewProviderState {
  // Define your state interface
}

export const NewProviderContext = createContext<NewProviderState | undefined>(
  undefined,
);
```

3. **Provider Component** (`new-provider-provider.tsx`):
```typescript
import type { PropsWithChildren } from "react";
import { NewProviderContext } from "./new-provider-context.ts";

export const NewProviderProvider = ({ children }: PropsWithChildren) => {
  // Provider logic and state management
  
  return (
    <NewProviderContext.Provider value={/* state */}>
      {children}
    </NewProviderContext.Provider>
  );
};
```

4. **Custom Hook** (`use-new-provider.ts`):
```typescript
import { useContext } from "react";
import { NewProviderContext } from "./new-provider-context.ts";

export const useNewProvider = () => {
  const context = useContext(NewProviderContext);
  if (!context) {
    throw new Error("useNewProvider must be used within a NewProviderProvider");
  }
  return context;
};
```

5. **Barrel Export** (`index.ts`):
```typescript
export * from "./new-provider-context";
export * from "./use-new-provider";
export * from "./new-provider-provider";
```

6. **Update Main Context Export** (`frontend/src/context-providers/index.ts`):
```typescript
export * from "./connect-api";
export * from "./new-provider";
```

7. **Wire into App** (`frontend/src/App.tsx`):
```typescript
import { NewProviderProvider } from "./context-providers";

// Nest providers as needed
<ConnectApiProvider>
  <NewProviderProvider>
    {/* App content */}
  </NewProviderProvider>
</ConnectApiProvider>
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