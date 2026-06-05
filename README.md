# FastAPI + LangGraph Workflow Orchestration  


## Features

- FastAPI-based REST API endpoints for workflow management
- LangGraph integration for AI workflow orchestration
- Modular, extensible workflow architecture
- Built-in state management and checkpointing
- PostgreSQL-backed workflow persistence
- Support for workflow interrupts and continuations
- Non-blocking concurrent workflow execution using ThreadPoolExecutor
- LLM response validation and retry utilities with LiteLLM integration
- Added langfuse for observability and tracing
- Structured JSON and concise text logging with 20MB log file rotation

## Prerequisites
- Python 3.11 or higher
- PostgreSQL database

## Installation


cd agentic-template
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Set up environment variables:
- Copy the example environment file:
```bash
cp .env.example .env
```
- Update values in `.env` to match your local setup (database URL, host, port, etc.).

## Usage

1. Start the server:
- Default port (8000):
```bash
uvicorn app:app --reload
```
- Custom port:
```bash
uvicorn app:app --reload --port 8080
```
- Using environment variables (defined in `.env`):
```bash
uvicorn app:app --reload --port $PORT --host $HOST
```


### Logging Architecture & Request Flow

The system uses standard Python logging combined with FastAPI middlewares and thread/async-safe `contextvars` to enrich logs with request metadata automatically.

#### Request Execution Flow

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant TraceID as TraceIDMiddleware
    participant AddRequestContext as AddRequestContextMiddleware
    participant Logging as LoggingMiddleware
    participant App as Application Route
    participant Logger as Logging System (ContextVar)

    Client->>TraceID: Send API Request
    Note over TraceID: Extract or generate<br/>X-Trace-ID
    TraceID->>AddRequestContext: Call next middleware
    Note over AddRequestContext: Set contextvars for request, trace_id, user_id, tenant_id
    AddRequestContext->>Logging: Call next middleware
    Note over Logging: Record request start time
    Logging->>App: Call route handler
    App->>Logger: logger.info("Workflow executing...")
    Note over Logger: Read trace_id, request,<br/>user_id from contextvars
    Logger-->>App: Output JSON / Concise log line to stdout & logs.log
    App-->>Logging: Route response
    Note over Logging: Calculate elapsed time (ms)
    Logging->>Logger: logger.info("Request completed", process_time=...)
    Logger-->>Logging: Output request completion log
    Logging-->>AddRequestContext: Return response
    Note over AddRequestContext: Clean up/Reset contextvars
    AddRequestContext-->>TraceID: Return response
    TraceID-->>Client: Return API Response (with X-Trace-ID header)
```

#### Core Components

1. **ContextVars**: Storage for thread-safe and asynchronous task-local values (like the current FastAPI Request, Trace ID, User ID, and Tenant ID). This ensures that any log statement executed during an active request has access to the request's context, without having to pass the request object around.
2. **Custom Formatter (`ContextLoggingFormatter`)**: Serializes log output either into machine-readable JSON strings for production monitoring (indexing fields like `traceId`, `userId`, `tenantId`, `path`, etc.) or pipe-separated strings for local development.
3. **Custom Logger (`CustomLogger`)**: Extends standard logging to support cosmos-style direct keyword arguments (`process_time`, `status_code`, etc.) on log calls (e.g. `logger.info("message", process_time=...)`).
4. **Middlewares Stack**:
   - `TraceIDMiddleware`: Extracts or creates `X-Trace-ID` and writes it to the response header.
   - `AddRequestContextMiddleware`: Pulls context parameters and binds them to `ContextVars` (with clean-up reset handling in a `finally` block).
   - `LoggingMiddleware`: Logs request start/completion events, measures processing latency, and records body payloads in case of uncaught errors.
