# Database Models

The framework provides an ORM-style Model system for working with the database. Models are stored in **/models/**.

## Database connection

The models use the `Database` service. The connection is opened automatically from the config:

| Key | Description |
|---|---|
| `DB_NAME` | Database name (for SQLite the path to the file, or `:memory:`) |
| `DB_DRIVER` | `mysql` (default) or `sqlite` |
| `DB_HOST` | Host (required for mysql) |
| `DB_USER` | User (required for mysql) |
| `DB_PASS` | Password |

You can also open the connection manually:

```php
$db = Container::getInstance()->get(Database::class);

$db->connect("localhost", "mydb", "user", "password"); // MySQL
$db->connectSqlite("data/app.sqlite");                 // SQLite, relative paths are resolved against ROOT
$db->connectPdo($pdo);                                 // already opened PDO connection
```

When no connection is opened, the model throws `Connection was not opened`.

## Defining a Model

Every model extends `abstract class Model` and uses PHP attributes to define the table structure and relationships.

```php
<?php
namespace Models;

use Column;
use PrimaryKey;
use Relation;
use RelationType;
use Table;

#[Table("users")]
class User extends \Model {
    #[PrimaryKey]
    public ?int $id;

    #[Column("login", length: 100)]
    public string $login;

    #[Column(length: 100)]
    public string $password;

    #[Column(length: 100)]
    public string $email;

    #[Column("permission_id")]
    public int $permissionId;

    #[Relation(RelationType::HasOne, Permission::class, "permission_id")]
    public function getPermission(): ?Permission {
        return $this->getRelation('permission');
    }

    /**
     * @return \QueryBuilder<\Models\Article>
     */
    #[Relation(RelationType::HasMany, Article::class, "author_id")]
    public function getArticles(): \QueryBuilder {
        return $this->getRelation('articles');
    }
}
```

**The attributes `Table`, `PrimaryKey`, `Column`, `Relation` and the enum `RelationType` live in the global namespace**, so in a model with a `namespace` you must import them with `use` (like above) or write them with a leading backslash (`#[\Table("users")]`).

The model must have the `#[Table]` attribute, otherwise the exception `Table name is not set for model` is thrown.

### Which properties are columns

Every **public non-static property** is a column of the table. Allowed types are `int`, `float`, `string`, `bool` and **backed enums**. Any other class type throws an exception.

A new model gets these default values:

| Type | Default |
|---|---|
| `int` / `float` | `0` / `0.0` |
| `string` | `""` |
| `bool` | `false` |
| nullable type (`?int`, ...) | `null` |
| enum | the first case (or `null` when nullable) |
| string with `#[Column(defaultValue: ...)]` | the given value |

## Attributes

| Attribute | Target | Description |
|---|---|---|
| `#[Table("users")]` | class | Table name in the database |
| `#[PrimaryKey]` | property | Marks the primary key column |
| `#[PrimaryKey(autoIncrement: false)]` | property | The primary key without auto increment, you set the value yourself |
| `#[Column("login")]` | property | Maps the property to a differently named column |
| `#[Column(length: 100)]` | property | Max length, used for `varchar` and for truncating the value on save |
| `#[Column(defaultValue: "value")]` | property | Default value, **only for `string` properties**. It is used in PHP and in `CREATE TABLE` too |
| `#[Relation(RelationType::..., Model::class, "fk", cascade: false)]` | method | Relationship, see below |

The `#[Column]` arguments can be combined: `#[Column("login", length: 100, defaultValue: "guest")]`.

Migration from the old PHPDoc annotations:

