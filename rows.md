## Fetching a row
```
<?php
$model = new Model_Bogus();
$id = 666;
$select = $model->select()->where('id = ?', $id);
$row = $model->fetchRow($select);
?>
```

## Fetching lots of rows
```
<?php
$model = new Model_Bogus();
$select = $model->select()->where('created > NOW()');
$row = $model->fetchAll($select);
?>
```

## Inserting a row
```
<?php
$model = new Model_Bogus();
$data = array('name' => 'Sid Vicious', 'vicious' => 1);
$insertId = $model->insert($data);
?>
```

## Updating a row
```
<?php
$model = new Model_Bogus();
$data = array('name' => 'Humphrey Bogart', 'vicious' => 0);
$id = 666;
$updatedRows = $model->update($data, 'id = ' . $id);
?>
```

## Deleting a row
```
<?php
$model = new Model_Bogus();
$id = 666;
$where = 'id = ' . $model->getAdapter()->quote($id);
$rowsDeleted = $model->delete($where);
?>
```

## Iterating results
Walking over a resultset can be annoying when the type of result is unknown (e.g. when it's either *Garp_Db_Table_Row* or *Garp_Db_Table_Rowset*). This is relevant in observer callbacks, because you never know if they are called from *fetchRow()* or *fetchAll()*.
Several problems arise, resetting the pointer to zero after looping the result set for instance.

**Garp_Db_Table_Rowset_Iterator** is created to help with this. It executes a given callback function on all the rows in the resultset, or the single retrieved row.
It works like this:
```
<?php
// example taken from Garp_Model_Behavior_Article
public function afterFetch(&$args) {
	$results = &$args[1];
	$iterator = new Garp_Db_Table_Rowset_Iterator($results, array($this, 'convertArticleLayout'));
	$iterator->walk();
	return true;
}
?>
```
The first parameter is the result(set), the second parameter can be anything callable. See http://php.net/manual/en/language.types.callable.php for an overview of what constitutes as callable. 
Note that it's not possible to pass protected methods, since *Garp_Db_Table_Rowset_Iterator* will not be able to call these.