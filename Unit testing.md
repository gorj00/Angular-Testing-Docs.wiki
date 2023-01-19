# Angular Unit Testing

## General information
- tests are defined in `*.spec.ts` files (may be configured differently),
- `ng test` runs the tests, 
- unit tests aim for **isolation** of the unit, it minimizes the use of any dependencies and the use of asynchronous coding,
- dependencies and data are **mocked**, 
- no real http requests are triggered, the calls are simulated and responses mocked

### Test Suite and Tests
- series of tests may be put into one thematic block (suite) with `describe()`,
- the test itself is declared with `it('test name', () => { /* test fn */})`, its internal assertions are declared with `expect()`,
- one test file may have any numbers of suites and tests, suites may be even nested into each other to any number of levels,
- manually, one may make the test fail with `fail()` or set as pending with `pending()`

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
- as said before, one **cannot** inject real services (or other dependencies) during tests,
- if the service imports _HttpClientModule_, in the TesBed, use an alternative for testing: instead of regular Angular _HttpClientModule_, use `HttpTestingController` which does not send real http requests

**Mock strategies**
- in terms of other provided dependencies, use **jasmine spies** to mock the services, that is quite a common jasmine-based solution, there are other strategies to provide mocked services, [here](https://generic-ui.com/blog/mocking-dependencies-in-angular) are a couple of other strategies, 
- the jasmine-based solution is taken in these docs as the default

**Requesting and receiving data over HTTP**
- where requesting and receiving data over http, no real requests are sent, the request are **manually simulated** and data provided from **mocked data** resources (_cypress_ may be used to generate them)

### Jasmine spy to mock a service dependency
- assuming there's a calculator service one is to test, such a service makes use of an additional logger service as its dependency, the spy would be set-up in the following manner: `loggerSpy = jasmine.createSpyObj('LoggerService', ["log"]);`, where
  - `LoggerService` - is the name of the service to spy on, 
  - `["log"]` - is an array of methods of the service to spy on.
- when then providing the service dependency in a testing module configuration, configure the dependency with the jasmine spy: `{ provide: LoggerService, useValue: loggerSpy },
`
- one may assert on the dependency's method being called with expect's `toHaveBeenCalledTimes()` method

**Example use of jasmine spy**
```ts
describe('CalculatorService suite', () => {
  let calculator: CalculatorService;
  let loggerSpy: any;

  beforeEach(() => {
    // Mock the services dependency
    loggerSpy = jasmine.createSpyObj('LoggerService', ["log"]);

    // Simulates the environment of using DI with testing module
    TestBed.configureTestingModule({
      providers: [
        // Real instance as it is being tested
        CalculatorService,
        // Configure the injection with the mocked dependency spy
        { provide: LoggerService, useValue: loggerSpy },
      ]
    });

    // Instantiate the tested service
    calculator = TestBed.get(CalculatorService);
  });

  it('should add two numbers', () => {
    const result = calculator.add(2, 2);
    expect(result).toBe(4);
    // See if the log method has been called only once!
    expect(loggerSpy.log).toHaveBeenCalledTimes(1);
  });
});	
```

### Requesting and Receiving Data with the Service
- in a normal setting; first, the data is requested and then handled; in tests, it is the other way around, i.e., the data is first handled (in subscription) and then request is manually simulated,
- `HttpTestingController` is used to simulate the request (not regular _HttpClientModule_!),

**Simulating request**
- the request may be simulated with _HttpTestingController_'s `expectOne()` method, meaning expect one request to have been made (alternatively, `expectNone()` is provided to expect none such request has been made), example of _expectOne_: `httpTestingController.expectOne('api_path')`,
- the request than holds all the familiar request-related information that one may test as well (request method type, params, etc.)

**Providing data as a response**
- use the request's `flush()` method to provide manually the data the simulated request is supposed to provide

**Simulating an errored response**
- for testing **errored** requests, make sure the subscriber's _next_ and _complete_ branches fail the test with `fail()`; furthermore, provide an error response `{ status: 500 }` in the request's _flush_ method

**Request parameters**
- to test the request's parameters, access each with `request.params.get('param_name')` method to assert for it,
- as the full url is filled with the params sent, one cannot simply provide only the api path to _expectOne/None()_ (because it lacks the params in the string and would not catch the given endpoint correctly); therefore, when providing api path to the said methods, use a function and compare it to the url property, example: `expectOne(req => req.url === '/api/lessons')`

**Request verification**
- use _afterEach_ hook that is applied to each test individually to **verify** with _HttpTestingController_'s `verify()` method that each test's _expectOne_ or _expectNone_ has beed fulfilled correctly and no more or less requests had been made

**Example use of requested and received data**
```ts
describe('CoursesService', () => {
  let coursesService: CoursesService;
  let httpTestingController: HttpTestingController;

  beforeEach(() => {

    TestBed.configureTestingModule({
      // Http client for testing purposes
      imports: [HttpClientTestingModule],
      providers: [
        CoursesService,
      ]
    });

    coursesService = TestBed.get(CoursesService);
    httpTestingController = TestBed.get(HttpTestingController);
  });

  it('should retrieve all courses', () => {
    // 1. RECEIVED DATA HANDLING
    coursesService.findAllCourses()
      .subscribe(courses => {
        expect(courses).toBeTruthy('No courses returned');
        expect(courses.length).toBe(12, "Incorrect number of courses");

        const course = courses.find(course => course.id === 12);
        expect(course.titles.description).toBe('Angular Testing Course');
      });

    // 2. REQUEST DATA WITH A SIMULATED REQUEST
    // simulates request
    const req = httpTestingController.expectOne('/api/courses');
    expect(req.request.method).toEqual('GET');
    // provides data to subscribe
    req.flush({ payload: Object.values(COURSES)});
  });

  afterEach(() => {
    // only one request has been sent, due to usage of `expectOne`
    httpTestingController.verify();
  });
});
```
**Example use of an errored response**
```ts
// ... test suite
  // ... beforeEach
    // ... testing module configuration
  
  it('should give an error if save course fails', () => {
    const changes: Partial<Course> = {
      titles: {description: 'Testing Course'},
    };
    coursesService.saveCourse(12, changes)
      .subscribe(
        () => fail('the save course operation should have failed'),
        (error: HttpErrorResponse) => expect(error.status).toBe(500),
        () => fail('the save course operation should have failed'),
      );

    const req = httpTestingController.expectOne('/api/courses/12');
    expect(req.request.method).toEqual('PUT');

    req.flush('Save course failed', { status: 500, statusText: 'Internal Server Error' });

  });

  // ... afterEach
```
**Example use request params**
```ts
// ... test suite
  // ... beforeEach
    // ... testing module configuration
  
  it('should find a list of lessons', () => {
    coursesService.findLessons(12)
      .subscribe(lessons => {
        expect(lessons).toBeTruthy();
        expect(lessons.length).toBe(3);
      });

    const req = httpTestingController.expectOne(
      // because the full url contains parameters
      req => req.url === '/api/lessons'
    );
    expect(req.request.method).toEqual('GET');

    // assert for each of the params
    expect(req.request.params.get('courseId')).toEqual('12');
    expect(req.request.params.get('filter')).toEqual('');
    expect(req.request.params.get('sortOrder')).toEqual('asc');
    expect(req.request.params.get('pageNumber')).toEqual('0');
    expect(req.request.params.get('pageSize')).toEqual('3');

    req.flush({
      payload: findLessonsForCourse(12).slice(0, 3)
    });

  });

  // ... afterEach
```

## Component Unit Testing
- _TestBed_ with testing module configuration is used similarly to the use in services testing, 
- in its declaration, ideally, only the component is declared, 
the _TestBed_ testing module must compile the declared components with `TestBed.compileComponents()`, that may include async operations (downloading stylesheets, fonts, template files, etc.), therefore, handled as a promise

**Rendering the component (fixture)**
- the component is rendered with `const fixture = TestBed.createComponent(CounterComponent)` as a **fixture**,
- fixture provides many useful utilities, namely:
  - **change detection**: `fixture.detectChanges()`, in the testing environment, there is no automatic change detection in the DOM (component re-rendering), must be triggered  manually,
  - **component instance**: `fixture.componentInstance`, provides an instance of the component,
  - **debugElement**: `fixture.debugElement`, wrapper for accessing DOM elements

**Component instance (by fixture)**
- mainly used to set inputs and subscribe outputs, input set requires change detection
```ts
const component = fixture.componentInstance;
// Set Input
component.startCount = 10;
fixture.changeDetection();
// Subscribe to Output
component.countChange.subscribe((count) => {
  /* … */
});
```

**Debug element (by fixture)**
- _debugElement_ contains `nativeElement` of type _any_, usually, it is a subclass of _HTMLEelement_, familiar information about the element may be extracted
```ts
const el = fixture.debugElement;
const { nativeElement } = el;
console.log(nativeElement.tagName);
console.log(nativeElement.textContent);
console.log(nativeElement.innerHTML);
```

**Query DOM of fixture's DebugElement**
- in deep rendering (child components being rendered), one may want to query a child element of the fixture's _DebugElement_ for assertions, in such a case, the following methods exist:
  - **query()**: returns first descendant meeting the condition, 
  - **queryAll()**: returns an array of all matching elements, 
- both mostly used with CSS selectors thanks to `By.css('...')` function as a predicate of the said methods
```ts
import { By } from '@angular/platform-browser';

// Find the first h1 element
const h1 = debugElement.query(By.css('h1'));
// Find all elements with the class .user
const userElements = debugElement.queryAll(By.css('.user'));
```

**Triggering event handlers of fixture's DebugElement**
- there are two ways to trigger an element's event:
  - `DebugElement.nativeElement`'s (familiar) events as _HTMLElement_ events,
  ```ts
  const tabs = el.queryAll(By.css('.my-tabs'));

  tabs[1].nativeElement.click();
  ```
  - `DebugElement.triggerEventHandler('eventType', {/* event properties */})` method, the second argument is a fake object passed to the handler
  ```ts
  const tabs = el.queryAll(By.css('.my-tabs'));

  tabs[1].triggerEventHandler('click', null);
  ```

**Unit and integration tests (child components)**
- in a true component unit test in a complete unit isolation, the component is tested only in its own level not considering any child components (not even rendering them), this is called **shallow rendering** and the test still remains a unit test, 
- on the other hand, if the child components are rendered, called **deep rendering**, the unit is now not as isolated and the test is considered to be rather an integration test, more on the matter [here](https://testing-angular.com/testing-components-with-children/#testing-components-with-children), 
- when referring to unit tests, many times that may include integration tests as well, and indeed, the larger part of docs focuses on unit tests in a sense of **integration tests**

### Unit Tests with Shallow Rendering
- to ignore the child component, one just does not declare them in the testing module configuration _TestBed_,
- this then throws errors: `'child-component' is not a known element`,
- to remove those, define `NO_ERRORS_SCHEMA` in the configuration, 
- example of _TestBed_ for _HomeComponent_ unit test with shallow rendering of child component _AppCounter_ follows:
```ts
TestBed.configureTestingModule({
  declarations: [HomeComponent],
  schemas: [NO_ERRORS_SCHEMA],
}).compileComponents()
```

**Child component presence test**
```ts
it('renders an independent counter', () => {
  const counter = debugElement.query(By.css('app-counter'));
  expect(counter).toBeTruthy();
});
```
**Child component inputs test**
- _DebugElement_ contains `properties` object of `{ [key: string]: any }` type
```ts
it('passes a start count', () => {
  const counter = debugElement.query(By.css('app-counter'));
  expect(counter.properties.startCount).toBe(5);
});
```

**Child component output events test**
- as there is no rendered child component, one has to simulate the output emitted by the child component
```ts
it('listens for count changes', () => {
  spyOn(console, 'log');
  const counter = debugElement.query(By.css('app-counter'));
  const count = 5;
  counter.triggerEventHandler('countChange', count);
  expect(console.log).toHaveBeenCalledWith(
    'countChange event from CounterComponent',
    count,
  );
});

/* `countChange` from the child component below as event

<app-counter
  [startCount]="5"
  (countChange)="handleCountChange($event)"
></app-counter>
*/
```








