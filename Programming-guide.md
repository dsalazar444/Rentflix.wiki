# Programming Style Guide

> This document defines **how code should look and read**. Consistent style reduces cognitive load, speeds up reviews, and keeps the codebase predictable for everyone.

---

## Table of Contents

- [[1. Naming Conventions](https://claude.ai/chat/3302bad3-5472-4d9e-8751-555c0ad5f6eb#1-naming-conventions)](#1-naming-conventions)
- [[2. Comments](https://claude.ai/chat/3302bad3-5472-4d9e-8751-555c0ad5f6eb#2-comments)](#2-comments)
- [[3. Model Attribute Documentation](https://claude.ai/chat/3302bad3-5472-4d9e-8751-555c0ad5f6eb#3-model-attribute-documentation)](#3-model-attribute-documentation)
- [[4. File and Folder Structure](https://claude.ai/chat/3302bad3-5472-4d9e-8751-555c0ad5f6eb#4-file-and-folder-structure)](#4-file-and-folder-structure)
- [[5. Blade Templates](https://claude.ai/chat/3302bad3-5472-4d9e-8751-555c0ad5f6eb#5-blade-templates)](#5-blade-templates)
- [[6. Spacing and Formatting](https://claude.ai/chat/3302bad3-5472-4d9e-8751-555c0ad5f6eb#6-spacing-and-formatting)](#6-spacing-and-formatting)
- [[7. Imports and Use Statements](https://claude.ai/chat/3302bad3-5472-4d9e-8751-555c0ad5f6eb#7-imports-and-use-statements)](#7-imports-and-use-statements)
- [[8. Error Handling Style](https://claude.ai/chat/3302bad3-5472-4d9e-8751-555c0ad5f6eb#8-error-handling-style)](#8-error-handling-style)
- [[9. Method Length and Responsibility](https://claude.ai/chat/3302bad3-5472-4d9e-8751-555c0ad5f6eb#9-method-length-and-responsibility)](#9-method-length-and-responsibility)

---

## 1. Naming Conventions

### Folders
All directory names use **camelCase**.

```
views/
adminServices/
orderHelpers/
```

### Variables and Functions/Methods
All variables and functions use **camelCase**.

```php
$newProduct = ...;
$orderTotal = 0.0;

public function getData(): Collection { ... }
public function calculateDiscount(float $price): float { ... }
```

### Classes
All classes (Controllers, Models, Services, etc.) use **PascalCase**, singular form, in English.

```
ProductController.php
OrderItem.php
InvoiceService.php
```

### Controllers
Suffix every controller class with `Controller`.

```
BillItemController.php
UserController.php
```

### Database Tables
Table names are **plural and snake_case**.

```
products
order_items
bill_payments
user_addresses
```

### Constants
Constants use **SCREAMING_SNAKE_CASE**.

```php
const MAX_RETRY_ATTEMPTS = 3;
const DEFAULT_TAX_RATE = 0.19;
```

---

## 2. Comments

All comments must be written in **English**.

### Single-Line Comments
Use `//` followed by exactly **one space**.

```php
// Retrieve all active products with their categories
$products = Product::with('category')->where('active', true)->get();
```

❌ Incorrect:
```php
//no space
//  double space
# hash style
```

### Multi-Line Comments
Use `/* ... */` block style, opening on the first line and closing on the last.

```php
/* Calculate the total price including taxes.
   This method applies the regional tax rate
   based on the user's billing address. */
public function calculateTotal(float $subtotal): float { ... }
```

### What NOT to Comment
Avoid comments that simply restate what the code already says clearly.

```php
// Bad: restates the obvious
$count = $count + 1; // increment count

// Good: explains the WHY
$count = $count + 1; // compensate for the header row included in the CSV
```

---

## 3. Model Attribute Documentation

All dynamic model attributes must be listed as comments at the top of the class, including timestamps.

```php
/* id: int
 * name: string
 * price: float
 * category_id: int
 * created_at: Carbon
 * updated_at: Carbon */
class Product extends Model { ... }
```

---

## 4. File and Folder Structure

### One Class Per File
Each file must contain exactly one class.

### Folder Mirrors Namespace
The file's folder structure must mirror its PHP namespace exactly.

```
app/Http/Controllers/Admin/ProductController.php
→ namespace App\Http\Controllers\Admin;
```

### View Folders Mirror Routes
Blade view folders should reflect the resource they belong to.

```
resources/views/products/index.blade.php
resources/views/products/show.blade.php
resources/views/orders/create.blade.php
```

---

## 5. Blade Templates

### Blade Directives Over PHP
Always use Blade directives. Never mix raw PHP.

```php
// Correct
@foreach($products as $product)
    <p>{{ $product->getName() }}</p>
@endforeach

@if($products->isEmpty())
    <p>No products found.</p>
@endif
```

### No Logic in Views
Views must only display data — no calculations, no queries, no conditionals beyond display toggling. If logic is needed, move it to the controller or a view composer.

---

## 6. Spacing and Formatting

### Indentation
Use **tabs** for indentation in PHP files. HTML files use **4 spaces** instead.

### Blank Lines
One blank line between methods inside a class.

### Braces
- **Functions and methods:** opening brace goes on the **line below** the declaration.
- **Control structures (`if`, `else`, `foreach`, etc.):** opening brace stays on the **same line**.

```php
public function index(): View
{
    // ...
}

if ($condition) {
    // ...
} else {
    // ...
}

foreach ($products as $product) {
    // ...
}
```

### Spacing Around Operators
Always include spaces around binary operators and after commas.

```php
$total = $price * $quantity;
$name = trim($first . ' ' . $last);
doSomething($arg1, $arg2, $arg3);
```

---

## 7. Imports and Use Statements

### Alphabetical Order
Group `use` statements alphabetically within their namespace depth.

```php
use App\Http\Controllers\Controller;
use App\Models\Category;
use App\Models\Product;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\View\View;
```

### No Wildcard Imports
Never use wildcard imports (`use App\Models\*`). Import each class explicitly.

### Remove Unused Imports
No import should remain in a file if it is not used. IDE tools or Laravel Pint can enforce this automatically.

---

## 8. Error Handling Style

### Descriptive Exception Messages
Exception messages must be descriptive enough to understand context without reading the stack trace.

```php
// Bad
throw new \Exception('Error');

// Good
throw new \RuntimeException("Product ID {$id} not found in category {$categoryId}.");
```

### Use Specific Exception Types
Prefer specific exception classes over the generic `\Exception`.

```php
use Illuminate\Database\Eloquent\ModelNotFoundException;

// Let Laravel handle 404 automatically
$product = Product::findOrFail($id);
```

### No Silent Catches
Never swallow exceptions without at minimum logging them.

```php
// Bad
try {
    $this->processOrder($order);
} catch (\Exception $e) {
    // silently ignored
}

// Good
try {
    $this->processOrder($order);
} catch (\Exception $e) {
    \Log::error('Order processing failed', ['order_id' => $order->getId(), 'error' => $e->getMessage()]);
    throw $e;
}
```

---

## 9. Method Length and Responsibility

### Single Responsibility
Each method should do **one thing**. If a method needs more than one paragraph of comments to explain what it does, it should be split.

### Recommended Max Length
Methods should ideally not exceed **20–25 lines**. Beyond that, extract sub-methods with descriptive names.

```php
// Instead of one long store() method:
public function store(StoreProductRequest $request): RedirectResponse
{
    $product = $this->buildProductFromRequest($request);
    $this->attachCategories($product, $request->getCategoryIds());
    $this->notifyStockManager($product);

    return redirect()->route('product.index');
}
```

### Avoid Deep Nesting
Maximum nesting depth of **3 levels**. Use early returns (guard clauses) to reduce nesting.

```php
// Bad
public function process(): void
{
    if ($this->isActive()) {
        if ($this->hasStock()) {
            if ($this->isEligible()) {
                // actual logic buried here
            }
        }
    }
}

// Good — early returns flatten the logic
public function process(): void
{
    if (!$this->isActive()) return;
    if (!$this->hasStock()) return;
    if (!$this->isEligible()) return;

    // actual logic at the top level
}
```

---

> **Tip:** Run [[Laravel Pint](https://laravel.com/docs/pint)](https://laravel.com/docs/pint) (`./vendor/bin/pint`) before every commit to auto-fix spacing and formatting issues. Treat Pint as a baseline — this guide goes beyond what Pint enforces.