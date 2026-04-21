# Recipes for common testing situations

## Reading an `@Input` bound to a mocked child

`MockBuilder` auto-mocks child components but preserves their selector and inputs. Find the child with `ngMocks.find(ChildComponent)` and read its inputs through the instance:

```ts
it('should pass the title to the header', () => {
    fixture.componentInstance.title = 'Hello';
    fixture.detectChanges();

    const header = ngMocks.find<AppHeaderComponent>(AppHeaderComponent);
    expect(header.componentInstance.title).toBe('Hello');
});
```

## Reacting to an output emitted by a mocked child

```ts
it('should react when child emits', () => {
    const spy = jest.fn();
    fixture.componentInstance.logoClick = spy; // or stub on point if no wrapper binding
    const header = ngMocks.findInstance(AppHeaderComponent);

    header.logo.emit();

    expect(spy).toHaveBeenCalled();
});
```

## Signals-based `Store` mock

When the component calls `store.selectSignal(selector)`:

```ts
.mock(Store, {
    selectSignal: jest.fn((sel: unknown) => {
        if (sel === selectActiveCase) return signal(activeCase);
        if (sel === selectIsLoading) return signal(false);
        return signal(null);
    }),
    select: jest.fn().mockReturnValue(of(null)),
    dispatch: jest.fn(),
})
```

## Observable-based `Store` with changing value per test

Use a `BehaviorSubject` you own; push new values in individual `it`s:

```ts
const screenType$ = new BehaviorSubject<ScreenWidthTypeEnum | null>(ScreenWidthTypeEnum.SM);

.mock(Store, {
    select: jest.fn().mockImplementation(sel =>
        sel === selectScreenType ? screenType$.asObservable() : of(null),
    ),
    dispatch: jest.fn(),
});

// inside a test
screenType$.next(ScreenWidthTypeEnum.LG);
fixture.detectChanges();
```

## `provideMockStore` when `overrideSelector` is needed

```ts
.provide(provideMockStore({
    selectors: [{ selector: selectUser, value: userFixture }],
}))

// later
const store = TestBed.inject(MockStore);
store.overrideSelector(selectUser, otherUser);
store.refreshState();
fixture.detectChanges();
```

## `ActivatedRoute`

```ts
const queryParams$ = new BehaviorSubject({});

.mock(ActivatedRoute, {
    queryParams: queryParams$.asObservable(),
    snapshot: { paramMap: convertToParamMap({}) } as never,
})
```

## HTTP — services under test

`HttpTestingController` still works, but most service specs are simpler with a direct mock:

```ts
.mock(HttpClient, {
    get: jest.fn().mockReturnValue(of(response)),
    post: jest.fn().mockReturnValue(of(response)),
})
```

For request-shape assertions where marbles aren't needed:

```ts
expect(TestBed.inject(HttpClient).post).toHaveBeenCalledWith(
    expect.stringContaining('/endpoint'),
    expect.objectContaining({ id: '1' }),
    expect.anything(),
);
```

## Functional guards and resolvers

They're plain functions that call `inject()`. Wrap the call in `TestBed.runInInjectionContext`:

```ts
describe('authGuard', () => {
    beforeEach(() =>
        MockBuilder().provide([
            {
                provide: AuthService,
                useValue: { isLoggedIn: jest.fn().mockReturnValue(true) },
            },
        ]),
    );

    it('should allow when logged in', () => {
        const result = TestBed.runInInjectionContext(() =>
            authGuard({} as never, {} as never),
        );
        expect(result).toBe(true);
    });
});
```

## `HttpInterceptor` (functional)

```ts
beforeEach(() =>
    MockBuilder().provide([
        provideHttpClient(withInterceptors([authInterceptor])),
        provideHttpClientTesting(),
        { provide: AuthStore, useValue: { token: () => 'TOK' } },
    ]),
);

it('should attach Authorization header', () => {
    const http = TestBed.inject(HttpClient);
    const ctrl = TestBed.inject(HttpTestingController);

    http.get('/x').subscribe();
    const req = ctrl.expectOne('/x');

    expect(req.request.headers.get('Authorization')).toBe('Bearer TOK');
});
```

## Reactive forms

```ts
it('should show an error for invalid email', () => {
    const emailInput = ngMocks.find('input[type=email]');
    ngMocks.change(emailInput, 'not-an-email');
    ngMocks.touch(emailInput);
    fixture.detectChanges();

    expect(fixture.nativeElement.textContent).toContain('Invalid email');
});
```

## Signals-based component state

Signals are synchronous — just read them or call `.set()`/`.update()` directly on the instance. No special ng-mocks API is needed. `fixture.detectChanges()` picks up the change.

```ts
component.count.set(5);
fixture.detectChanges();
expect(fixture.nativeElement.textContent).toContain('5');
```

## When a test needs two different TestBeds

Split the suite into two `describe`s. Do **not** call `MockRender` twice in a single test — that triggers "dirty TestBed". If you must, use `ngMocks.flushTestBed()`.