| Old annotation | New attribute |
|---|---|
| `@table("users")` | `#[Table("users")]` |
| `@primaryKey` | `#[PrimaryKey]` |
| `@autoIncrementDisabled` | `#[PrimaryKey(autoIncrement: false)]` |
| `@column("login")` | `#[Column("login")]` |
| `@length(100)` | `#[Column(length: 100)]` |
| `@default("value")` | `#[Column(defaultValue: "value")]` |
| `@hasOne("Model", "fk")` | `#[Relation(RelationType::HasOne, Model::class, "fk")]` |
| `@hasOneInverse("Model", "fk")` | `#[Relation(RelationType::HasOneInverse, Model::class, "fk")]` |
| `@hasMany("Model", "fk")` | `#[Relation(RelationType::HasMany, Model::class, "fk")]` |
| `@belongsTo("Model", "fk")` | `#[Relation(RelationType::BelongsTo, Model::class, "fk")]` |

_The model name in `#[Relation]` is now a class name (`Article::class`), not a short string. Use the full class name or import it with `use`._

## Relationships

Relationships are defined as `getX()` methods with the `#[Relation]` attribute. The `get` prefix is stripped and the first letter is lowercased, so `getRelation('permission')` maps to `getPermission()`.

| Type | Foreign key is | Example |
|---|---|---|
| `RelationType::HasOne` | in the current table | `users.permission_id` points to `Permission` |
| `RelationType::BelongsTo` | in the current table | `articles.author_id` points to `User` |
| `RelationType::HasOneInverse` | in the related table | `daily_stats.manifest_id` points back to this model |
| `RelationType::HasMany` | in the related table | `articles.author_id` points back to this model |

`HasOne` and `BelongsTo` work the same way (the foreign key is in this table), the second name only describes better what the relation means.

When you don't specify the foreign key, it is generated from the short class name in lowercase with `_id`:

- `HasOne` / `BelongsTo`: name of the **related** model (`Permission` -> `permission_id`)
- `HasMany` / `HasOneInverse`: name of the **current** model (`User` -> `user_id`)

This gives you full IDE autocomplete and type safety:

```php
$user = User::findById(1);

$permission = $user->getPermission();         // ?Permission
$articles = $user->getArticles()->fetchAll(); // Article[]
```

For `HasMany` relationships the return type is `QueryBuilder<T>` so you can chain further:

```php
$user->getArticles()
    ->where(['published' => 1])
    ->order('created_at DESC')
    ->limit(10)
    ->fetchAll();
```

The loaded `HasOne`, `BelongsTo` and `HasOneInverse` relations are cached in the model, so the database is queried only once. `HasMany` returns a new `QueryBuilder` every time.

The relation can also be called as a method without the `get` prefix: `$user->permission()`.

### Cascade delete

With `cascade: true` on a `HasMany` or `HasOneInverse` relation, the related rows are deleted when you delete the model:

```php
#[Relation(RelationType::HasMany, Article::class, "author_id", cascade: true)]
public function getArticles(): \QueryBuilder {
    return $this->getRelation('articles');
}
```

The delete runs in one transaction and the children cascade further by their own settings.

### Eager loading

To avoid the N+1 query problem you can load relations in advance with `with()`. It supports `HasOne`, `BelongsTo` and `HasOneInverse`.

```php
$articles = Article::toQuery()->with('author')->fetchAll();
// one query for the articles + one query for all authors
```

## Methods

### `__construct`
```php
public function __construct(array $data = [])
```
Creates the model with default values. The `$data` are a database row (keys are **column names**) and the model is then marked as loaded, so it is meant for internal use. To create a new row use `new User()` and set the properties.

### `findById`
```php
public static function findById(int|string $id): ?static
```
Fetches a single row by primary key, or `null` when it does not exist.
```php
$user = User::findById(1);
```

### `fetchAll`
```php
public static function fetchAll(): ?array  // static[]
```
Returns all rows from the table.
```php
$users = User::fetchAll(); // User[]
```

### `where`
```php
public static function where(string|array|callable $condition, $params = []): QueryBuilder
```
Creates a `QueryBuilder` instance with an initial condition.
```php
$users = User::where(['active' => 1])
    ->order('login ASC')
    ->limit(20)
    ->fetchAll();

$user = User::where(['login' => 'john'])->fetch(); // ?User
```

### `toQuery`
```php
public static function toQuery(): QueryBuilder
```
Creates an empty `QueryBuilder` for the table of the model.

