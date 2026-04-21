# ng-mocks cheatsheet

One-page reference for the APIs you'll actually reach for. Full docs live in the ng-mocks repo under `docs/articles/api/`.

## `MockBuilder`

Creates a test module where the target is real and everything else is mocked.

```ts
MockBuilder(Target); // standalone: finds imports automatically
MockBuilder(Target, ItsModule); // strict mode with an NgModule
MockBuilder(Target, [ModA, ModB]); // multiple modules (lazy-loaded, etc.)
```

Chain methods:

| Method                         | Purpose                                                           |
| ------------------------------ | ----------------------------------------------------------------- |
| `.mock(X)`                     | Replace `X` with a dummy (methods become `jest.fn()`).            |
| `.mock(X, shape)`              | Replace `X` and override properties/methods.                      |
| `.mock(TOKEN as never, value)` | Mock an `InjectionToken`.                                         |
| `.keep(X)`                     | Keep `X` real (escape hatch).                                     |
| `.provide(provider)`           | Add a provider to the test module (e.g. `provideMockStore(...)`). |
| `.exclude(X)`                  | Remove `X` from the module.                                       |

Always `await` or `return` the `MockBuilder` promise.

## `MockRender`

```ts
const fixture = MockRender(TargetComponent);
const fixture = MockRender(TargetComponent, { input1: value }); // proxies inputs
const fixture = MockRender(`<target [x]="x" (y)="y($event)"></target>`, ctx);
```

Returns `MockedComponentFixture<T>`:

- `fixture.point.componentInstance` — the real component.
- `fixture.point.injector.get(Service)` — pull mocked providers.
- `fixture.componentInstance` — proxy for inputs/outputs on the wrapper.
- `fixture.nativeElement` / `fixture.debugElement` — normal Angular APIs.

Call `fixture.detectChanges()` after mutating inputs or state.

## `MockProvider` and `MockInstance`

```ts
MockProvider(Service); // all methods empty
MockProvider(Service, { get$: () => EMPTY }); // override subset
MockProvider(TOKEN, 'value'); // token with value
```

`MockInstance(Service, 'method', jest.fn())` — customize a mock **before** the instance exists, useful with `ngMocks.faster` + spies that must differ per test.

```ts
describe(Target.name, () => {
  ngMocks.faster();
  beforeAll(() => MockBuilder(Target).mock(Dep));

  beforeEach(() =>
    MockInstance(Dep, 'doThing', jest.fn().mockReturnValue(of({}))),
  );
  afterAll(MockReset);
});
```

## Commonly used `ngMocks.*` helpers

| Call                                                  | Returns / does                                                                                                                             |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `ngMocks.faster()`                                    | Share the compiled `TestBed` across all `it`s in this `describe`. Put at top of `describe`, pair with `beforeAll` instead of `beforeEach`. |
| `ngMocks.find(selector)`                              | `DebugElement` — CSS string, tuple `['attr']`, or component class.                                                                         |
| `ngMocks.findAll(selector)`                           | `DebugElement[]`.                                                                                                                          |
| `ngMocks.findInstance(Class)`                         | Directly typed instance (no debug wrapper).                                                                                                |
| `ngMocks.input(el, 'name')`                           | Read an `@Input` on a mock child.                                                                                                          |
| `ngMocks.output(el, 'name')`                          | Read an `@Output` `EventEmitter`.                                                                                                          |
| `ngMocks.click(elOrSelector)`                         | Dispatches a real `click`, respects `disabled`.                                                                                            |
| `ngMocks.trigger(el, 'event', payload?)`              | Dispatch any DOM event.                                                                                                                    |
| `ngMocks.change(el, value)`                           | Set a form-control value + fire `input`/`change`.                                                                                          |
| `ngMocks.touch(el)`                                   | Fire `blur` (marks touched).                                                                                                               |
| `ngMocks.stub(obj, 'method')`                         | Replace with a spy.                                                                                                                        |
| `ngMocks.stubMember(obj, 'key', spy)`                 | Replace a specific property/method.                                                                                                        |
| `ngMocks.formatText(fixture)` / `formatHtml(fixture)` | Normalised string for assertions.                                                                                                          |
| `ngMocks.flushTestBed()`                              | Hard reset (rarely needed; breaks `ngMocks.faster`).                                                                                       |

## Useful type imports

```ts
import {
  MockBuilder,
  MockRender,
  MockedComponentFixture,
  MockProvider,
  MockInstance,
  MockReset,
  ngMocks,
} from 'ng-mocks';
```
