# Database
## Setup
Use composer to install the "brokencube\automatorm" package.

```php
use Automatorm\Database\Connection;

// Get db connection (registered as 'default')
Connection::register([
  'server' => 'database_url/ipaddress',
  'user' => 'root',
  'password' => 'password',
  'database' => 'defaultschema'
], 'default');

// Alternatively, use and existing PDO connection
Automatorm\Database\Connection::register($pdo);
```

The second parameter of the register function names the connection. This can be used as shorthand to access the Connection from a global context using Connection::get($name)

## SQL Queries

Having set up a database connection above, we can then run queries:

```php
use Automatorm\Database\Query;

// Create a new query, assuming default connection 'default'
$query = new Query();

// Specify a query to run
$query->sql('SELECT * FROM blog WHERE id = 1');

// Run query, and get results.
$results = $query->execute();
```

`->execute()` returns a 3 level array, corresponding to query, row and columns. Therefore, in the example above, which would return a single row, we can access the data thus:

```php
echo $results[0][0]['title'];  // Column 'title', from row 0, from query 0
```

For safety, we probably want to use parameterised queries to pass that '1' into the query. This can be done by passing an array of data as a second parameter to `->sql()` like this:

```php
// Pass data through as an array of values, instead of inline
$query->sql('SELECT * FROM blog WHERE id = ?', [1]);
```

## QueryBuilder