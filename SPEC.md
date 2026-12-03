# VIBES Language Spec

_Last updated 2026-12-03_

## Overview

VIBES is a programming language that sounds like a group chat and compiles to PHP 8.3. That last part is how it ports Laravel: every VIBES construct maps one-to-one onto a PHP construct, so a ported `Illuminate\Support\Collection` is still `Illuminate\Support\Collection` at runtime.

**Design goals:**

- **Sounds like vibes.** Keywords are things you'd say out loud. `yeet` throws. `serve` returns. `ghosted` is null.
- **Can actually run a framework.** Real numbers, classes, interfaces, traits, closures, generators, references and magic methods. Laravel uses all of them.
- **Port one file at a time.** VIBES and PHP files live side by side in the same Composer package. Half-ported Laravel still boots.
- **Fuzziness is opt-in.** Exact values are called receipts. Fuzzy amounts (`a lot`, `too many`) are a separate type, so they never leak into your SQL by accident.

Files end in `.vibe`. The compiler is `vibec`.

## Values

VIBES has two kinds of quantity: **receipts** (exact numbers, which you need for things like pagination) and **vibes** (fuzzy amounts, which you need for the bit).

| Value | VIBES | Compiles to |
| --- | --- | --- |
| Exact number | `42`, `3.14` (receipts) | `int` / `float` |
| Fuzzy amount | `nothing`, `a bit`, `some`, `a lot`, `too many` | `Vibes\Amount` backed enum |
| True / false | `yeah` / `nah` | `true` / `false` |
| Unsure | `eh` | `Vibes\Eh` sentinel |
| Null | `ghosted` | `null` |
| Text | `"hi {name}"` | `string` (interpolated) |
| List or map | `[1, 2]`, `['a' => 1]` (a pile) | `array` |

**Vibe math.** `a bit + a bit` is `some`. `some + some` is `a lot`. `a lot + anything` is `too many`. Nothing comes back from `too many`.

**Vibe checks** turn receipts into vibes, deterministically:

| Vibe | Receipts it covers |
| --- | --- |
| `nothing` | 0 |
| `a bit` | 1–3 |
| `some` | 4–10 |
| `a lot` | 11–99 |
| `too many` | 100+ |

So `if users.count() is giving a lot { … }` is real, framework-safe code.

**`eh`.** A vibe check returns `eh` when the number sits right on a bucket edge (3, 4, 10, 11, 99, 100). An `if` that gets `eh` throws `ReadTheRoom` unless it has an `or eh` branch.

## Syntax cheat sheet

Every PHP construct Laravel uses has exactly one VIBES spelling. No `$` on variables, and `.` replaces both `->` and `::`.

| PHP | VIBES |
| --- | --- |
| `namespace Illuminate\Support;` | `the scene is Illuminate\Support` |
| `use Foo\Bar;` | `rolling with Foo\Bar` |
| `$x = 1;` (first time) | `honestly x is 1` |
| `$x = 2;` (again) | `x is now 2` |
| `echo $x;` | `say x` |
| `return $x;` | `serve x` |
| `if / elseif / else` | `if … / or if … / or nah` |
| `match ($x) { … }` | `depends on x { … }` |
| `foreach ($items as $k => $v)` | `go thru items as k, v` |
| `while ($cond)` | `keep going while cond` |
| `break` / `continue` | `ok stop` / `skip` |
| `throw new E()` | `yeet summon E()` |
| `try / catch / finally` | `risk it / if it flops (e: E) / no matter what` |
| `new Foo($a)` | `summon Foo(a)` |
| `fn($x) => $x * 2` | `vibe(x) => x * 2` |
| `function ($x) use ($y) { }` | `vibe(x) bringing y { }` |
| `yield $x` | `drip x` |
| `$a ?? $b` | `a or else b` |
| `$a?->b` | `a?.b` |
| `$a instanceof B` | `a is a B` |
| `!$a` | `not a` |
| `$a === $b` | `a is literally b` |
| `$a == $b` | `a is basically b` |
| `Foo::class` | `Foo` (a bare type name is its class string) |
| `function f(array &$a)` | `can f(the actual a: array)` |
| `?string` | `maybe string` |
| `// comment` | `ngl comment` |
| `/** docblock */` | `tea: … :tea` |

