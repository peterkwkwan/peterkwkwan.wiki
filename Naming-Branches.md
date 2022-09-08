A good branch name should exhibit 3 traits:
- concise
- uniqueness
- descriptive

In order to achieve the 3 traits above across all developers in a team, we need to implement a consistent format for our branch names.

As such, we will be using the following format to easily checkout branches and organise our PRs:

```
type/JiraID-description
```

#### `type`
The type should be a topic / subject of the branch. This helps developers easily identify the type of change using a concise yet descriptive keyword. Valid types can be (but not limited to):

- `feature` : a new feature
- `hot-fix` : a bug fix
- `chore` : changes that do not relate to a fix or feature and don't modify src or test files (for example updating dependencies)
- `refactor` : refactored code that neither fixes a bug nor adds a feature

#### `JiraID`

Quite self-explanatory, as this should be the associated Jira ID. This helps developers easily identify the correct branch by querying by ID.

For example, if we type `git checkout 72`<TAB>, the terminal will present us with the appropriate matching results.

<img width="744" alt="image" src="https://user-images.githubusercontent.com/110086842/185536583-3f627139-ba34-437a-8cd7-2c388e2f1b4d.png">
 
#### `description`

As developers, we may have multiple PRs for a single Jira ticket. As such, we will need a descriptive summary to help us identify the correct PR. The description should **avoid long names** (over 5 words), and needs to be **informative** and **short**.


------
### Putting it all together

We should also stick with using hyphens and slash separators. The `type` should be followed by a slash `/`, after which the `Jira ID` and `description` should be separated by hyphens per word. This will help enforce consistency and improve branch readability.


##### Examples of inappropriate branch names will be:

```
"change-colour-billing-page-button"    // missing type of change and Jira ID

"refactor_AR-123=fix"                  // overly vague description and inappropriate separators
```

##### Examples of appropriate branch names will be:
```
"chore/AR-123-set-up-husky-pre-commit" 

"feature/AR-456-create-project-overview-cards"   
```
------
#### Additional Reading:
- [Git Branch Naming - 7 best practices to follow](https://hackernoon.com/git-branch-naming-convention-7-best-practices-to-follow-1c2l33g2)
- [Git branch naming conventions](https://deepsource.io/blog/git-branch-naming-conventions/)

**Note:** We are running [Trunk-based Development](https://trunkbaseddevelopment.com/). 

You can learn more about the difference between [Trunk-based vs Git flow here.](https://www.toptal.com/software/trunk-based-development-git-flow)

