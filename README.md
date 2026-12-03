# VIBES

> A programming language that sounds like a group chat and compiles to PHP 8.3.

VIBES is a language where every construct maps one-to-one onto a PHP construct. You write `yeet` instead of `throw`, `serve` instead of `return`, and `ghosted` instead of `null`. The compiler (`vibec`, not built yet) turns it into ordinary PHP, keeping class names, namespaces and docblocks, so the output runs anywhere PHP does.

The point is to port [Laravel](https://github.com/laravel/framework) into VIBES one file at a time. VIBES and PHP files can live side by side in the same Composer package, so a half-ported Laravel still boots. The port itself is in [vibevel](https://github.com/frank-q/vibevel).

This README is a tour. The full language is in **[SPEC.md](SPEC.md)**.

> **Status: draft.** Nothing here has been compiled or run. There is no compiler yet. Examples in this file are written to match the spec and the converted framework source, but they have not been executed.

## Contents

- [A first program](#a-first-program)
- [Language at a glance](#language-at-a-glance)
- [Values: receipts and vibes](#values-receipts-and-vibes)
- [Variables](#variables)
- [Control flow](#control-flow)
- [Functions and closures](#functions-and-closures)
- [Classes, interfaces, traits and enums](#classes-interfaces-traits-and-enums)
- [Magic methods](#magic-methods)
- [Errors](#errors)
- [Strings](#strings)
- [Arrays, null and nullsafe](#arrays-null-and-nullsafe)
- [Namespaces and imports](#namespaces-and-imports)
- [Comments and docblocks](#comments-and-docblocks)
- [Porting from PHP](#porting-from-php)
- [A ported Laravel example](#a-ported-laravel-example)
- [Tooling and status](#tooling-and-status)

## A first program

```
the scene is App\Greetings

rolling with InvalidArgumentException

main character Greeter {
    lowkey has greeting: string = 'hey'

    out loud can greet(name: string) -> string {
        if name is literally ghosted {
            yeet summon InvalidArgumentException('who are we greeting?')
        }

        serve "{me.greeting}, {name}!"
    }

    out loud can greetEveryone(names: array) {
        go thru names as name {
            say me.greet(name)
        }
    }
}

honestly g is summon Greeter()
g.greetEveryone(['Ada', 'Grace'])
```

Read it like this:

- `the scene is App\Greetings` is `namespace App\Greetings;`.
- `rolling with` is `use`.
- `main character Greeter` is `class Greeter`, and `lowkey has greeting` is a protected property.
- `serve` returns, `yeet` throws, `say` echoes.
- `g.greetEveryone(...)` calls a method. `.` replaces both `->` and `::`.
- Strings interpolate with `{ }`, and `{me.greeting}` is `$this->greeting`.

## Language at a glance

| You write | It means | PHP |
| --- | --- | --- |
| `the scene is X` | namespace | `namespace X;` |
| `rolling with X` | import | `use X;` |
| `main character X` | class | `class X` |
| `lore X` | abstract class | `abstract class X` |
| `energy X` | trait | `trait X` |
| `the expectation X` | interface | `interface X` |
| `the options X: string` | backed enum | `enum X: string` |
| `honestly x is 1` | first assignment | `$x = 1;` |
| `x is now 2` | reassignment | `$x = 2;` |
| `serve x` | return | `return $x;` |
| `yeet x` | throw | `throw $x;` |
| `say x` | echo | `echo $x;` |
| `yeah` / `nah` | true / false | `true` / `false` |
| `ghosted` | null | `null` |
| `me` / `whoever` / `my type` / `the og` | `$this` / `static` / `self` / `parent` | |
| `a or else b` | null coalescing | `$a ?? $b` |
| `a stuck to b` | string concatenation | `$a . $b` |
| `a is literally b` | strict equal | `$a === $b` |
| `a is basically b` | loose equal | `$a == $b` |
| `a is a B` | instanceof | `$a instanceof B` |
| `ngl text` | line comment | `// text` |
| `tea: ... :tea` | docblock | `/** ... */` |

## Values: receipts and vibes

VIBES has two kinds of number.

- **Receipts** are exact numbers: `42`, `3.14`. Use them when the number has to be right, such as a page size.
- **Vibes** are fuzzy amounts: `nothing`, `a bit`, `some`, `a lot`, `too many`. Use them when the number is for the bit. They are a separate type, so a vibe can never leak into a SQL query by accident.

```
honestly page is 20                 ngl a receipt, exact
honestly mood is a lot              ngl a vibe
honestly more is mood + some        ngl vibe math: a lot + some is too many
```

Vibe math follows one table: `a bit + a bit` is `some`, `some + some` is `a lot`, and `a lot + anything` is `too many`. Nothing comes back from `too many`.

To turn a receipt into a vibe, use a **vibe check**. The buckets are:

| Vibe | Receipts it covers |
| --- | --- |
| `nothing` | 0 |
| `a bit` | 1–3 |
| `some` | 4–10 |
| `a lot` | 11–99 |
| `too many` | 100+ |

```
if users.count() is giving a lot {
    say 'a healthy crowd'
}
```

A check can land on an edge (3, 4, 10, 11, 99, 100) and return `eh`, which means "not sure". An `if` that receives `eh` throws `ReadTheRoom` unless it has an `or eh` branch:

```
if users.count() is giving a lot {
    say 'a healthy crowd'
} or eh {
    ngl right on the edge, decide for yourself
} or nah {
    say 'quiet in here'
}
```

## Variables

The first time a name is assigned in a function, use `honestly`. Every later assignment uses `is now`.

```
honestly total is 0
go thru items as item {
    total is now total + item.price
}
```

Use `honestly` for a first assignment, not a second one, even inside a branch. The compiler will reject `is now` on a name that was never set. Lists can grow with `[]`:

```
honestly seen is []
seen[] is now 'first'
```

## Control flow

```
if score is literally 100 {
    say 'perfect'
} or if score > 50 {
    say 'fine'
} or nah {
    say 'try again'
}
```

Loops:

```
go thru users as user { say user.name }          ngl foreach
go thru users as id, user { say id }             ngl foreach with keys
keep going while queue.count() > 0 {             ngl while
    ok stop                                      ngl break
}
loop (honestly i is 0; i < 10; i is now i + 1) { ngl C-style for
    skip                                         ngl continue
}
at least once {                                  ngl do-while
    attempts is now attempts + 1
} keep going while attempts < 3
```

Multi-way choice is `depends on`, which is `match` in PHP. It compares strictly, and it's an expression:

```
honestly label is depends on status {
    'draft' => 'not yet'
    'live' => 'out there'
    else => 'who knows'
}
```

Switch statements compile to `depends on x loosely`, because PHP's `switch` compares with `==`:

```
depends on command.name loosely {
    'add' => {
        me.columns[] is now command.column
    }
    'drop', 'remove' => {
        me.columns is now array_values(array_filter(me.columns, vibe(c) => c.name is not literally command.name))
    }
    else => {
        yeet summon InvalidArgumentException('unknown command')
    }
}
```

Each arm ends in `serve`, `yeet` or `skip`, or in a trailing `break`, which is dropped. Fallthrough is not allowed.

## Functions and closures

```
can slug(title: string, separator = '-') -> string {
    honestly out is trim(title)
    out is now preg_replace('![^a-z0-9]+!i', separator, out)
    serve trim(out, separator)
}
```

`can` declares a function. A parameter is `name: type = default`. A nullable type is `maybe`:

```
can find(key: string, fallback: maybe string = ghosted) -> maybe string {
    serve cache[key] or else fallback
}
```

Closures are `vibe(...)`. Arrow functions capture automatically; full closures list what they bring in with `bringing`:

```
honestly double is vibe(x) => x * 2
honestly total is 0
honestly add is vibe(x) bringing total {
    serve total + x
}
```

By-reference parameters are `the actual`:

```
can push(the actual list: array, item) {
    list[] is now item
}
```

## Classes, interfaces, traits and enums

Visibility words: `out loud` (public), `lowkey` (protected), `secretly` (private). `always` marks a static member, `no take-backs` is readonly.

```
the scene is App\Models

rolling with Illuminate\Database\Eloquent\Model

main character Post is lowkey a Model lives up to Publishable, and that's final {
    brings HasSlug energy

    lowkey has fillable = ['title', 'body']
    secretly has cache: array = []
    forever STATUS_LIVE = 'live'

    out loud always can published() -> whoever {
        serve whoever.where('status', me.STATUS_LIVE)
    }

    out loud can author() {
        serve me.belongsTo(User)
    }
}
```

`main character X is lowkey a Y` is `class X extends Y`. `lives up to` is `implements`. `and that's final` is `final`. `lore` is `abstract`.

Interfaces and traits:

```
the expectation Publishable lives up to Renderable, Arrayable {
    out loud can publishedAt() -> maybe DateTime eventually
}

energy HasSlug {
    out loud can slugFor(title) {
        serve Str.slug(title)
    }
}
```

An interface uses `eventually` for methods without a body. A trait's `brings ... energy` pulls it in. Conflict rules go in a block:

```
brings Macroable, Conditionable energy {
    __call as macroCall
    Macroable.__call insteadof Conditionable
}
```

Enums use `the options` and `option`:

```
the options Status: string {
    option Draft = 'draft'
    option Live = 'live'
}
```

Constructor promotion puts the visibility in the parameter list:

```
main character Container {
    when summoned(lowkey config: array, secretly logger = ghosted) {
        ngl the two properties are set for you
    }
}
```

Anonymous classes use `summon class`:

```
honestly handler is summon class(config) is lowkey a BaseHandler {
    out loud can handle(request) {
        serve request
    }
}
```

## Magic methods

The magic methods have names, so you don't write their PHP names by hand.

| Phrase | Magic method |
| --- | --- |
| `when summoned` | `__construct` |
| `when someone asks for(key)` | `__get` |
| `when someone sets(key, value)` | `__set` |
| `when someone checks on(key)` | `__isset` |
| `when someone forgets(key)` | `__unset` |
| `when someone calls(method, args)` | `__call` |
| `always when someone calls on my type(method, args)` | `__callStatic` |
| `when spoken` | `__toString` |
| `when poked` | `__invoke` |

A facade in full:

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

`instance.[method](...args)` is `$instance->$method(...$args)`. Dynamic property access is `obj.{expr}`, and dynamic static calls are `Class.{expr}()`.

## Errors

```
risk it {
    honestly body is fetch(url)
} if it flops (e: HttpException) {
    say 'network said no'
} if it flops (e: Throwable) {
    yeet e
} no matter what {
    cleanup()
}
```

`risk it` is `try`. `if it flops (e: E)` is `catch (E $e)`, and `if it flops (E)` catches without a variable. `no matter what` is `finally`.

## Strings

Double quotes interpolate `{ }`. Anything inside the braces is an expression, so you can call methods in them:

```
say "hello {user.name}, you have {user.posts.count()} posts"
```

Single quotes don't interpolate. Concatenation is `stuck to`:

```
honestly key is 'user.' stuck to user.id
honestly path is "/users/{user.id}"
```

Heredoc works the same way, and nowdoc is a single-quoted string:

```
honestly sql is <<<SQL
    SELECT * FROM users
    WHERE id = {user.id}
SQL
```

## Arrays, null and nullsafe

```
honestly pile is [1, 2, 'k' => ghosted]
honestly name is user?.profile?.name or else 'anonymous'
honestly first is pile[0]
honestly both is pile + ['extra' => yeah]
```

`?.` is nullsafe (`?->` in PHP). `or else` is `??`. An expression for an array key goes in `[ ]`.

## Namespaces and imports

```
the scene is App\Http\Controllers

rolling with Illuminate\Http\Request
rolling with Illuminate\Support\Facades\Log

main character UserController {
    out loud can show(request: Request, id: int) {
        Log.info("showing user {id}")
        serve Models.User.find(id)
    }
}
```

`Log.info` is `Log::info`. VIBES decides between `::` and `->` by whether the name starts with a capital letter: `Log.info` is static, and `user.name` is an instance.

## Comments and docblocks

```
ngl a line comment, same as // in PHP

tea:
 * Find a user by email.
 *
 * @param  string  $email
 * @return User|null
 :tea
out loud can findByEmail(email: string) {
    serve whoever.where('email', email).first()
}
```

Docblocks are kept verbatim, so PHPStan and Larastan still see the `@param` and `@return` tags.

## Porting from PHP

The tool that writes `.vibe` files from PHP is [`tools/port.php`](https://github.com/frank-q/vibevel/blob/main/tools/port.php) in vibevel. It is a token-level draft converter: it does not parse, and its output is not checked by a compiler. Its output for the common forms:

| PHP | VIBES |
| --- | --- |
| `$x = 1;` (first) / `$x = 2;` (again) | `honestly x is 1` / `x is now 2` |
| `$a[] = $x;` | `a[] is now x` |
| `if ($x = f())` | `if (x is now f())` |
| `$this->name = $n;` | `me.name is now n` |
| `static $cache = [];` | `remember cache = []` |
| `unset($a[$k]);` | `forget a[k]` |
| `do { } while ($c);` | `at least once { } keep going while c` |
| `for ($i = 0; $i < $n; $i++) { }` | `loop (honestly i is 0; i < n; i is now i + 1) { }` |
| `$a ?? $b` | `a or else b` |
| `$a ? $b : $c` / `$a ?: $c` | unchanged |
| `function f(array &$a)` | `can f(the actual a: array)` |
| `use ($x, &$y)` | `bringing x, the actual y` |
| `$o->$m()` | `o.[m]()` |
| `#[Attr]` | `ngl #[Attr]` (kept as a comment for now) |

The full table, with the rules behind it, is in [SPEC.md](SPEC.md#grammar-additions).

## A ported Laravel example

This is `Arr::get` from the port, as the converter wrote it. The PHP original is in `laravel/framework`:

```
out loud always can get(array, key, default = ghosted) {
    if not whoever.accessible(array) {
        serve value(default)
    }
    if is_null(key) {
        serve array
    }
    if whoever.exists(array, key) {
        serve array[key]
    }
    if not str_contains(key, '.') {
        serve value(default)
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
```

`whoever` is `static`, so `whoever.accessible(array)` is `static::accessible($array)`. The rest reads as PHP would.

## Tooling and status

| Piece | Status |
| --- | --- |
| The spec ([SPEC.md](SPEC.md)) | Draft |
| `vibec`, the VIBES to PHP compiler | Not built |
| `vibe port` (PHP to VIBES) | Draft converter in [vibevel](https://github.com/frank-q/vibevel/tree/main/tools) |
| `vibe lint`, `vibe test` | Not built |
| Laravel port | 1,678 files converted, none compiled or run |

Open questions, which are the places where the spec still needs a decision, are at the end of [SPEC.md](SPEC.md#open-questions-for-the-spec). The main ones:

- Operator precedence for the word operators (`stuck to`, `not`, `is a`).
- A form for `goto`. None exists.
- Whether attributes (`#[...]`) should become real PHP attributes.

## Contributing

Ideas for the language, reports of spec ambiguities, and corrections to examples are all welcome. Open an issue, or send a pull request against SPEC.md with the change and the reason for it.