One loop is left over from the dumb version: `keep going until bored` runs 3–11 times at random. `vibe lint --serious` bans it in framework code.

## Classes and the OOP stuff

Laravel is mostly classes, so this is where VIBES does the most work. Classes are characters; interfaces are expectations; traits are energy.

| PHP | VIBES |
| --- | --- |
| `class Foo` | `main character Foo` |
| `abstract class Foo` | `lore Foo` |
| `final class Foo` | `main character Foo, and that's final` |
| `interface Foo` | `the expectation Foo` |
| `trait Foo` | `energy Foo` |
| `enum Status: string` | `the options Status: string` |
| `extends Bar` | `is lowkey a Bar` |
| `implements Baz` | `lives up to Baz` |
| `use SomeTrait;` (in a class) | `brings SomeTrait energy` |
| `public` / `protected` / `private` | `out loud` / `lowkey` / `secretly` |
| `static` | `always` |
| `readonly` | `no take-backs` |
| `const FOO = 1;` | `forever FOO = 1` |
| `public function f()` | `out loud can f()` |
| `abstract function f();` | `can f() eventually` |
| `$this` / `self` / `static` / `parent` | `me` / `my type` / `whoever` / `the og` |
| `$obj->$method(...$args)` | `obj.[method](...args)` |

### Magic methods

Facades, Eloquent and macros all run on magic methods, so they all get names.

| PHP | VIBES |
| --- | --- |
| `__construct` | `when summoned` |
| `__get` / `__set` | `when someone asks for(key)` / `when someone sets(key, value)` |
| `__call` | `when someone calls(method, args)` |
| `__callStatic` | `always when someone calls on my type(method, args)` |
| `__toString` | `when spoken` |
| `__invoke` | `when poked` |
| `__isset` / `__unset` | `when someone checks on(key)` / `when someone forgets(key)` |

## Ported Laravel examples

These are adapted from real laravel/framework code (simplified a little). Each compiles back to PHP with the same class and method names, so nothing that calls it can tell.

### `Arr::get` (Illuminate\Support\Arr)

```
the scene is Illuminate\Support

main character Arr {
    out loud always can get(array, key, default = ghosted) {
        if not whoever.accessible(array) {
            serve value(default)
        }

        if key is literally ghosted {
            serve array
        }

        if whoever.exists(array, key) {
            serve array[key]
        }

        if not str_contains(key, '.') {
            serve array[key] or else value(default)
        }

        go thru explode('.', key) as segment {
            if whoever.accessible(array) and whoever.exists(array, segment) {
                array is now array[segment]
            } or nah {
                serve value(default)
            }
        }

        serve array
    }
}
```

### `Collection::map` (Illuminate\Support\Collection)

```
the scene is Illuminate\Support

rolling with ArrayAccess
rolling with Illuminate\Support\Traits\Macroable

main character Collection lives up to ArrayAccess, Enumerable {
    brings Macroable energy

    lowkey has items: array = []

    out loud can map(callback: callable) -> whoever {
        serve summon whoever(Arr.map(me.items, callback))
    }
}
```

### `Facade::__callStatic` (Illuminate\Support\Facades\Facade)

This one method is how `Cache::get()`, `Route::get()` and every other facade works.

```
the scene is Illuminate\Support\Facades

rolling with RuntimeException

lore Facade {
    always when someone calls on my type(method, args) {
        honestly instance is whoever.getFacadeRoot()

        if not instance {
            yeet summon RuntimeException('A facade root has not been set.')
        }

        serve instance.[method](...args)
    }
}
```

### An Eloquent model (app code)

```
the scene is App\Models

rolling with Illuminate\Database\Eloquent\Model

main character User is lowkey a Model {
    lowkey has fillable = ['name', 'email', 'password']
    lowkey has hidden = ['password', 'remember_token']

    out loud can posts() {
        serve me.hasMany(Post)
    }
}
```

