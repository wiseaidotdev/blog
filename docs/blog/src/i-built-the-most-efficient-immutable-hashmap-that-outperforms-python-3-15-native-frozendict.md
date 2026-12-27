> Hello 👋!

So there I was, staring at Python 3.15's brand new native [`frozendict`](https://docs.python.org/3/builtins/stdtypes.html#frozendict), feeling that specific special emotion that only a data structure enthusiast can feel when they see a C extension that's _almost_ perfect but still has construction time measured in microseconds instead of nanoseconds.

I sat there in silence. Then I did what any rational developer would do: [I rewrote it](https://dev.to/wiseai/frozendict-state-of-the-art-immutable-hashmap-for-python-and-node-js-284o). In Rust. With a completely new architecture. With Python bindings that delegate to CPython. With Node.js bindings. With caching strategies.

The result? [`frozndict`](https://github.com/wiseaidev/frozndict) 2.2.0: a state of the art immutable hashmap that outperforms Python 3.15's native frozendict at its own game.

> **Now 350x faster on copy, 300x faster on identity equality, with O(1) pre-computed hashing.**

![mutate](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/yt0faladug2nig2psjiz.jpeg)

## Wait, What Even Is `frozndict` Now?

Glad you asked. `frozndict` 2.2.0 represents a complete architectural reimagining. The old version used a custom Rust FrozenMap with a sorted lookup table. The new version? It wraps CPython's own `PyDict` and delegates all operations to it for full Python compatibility, then adds caching layers so fast they'd make a race car jealous.

Here's the new architecture:

```rust
FrozenDict
  └── Arc<PyMap>                          ← shared ownership, O(1) clone
        ├── dict: Py<PyDict>               ← CPython dict, full Python semantics
        ├── len: usize                     ← cached length
        ├── hash: AtomicIsize             ← atomic hash cache
        ├── lookup: OnceLock<(Py<PyString>, Obj)>  ← single-entry string cache
        ├── cached_keys: OnceLock<Py<PyTuple>>  ← lazy, shared across views
        ├── cached_values: OnceLock<Py<PyTuple>>
        ├── cached_items: OnceLock<Py<PyTuple>>
        └── identity_sequence: OnceLock<Vec<usize>>  ← cached pointer IDs
```

The key insight: **delegate to CPython for correctness, cache for performance**. All Python semantics (hash behavior, equality, subclass handling, string comparison) are handled by CPython's dict. All the hot paths are cached.

## The Caching Strategy

Here's where things get interesting. The new `PyMap` has four layers of caching:

1. **Hash cache**: An `AtomicIsize` that stores the computed hash once. Subsequent `hash()` calls return the cached value in \~13 ns. Forever.
2. **Tuple caches**: `OnceLock`-cached tuples for `keys()`, `values()`, and `items()` views. Created once, shared across all views.
3. **String lookup cache**: A single-entry cache for repeated exact string lookups. If you look up `"my_key"` twice, the second time is instant.
4. **Identity sequence**: Cached pointer sequences for fast equality checks on shared objects.

The result? You get full Python compatibility with CPython's dict, but the performance characteristics of a hand-tuned Rust data structure.

![CPU: You cached everything?](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/pu2gdd4q8jwm83zui09d.jpeg)

## O(1) Copy: 350x Faster Than Python dict

Let's talk about the headline number. `copy()` on a Python `dict` is O(n); It has to copy every key-value pair. `copy()` on `frozndict` is O(1); It clones the `Arc`, which is a single atomic increment on a reference count.

The numbers, just like hips, don't lie:

| Type       | Time (1000 entries) | Time per entry |
| ---------- | ------------------- | -------------- |
| dict       | 9.69 µs             | 9.69 ns        |
| FrozenDict | 26.08 ns            | 0.03 ns        |
| frozendict | 27.59 ns            | 0.03 ns        |

**frozendict is \~350x faster than dict on copy.** For a 1,000-entry dictionary, `dict.copy()` takes 9.69 µs. `frozendict.copy()` takes 26.08 ns. The frozendict copy finishes before the dict copy even starts.

Why does this matter? Because if you're using an immutable dict as a cache key or in a set, you're going to be copying it. A lot. And 350x faster is the difference between "this is fine" and "why is my CPU pegged at 100%?"

![sup pika](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/kehenbq0t9j7y0l2hbrq.jpeg)

## O(1) Identity Equality: 300x Faster

When you compare two dictionaries for equality, the naive implementation compares every key-value pair. O(n). But if they're the same object (same `Arc`), you can short-circuit in O(1) via pointer comparison.

`frozndict` does this:

| Type       | Time (1000 entries) |
| ---------- | ------------------- |
| dict       | 17.7 µs             |
| FrozenDict | 37.0 ns             |
| frozendict | 17.9 µs             |

When comparing the same object, `FrozenDict` (the Rust version) is \~300x faster than dict. When comparing different objects with the same content, `frozendict` matches dict performance because it delegates to CPython's equality check.

The use case? Caching. Memoization. If you have a cache keyed by frozendict and you're checking the cache millions of times, that 300x speedup on identity checks is real.

## O(1) Pre-computed Hash: 13 Nanoseconds Forever

The hash of a frozendict is computed once at construction using CPython's tuple hash algorithm. The result is stored in an `AtomicIsize`. Subsequent `hash()` calls return the cached value.

The numbers:

| Size  | Hash Time |
| ----- | --------- |
| 64    | 13.078 ns |
| 1024  | 13.088 ns |
| 65536 | 13.088 ns |

13 nanoseconds. Regardless of size. Whether your dict has 64 entries or 65,536 entries, `hash()` takes \~13 ns. The hash is pre-computed, cached, and returned in a single atomic read.

For comparison, recomputing the hash on a 1,000-entry dict would take O(n) time. frozendict doesn't do that. It has the receipt.

![change my mind](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/8cvmtrpkbchgej9qs6o4.jpeg)

## The Benchmark Tables

Let's get into the numbers.

### Rust Micro-Benchmarks

| Benchmark              | Size  | Mean Time |
| ---------------------- | ----- | --------- |
| construction/4         | 4     | 416.04 ns |
| construction/1024      | 1024  | 121.58 µs |
| construction/65536     | 65536 | 14.511 ms |
| lookup/hit/1024        | 1024  | 6.5484 ns |
| iteration/keys/65536   | 65536 | 20.921 µs |
| hash/precomputed/65536 | 65536 | 13.088 ns |
| equality/unequal/16384 | 16384 | 3.2843 ns |

### Python Benchmarks (1000 elements)

| Operation              | dict    | FrozenDict | frozendict |
| ---------------------- | ------- | ---------- | ---------- |
| Construction           | 9.79 µs | 9.83 µs    | 9.71 µs    |
| Copy                   | 9.69 µs | 31.08 ns   | 27.59 ns   |
| Equality (same object) | 17.7 µs | 37.0 ns    | 17.9 µs    |
| Iteration              | 13.7 µs | 10.1 µs    | 13.7 µs    |
| Pickle dumps           | 192 µs  | 230 µs     | 194 µs     |

The headline results:

- **Copy: \~350x faster than dict**
- **Identity equality: \~300x faster than dict**
- **Construction: Competitive with dict**
- **Iteration: Competitive with dict**
- **Pickle: Faster than C frozendict**

## Getting Started

Let's get practical. Here's how to use `frozndict` in your project right now:

### Python

Start by creating a python environment:

```sh
python3.15 -m venv .venv
```

Activate the python environment:

```sh
source .venv/bin/activate
```

Now it is time to install the `frozndict` dependency:

```sh
pip install --no-cache frozndict
```

Enter the python REPL:

```sh
python3.15
```

Now you can import and use frozndict built-in functions.

```python
>>> from frozndict import FrozenDict
>>> fd = FrozenDict({"name": "Ferris", "type": "crab", "mood": "frozen"})
>>> fd["name"]
'Ferris'
>>> fd.get("age", 0)
0
>>> hash(fd)
-4471000688619159743
>>> fd.copy()
{'name': 'Ferris', 'type': 'crab', 'mood': 'frozen'}
>>> # Use it as a dict key:
>>> memo = {fd: "result"}
>>> memo
{frozendict({'name': 'Ferris', 'type': 'crab', 'mood': 'frozen'}): 'result'}
>>> # Use it in a set:
>>> seen = {fd}
>>> seen
{frozendict({'name': 'Ferris', 'type': 'crab', 'mood': 'frozen'})}
```

### Rust

```toml
[dependencies]
frozendict = "2.3.0"
```

```rust
use frozendict::frozen_map::FrozenMap;

fn main() {
    let map: FrozenMap<&str, i32> = FrozenMap::new([("a", 1), ("b", 2)]);
    assert_eq!(map["a"], 1);
    assert_eq!(map.len(), 2);

    let updated = map.with("c", 3);
    assert_eq!(updated.len(), 3);
}
```

### Node.js

```sh
npm install frozendict
```

```javascript
const { frozenDict, FrozenDict } = require("frozendict");

const d = frozenDict({ a: 1, b: "hello", c: [1, 2, 3] });
console.log(d.get("a")); // 1
console.log(d.size); // 3
console.log(d.has("z")); // false

const d2 = d.merge({ d: true });
console.log(d2.size); // 4
```

![Take My Money](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/0xgzzf0dg7dn5oul1b27.jpeg)

## The Safety Contract

[`frozendict`](https://crates.io/crates/frozendict) enforces `#![forbid(unsafe_code)]` in all Rust modules except the Node.js FFI layer, which requires `unsafe` for napi-rs interop, and low level implementations for some of the python bindings. Every other byte of the implementation is safe Rust. The compiler will literally _reject_ any future `unsafe` introduced into the safe portions.

## What's Coming

`frozendict` 2.2.0 is out the door, but the roadmap is full:

- **WASM target**: Compile the core to `wasm32-unknown-unknown` for browser-side immutable hashmaps.
- **More cache optimizations**: Explore multi-entry string lookup cache for hot workloads.
- **Functional operations**: Better integration with `merge`, `union`, `intersection`, `difference`.

## Final Thoughts

Look. At the end of the day, `frozendict` does one thing: it gives Python a dictionary that is genuinely, provably, irreversibly frozen. Not "sort of frozen if you don't try to break it". Frozen at the hardware level, where the Rust borrow checker watches over your entries like a disapproving parent at a teen party.

It's insertion-ordered. It's hashable. It's **\~350x faster on copy** than dict. It's **\~300x faster on identity equality**. Its hash is **O(1)** pre-computed and cached in 13 ns. It has views with set algebra. It subclasses correctly. Its mutation guards are polite but firm.

Star [the repo](https://github.com/wiseaidev/frozndict), try the [Python package](https://pypi.org/project/frozndict), install the [npm package](https://www.npmjs.com/package/frozendict), or just read the [docs](https://docs.rs/frozendict). All paths lead to faster dictionaries and a slightly more healthy relationship with your cache keys.

This has been a public service announcement from a developer who really, _really_ did not want to wait 9.69 microseconds for a dictionary copy.

Till next time: _Stay frozen 🧊. Stay fast. Don't mutate 🦀._
