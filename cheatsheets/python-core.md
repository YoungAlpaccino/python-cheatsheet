# Python Core & Idioms Cheatsheet

The language features and idioms that separate "writes Python" from "writes *good* Python."
Skimmable, with the gotchas that bite everyone.

---

## Data structures at a glance

| Type | Mutable | Ordered | Use for |
|---|---|---|---|
| `list` | ✅ | ✅ | ordered, changing sequences |
| `tuple` | ❌ | ✅ | fixed records, dict keys |
| `dict` | ✅ | ✅ (insertion) | key→value lookups |
| `set` | ✅ | ❌ | uniqueness, fast membership |
| `frozenset` | ❌ | ❌ | hashable set (dict keys) |

`x in some_set` is O(1); `x in some_list` is O(n). Use a set for membership tests.

---

## Comprehensions

```python
squares   = [x*x for x in range(10)]
evens     = [x for x in range(10) if x % 2 == 0]
lookup    = {k: v for k, v in pairs}
unique    = {x.lower() for x in words}
gen       = (x*x for x in range(10))      # lazy generator — no list built
matrix    = [[0]*3 for _ in range(3)]     # NOT [[0]*3]*3 (shared rows!)
```

Keep them one level deep. Nested comprehensions hurt readability — use a loop.

---

## Unpacking & the star

```python
a, b, *rest = [1, 2, 3, 4]      # a=1, b=2, rest=[3,4]
first, *_, last = items          # grab ends, ignore middle
merged = {**d1, **d2}            # dict merge (or d1 | d2 in 3.9+)
combined = [*list1, *list2]
def f(*args, **kwargs): ...      # variadic
```

---

## Type hints (use them — tooling pays off)

```python
from typing import Optional
from collections.abc import Iterable

def greet(name: str, times: int = 1) -> str:
    return f"hi {name} " * times

def process(items: list[int]) -> dict[str, int]: ...
def find(x: int) -> Optional[str]: ...        # str | None
def total(nums: Iterable[float]) -> float: ...
```

Run `mypy` or `pyright` to catch bugs before runtime. Modern syntax (3.10+): `int | None`,
`list[int]` — no `typing.List` needed.

---

## Dataclasses (structured data without boilerplate)

```python
from dataclasses import dataclass, field

@dataclass
class Point:
    x: float
    y: float = 0.0
    tags: list[str] = field(default_factory=list)   # NEVER use mutable default directly

p = Point(1, 2)
print(p)              # Point(x=1, y=2, tags=[])  — free __repr__, __eq__, __init__
```

Need validation/serialization? Use **Pydantic** instead. Need immutability? `@dataclass(frozen=True)`.

---

## Context managers (clean resource handling)

```python
with open("f.txt") as f:        # auto-closes even on exception
    data = f.read()

with open("a") as a, open("b") as b:    # multiple at once
    ...

# Custom one:
from contextlib import contextmanager
@contextmanager
def timer():
    import time; t = time.perf_counter()
    yield
    print(f"{time.perf_counter()-t:.3f}s")
```

---

## Enumerate, zip, dict methods

```python
for i, val in enumerate(items, start=1): ...
for name, age in zip(names, ages): ...
for k, v in d.items(): ...
d.get("key", default)            # no KeyError
d.setdefault("key", []).append(x)
from collections import defaultdict, Counter
counts = Counter(words)          # {'a': 3, 'b': 1}
groups = defaultdict(list)
```

---

## The gotchas that bite everyone

```python
# 1. Mutable default arguments — shared across calls!
def bad(items=[]):       # ❌ same list every call
    items.append(1); return items
def good(items=None):    # ✅
    items = items or []; items.append(1); return items

# 2. Late binding in closures / loops
fns = [lambda: i for i in range(3)]      # all return 2!
fns = [lambda i=i: i for i in range(3)]  # ✅ bind now

# 3. Integer/identity surprises
a = [1, 2]; b = a; b.append(3)           # a is now [1,2,3] — same object
import copy; b = copy.deepcopy(a)        # independent copy

# 4. == vs is
if x is None: ...        # ✅ identity check for None
if x == None: ...        # ❌ works but wrong style
```

---

## Errors: ask forgiveness, not permission (EAFP)

```python
try:
    value = d["key"]
except KeyError:
    value = default

# Catch specific exceptions, not bare `except:`
try:
    risky()
except (ValueError, TypeError) as e:
    log(e)
finally:
    cleanup()             # always runs
```

Raise meaningful errors: `raise ValueError("x must be positive")`.

---

## Iterators, generators, itertools

```python
def countdown(n):
    while n > 0:
        yield n          # lazy — produces values on demand
        n -= 1

import itertools as it
it.chain(a, b)           # flatten
it.islice(gen, 10)       # first 10 from an infinite gen
it.groupby(sorted(data, key=k), key=k)
it.product(a, b)         # cartesian
```

Generators are memory-efficient for large/streaming data — they don't build the whole list.

---

## f-strings (formatting)

```python
name, x = "Ada", 3.14159
f"{name}: {x:.2f}"          # 'Ada: 3.14'
f"{x:>10}"                  # right-align, width 10
f"{1000000:,}"              # '1,000,000'
f"{x=}"                     # 'x=3.14159'  — debug shortcut
f"{value:.1%}"              # percentage
```

---

## Modern tooling (2024+ stack)

| Job | Tool |
|---|---|
| Package & env management | **[uv](https://github.com/astral-sh/uv)** (fast) or Poetry |
| Linting + formatting | **[Ruff](https://github.com/astral-sh/ruff)** (replaces flake8/black/isort) |
| Type checking | mypy or pyright |
| Testing | pytest |
| Pre-commit hooks | pre-commit |

```bash
uv add --dev ruff pytest mypy
ruff check . && ruff format .
```
