We need to make a convention for a git flow. That is, a common way of making branches and merging them.

## Primary branches
* `main` branch: the "production" environment
  * This will be deployed to csse.laurcons.ro (and api.csse.laurcons.ro)
  * Only tested and prod-ready code will be merged here
* `dev` branch: the "development" environment
  * This will be deployed to dev.csse.laurcons.ro (and dev.api.csse.laurcons.ro)
  * We work on this branch, pushing new features here
  * Direct pushes are accepted only if they minimally change the code (the team must be informed)
  * Otherwise, code changes are only done through PRs

## Feature branches
Whenever we implement a new feature, we make a branch for it, from `dev`. Naming goes as follows:
* `feature/[feat-name]`: we add a new feature, a user-facing functionality, something that changes production code
* `fix/[fix-name]`: we fix something, some user-facing functionality, something that changes production code
* `chore/[name]`: we change something related to the build flow, development checks, something that does NOT change production code

We then make a PR to `dev`, and in the description and title we describe what we did, and also link relevant Trello cards, if any.