# Authentication basics
When you've built a new project using the Build command, authentication and ACL will be pretty much setup for you. The following are some short primers helping you in the configuration of these subjects.

# Setting access rights
To set permissions for controllers and routes, see [ACL](acl) — Authentication of routes.

# How to allow 3rd party login?
Garp provides various authentication adapters, such as Facebook, LinkedIn and Twitter. 

For all of these you are responsible for creating apps at the respective social networks.

## Facebook

An elaborate configuration (_note that only `class`, `appId`, `secret` and `mapping` are required_):

Configuration basics: this is the classname suffix of this adapter, should always be 'Facebook'.
```
auth.adapters.facebook.class = "Facebook"
```
Facebook app configuration: these credentials can be found on Facebook.
```
auth.adapters.facebook.appId = "334681097165"
auth.adapters.facebook.secret = "6bcba210d743f01b506bd4178b0bcb6f"
```
Mapping configuration, this maps Facebook OG data columns to our own database columns
Note that the part between brackets is the column name on the Facebook side, the part after that, `= "name"`, is the column name in our own database.
```
auth.adapters.facebook.mapping[name] = "name"
auth.adapters.facebook.mapping[email] = "email"
auth.adapters.facebook.mapping[imageUrl] = "imageUrl"
```
Scope is used to determine the level of info you're asking of your users. This defaults to the most basic level. (see also https://developers.facebook.com/docs/facebook-login/permissions/v2.2)
```
auth.adapters.facebook.scope = "email"
```

Wether to save the user's image:
```
auth.adapters.facebook.grabUserImage = true
```

Garp can automatically pull Facebook friends and sync them with our local User table. Simply configure the following lines and watch the magic happen:
```
auth.adapters.facebook.friends.collect = true
auth.adapters.facebook.friends.bindingModel = Model_UserUser
```

For this to work make sure to spawn the `AuthFacebook` model. A sample json can be found in the Garp folder.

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