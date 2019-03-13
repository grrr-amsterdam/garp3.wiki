# Deploying your project

We deploy with [Capistrano](https://github.com/capistrano/capistrano).

### Prerequisites
Before you can deploy, you will need to make sure your system meets the [deployment prerequisites](deployment-prerequisites). Obviously, the general [prerequisites](prerequisites) need to be met as well.

### Deploying your code

Once you’ve got it all set up, it’s really easy:
```
cd ~/Sites/my_little_pony_forum
cap staging deploy
```
This will deploy your code to the *staging* server. If you replace integration by either *production* or *integration*, you will deploy to that server. Running this command will start Garp’s Capistrano deploy script. The script also runs database and cache processes. After it has finished successfully (meaning it doesn’t mention a rollback at the end), you should be able to see your latest and greatest code on the server you've specified.

### Deploying to production

You have to confirm a deploy to production. You can disable this behaviour eg. for auto deployments.

```
cap production deploy interactive=false
```

### Deploying another branch
If you want to deploy a different branch than master, you can either provide it as a command line argument or configure it in a file.

To provide it on the command line:
```
$ cap staging deploy branch=my-branch
```

To configure it on a more permanent basis, do so in **/applications/configs/deploy.rb** in your project folder, specifying the **branch** parameter:
```
#!ruby
task :staging do
  server "example.com", :app, :web, :db, :primary => true
  set :deploy_to, "/path/to/httproot"
  set :user, "my-ssh-user"
  set :garp_env, "staging"
  set :branch, "develop"
end
```

Don't forget to build and distribute your assets!

### Environment variables

The parameters added to the `cap` command are environment variables. For example `branch`, `tag` or `interactive` are environment variables as well.

### Rolling back a deploy
We all know that we never make mistakes at Grrr. But should an unfortunate day like that ever occur in the future, we have an instant undo function on our hands.
```
cd ~/Sites/my_little_pony_forum
cap staging deploy:rollback
```
Warning: this cannot rollback the (spawned) database state, nor does it undo any of the asset distribution.

### Updating a project from Capistrano 2 to Capistrano 3
[Updating Capistrano](https://docs.google.com/a/grrr.nl/document/d/1cCcdMEjRGYILAaFTKfZy6Oe39x5qH_D6qhBUSXR5NlA)