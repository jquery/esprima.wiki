## Development Workflow

1. **Every commit has to refer to an associated issue**.
Rationale: Commit message is immutable and context-less. If there is an inaccurate information, the referred issue can be updated with new details. The issue may  provide additional background on the specific implementation. If the commit partially addresses the issue, the commit message must contain "Refs #<issue number>". If the commit completely addresses the issue, the commit message must contain "Fixes #<issue number>". This ensure fixed issues do not linger in the bug tracker. E.g.:
```
Example Short Description

Example Long description containing peripheral information.

Closes #123
Refs #456
```

2. **The commit history should be linear**. Rationale: Parser is a complicated project and a linear history facilitates better troubleshooting of a feature or performance regression. **Note**: this means that the green `Merge` button on Github interface should not be used. It also means that when landing pull requests, the commit message should be augmented to say `Closes #<pull request number>`. This ensures that the linear history has contextual information from both the bug tracker and from any relevant discussion in the pull request, and that the pull and the issue are automatically closed when the commit it pushed up to Github.

3. **Every commit should not regress the quality metrics**. Rationale: It is time consuming to fix a regressed code style, code complexity, linting rules, and code coverage at a later time.

4. **Every commit must be contributed by an author who has signed the CLA***. Rationale: Properly licensed code is a must. http://contribute.jquery.org/CLA/

Some implications for the contributors:

  * A pull request contains a commit that does not refer to an issue. Action: ask the contributor to file an issue.
  * A feature branch on a pull request might be outdated. Action: request the contributor to rebase the branch.
  * A pull request fails Travis CI's check of quality metrics. Action: remind the contributor to fix the regression.
  * A pull request fails the CLA check. Action: remind the contributor to sign the CLA.

## Proposing a Language Feature For Inclusion

All language additions should come with a tracking issue following its progress. The issue should of the following format:

Title: `<language version> Feature: <language feature name>: Tracking Issue`

Description:
```
## Syntax:

<Syntax section from the spec>
 
## Spec:

<link to the spec>

## Remaining Tasks:

 - [ ] Example Task 1
 - [ ] Example Task 2
 - [ ] Example Task 3
 - [ ] Fix Issue #123
 - [ ] Land Dependent Example Feature
```

Additional considerations:

  * Browser implementation. Does any browser support this and how is it represented?
  * Impact on the tokenizer. The pure tokenizer may need some tweaks to support the new syntax.
  * Performance implication. While an overhead is expected as the parser grows, the uptake needs to be carefully monitored.
  * Error messages. We try to align as much as possible to the same error messages produced by V8 (because Node.js is using V8). Check V8's [messages.js](https://chromium.googlesource.com/v8/v8.git/+/master/src/messages.js).

## Branch Management

The `master` branch is the active development branch. It is **unstable**. It carries the version number ending with `-dev`, e.g. `2.1.0-dev`.

The release branch, e.g. `2.0`, is the stable branch for a given release. It will receive fixes for critical defects. There should not be any feature development in this branch. The release branch will form the basis for the initial and subsequent patch releases, e.g. `2.0` is the home for `2.0.0`, `2.0.1`, and so on. Every patch release will be tagged accordingly.

The `harmony` branch is special. It contains experimental language features, particularly of a future version of ECMAScript. Some features may be ported to the `master` branch.