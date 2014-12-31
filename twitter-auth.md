# Twitter authentication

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