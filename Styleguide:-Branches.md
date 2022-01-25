All changes need to be created on new branches. After changes pushed, pull request must be opened. 

Currently, project contains the following types of branches.

#### Types
* `main - branch to merge issue branches after pull request & review`
* `feature - issue branch with features related to issue`

Feature issue branches should be reviewed before merging.

* `bug - issue branch with bugs connected to some issue`

Bug issue must be assigned to a dev to fix the problem. Bug branch contains fixes to a problem. 
Once bug is fixed - bug issue ought to be closed.

* `hotfix - branch with quick fix on simple issue`

Hotfix branches should be created if an issue is not sophisticated and not related to some major issue.


#### Examples
* `feature/ITF-01-01` - feature issue branch with new features related to ITF-01-01 issue
* `bug/ITF-02-01` - bug issue branch related to ITF-02-01 issue
* `hotfix/fix-for-auth` - hotfix issue related to some quick fix in authorization module
