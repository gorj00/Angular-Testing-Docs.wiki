# Angular Unit Testing

## General information
- tests are defined in `*.spec.ts` files (may be configured differently),
- `ng test` runs the tests, 
- unit tests aim for **isolation** of the unit, it minimizes the use of any dependencies and the use of asynchronous coding,
- dependencies and data are **mocked**, 
- no real http requests are triggered, the calls are simulated and responses mocked

### Test Suite and Tests
- series of tests may be put into oen thematic block (suite) with `describe()`,
- the test itself is declared with `it('test name', () => { /* test fn */})`, its internal assertions are declared with `expect()`,
- one test file may have any numbers of suites and tests, suites may be even nested into each other to any number of levels

### Test Suite Hooks
- logic may be applied to all tests prior in a suite in a `beforeEach` hook, 
- or after in `afterEach` hook

### Exclusion or Focus
- test suite or test may be excluded from evaluation or be the only point of its focus with prefixes `x` - as in eXclude and `f` as in Focus, therefore, the following is possible: 
  - `fdescribe()` - focused on this test suite only, the other suites are ignored, 
  - `xdescribe()` - this test suite is ignored, the other suites are evaluated,
  - `fit()` - focus on this test only, the other tests in the suite are ignored, 
  - `xit()` - this test is ignored, the other tests in the suite are evaluated.

### TestBed – Testing Module Set-up
- simulated testing module that provides the given service or component tested with its mocked dependencies,
- ideally each test has a fresh clean set-up, may be achieved by _beforeEach_ hook,
- dependencies and values set in the hooks that should be available to tests must be declared in the scope containing both – the hooks and the tests,
- dependencies and instances are set with `TestBed.get(/* dependency */)`,
- instead of regular Angular _HttpClientModule_, use `HttpTestingController` which does not send real http requests

**Generic suite layout**
```ts
import { TestBed } from "@angular/core/testing";

describe('My Tests', () => {
  // The logic in this hook below will run for each of the tests
  beforeEach(() => {
    // Testing module configuration
    TestBed.configureTestingModule({
      imports: [/* ... */],
      providers: [/* ... */],
      // ... other module features
    });
  });

  it('My test 1', () => {
    // ... test logic ...
  })

  it('My test 2', () => {
    // ... test logic ...
  })
});
```

**Example usage with dependencies**
```ts
describe('CoursesService suite', () => {
  // Variables to be declared in the highest scope ...
  let coursesService: CoursesService;
  let httpTestingController: HttpTestingController;

  beforeEach(() => {

    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [
        CoursesService,
      ]
    });

    // ... to be freshly then set in the beforeEach hook for every individual test ...
    coursesService = TestBed.get(CoursesService);
    httpTestingController = TestBed.get(HttpTestingController);
  });

  it('My test 1', () => {
    // ... test logic ... + may use declared variable
  })

  it('My test 2', () => {
    // ... test logic ... + may use declared variable
  })

```

## Service Unit Testing


