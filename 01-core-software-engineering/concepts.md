# Core Software Engineering — Concepts

> Fill this in as you learn each subtopic. Write in your own words to reinforce understanding.

## 1.1 Python Fundamentals

### Generators

- **What:** Functions that use `yield` to produce values lazily, one at a time. Don't hold all values in memory.
- **Generator function** = `def` with `yield` → complex logic, state, cleanup
- **Generator expression** = `(x for x in iterable)` → one-liner, simple transforms
- **Iterator vs Generator:** All generators are iterators, but generators add `send()`, `throw()`, `close()` (two-way communication). Regular iterators (like `range()`) only support `__next__`.
- **4 operations:**
  - `next(gen)` → advance to next yield, get value out
  - `gen.send(val)` → push value in, get next value out
  - `gen.throw(ExcType)` → inject exception at yield point
  - `gen.close()` → terminate (raises `GeneratorExit` inside)
- **When to use:** Large datasets, streaming, pipelines, anywhere you'd waste memory materializing a full list
- **Interview key point:** "What makes a generator different from an iterator?" → Two-way communication via `send()`/`throw()`/`close()`

### Decorators
<!-- TODO: Fill in -->

### Context Managers
<!-- TODO: Fill in -->

### Typing
<!-- TODO: Fill in -->

### OOP
<!-- TODO: Fill in -->

### Data Structures
<!-- TODO: Fill in -->

### Error Handling
<!-- TODO: Fill in -->

---

## 1.2 Async Python
<!-- TODO: Fill in -->

---

## 1.3 REST API Design
<!-- TODO: Fill in -->

---

## 1.4 FastAPI
<!-- TODO: Fill in -->

---

## 1.5 Flask (lightweight)
<!-- TODO: Fill in -->

---

## 1.6 Unit Testing
<!-- TODO: Fill in -->

---

## 1.7 AI App Architecture Patterns
<!-- TODO: Fill in -->

---

## 1.8 Design Patterns for AI
<!-- TODO: Fill in -->

---

## 1.9 Dependency Management (lightweight)
<!-- TODO: Fill in -->
