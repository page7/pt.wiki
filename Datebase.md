# Datebase

## Quick

##### 1.Create a link to datebase with project's db config (`/conf/db.php`).
```php
use pt\framework\db as db;
$db = db::init();
// or
$db = \pt\framework\db::init();
```


##### 2.Create a link to other config.
```php
$newconfig = array(
    'dsn'               => 'mysql:dbname=demo;host=localhost:3306',
    'username'          => 'root',
    'password'          => 'root',
    'charset'           => 'utf8',
);
$db = db::init($newconfig);
```

##### 3.Execute a sql statement.
```php
$row = $db -> prepare("SELECT * FROM `table` WHERE `id`=:id") 
           -> execute(array(':id'=>1));
```
> If it's a select query, will return the selected rows;<br />
> A Update/Delete query, will return effect rows number;<br />
> A Insert query, will return last_insert_id or effect rows number;


##### 4.Execute a same query.
```php
$row2 = $db -> execute(array(':id'=>2));
```

## Config
- dns : pdo's DSN to connect to the database
- username 
- password
- charset : default "utf8"
