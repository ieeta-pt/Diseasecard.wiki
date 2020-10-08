This document is only for developers of the EMIF Catalogue. If you're not one of them, you can stop read it.

# Branches 

At the moment there are two branches:

* master: this will be the more stable branch. Bug fixing should be always pull requested to master.
* dev: contains the new features 

![](https://imagizer.imageshack.us/v2/504x544q90/856/t4uc.png)



# Bug fixing

![](https://imagizer.imageshack.us/v2/546x544q90/191/qnuj.png)

Final: Pull request to master


# New features

![](https://imagizer.imageshack.us/v2/597x544q90/41/hgip.png)

## Pull request to another branch (in this case, *dev* ) 

![](https://github-images.s3.amazonaws.com/help/pull_requests/pull-request-review-edit-branch.png)

# What happens in normal periods?

dev should be synchronised with master. All the developer are allowed to do:

```
git fetch origin
git checkout dev
git pull origin dev
git pull origin master
git push origin dev
```

# What happens after a release?

For each release, a tag should be performed in master. For pushing tags, you can execute:

```
git push origin master --tags
```

![](https://imagizer.imageshack.us/v2/504x544q90/547/a3na.png)


# Keep branch sync with the remote repository (destroy your local changes)

```
git reset --hard origin/master # Replace master by your branch 
```
# Branch naming conventions

After some consideration, we decided to implement naming conventions in the branchs being created (since it was getting incredibly harder to pick names)

We decided to implement a scheme similar to the one refered here http://stackoverflow.com/a/6065944

Each branch name is composed of the following

**category**/_name_

The possible categories are listed below.

| Category | Description |
|----------|--------------------------------------------------------------------------------------|
| bug | Bug fixing |
| imp | Improvement on already existing features |
| new | New features being added |
| wip | Works in progress - Big features that take long to implement and will probably hang there |
| junk| Throwaway branch created to experimentation|

The name should be concise, and directly represent what the branch solves.

Some examples:

bug/issue234

bug/fixeditdb

new/statistics

junk/tryingboostrap3
