# 11 PHP coding standards

## 11.1 Naming conventions

| Guidance | Example |
|---|---:|
| File names | `sensor-reader.php` |
| Classes | PascalCase `TemperatureSensor` |
| Methods | camelCase `readValue()` |
| Parameters | camelCase `$totalPay` |
| Variables | camelCase `$totalPay` |
| Constants | `UPPER_CASE_WITH_UNDERSCORES` |
| Namespaces | `PiProject\Sensors` (PSR-4) |
| Strings | Prefer single quotes where interpolation is not required `'Hello'` |

Follow PSR-12 style guidance for general language conventions.

---

## 11.2 Spaces

* Single space after commas.
* Single space around binary operators (`=`, `+`, `-`, `.`).
* Single space between control parentheses and the opening brace:  
  `if ($x > 0) {`
* Two blank lines between top-level declarations (classes, functions).
* Use blank lines inside functions where it improves readability.

---

## 11.3 Brackets

* Opening brace goes on the same line as the construct with a space before it:  
  `function foo(array $a) {`
* Closing brace goes on a new line aligned with the construct.
* For multi-line argument lists, indent subsequent lines one level.

---

## 11.4 Comments

* Use `//` for single-line comments above a function or important block.  
  **Format:** space after `//`, capital letter at start, **no full stop**.  
  Example:  
  `// Read the temperature from the sensor`
* Use `/** ... */` (PHPDoc) for classes, methods and properties. Include `@param`, `@return`, `@throws` where helpful.
* Comments should explain **why**, not **what** (avoid redundant comments).

---

## 11.5 String formatting

Example:

```php
echo 'The sum of 1 to ' . $n . ' is: ' . $result;
```

Prefer single quotes unless interpolation or escape sequences are required.

---

## 11.6 Exemplar code

The following exemplar shows consistent style and structure for learners.

```php
<?php
declare(strict_types=1);

/*
Raspberry Pi Foundation
Developed as part of Ada Computer Science
Usage licensed under CC BY-NC-SA 4.0
Note: This file is designed to be copied out and run on your machine.
To run this file:
1. Copy the contents
2. Save as binary_search.php
3. Run: php binary_search.php
*/

// Performs a binary search recursively
function binarySearch(array $items, int $searchItem, int $first, int $last): int
{
    // Base case: stop when first index is greater than last
    if ($first > $last) {
        return -1; // Not found
    }

    $midpoint = intdiv($first + $last, 2);

    if ($items[$midpoint] === $searchItem) {
        return $midpoint;
    } elseif ($searchItem > $items[$midpoint]) {
        return binarySearch($items, $searchItem, $midpoint + 1, $last);
    } else {
        return binarySearch($items, $searchItem, $first, $midpoint - 1);
    }
}

// The entry point for simple command-line examples
// The comment above this call should explain the script behaviour
function main(): void
{
    $items = [1, 2, 3, 4, 5, 6];
    $n = 4;
    $result = binarySearch($items, $n, 0, count($items) - 1);
    echo 'Index of ' . $n . ' is: ' . $result . PHP_EOL;
}

// Call main when executed directly
if (php_sapi_name() === 'cli' && basename(__FILE__) === basename($_SERVER['SCRIPT_FILENAME'])) {
    main();
}
```

---

## 11.7 Entry point

* PHP scripts do not require a `main` method, but for consistency in examples use a `main()` function and call it at the bottom of the file.
* Include a short `//` comment immediately above the `main` invocation describing the script’s entry behaviour.

---

## 11.8 Comment for top of GitHub file

Place a short block comment near the top (after `<?php`) explaining:

* Project or organisation.
* License (for example, `CC BY-NC-SA 4.0`).
* How to copy and run the example locally (for example, steps to save and `php filename.php`).

---

## 11.9 Namespaces and autoloading

* Use namespaces and PSR-4 autoloading for multi-file projects.
* Avoid global classes or functions.
* Keep class and file names consistent to support autoloading.

---
