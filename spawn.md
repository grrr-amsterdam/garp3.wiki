# Introduction
The Spawner ‘spawns’ (generates) almost all of the assets needed for a content model in a web application.
A model consists of inputs, behaviors, relations and some meta properties, such as label and order. Running the Spawner will trigger it to generate a dual layered Javascript model, a dual layered Php module, at least one database table, and create entries in metafiles for namespace, platform configuration and security purposes.


# Quickstart
First create model config files. Then run the Spawner on the command line.
Voilà: *nutritious model soup!*

# Model config examples
A minimal Spawner model configuration file:
placed in **/application/modules/default/models/config/MyModestModel.json**

```
{
	"inputs": {
		"name": {}
	}
}
```

This will create a MyModestModel model, since the file name defines the model name. It will have an id column, since this is added automatically for every model. It will have a required text type column name, according to your configuration. It will also have the log columns created, modified, author_id, modifier_id.


# Starting the Spawner
## CLI
Calling the Spawner on the command line:
```
$ php garp/scripts/garp.php spawn
```

## Providing context
Calling the Spawner on a staging server, through SSH on the remote command line:
```
$ php garp/scripts/garp.php spawn --e=staging
```

## Batch mode
Calling the Spawner from within a script context, without interactive prompt or semi graphic output:
```
$ php garp/scripts/garp.php spawn -b --e=testing
```

Calling this command triggers the Spawner script. First, all model configs will be read from the configuration files.

It’s also possible to skip certain parts of the Spawn cycle (for instance: to only spawn files, php or the database). For more advanced options, please refer to the Spawn help command:
php garp/scripts/garp.php Spawn help


## The result
Per model:
- A dual layered Javascript model, and a dual layered Php model. See the module configuration property for details.
- A database table with columns, indexes and foreign keys
- An entry in **content.ini**, for namespace and cms availibility
- Entries in **acl.ini** for model-level authorization

Also, for the binding models, which act as intermediary in hasAndBelongsToMany relationships:
- A dual layered Php model: base and extended
- A database table with columns, indexes and foreign keys


# Inputs
Each content model consists of one or more fields. These are mostly input fields, but can also contain system values.

[Model properties](spawn-model-properties)

[Input types](spawn-input-types)

[Input properties](spawn-input-properties)

[Spawning relations](spawn-relations)

[Spawning behaviors](spawn-behaviors)