### Middleware with a vibe check

```
the scene is App\Http\Middleware

rolling with Closure
rolling with Illuminate\Http\Request

main character ChillOut {
    out loud can handle(request: Request, next: Closure) {
        honestly hits is RateLimiter.attempts(request.ip())

        if hits is giving too many {
            yeet summon TooManyRequestsHttpException()
        } or eh {
            ngl right on the edge, let them through but log it
            Log.warning('ip {request.ip()} is almost too much')
        }

        serve next(request)
    }
}
```

## Toolchain and porting plan

The port is mostly mechanical: since every construct maps one-to-one, a PHP-to-VIBES translator does the bulk and humans just check the vibes.

| Tool | What it does |
| --- | --- |
| `vibec` | Compiles `.vibe` files to PHP 8.3, keeping class names, line numbers (via source maps) and docblocks |
| `vibe port <dir>` | Translates PHP to VIBES, built on nikic/php-parser |
| `vibes/composer-plugin` | Compiles `.vibe` files on `composer install` so mixed PHP/VIBES packages autoload normally |
| `vibe lint --serious` | Bans `keep going until bored` and unhandled `eh` in framework code |
| `vibe test` | Runs Laravel's own PHPUnit suite against the compiled output |

Porting order, smallest dependencies first:

1. **Support** (`Arr`, `Str`, `Collection`). No framework dependencies, and everything else uses it.
2. **Container and Contracts.** Unlocks service providers and facades.
3. **Events, Config, Filesystem, Cache.** Small, self-contained components.
4. **Database and Eloquent.** The biggest and most magic-method-heavy part. Expect most of the bugs here.
5. **HTTP, Routing, Middleware, Foundation.** The app boots fully in VIBES.
6. **Done** when Laravel's full test suite passes against the compiled output with zero PHP source files left in `src/`.

Open question: Laravel's own docblocks feed static analysis (PHPStan, Larastan). `tea: :tea` blocks need to compile back to identical `/** */` docblocks, or those tools lose their types.

## Porting status

All 1,678 PHP files in `laravel/framework` under `src/Illuminate` now have a `.vibe` file, at the same path under `src/` in the framework repo. Blade templates and `resources/` view stubs are not application code, so they were left out. Nothing has been compiled or run, because there is no compiler.

- Source: `laravel/framework` at commit `1b57d01`, cloned under `reference/` (not committed).
- Converter: `tools/port.php`. It is a token-level draft tool: it does not parse, and it does not check its output. `tools/port-all.php` runs it over the whole tree.
- 1,676 files are converter output exactly as it came out. `Support/helpers.vibe` was written by hand for `retry`, which used `goto`. `Database/Schema/BlueprintState.vibe` came from the converter with the nested-`break` check relaxed, and was read by hand.
- Review so far is by reading samples: `Support/Arr.vibe`, `Support/Str.vibe` (`slug`, `snake`, `trim`), `Collections/Traits/EnumeratesValues.vibe` (`operatorForWhere`), and `Database/Schema/BlueprintState.vibe` (`update`). The rest of the tree has not been read.
- The Done test, Laravel's own suite passing against the output, cannot run without a compiler. Until one exists, this is a port of source text, not of behaviour.

## Grammar additions

The cheat sheet does not cover these PHP constructs. Each form below is what `tools/port.php` writes, so the converter and this spec use the same words. These are conventions, not a checked grammar.