### `save`
```php
public function save(): bool
```
Inserts or updates the row. If the model is new, it inserts and sets the primary key to the new row ID. Otherwise it updates **all columns** of the row.
```php
$user = new User();
$user->login = 'john';
$user->email = 'john@example.com';
$user->save();

echo $user->id; // new row ID

$user->email = 'new@example.com';
$user->save();  // UPDATE
```

What happens with the values:

- strings longer than `length` are **silently truncated**
- `bool` is stored as `0` / `1`
- backed enums are stored by their value
- the auto increment primary key is never written, a primary key with `autoIncrement: false` is inserted like a normal column

### `delete`
```php
public function delete(): bool
```
Deletes the row by primary key and returns `true` when a row was deleted. It throws an exception when the model was not saved yet.
```php
$user = User::findById(1);
$user->delete();
```

### `isNew`
```php
public function isNew(): bool
```
`true` for a model you created and did not save yet.

### `getPrimaryKeyValue`
```php
public function getPrimaryKeyValue(): mixed
```
Value of the primary key of this instance (`null` for unsaved auto increment models).

### `toList`
```php
public static function toList(int $limit = 20, ?string $orderBy = null, ?int $page = null, array $options = [], ?QueryBuilder $query = null): ModelListResult
```
Returns a paginated result with a `Paginator` instance attached. The current page is read from the url, or you can set it with `$page`. The links of the paginator keep the current query string (search, filters).
```php
$result = User::toList(limit: 20, orderBy: 'login ASC', page: 1);
// $result->paginator
// $result->query->fetchAll()
```

You can pass your own query to filter the list:

```php
$result = Article::toList(
    limit: 10,
    orderBy: 'created_at DESC',
    query: Article::where(['published' => 1])
);
```

### `onCreated`
```php
protected function onCreated(): void
```
Optional hook called when a new model instance is created (not when loaded from DB). Useful for setting computed defaults.
```php
protected function onCreated(): void {
    $this->createdAt = date('Y-m-d H:i:s');
}
```

### `metadata`
```php
public static function metadata(): ModelMetadata
```
Returns the description of the model (table, primary key, columns, relations). It is computed once per class and cached.

### `generateCreateTableQuery`
```php
public static function generateCreateTableQuery(
    string $modelClass,
    string $defaultCharset = "utf8",
    string $defaultCollation = "utf8_bin",
    ?string $dialect = null
): string
```
Generates a `CREATE TABLE` SQL statement from the model's attributes. Useful for migrations. The `$dialect` is `mysql` or `sqlite`, by default it is the driver of the active connection.
```php
echo User::generateCreateTableQuery(User::class);
```

How the columns are generated:

| PHP type | MySQL | SQLite |
|---|---|---|
| `string` | `varchar(length)` or `text` when no length | same |
| `int` | `int` (`int(length)` with a length) | `integer` |
| `float` | `float` | `real` |
| `bool` | `boolean` | `integer` |
| backed enum | type of its backing value | same |

- nullable types (`?int`) create a `NULL` column, others `NOT NULL`
- an `int` primary key gets `AUTO_INCREMENT` (`AUTOINCREMENT` in SQLite) unless `autoIncrement: false`
- for every `HasOne` / `BelongsTo` relation, whose foreign key column exists in the model, an index and a `FOREIGN KEY` constraint are added

### `createTables`
```php
public static function createTables(string ...$modelClasses): void
```
Runs the `CREATE TABLE` statements of the given models on the active connection. Handy for tests, SQLite setups and first-run installers.
```php
Model::createTables(Models\Permission::class, Models\User::class, Models\Article::class);
```

_Create the tables in the right order, the referenced table first, because of the foreign keys._

## Using models in controllers

When an action has a parameter with the type of a model, the model is loaded by `findById()` automatically, see the [Controller](Controller) page.

```php
#[Route("article/<id>")]
public function detail(\Models\Article $article) {
    return $this->view(["article" => $article]);
}
```