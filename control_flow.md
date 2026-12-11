# Control flow

```gdscript
if condition { } else if other_condition { } else { }
if nullable_value { } else { }     # nullable_value is its plain type inside the first block
while condition { }
switch enemy {
    Player: enemy.hurt()
    Monster: { enemy.die() }
}
```

That is all of it: `if`, `while` and `switch` (over a union, a `T?`, an enum or a `Boolean`), plus
`fallback` and `crash` ([failure.md](failure.md)). There is no
`for`, no `break` or `continue`, no ternary `? :`, and no `do`. Before reaching for a loop at all, check whether a
[member template](collections.md#member-templates-loops-you-do-not-write) already says it:
`items.filter_in_stock().sum_price()` reads better than the loop it replaces, and compiles to the same loop.

## `if`

Conditions are `Boolean`s, joined with `and`, `or` and `not`, which short-circuit. An `if` on a `T?` narrows it in
place: inside the block it is a plain value, and the `else` runs exactly when it is null
([failure.md](failure.md#narrowing)). `else if` is written on one line, and an `else` holding nothing but an `if` with no `else` of
its own is rewritten into one (`} else { if other { } }` becomes `} else if other { }`). A chain of `else if`s, like a `switch`, can be as
long as the file's statement budget allows ([style.md](style.md#the-file-content-budget)): the compiler takes one link
at a time, so a longer chain does not need more of its stack. It builds a long sum (`a + b + c + ...`) the same way.

```gdscript title=if_chains/if_chains.spite entry
var console = Console()

func IfChains() {
    var grades = [95, 72, 40]
    grades.each(show_grade)
}

func show_grade(grade: Integer) {
    var letter = letter_for(grade)
    console.print(grade, letter)
}

func letter_for(grade: Integer): String {
    if grade >= 90 {
        return "A"
    } else if grade >= 70 {
        return "B"
    }
    return "C"
}
```
```output
95 A
72 B
40 C
```

An `if` that only returns `null` from a function returning a `T?`, or only returns from one returning nothing, is
a `fallback` spelled the long way, and the compiler rewrites it into that `fallback` with a `fixed:` line
([failure.md](failure.md#an-if-that-only-returns-what-a-fallback-returns-is-a-fallback)). In a function returning a number, a
`Boolean`, a text or an object, `if handle == -1 { return false }` is the answer written down, since `fallback` may
not answer a default there. An `if` with no `else` that ends by returning proves the opposite of its condition
for the rest of the block, so `if not found { return -1 }` narrows `found`
([failure.md](failure.md#an-if-that-leaves-proves-the-rest)).

**An `if`/`else` directly inside a branch of another `if`/`else` is an error.**
Two stacked decisions are two things to hold in your head at once, so the inner one gets a name: move it into a
function named for what it decides, or, when both test which member of a union or which value of an enum a value
is, use one `switch`. The body of an `else if` counts as a branch too, so an `if`/`else` inside it is refused the
same way. A flat
`else if` chain is fine, and so is an `if` with no `else` inside a branch, or an `if`/`else` inside a `while` or a
`switch` inside the branch, since the loop or the switch is the unit. Markup is the one exception: an inner
`if`/`else` whose branches place tags is allowed, since there each branch is a piece of the tree as written
([markup.md](markup.md#a-choice-inside-a-choice)); one that only chooses a value is still the error.

```gdscript title=nested_decision_error/nested_decision_error.spite entry error
var console = Console()

func NestedDecisionError() {
    var label = label_for(3, true)
    console.print(label)
}

func label_for(count: Integer, loud: Boolean): String {
    if count == 0 {
        return "none"
    } else {
        var noun = "{count} apples"
        if loud {
            return "{noun}!"
        } else {
            return noun
        }
    }
}
```
```diagnostic
this 'if'/'else' is inside a branch of another 'if'/'else': move it into a function named for what it decides
```

The inner decision is how loudly to say it, so that is the function:

```gdscript title=nested_decision/nested_decision.spite entry
var console = Console()

func NestedDecision() {
    var label = label_for(3, true)
    console.print(label)
}

func label_for(count: Integer, loud: Boolean): String {
    if count == 0 {
        return "none"
    } else {
        var noun = "{count} apples"
        return said(noun, loud)
    }
}

func said(text: String, loud: Boolean): String {
    if loud {
        return "{text}!"
    }
    return text
}
```
```output
3 apples!
```

### An `if` inside an `if` is one `and`

An `if` with nothing in its body but another `if`, and no `else` on either, is one condition said twice, and the
compiler refuses it:

```gdscript
func stamp_of(path: Path): String {
    var file = File(path)
    var modified = file.last_written()
    var size = file.byte_count()
    if modified and size {
        return "{modified}-{size}"
    }
    return "missing"
}
```

Write `if modified and size`, not `if modified { if size { ... } }`. The error reads `this 'if' only contains
another 'if' and neither has an 'else': write one condition, 'if modified and size'`. It is only refused when the outer
`if` holds nothing else and neither `if` has an `else` or an `else if`: an inner `if` beside other statements, or
under an `else`, is fine.

## `while` is the only loop

There is no `for`, so that people favor metaprogramming over hand-written loops. Writing `for` is a
parse error that names the fix instead of silently doing something else:

```gdscript title=for_rejected/for_rejected.spite entry error
var console = Console()

func ForRejected() {
    var numbers = [1, 2, 3]
    for number in numbers {
        console.print(number)
    }
}
```
```diagnostic
Spite has no 'for'
```

A loop over a list of objects that only does what a
[member template](collections.md#member-templates-loops-you-do-not-write) does (calling, collecting, keeping,
counting, adding up or finding a member of each element) becomes that template, with a `fixed:` line
(`this 'while' walked every element of 'items' only to add up 'price'; wrote 'var total = items.sum_price()'`); in a
generic class or a walk, which are never rewritten, it is the error naming the template.
The compiler only recognises the plain shape: `var index = 0` right before the loop, the condition
`index < items.count()`, a last statement `index = index + 1`, and one statement in between that reads
`items[index]` (directly, or through one `var item = items[index]` first). The index may be read nowhere else in the
loop, and not after it. The one statement is a call of a member of the element (`item.restock()`), an `append` of the
element or of a member to a list you declared just before, an `if` on a member or on a function that does the same
with `append`, a count or a `return`, an addition into a total declared as `0`, or a call of a function of the same
class taking the element (`say_hello(item)`, answering a `Boolean` where the loop tests it). The members must be
public; a `T?` answered by the tested function is a presence test, which no template says, so that loop stays.
The one statement is one statement: a loop that first copies a member into a local of its own (`var label =
person.name`, then `labels.append(label)`) has two, so it is left alone even though `people.map_names()` says the
same. The one pair it takes is the plain spelling of appending what a function answers, since a call is never an
argument: `var loud = shout(name)` and then `result.append(loud)` into a list declared empty just before the loop
becomes `var result = names.map(shout)` when `shout` answers the list's own type.
A loop that also hands the function its index, `show(name, index)` (or `var shown = placed(name, index)` appended),
becomes `names.each_with_index(show)` (or `var result = names.map_with_index(placed)`): the compiler takes the most
specific form it can prove the same. A counter that walks numbers rather than a list, from a whole number or a local
to `index < count` or `index <= count` (a local or a whole number) by one, calling a function with the number or
appending what one answers, becomes a [range](collections.md#a-range-of-numbers): `(0..count - 1).each(show)` or
`var squares = (1..count).map(square)`.
Nothing wider is rewritten: no function is made up to hold a loop's body. A loop with another local, several
statements, an early exit or tags, or that passes extra arguments, walks two lists, scans text or stops early any
other way is left alone. The function in such a loop may be one of your class (`say_hello(item)`,
named `names.each(say_hello)`), a function of an attribute or a local (`evaluator.process_line(item)`, named
`lines.each(evaluator.process_line)`), or a local or attribute holding a function value; the loop over a list of
numbers or text is caught the same way. To call one of your own functions with each element, pass it:
`items.each(restock)`
([Passing a function for each element](collections.md#passing-a-function-for-each-element)).

When you do need to walk a list by hand (because the body needs more than one call, you walk two lists, or stop
early), index it. The loop's condition `index < names.count()` proves `names[index]` inside the body, so the read needs no
narrowing:

```gdscript title=while_basics/while_basics.spite entry
var console = Console()

func WhileBasics() {
    var names = ["alpha", "beta", "gamma"]
    var index = 0
    while index < names.count() {
        var name = names[index]
        var number = index + 1
        console.print("{number}. {name}")
        index = index + 1
    }
}
```
```output
1. alpha
2. beta
3. gamma
```

There is no `break` and no `continue`: writing either is an error (`Spite has no 'break': a loop stops in its own
condition`), though both stay usable as names. A word left on the line after a statement is a parse error at that
word (`'console' is left over after the '}' that closes this statement: a statement ends with its line, so remove it,
or put it on a line of its own`). A loop that stops early says so in its own condition, with a flag or with
the bound itself:

```gdscript title=early_exit/early_exit.spite entry
var console = Console()

func EarlyExit() {
    var words = ["alpha", "beta", "stop", "gamma"]
    var index = 0
    while index < words.count() and words[index] != "stop" {
        console.print(words[index])
        index = index + 1
    }
    console.print("stopped at", index)
}
```
```output
alpha
beta
stopped at 2
```

`while value` on a `T?`, or any side of its `and`, narrows the body the way `if value` does, which is how a linked chain is walked
([failure.md](failure.md#narrowing-a-path)).

A loop states the condition it runs under, so `while true` is an error, like any condition the compiler knows
([failure.md](failure.md#a-condition-known-while-compiling-is-fixed-or-refused)): `'while true' is decided while compiling
and is always true here: a loop ends by its condition, so loop 'while' what its leaving paths change, a 'running'
local they set to false or the loop's real exit test`. A loop that waits for a value loops `while not found` and
assigns it; one that runs until something happens loops `while running` and sets `running = false` where it ends.
A loop whose condition reads only locals that nothing inside it changes, with no `return`, `fallback` or `crash` and no
call, could only spin, so it is an error too: `'while running' never ends: nothing inside it changes 'running', and it
calls nothing and has no 'return', 'fallback' or 'crash', so the program would spin here for good: change 'running'
inside the loop, or leave it with a 'return'`.

A condition the compiler knows is fixed in your file instead when one fix exists: an `if` that is always true becomes its
body, one that is always false becomes its `else` or goes, and a `while` that is always false goes
([style.md](style.md)). Only a `while` that is always true, which could never end, stays an error: `while 1 == 1`
is refused just like `while true`.

A condition that reads an attribute, a member or a call is not judged this way: only a condition made of locals and
parameters can be known to spin.

None of this costs anything at run time beyond the branches and loops it compiles to: every rule on this page
is checked while compiling. Only a build with `--repl-port` or `--hot-reload` adds a check point at the end of each
pass of a `while` in your own code, where a waiting REPL line or a reload is answered. Other builds have none.

## `switch` over a union

A `switch` is over a union (or a `T?`, which is the union of a type and `Null`) and must cover every member.
Inside each case the value is narrowed to that member. A switch over a `T?` therefore needs a `Null:` case beside
the class (or every member of the union), so a null cannot be forgotten: leaving it out is `this switch over
'target' has no case for Null`. A switch whose every case leaves the function (a `return` or a `crash` in each)
leaves too, a `T?` switch with its `Null:` first or last included: it may end a function that answers a value, and
`if not found { switch ... }` with every case returning narrows `found` below it. A switch missing a case is refused
for that case, and one with a case that does not leave still reaches the function's end. A member is its whole
class, never its last name: a union holding `First.Item` and `Second.Item` needs a case for each, and a switch naming
only `First.Item` is `this switch over 'Held' has no case for Second.Item`, the member named by as much of its path
as tells it from the others. A member written with its codegen values is its own class too: a union holding
`Bunda<Cu>` and `Bunda<Glow>` has a case for each, named with its values, and leaving one out is `... has no case for
Bunda<Glow>` ([values_and_types.md](values_and_types.md#unions)). A case is one statement:
when a member needs more than that, the case calls a function named for what it does, so a switch reads as a list of what happens to each member.

```gdscript title=switch_cases/cat.spite
func sound(): String {
    return "meow"
}
```
```gdscript title=switch_cases/dog.spite
func sound(): String {
    return "woof"
}

func fetch(): String {
    return "fetches the stick"
}
```
```gdscript title=switch_cases/fish.spite
var fins = 2
```
```gdscript title=switch_cases/switch_cases.spite entry
union Creature {
    Cat
    Dog
    Fish
}

var console = Console()

func SwitchCases() {
    var dog = Dog()
    describe(dog)
    var fish = Fish()
    describe(fish)
    var cat = Cat()
    describe(cat)
}

func describe(creature: Creature) {
    switch creature {
        Dog: show_trick(creature)
        Fish: console.print("a fish with", creature.fins, "fins")
        Cat: show_sound(creature)
    }
}

func show_trick(dog: Dog) {
    var trick = dog.fetch()
    console.print("a dog that", trick)
}

func show_sound(cat: Cat) {
    var sound = cat.sound()
    console.print("something that says", sound)
}
```
```output
a dog that fetches the stick
a fish with 2 fins
something that says meow
```

**A switch names every member, and there is no `_:`.** A member added to the union later is then an error at
every switch until it has a case, so nothing takes a body written before it existed. Two cases may share a one-line
body, `Cat: show_sound(creature)` and `Dog: show_sound(creature)`. When every case but one shares its body, the switch
is an `if` instead: `if creature.class == Fish { swim(creature) } else { walk() }` (the compiler writes it). A `_:`
is an error: `'_:' answers for what the switch does not name, so a value added later slips past it: name every
value with a case of its own`. A `_:` after cases that already name every member answers for nothing, and the
compiler removes it (`fixed: every member of 'Creature' already had a case, so '_:' answered for nothing; removed it`). A case of the switch is one statement (a call, an assignment, a `return` or a `crash`),
alone on its line or alone inside `{ }`; two statements are `this case runs 2 statements: a case is one statement,
so move them into a function named for what they do and call it here`, in every kind of switch. The exception to the
shared body is a body that reads the switched value, which stays a `switch`.

**A case is one line.** It opens no `if`, `while` or `switch` with lines inside: `'dark': if ready {` followed by its
statements is `the 'if' this case opens spans several lines: a case is one line, so move the 'if' into a function named
for what it does and call it here`. A call too long for its line still breaks over several, one argument per line,
indented under its case.

**The subject runs once.** However many cases there are, and whatever it holds: `switch thing.pop().shade` calls `pop`
one time, and so does a subject that ends in an index or reads a getter. A subject holding a call narrows nothing in
its cases, since writing it again calls again, and a getter that may write something is not trusted on a second
read in a case either. To read the narrowed value, hold it in a `var` and switch on the name.

## `switch` over values

A `switch` also takes an enum value or a `Boolean`, and then each case is one value written out: an enum's `'value'`,
`true` or `false`. It covers every value, so a value added to the enum later cannot be forgotten. A number or a text
has more values than any switch could list, so choosing among them is an `if`, and `switch count` on a number is an
error saying so. The subject is evaluated once, and the cases are tried in order. A value named twice, a value that
the enum does not have, a name or a call in place of a value, a class as a case, a value case on a union, and a
value case on a `T?` (narrow it first) are errors too. A `_:` is refused here as well.

```gdscript title=value_switch_doc/value_switch_doc.spite entry
enum Light {
    'red'
    'amber'
    'green'
}

var console = Console()

func ValueSwitchDoc() {
    var wait = seconds_for('amber')
    var next = following('green')
    var word = spoken(2)
    console.print(wait, next, word)
}

func seconds_for(light: Light): Integer {
    switch light {
        'red': return 30
        'amber': return 5
        'green': return 20
    }
}

func following(light: Light): Light {
    switch light {
        'green': return 'amber'
        'amber': return 'red'
        'red': return 'green'
    }
}

func spoken(count: Integer): String {
    if count == 1 {
        return "one"
    }
    if count == 2 {
        return "two"
    }
    return "many"
}
```
```output
5 amber two
```

A missing value is the error that makes this worth having:

```gdscript title=missing_value_error/missing_value_error.spite entry error
enum Light {
    'red'
    'amber'
    'green'
}

var console = Console()

func MissingValueError() {
    var wait = seconds_for('red')
    console.print(wait)
}

func seconds_for(light: Light): Integer {
    switch light {
        'red': return 30
        'green': return 20
    }
}
```
```diagnostic
this switch over 'light' has no case for 'amber'
```

**Three `if`s that only compare one value with its enum values and return are a `switch`.** When they name every
value (a `return` or `crash` after them, which nothing reaches, goes), or when one statement after them, or their
`else`, can be the case of every value they leave out, the compiler writes the `switch` for you (`fixed: these 3
'if's each compared 'light' with one of its enum values and returned; wrote 'switch light' with a case for each
value`). Otherwise it is a compile error that shows the switch to write and names the values left to choose for. A chain over numbers or text stays a chain of `if`s, since no
switch can list every number. Two such `ifs` are left alone; the error starts at three, and an `if`/`else if` chain
of three such links is the same error. The compared thing must be a
name or a member path without a call, and each block exactly one `return`; links may compare several values joined
by `or`.

## `value.class == Class`

A value's class compared with a class asks what class the value is: `creature.class == Fish` is true when
`creature` is a `Fish`. The test is written on the class, `.class`, since a class is compared with a class:
`creature == Fish` is an error naming `creature.class == Fish`. A `T?` that is null is no class, so the test is false. Naming a class that cannot be a member of the
value's union is an error, since the answer could only be `false`. An `if` testing a value whose own type already
answers (a plain `Cat` tested for `Cat` or `Fish`, or a union already narrowed to `Fish` tested again) outside
a generic class becomes the code it runs or goes ([proofs.md](proofs.md#proving-what-is-proven-is-an-error)); anywhere else in a condition that test is an error. `if value.class == Class { }` narrows
the value inside the block, the way a switch case does:

```gdscript title=class_test_doc/cat.spite
func sound(): String {
    return "meow"
}
```
```gdscript title=class_test_doc/fish.spite
var fins = 2
```
```gdscript title=class_test_doc/class_test_doc.spite entry
union Creature {
    Cat
    Fish
}

var console = Console()

func ClassTestDoc() {
    var pet: Creature = Fish()
    var swims = can_swim(pet)
    console.print("swims", swims)
    var fins = fins_of(pet)
    console.print("fins", fins)
    var cat = Cat()
    var cat_fins = fins_of(cat)
    console.print("a cat's fins", cat_fins)
}

func can_swim(creature: Creature): Boolean {
    return creature.class == Fish
}

func fins_of(creature: Creature): Integer {
    if creature.class == Fish {
        return creature.fins
    }
    return 0
}
```
```output
swims true
fins 2
a cat's fins 0
```

An `or` of class tests of one value narrows it to those classes: inside `if creature.class == Cat or
creature.class == Fish { }` the block is compiled once per class, each copy with `creature` narrowed to its class,
the way a function taking a union is copied per argument type. A use is refused only where one of those classes
does not fit it, with the words that class gets alone (`a Fish cannot be used where an Integer is needed: ...`), so
`var shown: String = value` inside `if value.class == String or value.class == Integer` compiles, since both cast to
text. A value held through a `type` narrows the same way. The `else` and anything mixed into the `or` (a test of another value, a
comparison) narrow nothing.

A generic class is named with its codegen values and no parentheses: `found.class == Storage<Health>`, or
`found.class == Storage<$component_type>` inside a generic class. This is how a value read through a `type` is narrowed
back to the generic class it really is. A class that fits the `type` may be tested for before any value of it
has been stored there; one that does not fit is the error that says why.

```gdscript title=generic_class_test_doc/storage.spite
generic $item_type

var items = List<$item_type>()

func held_count(): Integer {
    return items.count()
}
```
```gdscript title=generic_class_test_doc/generic_class_test_doc.spite entry
type Counted {
    held_count: Function<Integer>
}

var console = Console()

func GenericClassTestDoc() {
    var words = Storage<String>()
    words.items.append("hello")
    var counted: Counted = words
    var holds_words = counted.class == Storage<String>
    var holds_numbers = counted.class == Storage<Integer>
    console.print(holds_words, holds_numbers)
    if counted.class == Storage<String> {
        var first = counted.items.first()
        crash first
        console.print(first)
    }
}
```
```output
true false
hello
```

Inside a generic class, a codegen value bound to a class tests for that class: `item.class == $wanted_type`. A value
read through a `type` that accepts anything is narrowed to the bound class, so a function can find the first
value of the class it was made for without a generic function (there are none). A number held as a `type`
keeps its class, so `Find<Integer>` finds it too. Where the value's own type already answers (a `Health` tested
against `$wanted_type` bound to `Health`, or a union that does not hold the bound class) the test is decided
while compiling, and it is never the "never true" error, since another binding may make it true. The same goes
for any class test inside a generic class: one that can never be true for one instantiation (`held.class == Health` in
a `Box<Label>`) folds to `false` and its branch is removed from that copy, while outside a generic it stays the
error. A value's `.class` is always one class, and a union or a `type` is not a class, so comparing the two, written
out or bound to the codegen value, is never a test that is never true: where the question fits (below) it is
rewritten to `item.class.satisfies_type($wanted_type)` with a `fixed:` line, and elsewhere it is the error
(`'$wanted_type' is a type here, bound to 'Pet', a union, not a class, so 'item.class' is never equal to it: test for
one of the classes it holds, or ask whether the class is one of them with 'item.class.satisfies_type($wanted_type)'`). Whether the class fits a
`type` is asked, not compared ([below](#a-value-narrowed-by-a-type-it-may-fit)). The rules for class tests are with
[unions](values_and_types.md#unions).

```gdscript title=codegen_class_test_doc/find.spite
generic $wanted_type

func first(items: List<CodegenClassTestDoc.Shown>): $wanted_type? {
    var index = 0
    var found: $wanted_type? = null
    while index < items.count() {
        var item = items[index]
        if item.class == $wanted_type {
            found = item
        }
        index = index + 1
    }
    return found
}
```
```gdscript title=codegen_class_test_doc/codegen_class_test_doc.spite entry
type Shown {
    to_debug: Function<String>
}

var console = Console()

func CodegenClassTestDoc() {
    var items = List<Shown>()
    items.append("hello")
    items.append(42)
    var find_text = Find<String>()
    var text = find_text.first(items)
    crash text
    var find_number = Find<Integer>()
    var number = find_number.first(items)
    crash number
    console.print(text, number + 1)
}
```
```output
hello 43
```

**So a switch that is one early return is rewritten.** A switch with one class case and `_:`, each a single
`return`, says no more than `if value.class == Class { return ... }` followed by what `_:` returns, and when both
return `Boolean` literals, it is `return value.class == Class`. The compiler writes that form for you, in every file
of the program wherever its folder sits (a program kept inside a folder named `.spite` too, as this page's own
programs are when they run as tests):

```gdscript title=single_case_switch/cat.spite
func sound(): String {
    return "meow"
}
```
```gdscript title=single_case_switch/fish.spite
func sound(): String {
    return "blub"
}
```
```gdscript title=single_case_switch/single_case_switch.spite entry
union Creature {
    Cat
    Fish
}

var console = Console()

func SingleCaseSwitch() {
    var fish = Fish()
    var swims = is_fish(fish)
    console.print(swims)
}

func is_fish(creature: Creature): Boolean {
    switch creature {
        Fish: return true
        _: return false
    }
}
```
```output
true
```
```diagnostic
fixed: this switch only asked what 'creature' is; wrote 'return creature.class == Fish'
```

The compiler prints `fixed: this switch only asked what 'creature' is; wrote 'return creature.class == Fish'`, and
`is_fish` is rewritten as:

```gdscript
func is_fish(creature: Creature): Boolean {
    return creature.class == Fish
}
```

A `_:` is refused anyway (above), but a switch shaped like this one never reaches that error: the fix removes the
`_:` with the switch.

## A value narrowed by a type it may fit

A class is not a type, so a class is never compared with one: whether a value's class can be used where a `type` is
wanted is asked, with `value.class.satisfies_type(Named)` ([reflection.md](reflection.md#whether-a-class-satisfies-a-type)),
by the one rule for [what fits a type](values_and_types.md#what-fits-a-type). It is how a value held as one `type` or
as a union is narrowed to another `type` it may fit: inside `if value.class.satisfies_type(Named) { }` the value reads
as a `Named` (`value.name`), and the `else` narrows nothing. A union none of whose members fits the `type` is refused,
since the answer could only be `false`: `'creature' is a 'Creature', which holds only Cat, Fish, and none of them fits
the type 'Named', so it never fits it: ask for a type one of them fits`. Given a union, it asks whether the class is
one of the union's members (`creature.class.satisfies_type(Furry)`), narrowing nothing.

Nothing is searched while running. A function taking the `type` is copied per argument type, so in each copy the
class is known and the question folds to `true` or `false`, the dead branch removed, as for any class test in a copy;
a generic class's copies (`Custom<Glow>`, `Custom<Shine>`) are classes like any other and each answers for itself. A
value whose class is known only while running (an item of a `List<Component>`) compares its class with the classes
that reach that place and fit, a list the compiler fills while compiling.

```gdscript title=type_test_doc/custom.spite
generic $uniforms_type

var key = "custom"
var uniforms = $uniforms_type()

func render(): TypeTestDoc.Component? {
    return this
}

func strength(): Float {
    return uniforms.strength
}
```
```gdscript title=type_test_doc/glow.spite
var strength = 1.5
```
```gdscript title=type_test_doc/plain.spite
var shown = "plain"

func render(): TypeTestDoc.Component? {
    return null
}
```
```gdscript title=type_test_doc/type_test_doc.spite entry
type Component {
    render: Function<Component?>
}

type AnyCustom {
    key: String
    strength: Function<Float>
}

var console = Console()

func TypeTestDoc() {
    var glow = Custom<Glow>()
    var plain = Plain()
    var components = List<Component>()
    components.append(glow)
    components.append(plain)
    var index = 0
    while index < components.count() {
        var component = components[index]
        var key = key_of(component)
        var shown = shown_of(component)
        console.print(key, shown)
        index = index + 1
    }
    console.print(plain.shown)
}

func key_of(value: Component): String {
    if value.class.satisfies_type(AnyCustom) {
        return value.key
    }
    return "none"
}

func shown_of(value: Component): String {
    if value.class.satisfies_type(AnyCustom) {
        return "strength {value.strength()}"
    }
    return "other"
}
```
```output
custom strength 1.5
none other
plain
```

`value.class == AnyCustom` compares the class with a type, which no class equals. In an `if`, a `while`, a
`fallback`, a `return` or a local's value, the compiler writes the question in its place, with a `fixed:` line
(`'value.class == AnyCustom' compares a class with a type, which no class equals: wrote
'value.class.satisfies_type(AnyCustom)' in its place, which asks whether the class fits it`), and `!=` becomes
`not value.class.satisfies_type(AnyCustom)`. Anywhere else it is the error that names the question: `'AnyCustom' is
a type, not a class, so 'held.class' is never equal to it: ask whether the class fits it with
'held.class.satisfies_type(AnyCustom)'`. The same goes inside a generic class and a walk, and for `item.class ==
$wanted_type` where a copy binds `$wanted_type` to a `type` or a union: the copy that binds it to one writes
`item.class.satisfies_type($wanted_type)` in its place. A copy that binds it to a class answers the question the
same way it answered `==`, so one copy binding a type is enough for the rewrite.

A `switch` case names a class, so a `type` is not a case: in a switch over a union, `Named:` is `'Named' is a type, so
it is not a case: a case names a class, and a class is never a type: ask whether the class fits it with 'if
creature.class.satisfies_type(Named)', which narrows 'creature' to that type inside`. A value held as a `type`, `?`
or not (`Component?` too), has no closed set of classes, so it is not switched on at all; its error names the same
question (`'switch value' chooses among values with no closed set, so no case list is ever whole: switch on an enum's
values or a union's members, or write the choice as 'if' tests, asking 'if value.class.satisfies_type(...)' for a
type it may fit`).

### A comparison no copy builds

What no copy builds (a branch every copy's test rules out, a function nothing calls that takes a `type`, a generic
class nothing makes) is not compiled, but a class compared with a `type` or a union in it is still refused, and
fixed the same way: once every reached function is built, the compiler reads the program's own files it read (a build
does not read a file nothing names, [compiler.md](compiler.md#every-function-is-checked)) for such a comparison, writes the question in its place where it would in built code, with the same `fixed:` line, and
refuses it with the same error anywhere else. A name written there is looked up in the class that holds it;
`item.class == $wanted_type` is rewritten when some copy of the class binds `$wanted_type` to a `type` or a union,
and left alone when none does.

## An assignment works out its value first

An assignment runs its value before it reads anything of its target: the index, the object a member is set on,
and the list or object an index is taken on. A call in the value that moves the index or replaces the object
therefore moves where the value lands:

```gdscript
var position = 0
var items = [0, 0, 0]

func store() {
    items[position] = moved()     # items is [0, 7, 0]: moved() ran before position was read
}

func moved(): Integer {
    position = 1
    return 7
}
```

It holds the same way inside a state machine ([concurrency.md](concurrency.md#what-the-compiler-does-at-a-wait)), where the value
may wait. A target that only reads locals, parameters, `this` or constants, or a value that calls nothing, compiles
as it always did, since nothing the value does can change where it lands.

Since the target is read after the value, a proof of the target is judged there too: in `keeper.target.body = made()`,
a `made()` that may assign `keeper.target` takes back the `crash keeper.target` before it, and the write is refused
like any read past such a call ([proofs.md](proofs.md)). To write the object proven before the call, name it
first: `var target = keeper.target` and then `target.body = made()`. A `[]` read stays a test where it runs, so
`crash boxes[position]` before `boxes[position].amount = moved()` tests the item `moved()` left `position` at.

## Nothing after a `return`

A statement written after a `return` in the same block could never run, so the compiler removes it and says so,
rather than skipping it without a word:

```gdscript title=after_return_error/after_return_error.spite entry
var console = Console()

func AfterReturnError() {
    var doubled = double(4)
    console.print(doubled)
}

func double(value: Integer): Integer {
    return value * 2
    console.print("doubled")
}
```
That compiles, with `fixed: this statement came after a 'return', so it never ran; removed it and whatever followed it`.

## `return` converts to the function's type

`return` already makes its value the function's result type, checking a number that would not fit as any
assignment does. So a local declared only to be returned on the next line says nothing the `return` does not:

```gdscript title=returned_local_error/returned_local_error.spite entry
var console = Console()

func ReturnedLocalError() {
    var total = doubled(21)
    console.print(total)
}

func doubled(amount: Integer): Long {
    var twice: Long = amount * 2
    return twice
}
```
The compiler returns the value itself: `fixed: 'twice' was declared only to be returned on the next line; wrote
'return amount * 2'`, since `return` already makes the value the function's `Long`. A local whose type differs from the function's (a narrower number, or a `T` in a
function that answers `T?`) is a different conversion, and is left alone. So is a local that narrows a decimal
into a whole number or a `Double` into a `Float`: that narrowing is written only on its own line and declared
`T?` ([values_and_types.md](values_and_types.md#a-number-that-may-not-fit-is-narrowed)), so `return` could not
carry it, and a plain `Integer` local there gets that rule's error instead:

```gdscript title=returned_local_narrowing/returned_local_narrowing.spite entry error
var console = Console()

func ReturnedLocalNarrowing() {
    var whole = rounded(2.6)
    console.print(whole)
}

func rounded(scaled: Float): Integer {
    var whole: Integer = scaled.round()
    return whole
}
```
```diagnostic
this value is a Float, which may not fit in an Integer: write 'var converted: Integer? = value' on its own line
```

Write `var whole: Integer? = scaled.round()`, then `crash whole` (or another way to narrow it), then `return whole`.

---

Next: [Style: the compiler is the formatter and the linter](style.md), how the compiler formats and lints code.
