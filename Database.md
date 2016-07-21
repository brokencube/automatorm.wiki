# Database
## Setup
Use composer to install the "brokencube\automatorm" package.

```php
use Automatorm\Database\Connection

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

## QueryBuilder