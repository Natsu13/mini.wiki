# Database Models

The framework provides an ORM-style Model system for working with the database. Models are stored in **/models/**.

## Defining a Model

Every model extends `abstract class Model` and uses PHPDoc annotations to define the table structure and relationships.

```php
namespace Models;

/**
 * @table("users")
 */
class User extends \Model {
    /** @primaryKey */
    public ?int $id;

    /** @column("login") @length(100) */
    public string $login;

    /** @length(100) */
    public string $password;

    /** @length(100) */
    public string $email;

    /** @column("permission_id") */
    public int $permissionId;

    /**
     * @hasOne("Permission", "permission_id")
     */
    public function getPermission(): ?Permission {
        return $this->getRelation('permission');
    }

    /**
     * @hasMany("Article", "author_id")
     * @return \QueryBuilder<\Models\Article>
     */
    public function getArticles(): \QueryBuilder {
        return $this->getRelation('articles');
    }
}
```

## Annotations

| Annotation | Description |
|---|---|
| `@table("users")` | Table name in the database |
| `@primaryKey` | Marks the primary key column |
| `@autoIncrementDisabled` | Disables auto increment for primary key |
| `@column("login")` | Maps property to a differently named column |
| `@length(100)` | Max length — used for varchar and value truncation |
| `@default("value")` | Default value for string properties |
| `@hasOne("Model", "fk")` | One-to-one — foreign key is in current table |
| `@hasOneInverse("Model", "fk")` | One-to-one — foreign key is in the related table |
| `@hasMany("Model", "fk")` | One-to-many — foreign key is in the related table |
| `@belongsTo("Model", "fk")` | Belongs to — foreign key is in current table |

## Relationships

Relationships are defined as public `getX()` methods with a `@hasOne` / `@hasMany` / `@belongsTo` annotation. The `get` prefix is stripped automatically so `getRelation('permission')` maps to `getPermission()`.

This gives you full IDE autocomplete and type safety:

```php
$user = User::findById(1);

$permission = $user->getPermission(); // ?Permission
$articles = $user->getArticles()->fetchAll(); // Article[]
```

For `hasMany` relationships the return type is `QueryBuilder<T>` so you can chain further:

```php
$user->getArticles()
    ->where(['published' => 1])
    ->order('created_at DESC')
    ->limit(10)
    ->fetchAll();
```

## Methods

### `findById`
```php
public static function findById(int|string $id): ?static
```
Fetches a single row by primary key.
```php
$user = User::findById(1);
```

### `fetchAll`
```php
public static function fetchAll(): ?array  // static[]|null
```
Returns all rows from the table.
```php
$users = User::fetchAll(); // User[]
```

### `where`
```php
public static function where($condition, $params = []): QueryBuilder
```
Creates a `QueryBuilder` instance with an initial condition.
```php
$users = User::where(['active' => 1])
    ->order('login ASC')
    ->limit(20)
    ->fetchAll();
```

### `save`
```php
public function save(): bool
```
Inserts or updates the row. If the model is new (no primary key set), it inserts and sets the primary key to the new row ID.
```php
$user = new User();
$user->login = 'john';
$user->email = 'john@example.com';
$user->save();

echo $user->id; // new row ID
```

### `delete`
```php
public function delete(): bool
```
Deletes the row by primary key.
```php
$user = User::findById(1);
$user->delete();
```

### `toList`
```php
public static function toList(int $limit, ?string $orderBy, ?int $page, array $options, ?QueryBuilder $query): ModelListResult
```
Returns a paginated result with a `Paginator` instance attached.
```php
$result = User::toList(limit: 20, orderBy: 'login ASC', page: 1);
// $result->paginator
// $result->query->fetchAll()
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

### `generateCreateTableQuery`
```php
public static function generateCreateTableQuery(string $modelClass): string
```
Generates a `CREATE TABLE` SQL statement from the model's annotations. Useful for migrations.
```php
echo User::generateCreateTableQuery(User::class);
```