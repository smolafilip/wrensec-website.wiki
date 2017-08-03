# Branching

The branching follows the [GitLab scheme](https://about.gitlab.com/2014/09/29/gitlab-flow/). There are four types of branches: `master`, `release/___`, `legacy/___`, and `feature/___`.

## Release Branches
* Contain the stable minor versions of the project.
* Based on the `master` branch.
* After the branching point, only serious bug fixes are applied.
* Names are `release/<major>.<minor>.x`.
* Patch versions on these branches are handled with tags.

## Legacy Branches
* Branches that are considered worth keeping in their state from the original code.

## Feature Branches
* First merged into the `master` branch.
* Then get cherry-picked into the maintenance branches if required (while increasing the patch version).

## Versioning
* Follows the standard Maven versioning scheme, starting one version up from where Forgerock left off.