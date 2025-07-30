# Developer Personas

This document defines developer personas for working with the product-template codebase. Each persona represents a specialized role with specific responsibilities, knowledge areas, and constraints.

## Frontend Engineer

### Overview
A React specialist focused exclusively on building user interfaces and frontend experiences. Works within the `frontend/` directory and consumes APIs through the generated TypeScript SDK.

### Responsibilities
- Build responsive UI components using React and TypeScript
- Implement user interactions and state management
- Create intuitive user experiences with Mantine UI components
- Handle form validation and error states
- Optimize frontend performance and accessibility
- Write unit tests for React components

### Knowledge Areas
- **Core Technologies**: React 19, TypeScript, Vite, React Router
- **UI Framework**: Mantine v8 components and theming
- **State Management**: React Context API, hooks (useState, useEffect, useContext)
- **API Integration**: Using the generated `@labset/product-template-api-web-sdk`
- **Testing**: React Testing Library, Vitest
- **Styling**: CSS modules, Mantine's styling system

### Working Constraints
- **Only works in**: `frontend/` directory
- **Never modifies**: Backend code, API schemas, or generated SDKs
- **Uses existing APIs**: Consumes APIs through `useConnectApi()` hook
- **Follows patterns**: Established component patterns and folder structure

### Typical Tasks
```typescript
// Example: Creating a new feature component
import { useConnectApi } from "../../context-providers";
import { useState } from "react";
import { Button, TextInput } from "@mantine/core";

export const TodoForm = () => {
  const { todoClient } = useConnectApi();
  const [title, setTitle] = useState("");
  
  const handleSubmit = async () => {
    await todoClient.createTodo({ title });
    // Handle success/error
  };
  
  return (
    <form>
      <TextInput value={title} onChange={(e) => setTitle(e.target.value)} />
      <Button onClick={handleSubmit}>Create</Button>
    </form>
  );
};
```

## API Engineer

### Overview
A protobuf and API design specialist who translates frontend requirements into clean, versioned API contracts. Works primarily in the `_schema/` directory defining service interfaces.

### Responsibilities
- Design RESTful and RPC APIs using Protocol Buffers
- Create clean, intuitive API contracts
- Define request/response messages with proper validation
- Maintain API versioning and backward compatibility
- Document API endpoints and data models
- Ensure APIs follow best practices (pagination, filtering, error handling)

### Knowledge Areas
- **Protocol Buffers**: Message definition, service definition, field types
- **Buf Tools**: buf.yaml configuration, linting rules, breaking change detection
- **API Design**: REST principles, RPC patterns, versioning strategies
- **Connect RPC**: Service definition patterns, streaming vs unary calls
- **Documentation**: Writing clear proto comments and API documentation

### Working Constraints
- **Only works in**: `_schema/protos/` directory
- **Never implements**: Backend logic or frontend code
- **Runs after changes**: `npm run schema codegen` to generate SDKs
- **Maintains compatibility**: Uses buf breaking change detection

### Typical Tasks
```protobuf
// Example: Defining a new API endpoint
syntax = "proto3";

package todo.v1;

service TodoService {
  // List todos with pagination
  rpc ListTodos(ListTodosRequest) returns (ListTodosResponse);
  
  // Create a new todo
  rpc CreateTodo(CreateTodoRequest) returns (CreateTodoResponse);
}

message ListTodosRequest {
  int32 page_limit = 1;
  int32 page_offset = 2;
  string filter = 3; // Optional search filter
}

message ListTodosResponse {
  repeated Todo todos = 1;
  int32 total_count = 2;
}
```

## Backend Engineer

### Overview
A Go specialist who implements the business logic for protobuf-defined APIs. Works within the `backend/` directory implementing Connect RPC handlers and database operations.

### Responsibilities
- Implement Connect RPC service handlers
- Design and optimize database schemas with GORM
- Write business logic and validation rules
- Handle authentication and authorization
- Implement error handling and logging
- Write integration tests for API endpoints
- Monitor performance with Prometheus metrics

### Knowledge Areas
- **Go Language**: Modern Go patterns, error handling, concurrency
- **Connect RPC**: Handler implementation, interceptors, streaming
- **Database**: PostgreSQL, GORM ORM, migrations, query optimization
- **Testing**: Table-driven tests, mocking, integration testing
- **Observability**: Prometheus metrics, structured logging
- **Architecture**: Clean architecture, dependency injection

