# Release Automation

## Ideal condition
1. New releases are automated, i.e. no human involvement to bump semver, add git tags etc.
2. Packages are automatically published and dependencies automatically updated.
3. Changelogs are automatically generated.

## High Level Solution
* Use a consistent commit language that can be parsed by various tools, e.g. [conventional commits](https://www.conventionalcommits.org)
  * This should be strictly enforced on the releasing branch (`master`)
* `lerna publish --conventional-commits` could then be used to consume all of the commit messages to automatically bump versions, publish packages and generate changelogs.

## Other considerations
* Use husky to lint commit messages
* Use GitHub apps to enforce PR titles and commit messages
* Could potentially release on _every_ commit to `master`

## Refernces
* https://medium.com/@jsilvax/a-workflow-guide-for-lerna-with-yarn-workspaces-60f97481149d
* https://www.commit-lint.com/