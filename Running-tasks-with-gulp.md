## Introduction

Gulp is a javascript task runner. What this means is that it can do all sorts of handy stuff, such as compiling css and minifying JavaScript. You can view Gulp as a Swiss army knife for the command line.

## Dependencies

Gulp and its plugins will be downloaded by `npm`, so you need to have this on your system.

Before you run Gulp, make sure `node_modules/.bin` in the $PATH of your profile. The default shell on OSX is bash, in which case you need to edit `~/.bash_profile` and add the following line:

```export PATH=node_modules/.bin:$PATH```

Now you're all set to run Gulp, party on!

## Running Gulp

You can run the default task by running `gulp` in the *root* of a project.

### Creating environment specific builds

You can create different builds for different environments, by using the `--e` parameter like so:

`gulp --e=[ENVIRONMENT]`

Run gulp for `development|staging|production`. Make sure you pick the right environment for the build you need, because this changes stuff like the CDN that is used, and whether or not the css and JavaScript are minified.

### Serving a site and live reload

The `gulp watch` command watches your files and uses Browser Sync to serve the site. When you save something in your editor, it automatically refreshes the page or live injects your styles.

Another advantage of this method, is that it allows you to access the site from a different device. You can do so by browsing to the IP address of your development computer, followed by the port Browser Sync uses (it will tell you on the command line).

For example: `http://192.168.1.31:3000`