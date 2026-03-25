<html><head></head><body><h1>Programming Rules</h1>
<blockquote>
<p>These are <strong>non-negotiable structural rules</strong>. Every violation degrades architecture integrity and will be flagged in code review.</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/3302bad3-5472-4d9e-8751-555c0ad5f6eb#1-strict-typing">1. Strict Typing</a></li>
<li><a href="https://claude.ai/chat/3302bad3-5472-4d9e-8751-555c0ad5f6eb#2-routes">2. Routes</a></li>
<li><a href="https://claude.ai/chat/3302bad3-5472-4d9e-8751-555c0ad5f6eb#3-controllers">3. Controllers</a></li>
<li><a href="https://claude.ai/chat/3302bad3-5472-4d9e-8751-555c0ad5f6eb#4-models">4. Models</a></li>
<li><a href="https://claude.ai/chat/3302bad3-5472-4d9e-8751-555c0ad5f6eb#5-views-blade">5. Views (Blade)</a></li>
<li><a href="https://claude.ai/chat/3302bad3-5472-4d9e-8751-555c0ad5f6eb#6-database-and-migrations">6. Database and Migrations</a></li>
<li><a href="https://claude.ai/chat/3302bad3-5472-4d9e-8751-555c0ad5f6eb#7-security">7. Security</a></li>
<li><a href="https://claude.ai/chat/3302bad3-5472-4d9e-8751-555c0ad5f6eb#8-single-language">8. Single Language</a></li>
<li><a href="https://claude.ai/chat/3302bad3-5472-4d9e-8751-555c0ad5f6eb#9-commit-convention">9. Commit Convention</a></li>
</ul>
<hr>
<h2>1. Strict Typing</h2>
<p>Every function or method <strong>must</strong> declare both input parameter types and return types. No exceptions.</p>
<pre><code class="language-php">function save(Request $request): void { ... }
public function getTotal(float $subtotal): float { ... }
</code></pre>
<hr>
<h2>2. Routes</h2>
<h3>Controller Binding</h3>
<p>Every route <strong>must</strong> be bound to a controller method. Closures/anonymous functions are <strong>not allowed</strong>.</p>
<h3>Named Routes</h3>
<p>Every route must have a unique name via <code>-&gt;name()</code>, following the <code>resource.action</code> convention.</p>
<pre><code class="language-php">Route::get('/products', [ProductController::class, 'index'])-&gt;name('product.index');
Route::post('/products', [ProductController::class, 'store'])-&gt;name('product.store');
</code></pre>
<h3>Single File</h3>
<p>All routes must live in a <strong>single</strong> <code>routes/web.php</code> file.</p>
<h3>Return Type per HTTP Method</h3>

HTTP Method | Required Return
-- | --
GET | return view(...)
POST, PUT, PATCH, DELETE | return redirect(...)


<h3>Formatting Rules for the Description</h3>
<ul>
<li>Must be in <strong>lowercase</strong></li>
<li>Must use <strong>imperative mood</strong> (<code>add</code>, <code>fix</code>, <code>remove</code>)</li>
<li>Must <strong>not</strong> end with a period</li>
</ul>
<h3>Examples</h3>
<pre><code>feat(products): add image upload to product form
fix(auth): resolve session expiration on idle timeout
refactor(orders): extract tax calculation to service class
chore(deps): update laravel framework to v11.x
feat(billing)!: change invoice number format — breaks existing references
</code></pre>
<h3>Body and Footer (Optional)</h3>
<pre><code>&lt;blank line&gt;
&lt;optional body: explains WHY the change was made&gt;

&lt;blank line&gt;
&lt;optional footer: breaking change notes or issue references, e.g. Closes #42&gt;
</code></pre>
<hr>
<blockquote>
<p><strong>Note:</strong> If a teammate pushes code that violates these rules, refer them to this document. Rules exist to prevent progressive architecture degradation — enforce them early.</p>
</blockquote></body></html># Programming Rules

> These are **non-negotiable structural rules**. Every violation degrades architecture integrity and will be flagged in code review.

---

## Table of Contents