| PHP | VIBES |
| --- | --- |
| `switch (x) { case A: ... break; default: ... }` | `depends on x loosely { A => { ... } else => { ... } }` |
| `match (x) { A, B => v, default => w }` | `depends on x { A, B => v` then `else => w`, one arm per line, strict `===` |
| `do { ... } while ($c);` | `at least once { ... } keep going while c` |
| `for ($i = 0; $i < $n; $i++) { ... }` | `loop (honestly i is 0; i < n; i is now i + 1) { ... }` |
| `static $cache = [];` (inside a function) | `remember cache = []` (without a value: `remember cache`) |
| `unset($a[$k], $b);` | `forget a[k], b` |
| `$a ?? $b` / `$a ??= $b` | `a or else b` / `a is now a or else b` |
| `$a . $b` / `$a .= $b` | `a stuck to b` / `a is now a stuck to b` |
| `$a !== $b` / `$a != $b` | `a is not literally b` / `a is not basically b` |
| `$a instanceof B` / `!$a` | `a is a B` / `not a` |
| `$a ? $b : $c` and `$a ?: $c` | unchanged |
| first `$a = 1` in a function / later `$a = 1` | `honestly a is 1` / `a is now 1` |
| `$a[] = $x` | `a[] is now x` |
| assignment inside an expression, `if ($x = f())` | `(x is now f())`, with the lvalue chain kept whole |
| `$i++` inside an expression | `i++` (kept as PHP spells it) |
| `function f(array &$a)` | `can f(the actual a: array)` |
| `$a = &$b;` | `honestly a is the actual b` |
| `use ($x, &$y)` | `bringing x, the actual y` |
| `foreach ($a as &$v)` | `go thru a as the actual v` |
| `?string $x` | `x: maybe string` |
| constructor promotion `protected Foo $x` | `lowkey x: Foo` in the parameter list |
| `$o->$m()` / `$o->{$e}` / `$c::{$m}()` | `o.[m]()` / `o.{e}` / `c.{m}()` |
| `new class (A) extends B implements I { ... }` | `summon class(a) is lowkey a B lives up to I { ... }` |
| `use A, B { m as n; A::m insteadof B; }` in a class | `brings A, B energy { m as n; A.m insteadof B }` |
| `#[Attr(1)]` | `ngl #[Attr(1)]` (a comment line; no compile meaning) |
| heredoc `<<<EOT` with `$x` | `"...{x}..."`; nowdoc `<<<'EOT'` becomes a single-quoted string |
| `yield $x` / `throw` as an expression | `drip x` / `yeet ...` |
| `catch (E $e) { }` / `catch (E) { }` | `if it flops (e: E) { }` / `if it flops (E) { }` |
| `else if` | `or if` |
| `interface I extends A, B` | `the expectation I lives up to A, B` |
| `enum E: string implements I { case X = 'x'; }` | `the options E: string lives up to I` with `option X = 'x'` inside |
| `const X = 1;` (class) | `out loud forever X = 1` |
| `abstract function f(): T;` | `can f() -> T eventually` |
| `final` method | suffix `, and that's final` |
| top-level `function f()` | `can f()` |
| `declare(strict_types=1);` | `ngl declare(strict_types = 1)` |

Rules that go with the table:

- `depends on x` (match) compares strictly, as PHP's `match` does. `depends on x loosely` (switch) compares with `==`, as PHP's `switch` does.
- A switch arm must end in `serve`, `yeet` or `skip`, or in a trailing `break`, which is dropped. Fallthrough is rejected. A `break` directly in an arm is rejected too, because it would end an outer loop; a `break` inside a loop inside an arm is fine.
- Statements end at the newline. There are no semicolons.
- Every public member is written `out loud`. Hand-written code may leave it out, as the Facade example does.
- Magic methods keep the phrase form from the cheat sheet and take no `can`.

## Open questions for the spec

1. Precedence of the word operators: `stuck to`, `not`, `is a`, `is now`, `or else`, `is literally`, `is basically`. Proposal: each keeps the precedence of the PHP operator it stands for. Nothing in this spec says so yet.
2. `goto` has no form. The only use in the tree was `retry` in `Support/helpers.vibe`, which is now a `keep going while yeah` loop with `risk it`.
3. Attributes (`#[...]`) are kept as comment lines. Whether they should become real PHP attributes is undecided.
4. The only tool is `tools/port.php`. The reverse direction (`vibe port` from a PHP tree) is the same converter; `vibec`, `vibe lint` and `vibe test` are not built.
