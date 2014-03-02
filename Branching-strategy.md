For the development we following the branching model as advertised by Nvie on http://nvie.com/posts/a-successful-git-branching-model/.

Please read and follow the procedure carefully and remember the following picture by heart:
![](http://nvie.com/img/2009/12/Screen-shot-2009-12-24-at-11.32.03.png)

We follow the proposed naming conventions for the names of branches.

* `master` every commit on this branch is a release (production ready code)
* `develop` actual development version (main development branch, integration branch)
* `release/[release-version]` planned new release
* `feature/[feature-name]` new feature
* `hotfix/[hotfix-name]` hotfix

## Using git flow

Git flow is a set of tools aimed to facilitate working with the above branching model. However in the beginning it might be best to learn the branching model with your bare hands in order to get a full understanding.

**Setup**

See https://github.com/nvie/gitflow and http://danielkummer.github.io/git-flow-cheatsheet/ for a quick overview.

When using 'git flow init' please accept all default branch names.
