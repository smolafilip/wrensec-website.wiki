# Branching

The branching will follow the [GitLab scheme](https://about.gitlab.com/2014/09/29/gitlab-flow/). That is, three types of branches: master, maintenance, and feature.

The maintenance branches contain the stable minor versions of the project. They are based on the `master` branch and after the branching point, only serious bug fixes are applied.

The feature branches get first merged into the `master` branch, and then cherry-picked into the maintenance branches if required (while increasing the patch version). This ensures that the feature is always in master and the same bug will not be encountered again down the line.

The versioning will follow the standard Maven versioning scheme, starting one version up from where Forgerock left off.