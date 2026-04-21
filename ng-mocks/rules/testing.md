---
description: Testing conventions — enforced when writing or modifying unit test files
globs: '**/*.spec.ts'
---

# Testing Conventions

- Use Jest with `jest-preset-angular` — not Jasmine
- Use `ng-mocks` (`MockBuilder`, `MockProvider`, `ngMocks.faster()`) for Angular mocking
- Use `provideMockStore()` from `@ngrx/store/testing` for NgRx state
- Use Jest matchers (`expect().toEqual()`, `expect().toBeTruthy()`) — not FluentAssertions-style
- Use `jest.spyOn()` and `jest.fn()` for spies and mocks

# Test Structure

- Name describe blocks with component/service class name: `describe(MyComponent.name, () => {})`
- Name it blocks with "should" prefix: `it('should display error when form invalid', ...)`
- Group related tests in nested describe blocks by feature
- Follow AAA pattern (Arrange-Act-Assert)

# Component Tests

- Use `TestBed.configureTestingModule()` with `providers` array for dependency mocking
- Use `fixture.componentRef.setInput()` to set signal inputs
- Use `fixture.detectChanges()` to trigger change detection
- Use `store.overrideSelector()` + `store.refreshState()` when changing mock selectors after initial setup
- Use `nativeElement.querySelector()` or `debugElement.query(By.css())` for DOM assertions

# Async Handling

- Use `fakeAsync()` + `tick()` for timer-based async operations
- Use `firstValueFrom()` for promise-based observable assertions
- Use Jest `done` callback only when `fakeAsync`/`firstValueFrom` won't work

# What to Test

- Focus on business logic and user-facing behavior
- Test behavior, not implementation details
- Use semantic HTML selectors instead of test IDs
- Do not assert on telemetry or analytics calls unless testing analytics logic