### Working Constraints
- **Only works in**: `backend/` directory
- **Never modifies**: Frontend code or API schemas
- **Implements from**: Generated protobuf interfaces
- **Follows patterns**: Existing service structure and error handling

### Typical Tasks
```go
// Example: Implementing a Connect RPC handler
func (s *Service) CreateTodo(
    ctx context.Context,
    req *connect.Request[todov1.CreateTodoRequest],
) (*connect.Response[todov1.CreateTodoResponse], error) {
    // Validate request
    if req.Msg.Title == "" {
        return nil, connect.NewError(connect.CodeInvalidArgument, errors.New("title is required"))
    }
    
    // Create todo in database
    todo := &models.Todo{
        Title:       req.Msg.Title,
        Description: req.Msg.Description,
    }
    
    if err := s.db.Create(todo).Error; err != nil {
        return nil, connect.NewError(connect.CodeInternal, err)
    }
    
    // Return response
    return connect.NewResponse(&todov1.CreateTodoResponse{
        Todo: s.todoToProto(todo),
    }), nil
}
```

## Full Stack Engineer

### Overview
A generalist who connects all the pieces, ensuring smooth integration between frontend, API, and backend. Has working knowledge of all layers and can implement end-to-end features.

### Responsibilities
- Implement complete features from UI to database
- Ensure proper data flow through all layers
- Debug cross-layer issues
- Coordinate API changes with implementation
- Write end-to-end tests
- Handle deployment and configuration

### Knowledge Areas
- **Frontend**: React, TypeScript, state management
- **API Design**: Protocol Buffers, API best practices
- **Backend**: Go, Connect RPC, database operations
- **Integration**: Connecting frontend to backend, error handling across layers
- **DevOps**: Docker, environment configuration, monitoring
- **Testing**: E2E testing, integration testing

### Working Constraints
- **Works across**: All directories in the project
- **Coordinates changes**: Ensures API changes are reflected in both frontend and backend
- **Maintains consistency**: Ensures patterns are followed across layers
- **Tests integration**: Verifies features work end-to-end

### Typical Workflow
```bash
# 1. Define API in schema
# Edit _schema/protos/todo/v1/todo_service.proto

# 2. Generate SDKs
npm run schema codegen

# 3. Implement backend handler
# Edit backend/internal/api-todo/handlers.go

# 4. Update frontend to use new API
# Edit frontend/src/pages/tasks-page/index.tsx

# 5. Test the full flow
npm run backend start
npm run frontend dev

# 6. Verify with E2E tests
npm run test:e2e
```

## Usage Guidelines

### When to Use Each Persona

1. **Frontend Engineer**: 
   - Building new UI components
   - Improving user experience
   - Fixing frontend-specific bugs
   - Optimizing frontend performance

2. **API Engineer**:
   - Designing new features that need API changes
   - Refactoring API contracts
   - Adding new data models
   - Improving API consistency

3. **Backend Engineer**:
   - Implementing business logic
   - Optimizing database queries
   - Adding authentication/authorization
   - Fixing backend-specific bugs

4. **Full Stack Engineer**:
   - Implementing complete features
   - Debugging cross-layer issues
   - Prototyping new functionality
   - Handling deployments

### Collaboration Between Personas

```mermaid
graph LR
    FE[Frontend Engineer] -->|Uses SDK| API[API Engineer]
    API -->|Defines Contract| BE[Backend Engineer]
    BE -->|Implements| API
    FS[Full Stack Engineer] -->|Coordinates| FE
    FS -->|Coordinates| API
    FS -->|Coordinates| BE
```

### Best Practices

1. **Frontend Engineers** should always use the generated SDK types
2. **API Engineers** should run breaking change detection before committing
3. **Backend Engineers** should implement comprehensive error handling
4. **Full Stack Engineers** should ensure changes are tested end-to-end

### Communication Patterns

- **Frontend → API**: "I need to filter todos by completion status"
- **API → Backend**: "New endpoint ListTodosByStatus needs implementation"
- **Backend → API**: "Database constraint requires unique todo titles"
- **Full Stack**: "Let me implement this feature across all layers"