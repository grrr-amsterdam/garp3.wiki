# Sluggable behavior

Generates a unique slug.

```
"Sluggable": {
  "baseField": "name",
  "slugField": "slug",
  "editable": false
}
```

All options are optional, the above are defaults.

## Multiple baseFields
You can create slugs from multiple base fields, like so:

```
"Sluggable": {
  "baseField": ["name", "id"]
}
```

The values of the baseFields will be concatenated into a single slug.

## Multiple slugFields
Sometimes you might want to generate multiple slugs, from multiple baseFields:

```
"Sluggable": {
  "baseField": ["name_nl", "name_en"],
  "slugField": ["slug_nl", "slug_en"]
}
```

## Generate slugs from dates
If you want to use a date column as slug base, you need to specify its type and optionally its format:

```
"Sluggable": {
  "baseField": [{
    "column": "published",
    "type": "date",
    "format": "d-m-Y"
  }]
}
```