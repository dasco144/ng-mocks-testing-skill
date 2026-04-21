# Testing NgRx Effects with ng-mocks

Source: team wiki (Confluence → "Effects — How to test using ngMocks").

The canonical pattern in this repo: build the effects class with `MockBuilder` + `provideMockActions` + `provideMockStore`, run tests with `ngMocks.faster()`, and reassign a shared `actions` observable inside each test.

## Skeleton

```ts
import { TestBed } from '@angular/core/testing';
import { provideMockActions } from '@ngrx/effects/testing';
import { provideMockStore } from '@ngrx/store/testing';
import { MockBuilder, ngMocks } from 'ng-mocks';
import { Observable, of, throwError } from 'rxjs';
import { cold } from 'jasmine-marbles'; // or TestScheduler – see below

describe(OfferStoreEffects.name, () => {
  ngMocks.faster();

  let actions: Observable<Action>;

  beforeAll(() =>
    MockBuilder(OfferStoreEffects)
      .provide(provideMockStore({}))
      .provide(provideMockActions(() => actions))
      .mock(OffersService)
      .mock(FeesService)
      .mock(GuestUserService),
  );

  // describe blocks per effect / action …
});
```

## Happy path — subscribe and assert the side-effect

```ts
it('should call the API with payload from the action', () => {
  const payload = {};
  actions = of(new LoadAllOffersAugmentedGameAction(payload));

  const effects = TestBed.inject(OfferStoreEffects);
  effects.loadOtherOfferSellerAugmentedGameEffect$.subscribe().unsubscribe();

  expect(getGetOtherOffersAugmentedGameSpy()).toHaveBeenCalledWith(payload);
});
```

Notes:

- Reassigning `actions` _before_ `TestBed.inject(OfferStoreEffects)` is required — the effect captures the `actions$` observable during construction.
- `.subscribe().unsubscribe()` runs the pipe for its side effects without leaving a live subscription.

## Assert the dispatched action with marble syntax

```ts
it('should dispatch SET_OTHER_OFFER_SELLERS when loading succeeds', () => {
  const otherSellersList = createOtherSellersList();
  getGetOtherOffersAugmentedGameSpy().mockReturnValue(of(otherSellersList));
  actions = cold('-a-|', { a: new LoadAllOffersAugmentedGameAction({}) });

  const effects = TestBed.inject(OfferStoreEffects);
  expect(effects.loadOtherOfferSellerAugmentedGameEffect$).toBeObservable(
    cold('-r-|', { r: new SetOtherOfferSellersAction(otherSellersList) }),
  );
});
```

## Error path

```ts
it('should dispatch LOAD_FAILURE when the API errors', () => {
  const error = new Error() as ApiErrorResponse;
  getGetOtherOffersAugmentedGameSpy().mockReturnValue(throwError(() => error));
  actions = cold('-a-|', { a: new LoadAllOffersAugmentedGameAction({}) });

  const effects = TestBed.inject(OfferStoreEffects);
  expect(effects.loadOtherOfferSellerAugmentedGameEffect$).toBeObservable(
    cold('-e-|', { e: new LoadFailureAction(error) }),
  );
});
```

## Cancellation (switchMap / exhaustMap)

```ts
it('should cancel in-flight request when a new action arrives', () => {
  getGetOtherOffersAugmentedGameSpy().mockReturnValue(
    cold('--r|', { r: createOtherSellersList() }),
  );
  actions = cold('-a-a--|', {
    a: new LoadAllOffersAugmentedGameAction({}),
  });

  const effects = TestBed.inject(OfferStoreEffects);
  expect(effects.loadOtherOfferSellerAugmentedGameEffect$).toBeObservable(
    cold('-----r|', {
      r: new SetOtherOfferSellersAction(createOtherSellersList()),
    }),
  );
});
```

## Typed accessor helper

Keep the spy-lookup in a helper so each `it` reads cleanly and you get proper types on `mockReturnValue` / `mockReturnValueOnce`:

```ts
function getGetOtherOffersAugmentedGameSpy(): jest.Mock<
  Observable<OtherSellersList>,
  [MyOffersGetParams],
  OffersService
> {
  return TestBed.inject(OffersService).getOtherOffersAugmentedGame as jest.Mock;
}
```

## `TestScheduler` variant

If the test uses `rxjs/testing` instead of `jasmine-marbles`, the pattern is the same — wrap assertions in `testScheduler.run`:

```ts
const testScheduler = new TestScheduler((actual, expected) =>
  expect(actual).toEqual(expected),
);

it('should dispatch success action', () => {
  testScheduler.run(({ hot, expectObservable }) => {
    getLoadOfferViewsSpy().mockReturnValue(of(OFFER_VIEWS));
    actions = hot('-a-', {
      a: loadSimilarOfferViews({ targetOfferId: OFFER_ID }),
    });

    const effects = TestBed.inject(SimilarOffersStoreEffects);
    expectObservable(effects.loadOffersFromServer$).toBe('-r-', {
      r: setSimilarOfferViews({ offerViews: OFFER_VIEWS }),
    });
  });
});
```

## When to deviate

If an effect uses `inject()` to grab constructor-injected dependencies (modern NgRx style), the `MockBuilder` flow above still works. The raw `TestBed.configureTestingModule({ providers: [Effects, provideMockActions(() => actions$), { provide: Service, useValue: mock }] })` pattern also appears in older code — consider migrating it to `MockBuilder` when touching the file, but don't rewrite wholesale unless the task is a refactor.
