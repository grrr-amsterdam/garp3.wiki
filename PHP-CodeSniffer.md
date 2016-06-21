# PHP CodeSniffer

We try to have a consistent codebase, and [SquizLabs' CodeSniffer](https://github.com/squizlabs/PHP_CodeSniffer/) helps.

## How to setup

- Make sure you have the CodeSniffer installed, by running 

```
composer require squizlabs/php_codesniffer --dev
```

- Make sure you have [this pre-commit hook](https://github.com/harmenjanssen/dotfiles/blob/master/git_template/hooks/pre-commit) installed, and very important, that it's executable:

```
chmod +x .git/hooks/pre-commit
```

- Make sure Garp3 is at least version `3.9.11`

That's it!

It's a good idea to create a `.git_template` directory to include the hook. That way `git init` will setup all your repos to automatically include the hook. See also [this Stack Overflow question](http://stackoverflow.com/questions/16363460/set-up-a-default-directory-structure-on-git-init).