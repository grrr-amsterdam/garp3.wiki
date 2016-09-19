# REST API

Garp has a REST API you can use to bolt a single-page-application frontend on top of, or to attach a custom CMS, or whatever else you like.

This is a succinct guide showing its various capabilities.   
In general:   
- All responses are in JSON.
- Authorization should be handled by the implementing app.
- Model data is almost entirely read from the [Spawner](spawn). If something is amiss, see if your model definition is correct.
- HTTP statuscode semantics are respected. Generally: anything in the `200` range is OK, the `400` range means you're doing it wrong, `500` means we're doing it wrong (or didn't anticipate whatever you're trying).

## Reading

```
OPTIONS /g/content/api/v1/
```

This can be your starting point: it will return paths for all editable models.

```
OPTIONS /g/content/api/v1/Event
```

Returns information about a single model. Its relations, but also a complete list of inputs and their configuration.  
From this, you should have everything you need to scaffold out a CMS.

```
GET /g/content/api/v1/Event
```

Returns records from a single model. A single parameter, `options` may be given in JSON format, for example: 

```
GET /g/content/api/v1/Event?options={"sort":"name ASC"}
```

(URL encoding omitted)

`options` can contain the following keys: 

- `sort`
- `start`
- `limit`
- `fields`
- `query`
- `group`

Example `options` object:

```
{
  "query": {
    "created >": "2016-05-01",
    "name LIKE": "%Foobar%",
    "status": 200
  },
  "start": 20,
  "limit": 20,
  "fields": ["name", "created", "id", "status"],
  "sort": "name ASC",
  "group": "id"
}
```

These correspond to SQL terminology you're probably familiar with.

```
GET /g/content/api/v1/Event/12345
```

Reads a single record.

```
GET /g/content/api/v1/Event/12345/Theme
```

Returns a collection of related records. Note that this takes the same `options` parameter as a regular `GET` on an index.

## Writing

```
POST /g/content/api/v1/Event
```

Create a new record. The record data should be the raw post body in JSON format.

```
PUT /g/content/api/v1/Event/12345
PATCH /g/content/api/v1/Event/12345
```

Update record by id. The record data should be the raw post body in JSON format.  
Note: at the time of writing partial updates are allowed, you do not have to provide the entire record. Only the given columns are updated.  
This essentially makes `PUT` behave the same as `PATCH`.

```
DELETE /g/content/api/v1/Event/12345
```

Remove record by id.

```
PUT /g/content/api/v1/Event/12345/Theme/12345
```

Add a new related record. In the example, event with id `12345` is related to theme with id `12345`.   
Note that any additional columns to be stored in the pivot table record may be given as raw post body in JSON format — same as regular `POST` and `PUT`.

```
DELETE /g/content/api/v1/Event/12345/Theme/12345
```

Destroy a relation between two records.

## Special requests

Get a dictionary of translatable strings from:

```
GET /g/content/api/v1/dictionary 
```