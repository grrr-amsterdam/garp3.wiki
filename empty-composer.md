When you have the issue of getting empty Composer packages on your web server (most often noted by an error stating Zend_Registry cannot be found when deploying). You can do the following:

Remove vendor directory and make a commit of this action. After the commit you can use the following command to reinstall all de composer packages.

    composer update --prefer-dist

