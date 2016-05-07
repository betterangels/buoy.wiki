> [[Wiki|Home]] ▸ [[Documentation]] ▸ [[Developer Documentation]] ▸ **Repository structure**

Our project repository maintains a structure that mimics [git-flow](http://nvie.com/posts/a-successful-git-branching-model/). We encourage individual contributors to use the [fork-and-pull workflow (aka "forking workflow")](https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow) when working on patches or to suggest pull requests.

* The `master` branch should always contain code that is "production-ready" (or as close to that as is reasonable before an official stable release is announced).
* The `develop` branch contains the latest integrated code.

Every push or pull request to [these branches](https://github.com/meitar/better-angels/blob/d6bff5bb92f45ec2f8a3e8e985b9c7128daa4d81/.travis.yml#L14) is automatically built and tested by [Travis-CI](https://travis-ci.org/meitar/better-angels) against the ([PHPUnit](http://phpunit.de/)) unit tests defined in the repository's `tests/` directory.
