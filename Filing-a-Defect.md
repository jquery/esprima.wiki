A defect is an unintended deviation of behavior compared to the reference specification.

For tracking purposes, every defect in Esprima must be reported as a simple issue using the pattern of test-case, actual, expected.

An example of a defect report following this pattern:

> **Title**: Failure to parse arrow function expression

> Test case:

> ```js
> require('esprima').parse('[].map(x => x)')
> ```

> Actual output: Error: Line 1: Unexpected token =>

> Expected:

> ```js
> { type: 'Program',
  body: [ { type: 'ExpressionStatement', expression: [Object] } ],
  sourceType: 'script' }
> ```

Reporting a defect like this gives the following benefits:

  * Anyone can reproduce it without going through a pull request discussion.
  * If the defect is demonstrated again in the future, the corresponding issue is reopened.

It is thus mandated that this workflow is followed, even if a defect seems trivial and/or a pull request to fix the defect is readily available.