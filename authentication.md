# Authentication basics
When you've built a new project using the Build command, authentication and ACL will be pretty much setup for you. The following are some short primers helping you in the configuration of these subjects.

# Setting access rights
To set permissions for controllers and routes, see [ACL](acl) — Authentication of routes.

# How to allow 3rd party login?
Garp provides various authentication adapters, such as Facebook, LinkedIn and Twitter. 

For all of these you are responsible for creating apps at the respective social networks.

- [Facebook](facebook-auth)

## Twitter

Configuration basics: this is the classname suffix of this adapter, should always be 'Twitter'.
```
auth.adapters.twitter.class = "Twitter"
```

Your Twitter app credentials. You can find these on Twitter
```
auth.adapters.twitter.consumerKey = "wAZMxoo2wBnC9xkfABg70F0Ye"
auth.adapters.twitter.consumerSecret = "brGk1xz8ecQeAABrIUJYGQTWpdlRX5oo5G87VqZTsuzKkU3XES"
```

Mapping which fields from Twitter go into which database columns. In the example below `profile_image_url` is the column name used by Twitter, whereas `imageUrl` is the name used in the database.
```
auth.adapters.twitter.mapping[name] = "name"
auth.adapters.twitter.mapping[profile_image_url] = "imageUrl"
```

For this to work make sure to spawn the `AuthTwitter` model. A sample json can be found in the Garp folder.

## LinkedIn

Note: when configuring your LinkedIn app take extra care to ensure the callback URLs are correct, they are sticklers for that.

### Installation
Garp's LinkedIn adapter uses the `linkedinapi/linkedin` composer package. Install via

```
composer require linkedinapi/linkedin
```
Make sure to add composer's `autoload` functions by adding the following to `index.php`:

```
require_once('../vendor/autoload.php');
```

### Configuration

LinkedIn adapter classname suffix, should always be 'LinkedIn':
```
auth.adapters.linkedin.class = "Linkedin"
```
LinkedIn app credentials:
```
auth.adapters.linkedin.consumerKey = "75c4netmgy3kkn"
auth.adapters.linkedin.consumerSecret = "4Ty7XsNz59zPZsTB"
```

Mapping LinkedIn columns to database columns. Note that in the example below `formattedName` is the name on the LinkedIn side of things, whereas `name` is in our own local database.
```
auth.adapters.linkedin.mapping[formattedName] = "name"
auth.adapters.linkedin.mapping[emailAddress] = "email"
auth.adapters.linkedin.mapping[pictureUrl] = "imageUrl"
```