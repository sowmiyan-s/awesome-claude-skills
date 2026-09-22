---
name: code-refactoring-clean-architecture
description: Refactor tangled legacy codebases, eliminate technical debt, and implement Clean Architecture, Hexagonal / Ports & Adapters, and SOLID principles. Use this skill when untangling tightly coupled code, breaking up god classes/functions, separating business logic from frameworks and databases, introducing test harnesses, or migrating monolithic code toward clean modular domain layers without breaking regressions.
---

# Code Refactoring & Clean Architecture Specialist 🏛️🔄

A master-level skill for safely transforming convoluted, tightly-coupled legacy codebases into modular, testable, and maintainable Clean Architectures. Operates with extreme defensive rigor: refactoring changes *structure*, never *observable behavior*.

---

## 🧭 Foundational Philosophy: Martin Fowler & Uncle Bob

> "Any fool can write code that a computer can understand. Good programmers write code that humans can understand." — Martin Fowler

### The Golden Rules of Safe Refactoring
1. **Never Mix Refactoring with Feature Work**: You either refactor to make the change easy, or you add the feature. Never do both in the same pass.
2. **Build a Safety Net (Characterization Tests)**: Before modifying unfamiliar legacy code lacking tests, write high-level characterization tests (Golden Master testing) that pin down current actual behavior, quirks and all.
3. **Take Small, Atomic Steps**: Run tests after every micro-refactor (extract method, rename variable, introduce parameter object). If a test breaks, revert immediately instead of debugging for an hour.
4. **Preserve Public Contracts**: External callers must not experience breaking changes during internal architectural cleanups.

---

## 🏗️ Clean Architecture & Hexagonal Layers

Keep business logic independent of UI, databases, third-party frameworks, and external services.

```
┌────────────────────────────────────────────────────────┐
│                   Frameworks & Drivers                 │
│         (Express, FastAPI, Postgres, Redis, AWS)       │
│   ┌────────────────────────────────────────────────┐   │
│   │             Interface Adapters                 │   │
│   │         (Controllers, Gateways, Presenters)    │   │
│   │   ┌────────────────────────────────────────┐   │   │
│   │   │         Application Use Cases          │   │   │
│   │   │   (CreateOrder, CalculateInvoice, etc.)│   │   │
│   │   │   ┌────────────────────────────────┐   │   │   │
│   │   │   │       Domain Entities          │   │   │   │
│   │   │   │  (Pure Business Rules & Models)│   │   │   │
│   │   │   └────────────────────────────────┘   │   │   │
│   │   └────────────────────────────────────────┘   │   │
│   └────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────┘
                    ───► Dependency Rule ───►
          (Dependencies point INWARD toward Domain only)
```

### 1. The Domain Layer (Core)
- Contains pure business logic and value objects.
- Zero imports from database drivers, HTTP frameworks, or cloud SDKs.
- Tested with lightning-fast pure unit tests without mocks.

### 2. The Ports & Adapters (Hexagonal Pattern)
- **Port (Interface)**: Defined inside the domain/use-case layer (e.g., `UserRepositoryPort`, `NotificationServicePort`).
- **Adapter (Implementation)**: Lives outside in the infrastructure layer (e.g., `PostgresUserRepository`, `SendgridEmailAdapter`).
- Inverted via Dependency Injection (DI).

---

## 🛠️ Code Smells & Refactoring Playbook

### 1. God Classes / Long Methods
- **Symptom**: 800-line controller handling validation, database transactions, hashing, and email sending.
- **Refactoring Strategy**:
  1. Extract pure utility functions into domain value objects.
  2. Extract use-case interactor class (`RegisterUserUseCase`).
  3. Push database operations into a repository interface.
  4. Controller now only maps HTTP requests to UseCase input DTOs.

### 2. Deep Nested Conditionals ("Arrow Anti-Pattern")
- **Symptom**: 5 levels of nested `if / else` statements.
- **Refactoring Strategy**:
  - Replace with early return guard clauses.
  - Replace complex type switching with the Strategy or Polymorphism pattern.

### 3. Primitive Obsession
- **Symptom**: Passing plain strings everywhere for emails, currency, phone numbers, or order statuses.
- **Refactoring Strategy**:
  - Encapsulate into validated Value Objects (`EmailAddress`, `Money`, `OrderStatus`).
  - Self-validating at instantiation time to make invalid states unrepresentable.

---

## 📋 Refactoring Execution Checklist

- [ ] Characterization/baseline test suite written and passing before any source edits.
- [ ] Business logic decoupled from framework-specific decorators, ORMs, and HTTP contexts.
- [ ] Dependencies point inward toward the core domain entities and use cases.
- [ ] All database access encapsulated behind repository interfaces (Ports).
- [ ] No regression: existing end-to-end and integration tests run green.
- [ ] Atomic commits documenting each structural step clearly.
