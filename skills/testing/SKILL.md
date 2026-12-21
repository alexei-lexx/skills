---
name: testing
description: Use when writing, rewriting, reviewing, adding, or modifying tests (Jest or Vitest).
---

# testing

## Scope

- Apply only to code you write or modify
- Do not update surrounding code to conform unless the user asks

## Test runner

Use the APIs of whichever runner the package uses (check `package.json`).

## Test file location

Co-locate: `service-name.test.ts` next to `service-name.ts`.

## What to test

Test the public API of the unit under test (exported functions, class methods).
Order `describe` blocks to match the declaration order in the source file.

## What not to test

Don't test implementation details (private helpers, internal state).
Don't re-test library or framework behavior.
Don't assert on things the type system already guarantees.

## Test naming

Name tests in present tense describing the expected behavior, not the implementation.

Omit articles (`a`, `an`, `the`) from test names and comments.

- Good: `it("creates new widget")`
- Bad: `it("creates a new widget")`
- Bad: `it("should create new widget")`

Start failure test names with one of the following prefixes, regardless of mechanism (throw, rejection, returned failure value). The name then stays stable if the mechanism changes.

- `fails ...` when the error or failure type does not matter
- `fails with <error or failure type> ...` when the type is part of the expected behavior
- `propagates ...` when the unit does not handle a failure from a dependency and passes it on unchanged

- Good: `it("fails when name is empty")`
- Good: `it("fails with ConflictError when name is already taken")`
- Good: `it("propagates error from API call")`
- Bad: `it("returns failure when name is empty")`
- Bad: `it("throws when name is empty")`
- Bad: `it("throws ConflictError when name is already taken")`

## Describe nesting

Up to three nested `describe` levels, outer to inner:

1. Class - `describe("WidgetService", ...)`, only when tests cover a class
2. Method or function - `describe("createWidget", ...)`
3. Scenario context, optional - `describe("when parent is provided", ...)`

Without a class, each function gets its own top-level `describe`.

Use level 3 to group tests that share a precondition that branches the method's behavior (input shape, entity state, mode flag). MUST hold 3+ `it` tests. Branches with fewer tests stay flat under level 2. Name it `"when ..."`, present tense, no articles.

## Test structure per method

Each method gets three groups of tests, separated by inline comments:

1. **Happy path** - the expected success case(s)
2. **Validation failures** - business rule violations (invalid input, uniqueness conflicts, missing entities, etc.)
3. **Dependency failures** - errors returned or thrown by repositories, external APIs, or other services

Mark each group with its label as a comment before the first test in that group:

```typescript
// Happy path

it("...", ...);

// Validation failures

it("...", ...);

// Dependency failures

it("...", ...);
```

## Test anatomy

Each `it` block uses `// Arrange`, `// Act`, `// Assert` sections:

- Omit `// Arrange` if there is nothing to set up
- Use `// Act & Assert` when the action and assertion are a single command
- Omit all three sections for one-line tests:
  ```typescript
  it("adds numbers", () => {
    expect(2 + 2).toBe(4);
  });
  ```

Add a short comment above each mock setup in `// Arrange` explaining what it simulates.
Omit articles (`a`, `an`, `the`) from comments:

- Good: `// Persists and returns new widget`
- Bad: `// Persists and returns the new widget`

Each test asserts the return value first, then verifies dependency calls.

## Async tests

Use `async/await`, not `.then()`.
Assert on resolved values with `await expect(fn()).resolves.toEqual(...)` or store and assert on the result.
For rejections, use `await expect(fn()).rejects.toThrow(...)`.

## Timers and dates

- Use `jest.useFakeTimers()` (Jest) or `vi.useFakeTimers()` (Vitest) when code under test depends on `setTimeout`, `setInterval`, or `Date.now()`
- Advance time explicitly with `jest.advanceTimersByTime(ms)` (Jest) or `vi.advanceTimersByTime(ms)` (Vitest)
- Run all pending timers with `jest.runAllTimers()` (Jest) or `vi.runAllTimers()` (Vitest)
- Restore real timers with `jest.useRealTimers()` (Jest) or `vi.useRealTimers()` (Vitest) in `afterEach`

## Test isolation

- Tests must not share mutable state
- Reset mocks in `beforeEach` (or via runner config: `resetMocks: true` (Jest) or `mockReset: true` (Vitest))
- Avoid `beforeAll` for state any test could mutate

## Mocks and fakes

**Mocks** replace real dependencies (repositories, clients) with mock objects whose return values can be controlled per test.

**Fakes** are factory functions that create realistic test data (entities, input objects) with randomized defaults via `faker`.

Reuse existing fakes and mocks. Create new ones if needed following the established patterns.

When calling fakes, override only fields that drive the assertion or branching logic. Extra overrides imply the fields matter when they don't.

Mock all dependencies - repositories, external API clients, other services.
Never call real implementations.

MUST type mocked dependencies with the runner's mocked type when an interface is available - `jest.Mocked<InterfaceName>` (Jest) or `Mocked<InterfaceName>` imported from `vitest` (Vitest).
MUST NOT use `ReturnType<typeof createMock...>` when an interface is available.

## Simulated errors

For error messages (throw, rejection, returned failure value):

- Use a neutral message such as `"Something went wrong"` to show that the text does not matter
- Use a real message only if the test needs it

Examples:

- Good: `new Error("Something went wrong")`
- Bad: `new Error("Connection pool exhausted")`

## After writing

Run these checks in order and fix all failures before considering the work done:

1. Tests in the written test file
2. Type check
3. Linter and formatter
4. Any other checks the project uses

## Reference

See `references/service.test.ts.md` for a complete annotated example.
