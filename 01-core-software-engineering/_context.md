# Context: Core Software Engineering for AI Engineers

> Drop this file into a Claude project for voice-based Q&A and practice sessions.

## Who You Are

You are preparing for a Senior AI Engineer interview. This topic covers the software engineering fundamentals expected of you: Python mastery, API design, web frameworks, testing, and architecture patterns used in AI systems.

## What You Need to Know

### Python Fundamentals
- **Generators:** Lazy iterables using `yield`. Memory-efficient. Support `send()`, `throw()`, `close()`. Generator expressions vs generator functions.
- **Decorators:** Functions that wrap functions. `functools.wraps` preserves metadata. Can be stacked (bottom-up application, top-down execution). Class-based decorators use `__call__`. Decorators with arguments = triple-nested functions.
- **Context managers:** `__enter__`/`__exit__` protocol. `__exit__` receives exception info. `contextlib.contextmanager` shortcut. Async variant: `async with`, `__aenter__`/`__aexit__`.
- **Typing:** `TypeVar`, `Generic`, `Protocol`, `Literal`, `TypedDict`, `Annotated`. Runtime validation (Pydantic) vs static checking (mypy).
- **OOP:** Inheritance vs composition, abstract classes (`ABC`), `__dunder__` methods, dataclasses, `@property`, MRO.
- **Data structures:** When to use dict vs defaultdict vs OrderedDict, deque, heapq, sets, namedtuple. Big-O awareness.
- **Error handling:** Custom exceptions, exception hierarchies, when to catch vs propagate, `try/except/else/finally`.

### Async Python
- `asyncio` event loop, `async/await`, `asyncio.gather()` vs `asyncio.TaskGroup`, `asyncio.Queue`
- When to use async (I/O-bound) vs threading vs multiprocessing (CPU-bound)
- Common patterns: semaphores for rate limiting, async context managers, async generators

### REST API Design
- Status codes: 200, 201, 204, 301, 302, 400, 401, 403, 404, 409, 422, 429, 500, 502, 503
- Versioning: URL path, query param, header
- Auth: Basic, API key (server-side lookup), JWT (stateless, self-contained claims), OAuth2 flows
- Pagination: offset-based, cursor-based, keyset. Tradeoffs.

### FastAPI
- Dependency injection, Pydantic models, middleware, background tasks, lifespan events
- Auto-generated OpenAPI docs, response models, status codes

### Flask (lightweight)
- Key differences from FastAPI: sync vs async, Jinja templates vs API-first, WSGI vs ASGI
- Blueprints, application factory pattern — know what they are, not deep

### Unit Testing
- pytest: fixtures, parametrize, marks, conftest.py
- Mocking: `unittest.mock`, `patch`, `MagicMock`, when to mock vs when to use fakes
- Testing async code, testing APIs with TestClient

### Dependency Management (lightweight)
- pip, poetry, uv — pros/cons of each
- Virtual environments: venv, conda
- pyproject.toml vs setup.py vs requirements.txt
- Lock files and reproducibility

### AI App Architecture & Design Patterns
- Microservices, event-driven, pipeline patterns for AI
- Chain of responsibility, strategy, observer, factory patterns in AI context

## How to Use This File

When doing audio practice, ask Claude to:
1. Quiz you on concepts ("Explain how Python decorators work")
2. Give you coding challenges ("Write a context manager from scratch")
3. Do mock interview questions with follow-ups
4. Correct misconceptions in your explanations
