# Pull Request Checklist

## General
* Are Copyright headers in place?
* Is formatting (indentation etc.) matching to the rest of the code?

## Code
* Are method-/class-/variable-names meaningful?
* Are methods concise, not too long?
* Are catch blocks catching catching precise Exceptions only (no catch all)?
* Is there commented code?

## Testing
* Are there unit-tests?
* Are there integration tests (or at least a jira to tackle these)?

## Function
* Does it work?
* Is maven build passing without errors and failures?
* Did you test the non-happy path?
* Does it work with rest of the tooling
* Have I tried border values, border cases?