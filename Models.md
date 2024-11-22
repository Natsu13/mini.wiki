The framework can use Database models for simply work with Database
Models are saved in folder **/models/**

For example the framework contains one model for Users you can find it in **/models/user.php**

How it works?

Simply just import the model in your page

```php
require_once "./models/user.php";
```

Then you can use by like 
```php
db\User::findById(1);
```

`findById` method is standart method that every model have, because every model inherits from `abstract class Model`

There is 3 public method that you can use `findById`, `where` and `save`

## Method `public static function findById(int|string $id): ?self`
This method just create simple query 
```sql
SELECT * FROM users WHERE id = :id
```

How the method know name of the table and primary key? Simply you can define it in your model, here is example of User model
```php
namespace db;

use Database;

/** 
 * @table("users") 
 */
class User extends \Model {
    /** @primaryKey */
    public ?int $id;

    /** @column("login") */
    public string $login;

    public string $password;

    public string $email;
}
```

How you can see there is in document comment defined name of table `@table("users")` then primary key `@primaryKey`

You can use this atributes
| Name  | What it does |
| ------------- | ------------- |
| @table("users") | Define name of the table in Database  |
| @primaryKey | Define the primary key of the Table  |
| @column("login") | Specify the name in Table if the name is not same as the property in model |
| @default("username") | You can specify the default value for string data types |

## Method `public function save(): bool`

This method save the current state of the model in table, when you dont provide primaryKey it will create new entry in table and set the primaryKey value to new row id

You can simply create new row in Table like this
```php
$user = new db\User();
$user->login = "test";
$user->password = sha1("pass");
$user->email = "test@test.cz";
$user->save();
```

And this will create new row in Table `users` with this data that you provided if you then print `$user->id` you will see the id of the created row.

## Method `public static function where($condition, $params = []): QueryBuilder`

This method create new instance of `QueryBuilder` that allow you to build SQL query in PHP

Here is example of the query builder from model

```php
$builder = db\User::where("login = 'admin'")
   ->where("id = :id", [":id" => 1])->limit(10);
```

You don't need to use where on model if you want to create custom query it's just wraper for inicialization

```php
$builder = new QueryBuilder($obj->database->getConnection(), static::$table);
return $builder->where($condition, $params);
```