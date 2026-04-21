# Test Naming Reference

Extended naming examples across all Angular construct types.

## Components

```ts
describe(ProductCardComponent.name, () => {
  describe('when product is in stock', () => {
    it('should display the Add to Cart button', …);
    it('should show the price without a strike-through', …);
  });

  describe('when product is out of stock', () => {
    it('should hide the Add to Cart button', …);
    it('should display the out-of-stock badge', …);
  });

  describe('Add to Cart button', () => {
    it('should emit addToCart with the product id when clicked', …);
    it('should be disabled while a request is in flight', …);
  });
});
```

## Services

```ts
describe(OffersApiService.name, () => {
  describe('loadOffers', () => {
    it('should call GET /offers with the correct gameId param', …);
    it('should map the response results array to Offer[]', …);
    it('should throw when the server returns 500', …);
  });

  describe('deleteOffer', () => {
    it('should call DELETE /offers/:id with the correct id', …);
    it('should complete without emitting a value on success', …);
  });
});
```

## Pipes

```ts
describe(PriceFormatPipe.name, () => {
  it('should format a positive number to two decimal places with the currency prefix', …);
  it('should return "—" for null', …);
  it('should return "—" for undefined', …);
  it('should return "$0.00" for zero', …);
});
```

## NgRx Effects

```ts
describe(ProductEffects.name, () => {
  describe('loadProducts$', () => {
    it('should dispatch loadProductsSuccess with the products on API success', …);
    it('should dispatch loadProductsFailure with the error on API error', …);
  });
});
```

## Guards and Resolvers

```ts
describe(AuthGuard.name, () => {
  it('should allow navigation when the user is authenticated', …);
  it('should redirect to /login when the user is not authenticated', …);
  it('should redirect to /login when the auth token is expired', …);
});
```

## HTTP Interceptors

```ts
describe(AuthInterceptor.name, () => {
  it('should attach the Authorization header to outgoing requests', …);
  it('should redirect to /login on 401 responses', …);
  it('should pass through requests without modification when no token is present', …);
});
```

## Naming anti-patterns with corrections

| Bad | Good |
|---|---|
| `it('renders')` | `it('should display the product name')` |
| `it('should work')` | `it('should return the formatted price for a valid number')` |
| `it('button')` | `it('should emit addToCart when the Add to Cart button is clicked')` |
| `it('null case')` | `it('should return "—" when the value is null')` |
| `it('loadProducts success')` | `it('should dispatch loadProductsSuccess with the mapped products on API success')` |
| `it('test error handling')` | `it('should dispatch loadProductsFailure with the error message when the API returns 500')` |
