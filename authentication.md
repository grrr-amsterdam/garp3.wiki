# Authentication basics
When you've built a new project using the Build command, authentication and ACL will be pretty much setup for you. The following are some short primers helping you in the configuration of these subjects.

# Setting access rights
To set permissions for controllers and routes, see [ACL](acl) — Authentication of routes.

# How to allow 3rd party login?
Garp provides various authentication adapters, such as Facebook, LinkedIn and Twitter. 

For all of these you are responsible for creating apps at the respective social networks.

- [Facebook](facebook-auth)
- [Twitter](twitter-auth)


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