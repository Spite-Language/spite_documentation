# Nullable values and failure

Spite has no exceptions, no error values and no `Result` types. Something that may not be there is a `T?`, and
something that went wrong has exactly three outcomes: a compile error, a `fallback`, or a `crash`.

## Nothing fails silently

**Anything that can go wrong silently is a bug.** Every failure is loud: a compile error, or a crash that names its
cause. It is never a wrong value that looks like a right one, a write that is lost, a
step that is skipped, memory that leaks or a program that hangs. When the compiler can know about a mistake it
refuses the program; when only the run can find it, the run stops and says where. Every rule on this page, and
every open question about the language, is judged against this one.

What that already means in practice:

- A value that may be missing is a `T?`, and nothing reads it until it is [narrowed](#narrowing); a `[]` read
  and `first()` answer a `T?` instead of a made-up element ([below](#reading-with--answers-t)).
- A check that stops proving something (after an assignment, or a call that may change what it read) has to be
  made again ([a call may undo a proof](#a-call-may-undo-a-proof)).
- A `fallback` stops a function and returns what its answer type builds with no arguments: nothing, `null`, an
  empty collection, `0`, `false`, `""` or a fresh object ([below](#a-fallback-returns-what-its-answer-type-builds-with-no-arguments)).
- A developer's mistake halts naming the line: a whole number divided by zero, arithmetic that does not fit,
  signed or unsigned, in every build (a value that may not fit a narrower name is a compile error instead,
  [values_and_types.md](values_and_types.md#a-number-that-may-not-fit-is-narrowed))
  ([values_and_types.md](values_and_types.md#arithmetic-that-does-not-fit-halts)),
  a `crash` that fails, a native fault ([below](#what-a-native-fault-reports)).
- A failed `crash` names what is missing instead of printing a default that reads like a real zero
  ([what a crash reports](#what-a-crash-reports)).
- The library halts only on the program's own mistakes (an index outside a text, a negative count), never on
  what the outside world does: a file that cannot be read whole, a lock or a random source the system refuses, a
  line of input that is not UTF-8, a path the system cannot give, the machine's time zone ICU cannot open, each is
  an answer, a `T?` that is `null` or a `Boolean`, and the program decides what it means with `fallback` (carry on)
  or `crash` (a bug) ([standard_library.md](standard_library.md)).
- Text that is not a number reads as `null`, never as a `0`: `var read: Integer? = text` is an `Integer?`
  ([standard_library.md](standard_library.md#string)), and the literal `"forty two"` there is a compile error.
- An operand that would be cut to fit is a compile error, in arithmetic and in comparisons
  ([values_and_types.md](values_and_types.md#wider-arithmetic-goes-wider-operand-first)).

## `T?`: a value that may be null

`Monster?` is a `Monster` or `null`. It is not a special wrapper: it is the union of `Monster` and `Null`, a class
whose only value is the literal `null`, so everything that works on a union works on it. `null` exists only as the
empty state of a `T?`; every other type has a default value instead (`0`, `""`, `false`, a class's attribute
defaults).

```gdscript
var target: Monster? = null

func find_target(): Monster? {
    return null
}
```

A `T?` must be **narrowed** before a member is read, a function is called on it, it is printed, or it is passed
where a plain value is wanted, a `type` included. There is no
`value == null`: comparing against `null` is an error naming the forms below:

```gdscript title=null_comparison_error/null_comparison_error.spite entry error
var console = Console()

func NullComparisonError() {
    announce(null)
}

func announce(name: String?) {
    if name == null {
        console.print("nobody")
    }
}
```
```diagnostic
'null' is not a value to compare against or pass around: narrow the value instead
```

## Narrowing

Narrowing proves a `T?` holds a value and turns it into a plain `T` in place: the same name, no new variable.
There is one rule, and every form below follows it.

| Written | When it is null |
|---|---|
| `if value { } else { }` | runs the `else`; inside the `{ }`, `value` is a `T` |
| `fallback value` | the function answers "nothing" (below); after it, `value` is a `T` for the rest of the block |
| `if not value { return ... }` | the block runs and leaves; after it, `value` is a `T` for the rest of the block |
| `crash value` | the program halts; after it, `value` is a `T` |
| `while value { }` | the loop ends; inside the body, `value` is a `T` |
| `switch value { Monster: ... Null: ... }` | runs the `Null` case |

**Narrowing tests presence, never the value.** A `0`, a `0.0`, a `false` or a `""` that is there is present:
`crash keys[index]` passes on an element holding `0.0`, and `if count` on an `Integer?` holding `0` runs its
block. A plain `Boolean` condition is the only test of a value, which is why a `Boolean?` cannot be one
([below](#reading-with--answers-t)), with one exception: `fallback flag` and `crash flag` on a `Boolean?` mean the
flag is true, so they pass only when the flag is there and not `false`, exactly as they do on a `Boolean`.

`fallback value and other_condition` narrows too, and `other_condition` already sees the narrowed type. Each side of
an `and` narrows on its own, for `fallback`, `crash` and `if` alike, since each is known true when the whole is:
`crash names[position] and ages[position]` proves both elements, exactly as two `crash` lines would.

```gdscript title=nullable_narrowing/monster.spite
var health: Integer

func Monster(starting_health: Integer) {
    health = starting_health
}
```
```gdscript title=nullable_narrowing/nullable_narrowing.spite entry
var console = Console()

func NullableNarrowing() {
    report_health()
    var name = find_name(false)
    if name {
        console.print("found", name)
    } else {
        console.print("missing")
    }
}

func find_monster(missing: Boolean): Monster? {
    fallback not missing
    return Monster(30)
}

func find_name(missing: Boolean): String? {
    fallback not missing
    return "kal"
}

func report_health() {
    var target = find_monster(false)
    fallback target
    console.print("health", target.health)
    var missing_target = find_monster(true)
    if missing_target {
        console.print("should not print", missing_target.health)
    }
    console.print("done")
}
```
```output
health 30
done
found kal
```

### Narrowing a path

One `fallback` proves a whole chain of nullable links, not only the last one: after `fallback start.next.next`,
both `start.next` and `start.next.next` are plain values for the rest of the block. It narrows the path and its
prefixes and nothing else: a sibling path stays a `T?`. Only a path with no call in it narrows: after
`if thing.pop().held`, `thing.pop().held` below calls `pop` again and is still a `T?`, so hold the answer in a `var`
and narrow that. A path read through a getter (`thing.reading`, which calls `get_reading()`) narrows while the getter
only reads; when it may write something, reading it again after the check is an error that says to hold it in a
`var`. `while current` narrows its body the same way, and is how a linked chain is walked:

```gdscript title=path_narrowing_doc/node.spite
var next: Node? = null
var name: String

func Node(new_name: String) {
    name = new_name
}
```
```gdscript title=path_narrowing_doc/path_narrowing_doc.spite entry
var console = Console()

func PathNarrowingDoc() {
    var first = Node("a")
    var second = Node("b")
    second.next = Node("c")
    first.next = second
    walk(first)
    third_of(first)
}

func walk(start: Node) {
    var current: Node? = start
    while current {
        console.print("visit", current.name)
        current = current.next
    }
}

func third_of(start: Node) {
    fallback start.next.next
    console.print("third", start.next.next.name, "after", start.next.name)
}
```
```output
visit a
visit b
visit c
third c after b
```

Assigning to a narrowed path, or to anything it reads through, undoes the narrowing from that point on:
`current = current.next` above stores a `Node?` into `current`, and the loop's condition proves it again before
the next pass. Inside a `while`, undoing a narrowing that was made *before* the loop and is read inside it is an
error, because the next pass would read it unproven: narrow it inside the loop instead. A body that narrows it
again after what undid it, before reading it, reads it narrowed on every pass, and is accepted.

Narrow the name or the path itself, never a copy of it: the compiler drops a local that only copies a value so it can be narrowed, and
every one of its uses names what it copied. A copy of such a copy goes too, and its uses name the first source:
`var receiver = call.inner` and then `var source = receiver.inner` leave `call.inner` and `call.inner.inner`.

```gdscript title=copy_to_narrow_error/tracker.spite
var drops = 0

func note_a_drop() {
    drops = drops + 1
}
```
```gdscript title=copy_to_narrow_error/copy_to_narrow_error.spite entry
var tracker: Tracker?

func CopyToNarrowError() {
    tracker = Tracker()
    record()
}

func record() {
    var watcher = tracker
    fallback watcher
    watcher.note_a_drop()
}
```

That compiles, with `fixed: 'watcher' only copied 'tracker' so it could be narrowed; narrowed 'tracker' itself and used it directly`. A copy read after a call or a write through another object that may change `tracker` is another thing, since it keeps the value the call may take away: it stays as written. A call handed `tracker`'s holder, anything on the copied path, as an argument or the receiver (`clean(bunda)` or `bunda.clean()` after `var cu = bunda.cu`), counts as one that may change it in every program, whatever this one makes the call reach, so that copy stays too; a call handed only the copy (`clean(cu)`), or only `this` (an own `clean()` after copying an own attribute), is followed as usual. So does a local holding what a call answers, `var held = thing.pop().held`, or what a getter that may write something answers, `var reading = thing.reading`: naming the source again would call again.

A check on something that cannot be null proves nothing: `fallback tracker` written twice, or a `fallback` on a
plain `Tracker`. On a line of its own the compiler removes it and names the check that already proved it ("fixed:
'tracker' was already narrowed by 'fallback tracker' on line 8; removed this check"), whatever the type, text and
numbers included. An `if` on it becomes the code it runs, "fixed: 'number' was already narrowed by 'if number' on line 18; removed
the 'if' and kept the code it runs". In a `while` condition, and on either side of an `and` or `or`, it is an error with the same words, ending in "remove this check".
A `while` condition is tested again after its body, so it is a new proof when the body may change what it tests:
after `fallback root`, `while root and steps < 3 { walk(root) }` is accepted when `walk` may set `root` to `null`,
and narrows `root` in the body again.
A check after a call handed anything on its path (`fallback bunda.cu` again after `clean(bunda)`) is a new proof and stays, in every program.

### A call may undo a proof

A write through another object undoes a proof when it could break it: after `fallback shelf.item`, `alias.item = null` means `shelf.item` must be proven again, since `alias` may be `shelf`. `alias.item = other` leaves it proven, since whichever object it reached, the attribute still holds an item.

A write or a call in a branch that returns does not reach what follows the branch, so it leaves the proof alone there,
a write to the narrowed path itself included, and in a loop no next pass reads it. A branch that may fall through
still undoes the proof. A call in a condition counts too: `if rack.item and clear(rack)` proves nothing about
`rack.item` when `clear` may write it, while `if clear(rack) and rack.item` does. So does a call earlier in the
same statement: `var sum = clear_count(rack) + rack.item.number` reads `rack.item` after the call, and is refused.
A write or a call in a `then` never reaches its `else`, so the `else` keeps what was proven before the `if`.

Proving it again is a check like any other: `fallback`, `crash` or `if` on the same path after that line tests the value at run time and narrows it again. With nothing that undoes the proof between, the same check is a repeat, and the compiler removes it.

A write to an earlier attribute of the path undoes the proof whatever it writes, since it changes which object is read: after `fallback rack.shelf.item`, `alias.shelf = empty` means `rack.shelf.item` must be proven again, and so does a call that may assign `shelf`.

A write to an object made in the same function reaches nothing proven until that object has been handed on: stored, copied, passed, called a function on, or returned. Fill it first, hand it on after. `var fresh = Shelf()`, `fresh.item = first`, `kept = fresh` is free; a later `fresh.item = null` undoes what was proven about `kept.item`. A constructor's write through an attribute only its own default makes (`var workshop = Workshop()`, then `workshop.hero = this`) reaches nothing a caller proved either, since that object did not exist yet, also when a setter does the write.

A call between a proof and a read undoes the proof only when the call may change what the proof depends on. The compiler follows the called function, and everything it calls, to see
which attributes it can assign and which lists it can shrink (`clear`, `remove_at`, `remove_first`,
`remove_last`, `remove_swapping`, `remove_where` and `remove_where_<member>`, `truncate`, `swap`, a dictionary's
`remove_at` and `clear`). If it may change an attribute the proven path reads through (or the
list a proven `[]` reads, or anything its index reads), the proof is gone and the read must be proven again; if
it provably cannot, the proof stands and nothing more is written. There is no `const` to declare: the compiler
reads the code. The call counts however its answer is used: in a `var`, or inside a `fallback`, a `crash`, an `if`, a `while` or a `switch`. What the
list refusal says: `'items[0]' was proven before line 9, where 'trim(...)' may shrink what it reads, so this read may fall outside it: prove 'items[0]' again after that line`.
A call that shrinks through other functions is followed by them: `'item_outer_height(...)', through 'Game.counted' and 'Game.trim', may shrink what it reads`.
A list proof watches everything that may be the same list: a shrink through a local given the list (`var alias = items`,
`alias.clear()`) or through a parameter, a call or a write that may give the attribute another list
(`shelf.renew()` assigning `items`), and a count kept in a `var` before such a call all undo it. A list the function
made itself, or a `copy()`, is its own until it is stored or passed.

```gdscript title=call_undoes_proof_error/monster.spite
var name = "goblin"
```
```gdscript title=call_undoes_proof_error/call_undoes_proof_error.spite entry error
var console = Console()

var target: Monster?

func CallUndoesProofError() {
    target = Monster()
    show()
}

func show() {
    fallback target
    forget()
    console.print(target.name)
}

func forget() {
    target = null
}
```
```diagnostic
this value may be null (it is a CallUndoesProofError.Monster?), so 'name' cannot be read from it yet
```

A call that cannot change the target keeps the proof:

```gdscript title=call_keeps_proof/monster.spite
var name = "goblin"
```
```gdscript title=call_keeps_proof/call_keeps_proof.spite entry
var console = Console()

var shown = 0
var target: Monster?

func CallKeepsProof() {
    target = Monster()
    show()
}

func show() {
    fallback target
    count_shown()
    console.print(target.name, shown)
}

func count_shown() {
    shown = shown + 1
}
```
```output
goblin 1
```

What the compiler follows: calls by name, method calls through the receiver's class, constructors, and what a
class's attribute defaults call. Calling a function value (`change(text)`) reaches only the functions that can flow into what it calls (the local, parameter, attribute, list or generic class it was stored in, followed over the whole program), and every function taken as a value with its signature only where the compiler cannot follow the value (every function value when none is taken with it); a function value handed to a function that only calls it counts as called where it is handed, and one handed to a function that never calls it (the `==` of two function values) counts as nothing there; and a call into C reaches the functions handed to a `ForeignCallback`, never every function value. A list is told apart by the attribute that holds it; a list reached any other way (a parameter, an item of another list) counts against every list of its class. Inside a `while`, a call that undoes a proof made before the loop and
read inside it is an error naming the call, the same as an assignment would be.

### A new name for a new type

A `var` may shadow a name in the same scope, and the new binding may hold a different type. That is how a
narrowed `String?` becomes the `String` it computes, without inventing a second name:

```gdscript title=shadowing_doc/shadowing_doc.spite entry
var console = Console()

func ShadowingDoc() {
    var first_line = read_first_line("  spite\nsecond  ")
    crash first_line
    console.print("[{first_line}]")
}

func read_first_line(text: String?): String? {
    fallback text
    var text = text.trim()
    var lines = text.lines()
    return lines.first()
}
```
```output
[spite]
```

The new value is computed first, then the old one is released, then the name is bound, so `var text =
text.trim()` reads the binding it is about to replace. Shadowing a name that was never read is still the unused
error.

### A value proven present needs no narrowing

A `T?` the compiler proves present while compiling is a `T` already, whatever made it, so it is read with nothing
written: a local every assignment of which cannot be null, an attribute of your class whose default and every
assignment cannot be null, and the answer of your function every `return` of which cannot be null.

```gdscript title=proven_present/monster.spite
var name: String

func Monster(starting_name: String) {
    name = starting_name
}
```
```gdscript title=proven_present/proven_present.spite entry
var console = Console()

var target: Monster? = Monster("ogre")

func ProvenPresent() {
    console.print(target.name)
    var found = strongest()
    console.print(found.name)
}

func strongest(): Monster? {
    return Monster("troll")
}
```
```output
ogre
troll
```

Checking such a name again proves nothing: a `crash found` line above is removed by the compiler, "fixed: 'found'
was already narrowed by the proof that every value it can hold is present; removed this check", and an `if found`
becomes the code it runs the same way. The proof does not reach a `T?` parameter,
an attribute with no default, or what the standard library answers: those are narrowed as usual. What the
library answers is the type its signature gives, the same on every target, so a program that compiles on one
target compiles on all. The same holds for a value that was never a `T?`: `crash` on any local that cannot be null,
a copy of an attribute included, is "this value cannot be null here". A proven `Boolean?` is a condition, and a
proven `Class` or function value is called, with nothing written.

In a `--hot-reload` or `--repl` build only locals are proven, never attributes: a running object may still hold a
null an older version of the program stored there, so `target` above is narrowed as usual in those builds. They are
built for how fast you iterate, not for the last check.

### A condition known while compiling is fixed or refused

An `if` or `while` whose condition the compiler already knows, and a `fallback` that can never hold, are errors:
`if 2 > 1` is "'if 2 > 1' is decided while compiling and is always true here, so it tells a reader nothing: remove
the 'if' and keep the code it runs". In your own files the compiler makes that change itself: an `if` always true
becomes its body, one always false becomes its `else` or goes, a `while` that never runs goes, and each prints a
`fixed:` line. An `if` whose body declares a name the rest of the function also mentions stays the error, since moving it left would change what that name means. Two are kept, since choosing at compile time is their purpose: a condition on
a field of `Build`, which the command line sets ([programs.md](programs.md#compile-time-settings-build)), and a
codegen value in a generic class. `while true` is no exception: a loop states the condition it runs under, so it
loops `while running`, `while not found` or on its real exit test.

### Reading with `[]` answers `T?`

An index or a key may not be there, so `names[index]` and `table["key"]` are `T?` and are narrowed like any other
path. Every `[]` answers this way: a `List`, a `Dictionary`, a `String`, and any
class of your own, since `a[x]` is only a shortcut for the class's `get_at(x)` and every `get_at` answers a `T?`
([functions_and_operators.md](functions_and_operators.md#every-operator-is-a-function)). Writing the call yourself, `names.get_at(0)`, is a
compile error that names the operator ("'get_at' is what '[]' calls: write 'names[0]'"), so the answer is always read
as a path and narrowed like one. The
compiler also understands the usual proofs for the library's collections, so most reads need nothing extra:

- **A proven count proves the indices below it**: after `crash names.count() == 3`, or `>= 3`, or `> 2`,
  `names[0]` to `names[2]` are plain values, and `crash not names.is_empty()` proves `names[0]`. So are
  `sizes[0]` to `sizes[2]` after `var sizes = [3, 5, 8]`: a list literal proves the indices of its items until
  the list or its name changes. A `Dictionary`'s count proves no key, since its keys need not be `0`, `1`, `2`.
- **A bound proves its index**: `while index < names.count()` proves `names[index]` in the loop body, and
  `while index < lines.count() and lines[index] != "end"` needs nothing more.
- **A bound past the index proves the reads below it**: `while at + 2 < spans.count()` proves `spans[at]`,
  `spans[at + 1]` and `spans[at + 2]`, so a loop over records of three reads them with nothing written. The bound
  is the loop's own condition: `while at < spans.count()` proves only `spans[at]`. Mind what the stronger bound
  changes: a last record that is not whole is now skipped without a word, where `crash spans[at + 2]` would have
  halted on it. When the list must hold whole records, say so first: `crash spans.count() % 3 == 0`.
- **Two lists read by one counter**: `while index < names.count() and index < ages.count()` proves both reads, but
  it stops at the shorter list without a word. When the two must be as long as each other, keep the one bound and
  write `crash ages[index]` in the body, which halts on the first missing age instead.
- **A count kept in a name proves too**: after `var count = values.count()`, `while index < count` proves
  `values[index]`, until `values` shrinks or `count` is assigned (a shrink inside the loop is then an error, as
  for any proof the loop reads). A count worked out some other way (`count() / 8`, a width times a height) proves
  nothing.
- **Inside a loop, a read may be proven again**: `crash names[index - 1]` inside a loop is accepted even when a
  line before the loop already proved that read, since the loop changes what the index means from one pass to the
  next.
- **The index may be any expression without a call**: `crash glyphs[code - 32]` proves `glyphs[code - 32]`
  on the next line. An index with a call in it, `glyphs[offset()]`, is not a path: name it first.
- **Changing the list or the index undoes it**: after `index = index + 1` or `names.clear()`, or a call that
  may do either ([above](#a-call-may-undo-a-proof)), the read must be proven again.
- **Checking a proven read again is removed**: the compiler deletes the check, and its `fixed:` line names what
  already proved it (`'names[1]' was already proven by 'names.count() == 2', so this 'fallback' proved nothing; removed it`).
- A `Boolean?` cannot be a condition: `if flags[index]` would test that the element is there, not that it is true.
  Prove it is there first, or compare it: `flags[index] == true`. Only `fallback flags[index]` and `crash flags[index]`
  take one, and they pass when the element is there and `true`.
- **An unproven read names how to prove it.** `names[0].upper_case()` with nothing proving `names[0]` is
  `'names[0]' may be missing, since every '[ ]' answers a 'T?' (this one is a String?), so 'upper_case' cannot be
  called on it yet: narrow it first with 'crash names[0]', 'fallback names[0]' or 'if names[0] { }', or prove the
  count first, 'crash names.count() > 0'`; a read by a counter names the loop bound instead (`... or read it where a
  bound proves it, inside 'while index < names.count()'`), and a `Dictionary` or a class of your own names the
  three narrowing lines only.
- **A class of your own is proven by what you write.** The compiler knows what `count()` and `get_at` mean for the
  library's collections only, so `while index < shelf.count()` proves nothing about `shelf[index]` when `Shelf`
  is yours: narrow the read with `crash`, `fallback` or `if`.

A proven
read still checks its bounds at run time and halts naming the read when its index was outside the list, so a
proof removes a line of source, not a safety check.

```gdscript title=index_reads_doc/index_reads_doc.spite entry
var console = Console()

func IndexReadsDoc() {
    var names = ["ada", "bo", "cy"]
    crash names.count() == 3
    var first = names[0].upper_case()
    console.print(first, names[2])
    var index = 0
    while index < names.count() {
        var name_length = names[index].length()
        console.print(names[index], name_length)
        index = index + 1
    }
    var ages = Dictionary<String, Integer>()
    ages["ada"] = 36
    crash ages["ada"]
    console.print("ada is", ages["ada"])
}
```
```output
ADA cy
ada 3
bo 2
cy 2
ada is 36
```

A read kept in a local is narrowed like any other value, so a `Dictionary` is looked up once: `var age =
ages[name]` reads the key, and `if age` or `fallback age` narrows the local. This is not a copy made only to narrow
it, since the local holds what the read answered, not a second name for the path:

```gdscript title=kept_read/kept_read.spite entry
var console = Console()

func KeptRead() {
    var ages = Dictionary<String, Integer>()
    ages["ada"] = 36
    show_next_year(ages, "ada")
    show_next_year(ages, "bo")
}

func show_next_year(ages: Dictionary<String, Integer>, name: String) {
    var age = ages[name]
    if age {
        console.print(name, "turns", age + 1)
    } else {
        console.print(name, "is not listed")
    }
}
```
```output
ada turns 37
bo is not listed
```

### An index reads nothing

An index is a name, a path, a number or arithmetic on those, never another `[]` read. `draws[run_draws[run]]` is
hard to read, and under the rule above it would need two `crash` lines for one value, so it is an error:
read the inner value into a named `var` first, narrow it, and index with the name.

```gdscript title=read_in_index_error/read_in_index_error.spite entry error
var console = Console()

func ReadInIndexError() {
    var draws = ["sky", "ground"]
    var run_draws = [1, 0]
    console.print(draws[run_draws[0]])
}
```
```diagnostic
is read inside the index of 'draws': compute it first into a named 'var' and pass the name
```

### Comparing needs no narrowing

`==` and `!=` accept a `T?` on either side: `null` is equal only to `null`. So `maybe_name == "ada"` is a
whole test, and is `false` when there is no name, while two values that are both missing are equal
(`texts["a"] == texts["b"]` on an empty dictionary is `true`), so comparing two `T?` values to see whether
something changed never answers "changed" when neither is there.

The same goes for a chain read through a `T?` inside a comparison: `made.kind == "make"` is `false` when there is
no `made`, so you write the comparison you mean and nothing in front of it, in an `if`, a `fallback`, a `crash` or a
`return` alike:

```gdscript
func is_made(made: Operation?): Boolean {
    return made.kind == "make"
}
```

Outside a comparison, reading a member through a `T?` still needs it narrowed, and so does assigning through one.

```gdscript title=nullable_comparison/nullable_comparison.spite entry
var console = Console()

func NullableComparison() {
    var nobody: String? = null
    var someone: String? = "ada"
    var nobody_either: String? = null
    console.print(nobody == "ada", someone == "ada", nobody != "ada", nobody == nobody_either)
}
```
```output
false true true true
```

## Three outcomes, and no others

1. **A compile error**, for anything the compiler can know: a type that does not fit, a member a template
   cannot use, a symbol outside its enum, an unfilled codegen value, a missing foreign symbol.
2. **`fallback`**, when something is absent and the program should keep running: there is nothing more to do
   here, and everything else carries on.
3. **`crash`**, when something is absent and that is a bug: everything stops so the code gets rewritten.

`T?` is the only run-time failure value, and it carries no reason. When a caller must tell cases apart (a
timeout from a refusal), that is data, not an error: return an enum or a union that models exactly those cases,
and handle it like any other value.

Absence is fine: `fallback`. Absence is a bug: `crash`. Absence is a case: `if value { } else { }`.

### Why there are no exceptions

An error that bubbles up tells the code above it a message it has no action to take about. The handler can log it,
wrap it and pass it on, and each layer of that is code written only to be defensive: it does not make the program
more correct, it makes it longer. So Spite does not offer a way to carry a reason upward at all. Either the
compiler can know (a compile error), or something is simply not there and the program carries on (`fallback`), or it
is a bug and the program stops where it happened (`crash`). When the caller really can do something different for
each cause, the cause is a value the function returns, an enum or a union that names exactly those cases, and the
caller handles it like any other value.

## `fallback` is a guard

`fallback condition` is a production feature, not a debug one: when the condition is false, the function stops
there and answers "nothing", and no code after it runs. A failed one is remembered for the crash report
([below](#what-a-crash-reports)). "Nothing" is what the function's answer type builds with no arguments
([below](#a-fallback-returns-what-its-answer-type-builds-with-no-arguments)):

- a function that returns nothing just returns;
- a function returning a `T?` answers `null`;
- a function returning a `List` or a `Dictionary` answers an empty one;
- a number answers `0`, a `Boolean` `false`, a `String` `""`, and a class made with no arguments a fresh object.

```gdscript title=assert_guard/assert_guard.spite entry
var console = Console()

var names = ["ada", "bo"]

func AssertGuard() {
    report(1)
    report(7)
    var short = short_names(3)
    var nothing_short = short_names(0)
    var short_count = short.count()
    var nothing_count = nothing_short.count()
    console.print(short_count, nothing_count)
}

func report(index: Integer) {
    var name = name_at(index)
    fallback name
    console.print(index, name)
}

func name_at(index: Integer): String? {
    fallback index >= 0 and index < names.count()
    return names[index]
}

func short_names(longest: Integer): List<String> {
    fallback longest > 0
    return names.filter(is_short)
}

func is_short(name: String): Boolean {
    return name.length() < 3
}
```
```output
1 bo
1 0
```

### A fallback returns what its answer type builds with no arguments

When its condition fails, a `fallback` returns at once with what the function's answer type builds with no
arguments, so the answer type alone says what comes back:

| Answer type | A `fallback` returns |
|---|---|
| nothing | nothing |
| `T?` | `null` |
| `List`, `Dictionary` | an empty one |
| a number | `0` |
| `Boolean` | `false` |
| `String` | `""` |
| a class with no constructor, or one without parameters | the object its constructor makes |

```gdscript title=fallback_answers/fallback_answers.spite entry
var console = Console()

func FallbackAnswers() {
    var empty = first_name("")
    var found = first_name("Ada Lovelace")
    var counted = word_count("")
    console.print("[{empty}]", found, counted)
}

func first_name(name: String): String {
    fallback not name.is_empty()
    var words = name.split(" ")
    var first = words.first()
    crash first
    return first
}

func word_count(text: String): Integer {
    fallback not text.is_empty()
    var words = text.split(" ")
    return words.count()
}
```
```output
[] Ada 0
```

A caller that must tell "missing" from a real `0` or `""` gets a function answering a `T?`, whose `fallback`
returns `null` and must be narrowed. Where the answer type has nothing to build with no arguments, an enum, a
class whose constructor takes arguments, or a singleton, a `fallback` is a compile error naming the two ways out:

```gdscript title=fallback_enum_error/fallback_enum_error.spite entry error
enum Day {
    'monday'
    'tuesday'
}

var console = Console()

var rows = [10, 20, 30]

func FallbackEnumError() {
    var day = day_of(7)
    console.print(day)
}

func day_of(entity: Integer): Day {
    fallback entity < rows.count()
    return 'tuesday'
}
```
```diagnostic
'fallback' returns what the answer type builds with no arguments, and a Day has none (an enum is never built, so it has no value to fall back to): make the result 'Day?' so the fallback returns null, or write 'crash entity < rows.count()' if this is a developer mistake
```

### An `if` that leaves proves the rest

An `if` with no `else` whose block ends by leaving the function (a `return`, a bare `crash`, or a `switch` whose
every case ends so) proves the opposite of its condition for the rest of the block, the way a `fallback` does. So `if not found { return -1 }`
narrows `found`, `if not left or not right { return -1 }` narrows both, and `if index >= names.count() { return
"none" }` proves `names[index]`:

```gdscript title=leaving_if/leaving_if.spite entry
var console = Console()

var prices = Dictionary<String, Integer>()

func LeavingIf() {
    prices["apple"] = 3
    var apple = price_or_zero("apple")
    var pear = price_or_zero("pear")
    console.print(apple, pear)
}

func price_or_zero(name: String): Integer {
    fallback prices[name]
    return prices[name] * 100
}
```
```output
300 0
```

### Every path ends in a `return`

A function that declares a result answers it on every path. A path that reaches the end of the function without
a `return` is a compile error at the function's last line, naming the path, since the caller would otherwise get
a `0` or a `""` that nobody wrote. A bare `crash` ends a path as a `return` does:

```gdscript title=falling_end_error/falling_end_error.spite entry error
var console = Console()

func FallingEndError() {
    var sign = sign_of(3)
    console.print(sign)
}

func sign_of(value: Integer): String {
    if value > 0 {
        return "positive"
    }
    if value < 0 {
        return "negative"
    }
}
```
```diagnostic
'sign_of' answers a String, but when 'value < 0' is false (line 12, an 'if' with no 'else') it reaches its end without a 'return', so a caller would get a String nobody wrote: end that path with 'return <value>', or with 'crash' if it cannot happen
```

In a generic class, each instance is checked on its own, and the error names the one that falls off: `'name'
answers a String, but in Marker<Label> it reaches its end without a 'return'`, where `Marker<Health>` returns.

A `switch` covers every case, so one whose cases all return needs nothing after it:

```gdscript title=falling_end_fixed/falling_end_fixed.spite entry
enum Light {
    'red'
    'green'
}

var console = Console()

func FallingEndFixed() {
    var sign = sign_of(0)
    var wait = wait_for('green')
    console.print(sign, wait)
}

func sign_of(value: Integer): String {
    if value > 0 {
        return "positive"
    }
    if value < 0 {
        return "negative"
    }
    return "zero"
}

func wait_for(light: Light): Integer {
    switch light {
        'red': return 30
        'green': return 20
    }
}
```
```output
zero 20
```

### An `if` that only returns what a `fallback` returns is a `fallback`

A `fallback` is the only way to write a guard. An `if` with no `else` whose whole body returns what a `fallback`
would (`null` from a function returning a `T?`, an empty collection made on the spot from one returning a
collection, `0`, `false`, `""`, an object made with no arguments, or a bare `return` from one returning nothing) is a
guard spelled the long way, wherever it stands, inside a loop or a nested `if` included. It has exactly one fix,
so the compiler makes it: it writes the `fallback` of the opposite condition in the `if`'s place, says
so, and compiles the fixed file:

```gdscript title=default_guard_error/default_guard_error.spite entry
var console = Console()

var names = List<String>()

func DefaultGuardError() {
    var first = first_name()
    console.print(first == "ada")
}

func first_name(): String? {
    if names.is_empty() {
        return null
    }
    return names.first()
}
```
```output
false
```
```diagnostic
fixed: this 'if' only returned 'null', which is what 'fallback' returns when its condition fails; wrote 'fallback not names.is_empty()' in its place
```

The same rewrite applies when the guard returns an object made with no arguments (`return Mark()`) and when the `if` sits
inside another `if`. An `if` that holds a comment is the one case that stays an error, since the rewrite would lose the
comment: it says "write 'fallback not wanted' and let the rest run unindented", and moving the comment is yours to do.

The file then reads top to bottom:

```gdscript title=default_guard_fixed/default_guard_fixed.spite entry
var console = Console()

var names = List<String>()

func DefaultGuardFixed() {
    var first = first_name()
    console.print(first == "ada")
}

func first_name(): String? {
    fallback not names.is_empty()
    return names.first()
}
```
```output
false
```

The fix turns the condition around for you and never changes what the program does: `if count == 0 or name.is_empty()`
becomes `fallback count != 0 and not name.is_empty()`. An order (`<`, `<=`, `>`, `>=`) is turned around only
where both its sides are whole numbers: `if count < 0 or count > limit` on whole numbers becomes
`fallback count >= 0 and count <= limit`. A decimal's order is not total, since NaN fails every comparison:
`not (scaled > limit)` holds for NaN and `scaled <= limit` does not, so a condition comparing a decimal stays whole
under one `not`, `fallback not (scaled > limit or count < 0)`. The rewrite of the `if` reads the syntax tree, which
has no types, so it first writes the `not` around any order; once building knows the types, a second `fixed:` line
moves the `not` in where every order it turns compares whole numbers (`'not (count < 0 or count > limit)' only
compares whole numbers, which are never NaN, so the 'not' goes in`). A `fallback not (...)` you write yourself is
turned the same way. Three cases stay errors naming that `fallback`, since the fix is not
the compiler's to make: an `if` in a constructor, which takes no `fallback`, an `if` holding a comment, which
the rewrite would lose, and one in a file of the standard library or of a pinned commit, which the compiler never rewrites.

The rule covers every answer type a `fallback` can return, so an `if` that only returns `0`, `false` or `""` is
rewritten the same way into the `fallback` it is:

```gdscript title=default_answer/default_answer.spite entry
var console = Console()

var text = ""

func DefaultAnswer() {
    var bytes = size()
    console.print(bytes)
}

func size(): Integer {
    fallback not text.is_empty()
    return text.length() + 1
}
```
```output
0
```

### The last `if` of a function

A function whose *last* statement is `if value { ... }` with no `else` (wrapping the rest of the function only
to check that something exists) is rewritten with the `fallback` that lets the rest run unindented:

```gdscript title=terminal_if_error/terminal_if_error.spite entry
var console = Console()

func TerminalIfError() {
    announce()
}

func try_get_name(): String? {
    return null
}

func announce() {
    var maybe_name = try_get_name()
    if maybe_name {
        console.print(maybe_name)
    }
}
```

The compiler writes the file as below and says `fixed: ...; wrote 'fallback maybe_name' and moved the code it ran left`:

```gdscript title=terminal_if_fixed/terminal_if_fixed.spite entry
var console = Console()

func TerminalIfFixed() {
    announce()
}

func try_get_name(): String? {
    var names = ["Aria"]
    return names.first()
}

func announce() {
    var name = try_get_name()
    fallback name
    console.print(name)
}
```
```output
Aria
```

A narrowing `if` with an `else`, or one that is not the function's last statement, is ordinary code, and so is the
last `if` of a constructor, which takes no `fallback`: the compiler leaves it as it is.

### `fallback` is not allowed in a constructor

A constructor is setup, not logic. If something can be invalid inside one, logic has been put where only setup
belongs, and the caller would receive an object with every field at its default that it cannot tell from a
properly built one. So `fallback` in a constructor is an error, and so is an `if` that only leaves it; the message
names `crash` for when absence there is a bug:

```gdscript title=constructor_assert_error/constructor_assert_error.spite entry error
var console = Console()

var ready = false

func ConstructorAssertError() {
    fallback ready
    console.print("ready")
}
```
```diagnostic
'fallback' is not allowed in a constructor: a constructor is setup, not logic
```

## `crash`

`crash condition` mirrors `fallback` exactly (same polarity, same narrowing) with the other severity: when the
condition is false, the program halts. The report names the line and shows the values of the condition's
operands and of the other names in scope, so nothing has to be written and nothing can drift out of date. A bare
`crash` marks a branch that cannot happen (`crash false` is formatted to it).

```gdscript title=crash_guard/crash_guard.spite entry
var console = Console()

var names = Dictionary<String, String>()

func CrashGuard() {
    names["ada"] = "Ada Lovelace"
    var name_length = full_name_length("ada")
    console.print(name_length)
    var description = describe(3)
    console.print(description)
}

func full_name_length(key: String): Integer {
    crash names[key]
    return names[key].length()
}

func describe(value: Integer): String {
    crash value > -5
    if value > 0 {
        return "positive"
    }
    if value < 1 {
        return "not positive"
    }
    crash
}
```
```output
12
positive
```

`crash` is allowed in a constructor, which is where a program that cannot start says so.

### `crash` on a `Boolean?` halts on `false` too

`crash flag` on a `Boolean?` goes on only when the flag is there and `true`; it halts on `null` and on `false`. So
`crash flags[index]` on a `List<Boolean?>` halts on an element holding `false`, although the element is there. This
is on purpose:

- A `crash` asks one question, "is this a yes?", and a `Boolean` and a `Boolean?` answer it the same way. A missing
  flag is not a yes, so the program never goes on past a `crash` on a flag nobody set. Turning a `List<Boolean>`
  into a `List<Boolean?>` never quietly changes what its `crash` lines check.
- `if flag` and `while flag` refuse a `Boolean?` because "there" and "true" are two questions. `crash` and
  `fallback` take it by asking the stricter one, so the doubt can only stop the program, never let it go on.

To test that the flag is there and nothing else, compare it with both values: a comparison takes a `Boolean?` as it
is, and a flag is there exactly when it is one of them. Act on each value with `if flag == true` and
`if flag == false`, the rest being `null`. Only the slot of a list is `crash index < flags.count()`.

```gdscript
func is_on(flags: List<Boolean?>, index: Integer): Boolean {
    var flag = flags[index]
    crash flag == true or flag == false
    return flag == true
}
```

**`crash` never takes a message, and neither does `fallback`.** There is no text to write
after the condition: the report points at the line of code and shows the values there, and the reader opens
that line and reads the data, which says more than a sentence about them would and cannot drift from the code. Do
not smuggle text into a condition to have it printed (`crash found or bone_name == ""`): the report shows the
values in scope without it.

A `crash` the compiler can decide is not left for the run: one whose condition asks only what is known while
compiling (a codegen value, `functions["run_each"]`, `is_fixed_size`, ...) and is false, in a function the program reaches,
is a compile error at the `crash`, since the program would halt there every time
([codegen values](metaprogramming.md#generics-and-codegen-values-)). The refusal is narrower than that sentence
sounds: it holds only where the function reaches the `crash` every time it runs. One under an `if`, a `while` or a
`switch` case the compile cannot decide is left to the run, and so is one after a way out under such a branch.

### An answer is used

A function that answers a value says something the caller must hear, so calling it on a line of its own, where
the answer goes nowhere, is a compile error. The library answers what the outside world did (a write that did
not land is `false`, a file that is not there is `null`) and leaves the decision to the program, which uses the
answer: keeps it, passes it, returns it, compares it, or at least writes `fallback` to carry on without it or
`crash` when its absence is a bug. One call may stand alone: `call.call()` of a `Call` known only at run
time, whose answer is `null` for a function that answers nothing
([reflection.md](reflection.md#a-call-built-before-it-runs)).

```gdscript title=dropped_answer_error/dropped_answer_error.spite entry error
var console = Console()

var names = ["Ada", "Grace"]

func DroppedAnswerError() {
    names.contains("Ada")
    console.print(names.count())
}
```
```diagnostic
'names.contains("Ada")' answers a 'Boolean' and drops it: an answer must be used, at least with 'fallback names.contains("Ada")' to carry on without it or 'crash names.contains("Ada")' when that is a bug
```

A write to a file is one line, and the line says what happens when it does not land:

```gdscript
fallback file.write_string(text)     # a lost write ends this function; the program carries on
crash  file.write_string(text)     # a lost write is a bug: halt here, with the report
```

An answer that is not a `Boolean` or a `T?` is kept, passed, returned or compared: `var score_count = scores.count()` is a
name that must then be read. A function that answers nothing is untouched, and a constructor is covered by
its own rule (a made object is kept and used). The rule holds for your functions as much as the library's, and for
a function value you call, and for a foreign function's [declaration](foreign_libraries.md#declaring-a-foreign-function):
a C answer the program never reads is declared as no answer.

A walk drops answers the same way: `speeds.each_described()` runs `described` on every item and keeps nothing, so
when `described` answers a value the line is an error, "'speeds.each_described()' runs 'described', which answers a
'String', and drops each answer: an answer must be used, so keep the answers with a 'map_' over 'described', or walk
a member that answers nothing". Collect the answers with `speeds.map_described()`, or give `each_` a member that
answers nothing.

### What a crash reports

A report is the place of the crash and the memory that matters there: its file and line, and every value the failed
condition read, each tied to the position it was read at. It does not repeat the condition, which is on the line it
names, and it is written for a person and for an AI alike, so it holds whatever is needed to fix the problem without
running the program again.

A crash flushes what the program printed, writes one line to the error stream, then the fallbacks taken that came before
it, then the call chain, and exits with status 1. The first line is
`spite: the program stopped at <path>:<line> in <Class>.<function>, site <id> (name=value, ...)`: the site's id,
which `grep` finds in the `.crashes` map beside the executable, then one field for each value. Each
failed `fallback` that came before is a `spite.fallback` line, because those are usually the trail that explains how the
program got there; each names what its function answered instead (`returned=nothing` for a function that returns
nothing, `null` for a `T?`, `empty` for a list or a dictionary). Last comes the call chain, a
`spite.frame` line for each function of the program on the stack, innermost first, walked the way a
[native fault](#what-a-native-fault-reports) walks its callers:

```
spite: the program stopped at crash_report/crash_report.spite:14 in CrashReport.check, site 8f08ef15 (value=-9, limit=0)
spite.fallback	31e75702	crash_report/crash_report.spite:18	CrashReport	announce	returned=nothing	repeated=2
spite.frame	crash_report/crash_report.spite:14	CrashReport	check
spite.frame	crash_report/crash_report.spite:8	CrashReport	CrashReport
```

The values come in this order. First every part of the condition, left to right and each once, by its text: a bare
name, a path, a `[ ]` read, the answer of a call (and inside a call its receiver and its arguments). Then the function's
parameters and locals in scope, in the order they were declared, then the attributes of the object it runs on, leaving
out a name the condition already mentioned. A report shows at most 12 values unless the condition alone has more.
Whole numbers, decimals, `Boolean`s, enums and text are shown, and an object only when it is a part of the condition,
as its `to_string()` (`settings=saves/settings.txt`). A `T?` that is empty is `name is null`, and text is cut to its
first 80 bytes, back to a whole character, followed by its full length: `...(92 bytes)`. The position says which
expression a value is, so the report never repeats the source text.

A condition of any shape (`or`, `not`, comparisons, arithmetic, calls inside it) reports every part it read. A call in
the condition is never run twice: its answer is kept for the check and for the report. A part that an `and` or an `or`
skipped never ran, so it is left out:

```
spite: the program stopped at crash_compound/crash_compound.spite:21 in CrashCompound.finish, site 8ee741b6 (record is null, cooked.count()=1, never_cooked_id=cake, name=cake)
spite.frame	crash_compound/crash_compound.spite:21	CrashCompound	finish
spite.frame	crash_compound/crash_compound.spite:10	CrashCompound	CrashCompound
```

A crash that narrows a `T?` fails because something is not there, so it never prints a value for it: a default would
read like a real `0`. It reports only the first link of the path that is missing, and for a `[ ]` read what was asked
for: the index and the count of a list, the key of a dictionary. A `[ ]` read that found its place holding null is
`name is null` instead, so the three causes read apart: `flags[5] is missing: index 5, count 2` (past the end),
`flags[1] is null` (there, and null) and `flags[0]=false` (a `Boolean?` there and `false`, since a `crash` on one
needs it there and `true`). A key a dictionary does not hold is `is missing: key "c"`, and one it holds with null is
`is null`.

```
spite: the program stopped at crash_missing_item/crash_missing_item.spite:13 in CrashMissingItem.read, site dee21e94 (clip.keys[start + 1] is missing: index 3, count 2)
spite: the program stopped at crash_missing_key/crash_missing_key.spite:11 in CrashMissingKey.show, site d458f5d0 (scores[player] is missing: key "bea")
spite: the program stopped at crash_missing_link/crash_missing_link.spite:14 in CrashMissingLink.show, site 9c008993 (rig.skeleton is null)
```

The call chain is always written, even when it is one line. Only the functions of the program and of the packages it
loads are listed; a frame inside the standard library is left out, as the fallbacks taken of the library are. Consecutive
equal lines are one line ending in `repeated=<count>`, at most 16 lines are written, and `spite.frame	more` says the stack
goes deeper. An inlined function keeps its own frame. Work the compiler ran apart from its caller
([concurrency.md](concurrency.md)) lists its own frames down to its first function, then one line ending in
`started`, the place the program wrote the call, since nothing in the program says it ran apart:
`spite.frame	game/game.spite:40	Game	update	started`. The caller's further frames are not listed. The chain is walked with the unwind data every executable carries (a
`--hot-reload` build's too, so it lists the same frames; code a reload swapped in is stepped out of through its frame
pointer), as a
[native fault's](#what-a-native-fault-reports) is, and read against a table of the program's calls that sits in the
executable beside its code, so nothing runs for it until a crash. A stop inside or under a resumable function (one that
waits) lists the functions on the stack below it too: after its own frames comes the line whose wait stepped it, as in
`tests/crash_under_a_resumable_function`, where `program.sleep(pause)` on line 15 ran `worker.work()` again once the
loop had let it through:

```
spite: the program stopped at crash_under_a_resumable_function/worker.spite:16 in CrashUnderAResumableFunction.Worker.checked, site 7f9a30ce (seen=0, done=false, count=0, is_let_through=true)
spite.frame	crash_under_a_resumable_function/worker.spite:16	CrashUnderAResumableFunction.Worker	checked
spite.frame	crash_under_a_resumable_function/worker.spite:11	CrashUnderAResumableFunction.Worker	work
spite.frame	crash_under_a_resumable_function/crash_under_a_resumable_function.spite:15	CrashUnderAResumableFunction	CrashUnderAResumableFunction
```

The id of a `spite.fallback` line is derived from the site's content, so it stays the same when unrelated lines move.
Each build also writes a `.crashes` file beside the executable it builds: one line per `crash` site of every function
compiled and per `fallback` site outside the library, sorted by id, with its file, line, column, class, function, kind,
condition and the type of every part of the condition (`value:Integer limit:Integer`), in the order the report shows
them, receivers whose value the report leaves out included. `grep 6d183761 program.crashes` finds a fallback from its
line and the condition it checked.

A `fallback` taken prints nothing when it fails, in every build: it is the program answering "nothing" and
carrying on, and a long run fails thousands of them, which would bury the one line that matters. It is kept for the
report instead. To watch them as they fail, build with `--trace-fallbacks` (a `Build` field, `trace_fallbacks`): each
failed `fallback` of the program then also writes its `spite.fallback` line to the error stream at once, after flushing
what the program printed, and still enters the ring.
The trace keeps only the latest fallbacks taken, in a fixed-size ring, so it never allocates and never grows. A
`fallback` that fails again right after itself adds to its last line instead of taking a new one, which then ends in
`repeated=<count>`: a guard that fails every frame is one line, and the 32 lines are 32 steps of the trail, not one
step 32 times. Both counts, `repeated=` and the `earlier=` count of lines no longer kept, are `Long`s: a long run
taking billions of fallbacks (a compiler pass falls back for most instructions it looks at) reports them past the
`Integer` range instead of halting on the count.

```
spite.fallback	4b7a8666	assert_runs/assert_runs.spite:17	AssertRuns	name_at	returned=null	repeated=1000
spite.fallback	3a356b09	assert_runs/assert_runs.spite:22	AssertRuns	title_of	returned=null
```

A loop the compiler runs as a worklist ([a fixed-point loop revisits only the passes whose inputs changed](https://github.com/Spite-Language/spite_compiler/blob/master/OPTIMIZATIONS.md#a-fixed-point-loop-revisits-only-the-passes-whose-inputs-changed)) skips passes
that would answer as they did before, and with them the fallbacks they would have taken again. After a round that
skipped a pass, it writes one `spite.skipped` line naming the loop, so the trail says passes were left out there
(a build that can be inspected or traces fallbacks runs every pass):

```
spite.skipped	fixpoint_worklists/walked.spite:35	Walked	study
```

A `spite.fallback` line carries no values. The fallback's place, the `.crashes` map and its condition are what it says: a
guard that narrows failed because something was not there, and one that tests a condition names its operands on that
line, while the crash that ends the run prints every value at its own site. A `fallback` of several parts joined by `and`
is a site per part, so its line names the part that failed; the map gives each part's column, and each value a
report names the line and column it was read at.
It holds the fallbacks of the program and of every package it `load`s, never those of the standard library: a
`fallback` in the standard library is how the library answers routine questions (a key that is not there, text that does not
match, a read past the end), and those would push the program's own entries out of the ring. The compiler leaves
the record out of a library `fallback` altogether, so it costs what an `if` costs. A crash inside the library still
reports its own site.
A crash reports the ring as it stood when the crash began. Other threads may still be failing fallbacks while it
prints, such as a game's pool threads running their guards, and those never lengthen the report: it is the crash line,
at most 32 `spite.fallback` lines and the `earlier=` count of the lines before them, then the call chain of the thread that crashed, and then
the program exits. Only the first thread to crash
reports; one that crashes while that report is being written waits for the program to end, so two reports never
interleave.

### A function the compiler writes has a place

A frame through a function the compiler writes names that function, inlined or not, at the declaration it stands
for: an attribute's getter and setter at the attribute's line, a markup setter that runs the pieces reading its
attribute at that attribute's line too, and a live piece (`_live_0`) at the brace or block it runs again. One that
stands for no single declaration, such as `to_debug()`, `to_json()` or `_attribute_defaults`, which gives a class its
defaults, is named by its class's file and line 1, and a call inside it at the line it was written on when there is
one, as a default's:

```
spite: the program stopped at a_crash_through_a_written_constructor_names_its_class/sizer.spite:2 in ACrashThroughAWrittenConstructorNamesItsClass.Sizer.measured, site 69269962 (given=2)
spite.frame	a_crash_through_a_written_constructor_names_its_class/sizer.spite:2	ACrashThroughAWrittenConstructorNamesItsClass.Sizer	measured
spite.frame	a_crash_through_a_written_constructor_names_its_class/box.spite:1	ACrashThroughAWrittenConstructorNamesItsClass.Box	_attribute_defaults
spite.frame	a_crash_through_a_written_constructor_names_its_class/a_crash_through_a_written_constructor_names_its_class.spite:4	ACrashThroughAWrittenConstructorNamesItsClass	ACrashThroughAWrittenConstructorNamesItsClass
```

Markup's own lines are written after the end of the file; a crash, a frame, a `.crashes` entry or a drop place
([compiler.md](compiler.md#read-what-was-not-optimised)) inside them names the line of the file they were written
for, never one past its end. The place is only what a report shows: the compiler optimises such a function as it did
before it had one, so two of them with the same code are still one function, named by the place of the one kept.

### A crash names the same file on every machine

The `<path>` of a crash line, of a `spite.fallback` and `spite.frame` line, of a native fault and of the `.crashes` map
never says where the program sat on the disk when it was built. A file of the program is named from the program's
folder, `crash_report/crash_report.spite`, a file of a package it `load`s from that package's folder,
`json_tools/reader.spite`, and a file of the standard library by its place in the library,
`spite_standard_library://common/spite/list.spite` ([compiler.md](compiler.md#a-library-file-is-named-the-same-on-every-machine)).
So the same source builds to the same executable in any folder, and its reports name the same files on every machine.
Errors while compiling still name the file where it is, so an editor can open it.

### Why a crash carries no message

A crash has no message because a message is prose someone wrote about the problem, and it goes out of date the day the
code changes. What the reader needs is the place and the memory there: the line of code that failed and the values
it was looking at. A person opens the line, and an AI reads the values directly, which is more than any sentence
written beforehand could say. If a warning against a future change is worth giving, write a test or let the
compiler refuse the change: both stop the change, where a message only describes it.

### What a native fault reports

Some failures happen below Spite: a foreign library reads through a null pointer, a recursion runs out of stack, a
driver runs an instruction the processor refuses. The program cannot survive them, but it never ends silently:
every program installs a fault handler before its first line runs, and a fault writes a
`spite.fault` line to the error stream, then the Spite functions on the stack, and ends the program. A native fault
does not list the fallbacks taken before it; only a crash does.

```
spite.fault	stack-overflow	native_fault_stack/native_fault_stack.spite:10	NativeFaultStack	descend	code=0xc00000fd	at=native_fault_stack.exe+0x1029
spite.function	NativeFaultStack.descend
spite.caller	NativeFaultStack.descend	repeated=2931
```

Read it left to right:

- **What happened**: `read-violation`, `write-violation` or `execute-violation`, `stack-overflow`,
  `illegal-instruction`, `integer-division-by-zero`, `heap-corruption` (the C library's heap found its own
  bookkeeping overwritten, usually by a double free or a write past a block; its line carries `status=` where the
  others carry `code=`), or `fault` for any other code the system raises (its `code=` names it).
- **Where**, as `path:line`, class and function: the Spite function the faulting instruction is in, with the line
  that function starts on: a fault has no Spite line of its own. `-	-	-` means it is in no Spite function:
  inside a foreign library or the C library.
- `address=`: the address that could not be read or written. `code=` is the exception code. A Linux build names
  the code its signal stands for, so a report reads the same on both: `SIGSEGV` and `SIGBUS` are `0xc0000005`, or
  `0xc00000fd` (`stack-overflow`) when the address is beside the stack, `SIGFPE` is `0xc0000094` and `SIGILL`
  `0xc000001d`.
- `at=`: the file the faulting instruction is in (the program itself or a foreign library) and its offset from
  the start of that file, which `llvm-objdump -d` or a debugger turns into the instruction.
- `foreign=`: the foreign function the faulting thread is in, the `library=` it is in, and `from=` the line of Spite
  that called it. Each thread keeps its own, so a thread waiting in a foreign call never names its call in another
  thread's report. When the call returns it puts back what the thread held before, so a fault in Spite code outside
  any callback has no `foreign=` and names its Spite place, and after a callback's own foreign call returns, the
  call that called back is named again.
- `spite.function` names the function that faulted, and each `spite.caller` is a function further up the stack,
  innermost first, at most 64 of them; `repeated=` counts the same caller called from itself. A fault outside Spite
  code (in a library the program calls, or in the program's own allocation) has a bare `spite.function`, and its
  first `spite.caller` is the Spite function that called into it. The stack is walked with the unwind data every
  executable carries, so a resumable function (one that waits) and the functions that called it are named like
  any other. These lines come from
  `<program>.functions`, a file every build writes beside the executable. A fault inside a foreign call keeps its
  `foreign=` and `from=` fields and adds no function lines, and without the file only the `spite.fault` line is
  printed. A function a `--hot-reload` build swapped in is named like any other.

What the program printed is flushed after the report, and the program ends with a failure status. A fault at any
point of the exit is reported too: in a `drop()` the last collection at exit runs, after `Console` was destroyed,
the report makes `Console` again to print.

### A fault a foreign library catches itself

Some C libraries fault on purpose and catch it: a graphics driver probes memory inside a `__try`/`__except`, or
registers a handler of its own that fixes the fault and goes on. On Windows such a fault, raised inside a foreign
call and outside the program's own code, goes to the library's handlers first; the program reports it only when
none of them takes it, with the same `spite.fault` line. A fault in the program's own code, a fault on a
thread that is in no foreign call, and a corrupted heap are reported at once, as before, whatever a library has registered.
An exception that would unwind the stack through Spite functions (a C++ `throw` or a `longjmp` crossing a callback)
is reported too, since unwinding would skip what those functions still owe. A
`--hot-reload` build reports every fault at once.

### A C++ exception through a Spite frame

Spite has no exceptions, so an exception a foreign library throws must be caught on the library's side before it
returns. When it is not, and it would unwind through a callback into a C++ `catch` further out, the program
reports the exception that was thrown, not the system's unwinding, and ends:

```
spite.fault	fault	-	-	-	code=0xe06d7363	at=KERNELBASE.dll+0x...	foreign=throw_now	library=fixture.dll	from=program.spite:10
```

`code=0xe06d7363` is the code every C++ `throw` built with Microsoft's runtime raises, `at=` where it was raised,
and `foreign=` the foreign call it came out of. A `longjmp` across a callback reports `code=0x80000026`, the
system's code for it.

## What it costs at run time

- **Narrowing costs nothing.** Every proof (`fallback`, `crash`, `if`, `while`, a proven `[]` read, following a
  call to see what it may change) is worked out while compiling, and nothing of it is emitted. A proven `[]`
  read still checks its bounds, as every `[]` read does.
- **A `T?` of an object is just the pointer**; a `T?` of a number or a `Boolean` is the value with a flag beside
  it, passed by value, never allocated.
- **A passing `fallback` or `crash` is one branch.** A `fallback` taken in the program or a loaded package also
  stores one pointer into the 32-entry ring and counts it; one in the standard library does not.
- **A crash's report is written only when it fires**: each site's place and condition are fixed text in the
  program, and the operand values are turned into text on the way out. A `crash` whose condition has a call inside
  a comparison, an `and` or an `or` keeps that call's answer and a flag in locals as it runs, so the report can name
  the answer without calling again: two stores only the failure branch reads. The `.crashes` map is a file beside the
  executable, which nothing reads at run time. A crash then lets go of the call's answer right after its check.
- The ring and the function that prints it are in every program, since the standard library has
  `crash` sites of its own; they are 32 pointers, a counter and one function. A crash's call chain is walked by
  the fault handler's own walker, which adds one small function and one pointer the handler sets when it is
  installed.
- **The fault handler is in every program and costs nothing until a fault.** It is about 3.7 KB of machine code, and
  a table of every function the program kept (its start address and name, 32 bytes and the name each; 73
  functions, about 4 KB, in `examples/hello`). Installing it is five system calls when the program starts (two of
  them take the thread slots for the foreign-call site), and one more when a thread starts. Each foreign call sets
  its site and library in those slots before it goes in and puts back the ones it found after, eight calls that
  never enter the system (two of them keep the thread's last error)
  ([optimizations.md](optimizations.md#a-fault-report-is-the-only-machinery-in-every-program)).

---

Next: [Functions and operators](functions_and_operators.md), functions, calls, operators and their rules.