- [[1. Strict Typing](https://claude.ai/chat/3302bad3-5472-4d9e-8751-555c0ad5f6eb#1-strict-typing)](#1-strict-typing)
- [[2. Routes](https://claude.ai/chat/3302bad3-5472-4d9e-8751-555c0ad5f6eb#2-routes)](#2-routes)
- [[3. Controllers](https://claude.ai/chat/3302bad3-5472-4d9e-8751-555c0ad5f6eb#3-controllers)](#3-controllers)
- [[4. Models](https://claude.ai/chat/3302bad3-5472-4d9e-8751-555c0ad5f6eb#4-models)](#4-models)
- [[5. Views (Blade)](https://claude.ai/chat/3302bad3-5472-4d9e-8751-555c0ad5f6eb#5-views-blade)](#5-views-blade)
- [[6. Database and Migrations](https://claude.ai/chat/3302bad3-5472-4d9e-8751-555c0ad5f6eb#6-database-and-migrations)](#6-database-and-migrations)
- [[7. Security](https://claude.ai/chat/3302bad3-5472-4d9e-8751-555c0ad5f6eb#7-security)](#7-security)
- [[8. Single Language](https://claude.ai/chat/3302bad3-5472-4d9e-8751-555c0ad5f6eb#8-single-language)](#8-single-language)
- [[9. Commit Convention](https://claude.ai/chat/3302bad3-5472-4d9e-8751-555c0ad5f6eb#9-commit-convention)](#9-commit-convention)

---

## 1. Strict Typing

Every function or method **must** declare both input parameter types and return types. No exceptions.

```php
function save(Request $request): void { ... }
public function getTotal(float $subtotal): float { ... }
```

---

## 2. Routes

### Controller Binding
Every route **must** be bound to a controller method. Closures/anonymous functions are **not allowed**.

### Named Routes
Every route must have a unique name via `->name()`, following the `resource.action` convention.

```php
Route::get('/products', [ProductController::class, 'index'])->name('product.index');
Route::post('/products', [ProductController::class, 'store'])->name('product.store');
```

### Single File
All routes must live in a **single** `routes/web.php` file.

### Return Type per HTTP Method

| HTTP Method | Required Return |
|---|---|
| `GET` | `return view(...)` |
| `POST`, `PUT`, `PATCH`, `DELETE` | `return redirect(...)` |

---

## 3. Controllers

### No Business Logic
Controllers are **traffic agents only**. They receive requests, delegate to models/services, and return responses. Business logic and validation rules belong in models or service classes.

### No Direct Output
`echo` and direct print statements are **forbidden**. Always return a `View` or `RedirectResponse`.

### Data Passing
All variables passed to views must be wrapped in a `$viewData[]` array.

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

### Encapsulation
Direct attribute access is **prohibited**. All data interactions must go through Accessors and Mutators.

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

### Mass Assignment Protection
`protected $fillable` **must** be defined in every model. Never use `$guarded = []` without justification.

```php
protected $fillable = ['name', 'price', 'category_id'];
```

### Eager Loading
The `with()` method **must** be used to prevent N+1 query problems.

```php
// Correct
$products = Product::with('category')->get();
```

---

## 5. Views (Blade)

### Blade Files Only
All views must be `.blade.php` files. Raw PHP tags (`<?php ?>`) are **forbidden** inside views.

### CSRF Protection
The `@csrf` directive is **mandatory** in every form.

```html
<form method="POST" action="{{ route('product.store') }}">
    @csrf
    ...
</form>
```

### Layout Inheritance
Every view must extend a base layout.

```php
@extends('layouts.app')
```

### Use Named Routes in Views
Always reference routes by name, never by hardcoded URL.

```html
{{-- Correct --}}
<a href="{{ route('product.index') }}">Products</a>

{{-- Wrong --}}
<a href="/products">Products</a>
```

---

## 6. Database and Migrations

### Timestamps Required
`$table->timestamps()` is **mandatory** in every migration.

### CLI Generation
Migrations must always be created via Artisan to preserve chronological ordering.

```bash
php artisan make:migration create_products_table
```

### No Direct Schema Editing
Never modify a migration file that has already been run in any shared environment. Create a new migration instead.

---

## 7. Security

### Input Validation
All incoming request data **must** be validated before use. Use Form Request classes for complex validations.

```php
public function store(StoreProductRequest $request): RedirectResponse
{
    // $request is already validated at this point
}
```

### Authentication & Authorization
Route groups with sensitive operations must be protected by `auth` middleware. Authorization logic must use Gates or Policies — never inline role checks in controllers.

---

## 8. Single Language

Mixing languages in code, variable names, or database definitions is **strictly prohibited**. Pick one language (English is the project standard) and apply it everywhere.

---

## 9. Commit Convention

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
| `style` | Formatting changes (no functional impact) |
| `refactor` | Code restructuring without functional change |
| `test` | Adding or fixing tests |
| `chore` | Maintenance tasks (build, dependencies, config) |
| `perf` | Performance improvements |

### Formatting Rules for the Description

- Must be in **lowercase**
- Must use **imperative mood** (`add`, `fix`, `remove`)
- Must **not** end with a period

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
<optional body: explains WHY the change was made>

<blank line>
<optional footer: breaking change notes or issue references, e.g. Closes #42>
```

---

> **Note:** If a teammate pushes code that violates these rules, refer them to this document. Rules exist to prevent progressive architecture degradation — enforce them early.