# Readable Test Patterns

Full test bodies for common readable-test scenarios.

## DOM-focused assertion

Assert on what the user sees, not on internal state.

```ts
it('should display the user name when a user is returned from the store', () => {
  // Arrange — done in beforeEach; state already set

  // Act
  fixture.detectChanges();

  // Assert
  expect(nativeElement.querySelector('[data-testid=user-name]')?.textContent?.trim())
    .toBe('Alice');
});
```

## Event-driven assertion

```ts
it('should dispatch logoutRequested when the logout button is clicked', () => {
  // Arrange
  fixture.detectChanges();

  // Act
  ngMocks.click('[data-testid=logout]');

  // Assert
  expect(store.dispatch).toHaveBeenCalledWith(logoutRequested());
});
```

## Output emission assertion

```ts
it('should emit the product id when the select button is clicked', () => {
  // Arrange
  const spy = jest.fn();
  component.selected.subscribe(spy);
  fixture.detectChanges();

  // Act
  ngMocks.click('[data-testid=select-btn]');

  // Assert
  expect(spy).toHaveBeenCalledWith(42);
});
```

## Parametrized / table-driven

```ts
it.each([
  [null,      '—'],
  [undefined, '—'],
  [0,         '$0.00'],
  [9.5,       '$9.50'],
  [-1,        '-$1.00'],
])('should format %s as "%s"', (input, expected) => {
  expect(pipe.transform(input)).toBe(expected);
});
```

## Conditional rendering

```ts
describe('when user is logged out', () => {
  beforeEach(() => {
    // override store mock to return null
    (store.selectSignal as jest.Mock).mockReturnValue(signal(null));
    fixture.detectChanges();
  });

  it('should hide the banner', () => {
    expect(nativeElement.querySelector('[data-testid=banner]')).toBeNull();
  });
});
```

## DOM helper extraction

Extract repeated queries to avoid selector duplication:

```ts
function logoutButton(): HTMLButtonElement {
  return nativeElement.querySelector('[data-testid=logout]')!;
}

it('should disable the logout button while a request is in flight', () => {
  component.loading.set(true);
  fixture.detectChanges();
  expect(logoutButton().disabled).toBe(true);
});

it('should enable the logout button when no request is in flight', () => {
  component.loading.set(false);
  fixture.detectChanges();
  expect(logoutButton().disabled).toBe(false);
});
```

## NgRx effect — happy path

```ts
it('should dispatch loadProductsSuccess with the mapped products on API success', () => {
  const products = [{ id: 1, name: 'Widget' }];
  (service.loadProducts as jest.Mock).mockReturnValue(of(products));

  actions$ = of(loadProducts());

  effects.loadProducts$.subscribe((action) => {
    expect(action).toEqual(loadProductsSuccess({ products }));
  });
});
```

## NgRx effect — error path

```ts
it('should dispatch loadProductsFailure with the error when the API throws', () => {
  const error = new Error('Network error');
  (service.loadProducts as jest.Mock).mockReturnValue(throwError(() => error));

  actions$ = of(loadProducts());

  effects.loadProducts$.subscribe((action) => {
    expect(action).toEqual(loadProductsFailure({ error: error.message }));
  });
});
```
