# `Object.associateBy` and `Map.associateBy`

## Status

Champion(s): *seeking champion*

Author(s): Artem Korniev

Stage: 0

## Motivation

Creating lookup tables - objects or Maps keyed by a property of each element - is a very common operation in JavaScript.
Unfortunately, there is no built-in method that directly converts an iterable into a keyed object or Map.

ES2024 introduced `Object.groupBy` and `Map.groupBy`, which collect elements into arrays grouped by a key.
However, when each key maps to exactly one element (the far more common case), developers must use verbose workarounds:

```js
// Using Object.fromEntries + .map - requires array, iterates twice, allocates intermediate tuples
const idToUser = Object.fromEntries(users.map(u => [u.id, u]));

// Using reduce - verbose and error-prone
const idToUser = users.reduce((acc, u) => { acc[u.id] = u; return acc; }, {});

// Using a for loop - most efficient but most boilerplate
const idToUser = {};
for (const u of users) idToUser[u.id] = u;
```

`Object.associateBy` and `Map.associateBy` fill this gap with an efficient, single-pass method that works on any iterable:

```js
const idToUser = Object.associateBy(users, u => u.id);
const idToUserMap = Map.associateBy(users, u => u.id);
```

## Use cases

**Building a lookup table for joining data**

```js
const departments = Object.associateBy(allDepartments, d => d.code);

for (const employee of employees) {
  const dept = departments[employee.deptCode];
  console.log(`${employee.name} works in ${dept.name}`);
}
```

**Deduplicating by a key (last wins)**

```js
const latestEvents = Object.associateBy(events, e => e.type);
// If multiple events share a type, the last one is kept
```

**Using non-string keys with `Map.associateBy`**

```js
const nodeMap = Map.associateBy(domNodes, node => node);
// Keys can be objects, DOM nodes, or any value - not just strings/symbols
```

**Working with any iterable, not just arrays**

```js
function* generateUsers() {
  yield { id: 1, name: 'Alice' };
  yield { id: 2, name: 'Bob' };
}

const idToUser = Object.associateBy(generateUsers(), u => u.id);
```

## Description

### `Object.associateBy(items, callbackFn)`

Creates a null-prototype object from an iterable, where each element is keyed by the result of calling `callbackFn` on that element.

- **`items`** - an iterable of elements.
- **`callbackFn`** - a function that accepts an element and its index, and returns a property key (string or symbol).

Returns a null-prototype object. If multiple elements produce the same key, the last element overwrites the previous one.

```js
Object.associateBy([1, 2, 3], x => `key_${x}`);
// { key_1: 1, key_2: 2, key_3: 3 }
```

### `Map.associateBy(items, callbackFn)`

Creates a Map from an iterable, where each element is keyed by the result of calling `callbackFn` on that element.

- **`items`** - an iterable of elements.
- **`callbackFn`** - a function that accepts an element and its index, and returns any value to be used as the Map key.

Returns a Map. If multiple elements produce the same key, the last element overwrites the previous one.

```js
Map.associateBy([1, 2, 3], x => `key_${x}`);
// Map { 'key_1' => 1, 'key_2' => 2, 'key_3' => 3 }
```

## Relationship to `groupBy`

`associateBy` is the singular counterpart to `groupBy`:

| Method | Key → Value | Use case |
|--------|-------------|----------|
| `Object.groupBy` | key → **Array** of elements | Multiple elements per key (categorization) |
| `Object.associateBy` | key → **single element** | One element per key (lookup table) |
| `Map.groupBy` | key → **Array** of elements | Non-string keys, multiple per key |
| `Map.associateBy` | key → **single element** | Non-string keys, one per key |

```js
// groupBy: groups products by category
Object.groupBy(products, p => p.category);
// { electronics: [iPhone, MacBook], clothing: [shirt, pants] }

// associateBy: indexes products by unique SKU
Object.associateBy(products, p => p.sku);
// { 'SKU-001': iPhone, 'SKU-002': MacBook, ... }
```

## Comparison

### JavaScript ecosystem

| Library                                         | Method                                    | Notes                           |
|-------------------------------------------------|-------------------------------------------|---------------------------------|
| [Lodash](https://lodash.com/docs/4.17.15#keyBy) | `_.keyBy(collection, iteratee)`           | Same semantics, last value wins |
| [Underscore](https://underscorejs.org/#indexBy) | `_.indexBy(list, iteratee)`               | Same semantics                  |
| [Ramda](https://ramdajs.com/docs/#indexBy)      | `R.indexBy(fn, list)`                     | Same semantics                  |
| [Immutable.js](https://immutable-js.com/)       | `Map(collection.map(v => [keyFn(v), v]))` | Manual construction             |

### Other languages

| Language   | Method                                                                                                                                                          | Notes                                                                                 |
|------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| **Kotlin** | [`associateBy`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/associate-by.html)                                                             | Direct inspiration. Also supports `associateBy(keySelector, valueTransform)` overload |
| **C#**     | [`ToDictionary`](https://learn.microsoft.com/en-us/dotnet/api/system.linq.enumerable.todictionary)                                                              | Throws on duplicate keys by default                                                   |
| **Java**   | [`Collectors.toMap`](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Collectors.html#toMap-java.util.function.Function-java.util.function.Function-) | Throws on duplicate keys by default; optional merge function                          |

## Implementations

### Polyfill

```js
Object.associateBy = function (items, callbackFn) {
  const result = Object.create(null);

  if (Array.isArray(items)) {
    // Faster path for arrays
    for (let i = 0; i < items.length; i++) {
      const key = callbackFn(items[i], i);
      result[key] = items[i];
    }
    return result;
  }
  
  // Slower path for other iterables
  let i = 0;
  for (const value of items) {
    const key = callbackFn(value, i++);
    result[key] = value;
  }
  return result;
};

Map.associateBy = function (items, callbackFn) {
  const result = new Map();

  if (Array.isArray(items)) {
    // Faster path for arrays
    for (let i = 0; i < items.length; i++) {
      const key = callbackFn(items[i], i);
      result.set(key, items[i]);
    }
    return result;
  }

  // Slower path for other iterables
  let i = 0;
  for (const value of items) {
    const key = callbackFn(value, i++);
    result.set(key, value);
  }
  return result;
};
```

## Other ideas

### `valueTransform` parameter

Like Kotlin's `associateBy(keySelector, valueTransform)`, an optional third argument could transform values in a single pass:

```js
Object.associateBy(users, u => u.id, u => u.name);
// { 1: 'Alice', 2: 'Bob' }
```

The same parameter could be added to the existing `Object.groupBy` / `Map.groupBy` for consistency (and convinience).
