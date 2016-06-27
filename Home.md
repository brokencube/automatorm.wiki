# Basic Usage
## Basic setup
Use composer to install the "brokencube\automatorm" package.

```php
// Get db connection (registered as 'default')
Automatorm\Database\Connection::register($pdo);

// Get db schema for the ORM and assign to 'models' namespace
Automatorm\Orm\Schema::generate('default', 'models');  

// Create a class that is linked to a table named "blog"
namespace models {
  Class Blog extends Automatorm\Orm\Model {}
}

// Find a table row based on a simple where clause
// Equivalent: Select * from blog where title = 'My First Entry';
$blog = Blog::find(['title' => 'My First Entry']);

echo $blog->id;     // Prints "1"
echo $blog->title;  // Prints "My First Entry"
```

# Database 
The ORM requires you to follow a few schema design rules to function correctly:
* Table names must be lowercase and underscore_case (The ORM will automatically convert these to TitleCase for matching to class names)
* All tables (excepting M-M junction tables) must have an integer 'id' column. It is recommended you use this as the primary key.
* Junction tables should contain an equal number of columns and foreign keys (and no id column)
* All columns that are foreign keys must end in '_id'

It uses the Automatorm\Database\Connection class for database connections. Each connection should be assigned a name (if one is not supplied, it will be `'default'`). Syntax:
```php
Automatorm\Database\Connection::register([
  'server' => 'database_url/ipaddress',
  'user' => 'root',
  'password' => 'password',
  'database' => 'defaultschema'
], 'default');
```

Alternatively, the Connection class can be handed an existing PDO object:

```php
Automatorm\Database\Connection::register($pdo, 'default');
```
Many of the examples below will be based around this small example database:

![Basic Database Layout image](http://static.brokencube.co.uk/basic_db_layout.png)

# Functionality
## Search Functions
* `Blog::get($id)`  Returns the object corresponding to the table row with id = $id (or null)
* `Blog::find($where)`  Returns the first object found using the $where clause (see below) or null
* `Blog::getAll(array $ids)`  Returns a Orm\Collection object containing all matching rows found where id in $ids 
* `Blog::findAll($where)` Returns a Orm\Collection object containing all matching rows found using $where clause.

$where are an array of simple comparisons which are transformed into a set of where clauses 'AND'ed together.
Common\SqlString objects can be used to pass raw SQL strings that will not be auto-escaped (e.g. to run functions).
Examples:
```php
use Automatorm\Database\SqlString;

// Select * from blog where id = 4 Limit 1;
Blog::get(4);                      
Blog::find(['id' => 4]);                      

// Select * from blog where title = 'Fool\'d' Limit 1;
Blog::find(['title' => "Fool'd"]);            

// Select * from blog where id = 100 and title = 'Foo';
Blog::findAll(['id' => 100, 'title' => 'Foo']);

// Select * from blog where date is null;
Blog::findAll(['date' => null]);

// Select * from blog where id in (1,2,3,4);
Blog::findAll(['id' => [1,2,3,4] ]);
Blog::getAll([1,2,3,4]);
  
// Select * from blog where date = now();
Blog::findAll(['date' => new SqlString('now()') ]);
                                              
// Select * from blog where id = 3 or (id = 4 and title = 'foo');
Blog::findAll([new SqlString("id = 3 or (id = 4 and title = 'foo')")]);

// Select * from blog where id > 123;
Blog::findAll(['id>' => 123]);           
Blog::findAll(['>id' => 123]);           

// Select * from blog where id is not null
Blog::findAll(['!id' => null]);           

// Select * from blog where title like '%today%'
Blog::findAll(['%title' => '%today%']);

// Select * from blog where title not like '%today' Limit 1
Blog::find(['!%title' => '%today']);
```

The SQL generated for the above examples will actually differ slightly as it will use PDO's paramaterized queries to avoid SQL injection issues.

## Properties
The properties available on Model objects are combination of standard PHP properties set on the object, dynamically created properties, and database table data. In some circumstances, some of these different sources of properties may have duplicate names - the code evaluates to various sources of data in a specific priority order (in order of the subheadings below). You can see all of the properties in this order by calling `echo Orm\Dump::dump($object);`. Inaccessible properties (due to their name being used by a higher priority source) will be struckthrough and greyed out. You can see this on almost all objects with the 'id' property, which is both set directly on the object, and returned in the table data.

Example output from Dump:
![Dump Example](http://static.brokencube.co.uk/orm_dump_example.png)

### Object Properties
These are just the normal PHP properties set directly on the object.
E.g:
```php
$blog->random = 'foo';
```
These properties trump all and are always returned first. A limited number of these are set automatically (e.g. $blog->id)

### "Dynamic Properties" - Property Functions
In the style of "lazy loading", you can define special functions that present themselves as properties. This allows you to put off calculating the value of a property until it is actually accessed.

These are defined like this:
```php
class Blog extends Automatorm\Orm\Model 
{
  protected function _property_foo()
  {
    return $this->id . '-' . $this->title;
  }
}

$blog = Blog::get(1);
echo $blog->foo;   // Prints "1-My First Entry"
```

### Table Data
Next, the Model will look for table data from a column matching the property name. This is returned now if found.

```php
echo $blog->title;    // Prints "My First Entry"
```
### "External Tables" - Foreign Keys
Various database relationships can be automatically traversed using properties:

#### Simple Joins (M-1)
The simple case where a column in the table has a foreign key connected to the primary key of another table. For example, if we have a `blog_comment` table that links to `blog` via a column called "blog_id", we could access the blog entry for a comment like this:

```php
$comment = BlogComment::get(1);
$blog = Blog::get($comment->blog_id);
```
This is a bit longwinded and not very chainable. The ORM creates a property that is a "shortcut" for this kind of relationship by dropping the '_id' suffix from foreign keys, and using that as a direct accessor for the appropriate object:

```php
$comment = BlogComment::get(1);
$blog = $comment->blog;         // equivalent to $blog = Blog::get($comment->blog_id);
echo $comment->blog->title;     // Prints "My First Entry"
```
#### Reverse Joins (1-M)
You can also lookup these column -> primary key relationships in reverse. The system will try and generate a sensible name for this property, but you many need to look up the generated name using the `Dump::dump()` function. This property will return a Collection (see below) of the appropriate Model objects (because 'many' results could come back). Collections act like arrays in most cases.

```php
$blog = Blog::get(1);
$comments = $blog->blog_comment;  
// (Note that the property is singular because BlogComment is singular)

foreach($comments as $comment)
{
   echo $comment->message; // Prints "First Comment", "Second Comment", ...
}
```
#### Junction / Pivot Tables (M-M)
Many to many relationships are normally encapsulated in databases by using an intermediary table. The Model object will expose a property named for the junction table, which directly connects the two tables. Accessing the property from one end of the M-M relationship, will return a Collection of objects from the other end (skipping over the Junction table completely). So, in the context of the example db above, using the "blog_likes" property on the Blog object will yield a Collection of Account objects.

```php
$blog = Blog::get(1);
$accounts_that_liked_entry = $blog->blog_likes;
// BlogLikes is the name of the Junction Table

foreach($accounts_that_liked_entry as $account)
{
   echo $account->name; // Prints "First User", "Second User", ...
}
```

## Collections
Any function call that could return multiple results (e.g. `::findAll()`) will return an Orm\Collection object. This object utilises the ArrayAccess, Iterator and Countable interfaces, and in many cases acts like a normal PHP array (if a real array is needed, it's only a `->toArray()` call away). 

Collection objects have two enhancements specific to Model objects

### Filters

A number of manipulation functions are available on the object. Of particular note is the `->filter($arguments)` function that allows you reduce a set of results down further depending on them matching criteria. The $arguments clause here is similar to the $where clause of the `::find` functions, but is run within PHP instead of the database. This means that direct sql (via the SqlString object) cannot be used, but in compensation, dynamic properties (i.e. `_property_*` functions) _can_ be specified.

Short list of filters available:
* `->filter(['id' => 1])` Remove any objects that don't match criteria
* `->not(['id' => 1])` or `->remove(['id' => 1])` Remove any objects that do match criteria
* `->add($array | $Collection)` or `->merge($array | $Collection)` Merge an array (or Collection) into this collection

Other array functions available:
* `->reverse()`
* `->slice($start, $length)`
* `->sort(Callable $function)` sorts via uasort()
* `->toArray()` return normal array. If called on a collection of Model objects, will be key'd on the $obj->id.

### Group Functions

Properties and methods of the objects within the collection can obviously be accessed by foreach-ing through the collection. However, it is also possible to call these directly on the collection (it is almost like an implicit map command). The collection will call the method/property on each of the items it contains, and then return a new collection containing the collated results of all of the calls. In this regard, it functions similar to jQuery in that you can select a group of elements and then apply changes to all of them simultaneously.

For example:
```php
// Get a Collection of the first two blogs
$blogs = Blog::findAll(['id' => [1, 2]);

// Get a Collection of all of the comments on the first two blogs
$comments = $blogs->blog_comment;

// Get a Collection of the ids of those comments
$comment_ids = $comments->id

// Get a normal array of those ids and output a comma separated list
echo implode(',', $comment_ids->toArray());

// Shorthand via chaining
echo implode(',', Blog::findAll(['id' => [1, 2]])->blog_comment->id->toArray());
```

## Updates / Inserts