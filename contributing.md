# Contributing to Garp

For outside enthusiasts, fork it and offer us your pull requests!   
We're always happy to merge good ideas.

## Workflow for anyone with writing access

Garp3 follows the [git flow model](http://nvie.com/posts/a-successful-git-branching-model/), so features can be merged into `develop` using the `git flow` cli tool. (I recommend this one: https://github.com/petervanderdoes/gitflow-avh)

In order to publish new changes to Packagist the workflow would be something like:

- Make sure `develop` and `master` are both up to date with `origin` by pulling from both branches.
- Start in branch `develop`.
- Make note of the current semver:
```
$ semver
v3.9.22
```
- From `develop`, start a new release branch, increasing semver appropriately:
```
git flow release start v3.9.23
```
Note that we don't strictly follow semver and only ever update the minor number for breaking changes. The major version is tight to 3 because the project is called Garp 3. `¯\_(ツ)_/¯`

- Within the release branch, increment and commit semver:
```
semver inc patch
git commit -am 'Incremented version'
```
- Finish the release branch and push changes. Note that it's *VERY IMPORTANT* to push the tags, otherwise Packagist won't publish the new release. The `--push` flag of the AVH version of `git flow` takes care of this for you.
```
git flow release finish --push
```
Note that the `-m` argument can be used to save yourself one interactive commit message. In a fish shell, this is the most automatic way to finish the release branch:
```
git flow release finish -m (semver) --push
```

That's it! `git flow` will have pushed your branches and tags at this point and the Github webhook will notify Packagist of the changes. Sometimes it takes a minute but after that you should be able to `composer update` and get a brand new Garp inside your project.