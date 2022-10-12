## Workflow
No one like labels, but if we have to label the workflow we could say we follow the [trunk-based development](https://www.atlassian.com/continuous-delivery/continuous-integration/trunk-based-development) pattern.

In practice, we will have short-lived `feature` branches that all go into a `develop` branch (the _trunk_). In the latter, therefore, we will frequently push changes reviewed via PRs. 

In addition, there is a `main` branch that we use to "publish" our code when we believe we reached a stable version. For instance, when the demo is ready, or the final submission.

## Branches
|Name|Role|Restrictions*|
|---|---|---|
|`main`| The working and 100% reviewed version of the code. There will be few commits on this branch.|Merge only via PRs, 4 reviewers needed.|
|`develop`| The code we are developing. We expect this to work, but we are less strict than the main branch. There will be frequent PRs merged on this branch.|Merge only via PRs, 1 reviewer.|
|`username\branch-name`| These are feature branches. Normally just one developer works on these branches. It could happen that more than one person will work on the same feature, but this could cause conflicts difficult to handle. This should be the exception, not the rule.|No restrictions! Rewrite history, mess things up, develop!|

\* For the `main` and `develop` branches we have no status checks in the restrictions. It would be nice to implement one Github action with a Linter, and another one that checks if the project builds.

## PRs

Todo

## Commits

Todo

## Update branches