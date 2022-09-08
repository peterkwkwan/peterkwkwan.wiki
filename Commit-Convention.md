We will be following the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification.

Our commit styling can be broken down as follows:

```
type(scope): message
```

##### `type`

Can be any of:
- `feat` : a new feature is introduced with the changes
- `fix` : a bug fix has occurred
- `chore` : changes that do not relate to a fix or feature and don't modify src or test files (for example updating dependencies)
- `refactor` : refactored code that neither fixes a bug nor adds a feature
- `docs` : updates to documentation such as a the README or other markdown files
- `style` : changes that do not affect the meaning of the code, likely related to code formatting such as white-space, missing semi-colons, and so on.
- `test` : including new or correcting previous tests
- `perf` : performance improvements
- `ci` : continuous integration related
- `build` : changes that affect the build system or external dependencies
- `revert` : reverts a previous commit

##### `scope`

The scope refers to our Jira project (`AR`) and story ID (`XXX`). Convention will be `AR-XXX`.

An example of a valid scope would be:

> AR-123


##### `message`

The message should be a descriptive indicator of what the commit achieves. 

It must be at least 5 characters long and up to 50 characters max.

-------- 

### Putting it all together

##### Examples of invalid commit messages will be:

```
"feat(AR-) some message"    // missing semicolon and Jira ticket number

"asdf(AR-123): fix"         // improper type and message is less than 5 characters
```

##### Examples of correct commit messages will be:
```
"test(AR-123): testing ABC components"    

"docs(AR-456): writing some readme"        
```
------
#### Helpful docs to set up commit-msg & pre-commit checks in other projects:
- [Medium Guide for setting up Husky w/ CommitLint](https://betterprogramming.pub/how-to-lint-commit-messages-with-husky-and-commitlint-b51d20a5e514)
- [lint-staged npm](https://github.com/okonet/lint-staged)
- [Husky npm](https://www.npmjs.com/package/husky)
- [Official CommitLint Docs](https://commitlint.js.org/#/)
- [FreeCodeCamp Guide on setting up CommitLint rules](https://www.freecodecamp.org/news/how-to-use-commitlint-to-write-good-commit-messages/)