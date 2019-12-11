We use **Jest** for both our testing library and our test runner.
As a rule, our tests mock wherever possible, rather than using dependency injection. 
Our test script has --watchAll, but sometimes this can be unreliable as to picking up the most recent changes to a file, so restart tests to verify results whenever necessary.

## Serverside routing
 tests use jest.mock's module factory paramter and the supertest package. 
`tests/server/routes/birdRoutes.test.js`


## Database functions 
rely on the configuration of an environment dedicated to testing (`tests/server/db/test-environment.js`). This is responsible for opening and closing the database connection for each test individually, and reseeding the database so that tests cannot affect each other.
`dbfunctions.test.js` has a beforeEach() call which reseeds the database before each test.

## Component 
Use enzyme to render components. Rendering is done with enzyme `mount`. Refer to `tests/setup.js` for our enzyme config.
We also test our components with snapshot testing, utilising `toJson` from `enzyme-to-json`






