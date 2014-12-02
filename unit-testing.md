# Unit testing

We strive to have a very complete test suite to provide developers a way to validate changes and new functionality.
Garp uses [PHPUnit](http://phpunit.de), albeit an older version, to execute unit tests.

## Installation

See http://code.grrr.nl/golem/wiki/installing-php-unit for more!

## Running the suite

You can use the `Golem` task `test` to run the suite. It's split into a _Garp_ module and a _default_ module, which you can run separately if you want:

```
# runs all tests
g test 

# runs Garp tests
g test --module=garp

# runs app-specific tests
g test --module=default
```

Test cases can be grouped (see *Grouping test cases* below). This allows you to run only the given group:

```
g test --module=default --group=Controllers
```

### Database

Make sure you have a database setup for your testing environment! It can be configured just like you would the development database in `/application/configs/db.ini`. You might want to run a `spawn` beforehand:
```
g spawn --e=testing
```

## Writing tests

Conventionally, the name of a testcase follows the name of the class it tests. 

A test for `/application/modules/default/models/Article.php` should go in `/tests/application/modules/default/models/ArticleTest.php` and look a little something like this:

```
<?php
class Model_ArticleTest extends Garp_Test_PHPUnit_TestCase {

}
?>
```

Inside the test class, all methods starting with _test_ are executed by phpunit:

```
<?php
class Model_ArticleTest extends Garp_Test_PHPUnit_TestCase {
  
  public function testShouldOnlyFetchPublishedArticles() {
    $model = new Model_Article();
    $this->assertCount(3, $model->fetchAll());
  }

}
?>
```

A couple of things to take from this:

- It's encouraged to make the method name self-documenting. Try to make it into a little sentence that communicates the intent of the test
- PHPUnit offers a wide range of `assertSomething()` methods you can use to do assertions. [Here is a complete list.](https://phpunit.de/manual/current/en/appendixes.assertions.html)

### Testing controllers

In order to test controllers you can extend from `Garp_Test_PHPUnit_ControllerTestCase`. This opens up a range of functionality that is described [here](http://framework.zend.com/manual/1.12/en/zend.test.phpunit.html). Most notable is `dispatch()`, which mimics a regular HTTP request. This allows you to do `assertController`, `assertAction` and `assertModule`, which do exactly what it says on the tin.

Another interesting method is `assertQuery`, which you can feed a CSS selector. It will then assert an element exists in the page corresponding to the given selector:

```
<?php
class ArticlesControllerTest extends Garp_Test_PHPUnit_ControllerTestCase {
  public function testHomepageShouldContainLatestArticles() {
    $this->dispatch('/');
    $this->assertController('index');
    $this->assertController('index');
    $this->assertModule('default');
    $this->assertQuery('.latest-articles');
  }
}
?>
```

### setUp and tearDown

Two special methods can be used to prepare your environment: `setUp` and `tearDown`. The former is called _before_ every test, the latter _after_ every test. Use them to prepare your environment and cleanup after yourself.

It's important enough to write in all caps that YOU MUST ALWAYS CALL `parent::setUp()` AND `parent::tearDown()`! If you don't you're in the best case missing out on very, very useful functionality, and in the worst case leaving behind some debris from your testing:

```
<?php
public function setUp() {
  parent::setUp();
  // setup some stuff
}

public function tearDown() {
  parent::tearDown();
  // cleanup after yourself
}
?>
```

The following is an example of what automatically gets done for you in `Garp`'s `setUp` and `tearDown` methods:

- Clearing the cache
- Inserting and deleting mock data (see below)
- Making sure `Garp_Auth` is setup 
- Making sure no user is logged in

All `Garp_Test_PHPUnit_TestCase` and `Garp_Test_PHPUnit_ControllerTestCase` instances are setup with a `_helper` property, thru which various utility functions can be accessed. The following two chapters elaborate on this.

### Configuring the runtime

The helper allows you to set configuration values at runtime. This is especially helpful because the unit test environment should be predictable. You don't want your Garp tests to fail because the application at hand happens to be configured differently. 

```
<?php
// From a testcase method
$this->_helper->injectConfigValues(array(
  'cdn' => array('domain' => 'http://example.com')
));
?>
```

As you can see, the parameter follows the usual ini file structure. Everything you set in an ini file can also be set by the helper.

*Note*, the helper _merges_ the given configuration values with the configuration runtime, so only the values you pass to the helper are changed.

### Logging in users

Need a logged in user for a test?

```
<?php
$this->_helper->login(array('name' => 'Henk', 'id' => 5, 'role' => 'fire marshall'));
?>
```

### Inserting mock data

Specify mock data as a property of the test class:

```
<?php
$_mockData = array(
  'Tag' => array(
    array('name' => 'development', 'id' => 1),
    array('name' => 'design', 'id' => 2),
    array('name' => 'project management', 'id' => 3)
  ),
  'Article' => array(
    array('name' => 'How to Javascript in 1 hour', 'id' => 1),
    array('name' => 'Five CSS properties you might not know!', 'id' => 2)
  ),
  'ArticleTag' => array(
    array('article_id' => 1, 'tag_id' => 1),
    array('article_id' => 2, 'tag_id' => 1),
    array('article_id' => 2, 'tag_id' => 2)
  )
);
?>
```

This will insert the given records automatically before every test and deletes them after each test. It's also important to note that the `$_mockData` array will be populated by fresh data from the database, for you to use in the tests.

For instance, in the case of the above example, `$this->_mockData['Tag'][0]` will most likely be populated with:

```
<?php
array('name' => 'development', 'id' => 1, 'created' => '2014-11-11 13:03', 'modified' => null, 'slug' => 'development')
?>
```

For internationalized models, specify `'i18n' => true` on the array:

```
<?php
$_mockData = array(
  'Tag' => array(
    'i18n' => true,
    array('name' => array('en' => 'development'), 'id' => 1),
    array('name' => array('en' => 'design'), 'id' => 2),
    array('name' => array('en' => 'project management'), 'id' => 3)
  )
);
?>
```

### Grouping test cases

Running the whole test suite can take a lot of time. Grouping your cases allows you to run a smaller portion and thus speed up development. Add a group like so:

```
<?php
/**
 * @group Foobar
 */
class FoobarTest extends Garp_Test_PHPUnit_TestCase {
}
?>
```

You can then run only that group by running

```
g test --group=Foobar
```

(this will run the group `Foobar` on both the `Garp` and `default` modules. You can add `--module=default` to filter further)


## Testing workflow

For starters, find articles on _Test Driven Development_ for a broader overview.

In a nutshell, you should:

- Create the TestCase class for the given class
- Think about the environment necessary for running the test
- Use the helper or `setUp` to setup said environment
- Start adding tests for the functionality that should be in the class. Write the test first, then the implementation, which should be doing minimum effort to make the test succeed. 
- Run the test after every modification. This means you're starting with a failing test, then succeeding, then failing again, and so on and so forth.
- Expand the TestCase and the functionality it tests until it fulfils your business goal
- When you're done, run the entire suite one more time to ensure your work did not break other stuff








