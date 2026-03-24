# Development Standards

## Table of Contents

- [1. Naming and Typing Conventions](#1-naming-and-typing-conventions)
- [2. Routes (`routes/web.php`)](#2-routes-routeswebphp)
- [3. Controllers](#3-controllers)
- [4. Models](#4-models)
- [5. Views (Blade)](#5-views-blade)
- [6. Database and Migrations](#6-database-and-migrations)
- [7. PHP Comments](#7-php-comments)
- [Commit Convention](#commit-convention)

---

## 1. Naming and Typing Conventions

### Folders
All directory names must use **camelCase** notation.

```
views/
adminServices/
```

### Functions and Variables
All functions and variables must use **camelCase** naming throughout the codebase.

```php
public function getData() { ... }
$newProduct = ...;
```

### Strict Typing
Every function or method **must** declare both the input parameter type and the return type.

```php
function save(Request $request): void { ... }
```

### Single Language
Mixing languages is **strictly prohibited**. All code and database definitions must remain consistent in a single language.

### Comments in English
All code comments must be written exclusively in **English**. See [Section 7](#7-php-comments) for formatting rules.

---

## 2. Routes (`routes/web.php`)

### Controller Binding
Every route must be bound to a **controller method**. Anonymous functions (closures) are not allowed.

### Named Routes
Every route must have a unique name assigned via `->name()`, following the `resource.action` convention.

```php
Route::get('/products', [ProductController::class, 'index'])->name('product.index');
Route::post('/products', [ProductController::class, 'store'])->name('product.store');
```

### Single File
A **single route file** (`web.php`) must be maintained to centralize all system access points.

### Return Type per HTTP Method

| HTTP Method | Required Return |
|---|---|
| `GET` | `return view(...)` |
| `POST`, `PUT`, `PATCH`, `DELETE` | `return redirect(...)` |

```php
// GET route handler → must return a view
public function index(): View
{
    return view('products.index', $viewData);
}

// POST route handler → must return a redirect
public function store(Request $request): RedirectResponse
{
    // ...
    return redirect()->route('product.index');
}
```

---

## 3. Controllers

### Naming
Controllers must be named in **PascalCase**.

```
BillItemController.php
UserController.php
```

### No Business Logic
Controllers act solely as **traffic agents**. Their only responsibility is to receive the request, delegate work to models or services, and return a response. Business logic and validations are **not allowed** inside controllers.

### No Direct Output
Never use `echo` or print data directly. A controller must always return a `View` or `RedirectResponse` object.

### Data Passing
All variables passed to a view must be encapsulated in a standardized array named `$viewData[]`.

```php
public function index(): View
{
    $viewData['title'] = 'Product List';
    $viewData['products'] = Product::with('category')->get();

    return view('products.index', $viewData);
}
```

---

## 4. Models

### Naming
Model classes must be named in **English, singular, and PascalCase**.

```
Product.php
OrderItem.php
```

### Encapsulation
Direct attribute access is **prohibited**. Getters and setters (Accessors and Mutators) must be defined and used for all data interactions.

```php
// Accessor
public function getNameAttribute(string $value): string
{
    return ucfirst($value);
}

// Mutator
public function setNameAttribute(string $value): void
{
    $this->attributes['name'] = strtolower($value);
}
```

### Attribute Documentation
Dynamic attributes must be listed as **comments at the top of the class**, including `created_at` and `updated_at`.

```php
/**
 * @property int    $id
 * @property string $name
 * @property float  $price
 * @property \Carbon\Carbon $created_at
 * @property \Carbon\Carbon $updated_at
 */
class Product extends Model { ... }
```

### Security and Efficiency
The `protected $fillable` property **must** be defined. **Eager Loading** (via the `with()` method) must be used to optimize queries and prevent the N+1 problem.

```php
protected $fillable = ['name', 'price', 'category_id'];

// Correct usage
$products = Product::with('category')->get();
```

---

## 5. Views (Blade)

### Blade Files Only
All views must be `.blade.php` files and must extend a base layout.

```php
@extends('layouts.app')
```

### No Raw PHP
The use of `<?php ?>` tags inside views is **prohibited**. Only Blade directives are allowed.

```php
@if($products->isEmpty())
    <p>No products found.</p>
@endif

@foreach($products as $product)
    <p>{{ $product->getName() }}</p>
@endforeach
```

### CSRF Protection
The `@csrf` directive is **mandatory** in every form.

```html
<form method="POST" action="{{ route('product.store') }}">
    @csrf
    ...
</form>
```

---

## 6. Database and Migrations

### Table Names
Table names must be in **plural and snake_case**.

```
products
order_items
bill_payments
```

### Timestamps
The `$table->timestamps()` method is **mandatory** in every migration.

```php
public function up(): void
{
    Schema::create('products', function (Blueprint $table) {
        $table->id();
        $table->string('name');
        $table->timestamps(); // required
    });
}
```

### CLI Generation
Migrations must always be generated via the command line to ensure correct **chronological ordering** through the file timestamp.

```bash
php artisan make:migration create_products_table
```

---

## 7. PHP Comments

All comments must be written in **English** (see [Section 1](#1-naming-and-typing-conventions)).

### Single-Line Comments
Use `//` followed by a **single leading space** before the comment text.

```php
// Retrieve all active products with their categories
$products = Product::with('category')->where('active', true)->get();
```

> ❌ Incorrect: `//no space`, `//  double space`, `# hash style`

### Multi-Line Comments
Use the `/* ... */` block style, with each line of content on its own line.

```php
/*
 * Calculate the total price including taxes.
 * This method applies the regional tax rate
 * based on the user's billing address.
 */
public function calculateTotal(float $subtotal): float { ... }
```

> ❌ Incorrect: inline block comments like `/* comment */` on a single line for multi-line intent.

### DocBlocks
Use the standard PHPDoc format for classes, methods, and properties.

```php
/**
 * Store a newly created product in the database.
 */
public function store(Request $request): RedirectResponse { ... }
```

---

## Commit Convention

A structured commit message format is adopted to improve traceability, readability, and automation of the development workflow.

### General Structure

```
<type>(<scope>)!: <description>
```

### Components

| Component | Required | Description |
|---|---|---|
| `type` | ✅ Yes | Nature of the change |
| `scope` | ❌ Optional | Module or system area affected |
| `!` | ❌ Optional | Indicates a breaking change |
| `description` | ✅ Yes | Brief summary of the change |

### Commit Types

| Type | Purpose |
|---|---|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation changes only |
| `style` | Formatting changes (spaces, linting — no functional impact) |
| `refactor` | Code restructuring without functional change |
| `test` | Adding or fixing tests |
| `chore` | Maintenance tasks (build, dependencies, config) |
| `perf` | Performance improvements |

### Formatting Rules

The description must:
- Be in **lowercase**
- Use the **imperative mood** (e.g., `add`, `fix`, `remove`)
- **Not** end with a period

The scope should be concise and representative of the affected module.

### Examples

```
feat(products): add image upload to product form
fix(auth): resolve session expiration on idle timeout
refactor(orders): extract tax calculation to service class
chore(deps): update laravel framework to v11.x
feat(billing)!: change invoice number format — breaks existing references
```

### Body and Footer (Optional)

```
<blank line>
<optional body>

<blank line>

<optional footer>
```

The body provides context for *why* the change was made. The footer is used for breaking change notes or issue references (e.g., `Closes #42`).

---

> **Note:** If a teammate pushes a commit that does not follow these rules, refer them to this documentation. The goal is to maintain a clean and consistent architecture, avoiding progressive code degradation.
