# Laravel Schema Builder — Essential Methods

**Practical list of Schema Builder methods you must know** to work confidently with Laravel migrations. This is not exhaustive documentation—this is the **80/20 set used in real projects**.


## 1. Table Creation & Removal

### Core Methods

```php
Schema::create()
Schema::table()
Schema::drop()
Schema::dropIfExists()
Schema::rename()
```

### Example

```php
Schema::create('products', function (Blueprint $table) {
    $table->id();
});
```

---

## 2. Column Types (Most Important)

### Numeric

```php
$table->id();               // BIGINT auto increment
$table->bigInteger('x');
$table->integer('x');
$table->unsignedInteger('x');
$table->decimal('price', 8, 2);
$table->float('rating');
```

---

### Strings & Text

```php
$table->string('name');     // VARCHAR(255)
$table->string('email')->unique();
$table->char('code', 6);
$table->text('description');
$table->longText('content');
```

---

### Boolean

```php
$table->boolean('is_active')->default(true);
```

---

### Dates & Time

```php
$table->timestamps();        // created_at, updated_at
$table->timestamp('published_at')->nullable();
$table->date('birth_date');
$table->time('start_time');
```

---

### JSON & UUID

```php
$table->json('settings')->nullable();
$table->uuid('uuid')->unique();
```

---

## 3. Modifiers (Very Important)

These **change column behavior**.

```php
->nullable()
->default($value)
->unique()
->index()
->comment('text')
->unsigned()
```

### Example

```php
$table->string('phone')->nullable()->unique();
```

---

## 4. Indexes & Constraints

### Indexes

```php
$table->index('email');
$table->unique('email');
$table->primary('id');
$table->fullText('content');
```

### Composite Index

```php
$table->unique(['user_id', 'product_id']);
```

---

## 5. Foreign Keys (Critical)

### Modern Laravel (Recommended)

```php
$table->foreignId('user_id')
      ->constrained()
      ->cascadeOnDelete();
```

### Explicit Version

```php
$table->foreign('user_id')
      ->references('id')
      ->on('users')
      ->onDelete('cascade');
```

---

## 6. Enum & Set (Use Carefully)

```php
$table->enum('status', ['draft', 'published', 'archived']);
```

**Note:** Enums are hard to change later—many teams prefer strings + validation.

---

## 7. Soft Deletes

```php
$table->softDeletes(); // deleted_at
```

Used with:

```php
use SoftDeletes;
```

---

## 8. Table Alteration (Schema::table)

### Add Column

```php
Schema::table('users', function (Blueprint $table) {
    $table->string('avatar')->nullable();
});
```

### Rename Column

```php
$table->renameColumn('old', 'new');
```

### Drop Column

```php
$table->dropColumn('avatar');
```

---

## 9. Checking Existence

```php
Schema::hasTable('users');
Schema::hasColumn('users', 'email');
```

Rare but useful in defensive migrations.

---

## 10. Rollback Support (down method)

Always reverse your changes.

```php
public function down()
{
    Schema::dropIfExists('products');
}
```

---

## 11. The “Must-Memorize” List

If you memorize only these, you are production-ready:

```php
Schema::create
Schema::table
$table->id
$table->string
$table->text
$table->boolean
$table->decimal
$table->timestamps
$table->foreignId()->constrained()
$table->softDeletes
->nullable
->default
->unique
->index
```

---

## 12. Common Beginner Mistakes

❌ Using `string()` for prices
✅ Use `decimal()`

❌ Forgetting indexes on foreign keys
✅ `foreignId()->constrained()`

❌ Using enum too early
✅ Use string + validation

---

## 13. Practice Exercise (Highly Recommended)

**Task:** Create a `products` table with:

* id
* name
* price
* is_active
* category_id (FK)
* timestamps
* soft deletes


