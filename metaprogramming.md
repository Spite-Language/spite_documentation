# Metaprogramming

There are no macros. **Every class is an instance of `Class`**, a folder's class included, and every
function a `FunctionDeclaration`, so "do this for every attribute" is ordinary
code over ordinary objects: `Monster.attributes.each(show)`. The compiler knows those objects while compiling, so
it runs that code there: a walk is unrolled into one call per attribute, each call compiled for its own attribute
and typed by it, and nothing is looked up when the program runs.

Two more tools complete it. A **template** is a function whose name says what it is given, like `show_health(troll)`
or `filter_alive()`: a parameter named by a word of the function's own name, typed `AttributeDeclaration`,
`FunctionDeclaration` or `Argument`, says what the function ranges over, and the compiler writes one copy
for each name a program calls. A **generic** is a class that takes codegen values, `List<Integer>`. All three are
ordinary functions and classes, so what they make is typed, visible in `--final-classes`, and removed when nothing
calls it ([Tree shaking](#tree-shaking)).

```gdscript title=walks_and_templates/monster.spite
var name: String
var health: Integer

func Monster(new_name: String, new_health: Integer) {
    name = new_name
    health = new_health
}

func alive(): Boolean {
    return health > 0
}
```
```gdscript title=walks_and_templates/walks_and_templates.spite entry
var console = Console()

func WalksAndTemplates() {
    Monster.attributes.each(describe)
    var troll = Monster("troll", 10)
    show_health(troll)
    var monsters = List<Monster>()
    monsters.append(troll)
    var ghost = Monster("ghost", 0)
    monsters.append(ghost)
    var living = monsters.filter_alive()
    var total = living.sum_health()
    var living_count = living.count()
    console.print("alive", living_count, "with", total, "health")
}

func describe(attribute: AttributeDeclaration) {
    console.print("Monster has", attribute.name, "of class", attribute.class)
}

func show_attribute(attribute: AttributeDeclaration, monster: Monster) {
    console.print(monster.name, attribute.name, monster.attributes[attribute].value)
}
```
```output
Monster has name of class String
Monster has health of class Integer
troll health 10
alive 1 with 10 health
```

`describe` is compiled twice, once per attribute, and the `each` is two calls to those copies. `show_health` is the
template `show_attribute` written for `health`: `monster.attributes[attribute].value` is the attribute of that name read on the monster
it is given, so the body is what tells the compiler the template ranges over `Monster`. `filter_alive` and `sum_health`
are the standard library's member templates written for `alive` and `health`. The objects and every member they answer
are [reflection.md](reflection.md)'s; this page is what a program builds with them.

## Walking a program's structure

A walk is a call on a list of reflection objects. `.attributes` and `.functions` are dictionaries keyed by name, in
declaration order, and every other list a reflection object has is an ordinary `List`, so a walk is `each`, a selection is a filter or a member template, and a member by name is `[]`, which answers it or
`null`:

| To reach | Write |
|---|---|
| every attribute of a class | `Monster.attributes.each(show)` |
| every class of a folder | `Shop.Tools.nested_classes.each(make)`, with `make(part: Class)` |
| every value of an enum | `Phase.values.each(run)`, with `run(phase: Phase)` |
| one function, if the class has it | `Runner.functions["run_each"]`, a `FunctionDeclaration?` narrowed by `if` or `fallback` |
| the same function bound to an instance | `runner.functions["run_each"]`, a `Function?` |
| a call filled argument by argument | `Call(Runner.functions["run_each"], runner)`, then `call.arguments["name"] = value` (`null` for a nullable parameter) and `call.call()` |
| the functions whose names end in `_each` | `Runner.functions.filter(walks_each)`, or `Runner.functions.filter_name_ends_with("_each")` to count or to ask |
| a function's arguments | `function.arguments.each(describe_taken)` |
| an enum's values, in order | `Phase.values` |
| every folder named `part`, anywhere | `Class.instances.filter(holds_parts)`, then `folder.nested_classes` |
| every class of the program | `Class.instances`, folders' classes included |
| every construction of a class the source writes | `Framework.Psd.call_declarations.each(cook)`, with `cook(call: Spite.CallDeclaration)`: each argument's `.value` as written, unless it `.is_computed` ([reflection.md](reflection.md#the-calls-written-in-the-source)) |

A name is selected, never built from text known only while running: `[]` takes a name written in the code, and anything else is a filter
over the names that exist. Each of these is a constant while compiling, so a walk is unrolled and the function it
calls is compiled once for each element ([reflection.md](reflection.md#known-while-compiling)). A function whose
result is typed by its reflection parameter answers a different class in each copy:

```gdscript title=walked_arguments/runner.spite
var total = 0

func update_each(amount: Integer, label: String) {
    total = total + amount + label.length()
}

func render_each(scale: Float) {
    if scale > 1.0 {
        total = total + 1
    }
}

func reset() {
    total = 0
}
```
```gdscript title=walked_arguments/walked_arguments.spite entry
var console = Console()

func WalkedArguments() {
    var phases = Runner.functions.filter(walks_each)
    phases.each(describe)
    var count = Runner.functions.count_name_starts_with("re")
    console.print(count, "functions start with re")
}

func walks_each(function: FunctionDeclaration): Boolean {
    return function.name.ends_with("_each")
}

func describe(function: FunctionDeclaration) {
    console.print(function.name)
    function.arguments.each(describe_taken)
}

func describe_taken(argument: Argument) {
    var fresh = made(argument)
    console.print(" ", argument.index, argument.name, "starts as '{fresh}'")
}

func made(argument: Argument): argument.class {
    return argument.class()
}
```
```output
update_each
  0 amount starts as '0'
  1 label starts as ''
render_each
  0 scale starts as '0'
2 functions start with re
```

`filter(walks_each)` keeps the functions whose test answers true, and a walk over what it kept is unrolled like a walk over
`Runner.functions` itself: the test still runs when the program does, but the compiler writes one `describe` for each
function the test can keep; a function the test is known to refuse while compiling (`walks_each` folds for each
function, since its name is known) gets none, so `describe` never has to fit its arguments
([reflection.md](reflection.md#known-while-compiling)). `count_name_starts_with("re")` counts `render_each` and `reset`. A walk over nothing walks nothing: a class with no
attributes, or a filter that keeps none, calls the function zero times. The walker could as well be called
`describe_argument`: a parameter named by a word of its function's name makes the function a template
([below](#templates-when-the-name-says-what-it-is-given)), and a template whose only parameter is that one, handed to
`each` over a class's functions or a function's arguments, is that walk's walker all the same, whether the compiler knows
the list or it is only known when the program runs. The list must be the class's own functions: a function of another class put
into a kept list (`walked.append(...)`) is an item the compiler wrote no copy for, and the walk stops the program with
`spite: 'walked.each' holds an item the compiler did not list for it`, naming the line.

### Walking a type's members

A `type` is a value of `Type` ([reflection.md](reflection.md#a-type-is-a-value-of-spitetype)), so its
`.attributes` walks like a class's: one `AttributeDeclaration` per member the type requires, functions and
attributes alike, in the order the type lists them. `Shown.attributes.each(show)` and `$row_type.attributes.each(show)`
with `$row_type` bound to a `type` are unrolled while compiling, one copy of the walker per member, as a walk over a
class is; a `Type` held in a variable walks its `.attributes` when the program runs.

```gdscript title=walk_a_type/walk_a_type.spite entry
type Shown {
    to_debug: Function<String>
    count: Integer
}

var console = Console()

func WalkAType() {
    Shown.attributes.each(show)
    var kind: Type = Shown
    var count = kind.attributes.count()
    console.print(kind.name, count)
}

func show(declared: AttributeDeclaration) {
    console.print(declared.name, declared.class)
}
```
```output
to_debug String
count Integer
Shown 2
```

A member that is a function is described by what it answers (`to_debug` by `String`), as a template over a type's
members sees it.

### A walker of another object

The walker can be another object's function, written `object.function`: `hero.attributes.each(printer.show_text)`
is compiled per attribute exactly like `each(show_text)` in `Printer` itself, and each copy runs on `printer`. So one
helper class can hold a walker every class that needs it calls, instead of a copy of it in each. The object is a
local, a parameter or an attribute, named directly.

```gdscript title=walker_of_another_object/printer.spite
var console = Console()

func show_text(attribute: Attribute<String>) {
    console.print(attribute.name, attribute.value)
}
```
```gdscript title=walker_of_another_object/hero.spite
var name = "ada"
var title = "captain"
var level = 3
```
```gdscript title=walker_of_another_object/walker_of_another_object.spite entry
var printer = Printer()

func WalkerOfAnotherObject() {
    var hero = Hero()
    hero.attributes.each(printer.show_text)
}
```
```output
name ada
title captain
```

### A walk over a union value

A value of a union walks the attributes of the member it holds: `shape.attributes.each(show_number)`, with `shape`
a `Shape` that is a `Circle` or a `Square`, is compiled once per member, each copy over that member's attributes,
and the one for the class the value holds when the program runs is the one that runs. A member none of whose
attributes the walker takes adds nothing.

```gdscript title=walk_over_a_union_value/circle.spite
var radius = 2
```
```gdscript title=walk_over_a_union_value/square.spite
var side = 3
var corners = 4
```
```gdscript title=walk_over_a_union_value/walk_over_a_union_value.spite entry
union Shape {
    Circle
    Square
}

var console = Console()

func WalkOverAUnionValue() {
    var square = Square()
    var shape: Shape = square
    shape.attributes.each(show_number)
}

func show_number(attribute: Attribute<Integer>) {
    console.print(attribute.name, attribute.value)
}
```
```output
side 3
corners 4
```

### A walk over a value held as a type

A value held as a `type` walks the attributes of the class it holds the same way: `value.attributes.each(visit)`,
with `value` typed by a `type`, a parameter or a value narrowed by `value.class.satisfies_type(Styling)`, is
compiled once per class that reaches the type, each copy over that class's attributes, and the copy for the class
the value holds runs. A class that reaches the type later in the program gets its copy too.

```gdscript title=walk_over_a_type_value/button.spite
var name = "button"
var gap = 4
var padding = 2
```
```gdscript title=walk_over_a_type_value/label.spite
var name = "label"
var gap = 7
```
```gdscript title=walk_over_a_type_value/walk_over_a_type_value.spite entry
type Styling {
    gap: Integer
}

var console = Console()

func WalkOverATypeValue() {
    var button = Button()
    show_styled(button)
    var label = Label()
    show_styled(label)
}

func show_styled(value: Styling) {
    value.attributes.each(show_number)
}

func show_number(attribute: Attribute<Integer>) {
    console.print(attribute.name, attribute.value)
}
```
```output
gap 4
padding 2
gap 7
```

### A refused walk

A walk that cannot run is refused with what is wrong with that walk, never with the listing error that suggests the
walk already written. The value walked may be `null` (`value: Styling?`), the walker may take more than one
parameter, take something other than a `Spite.Attribute<...>` (or a `Spite.AttributeDeclaration`), or take one that may
be `null`:

```text
shapes.spite:15: error: 'value.attributes.each(show_number)' walks a 'Shapes.Styling?', which may be null, and a walk needs the value whose attributes it lists: prove it present first, with 'fallback' or an 'if' (in Shapes.show_styled)
shapes.spite:15: error: 'show_number' takes 2 parameters, and 'value.attributes.each(show_number)' calls it with one attribute at a time: take only the 'Spite.Attribute<...>' it reads (in Shapes.show_styled)
shapes.spite:5: error: 'show_number' takes a 'Integer', and 'button.attributes.each(show_number)' hands it each attribute as a 'Spite.Attribute<...>': take the attribute it reads, as 'Spite.Attribute<Integer>' (in Shapes.Shapes)
```

### Asking a question while compiling

Every question a reflection object answers is a get-only attribute, so asking one is reading it, and on a constant
the answer is a `true` or `false` in the generated code. An `if` on it keeps only the branch taken:

```gdscript title=asking_functions/loader.spite
var loaded = List<String>()

func load_each(path: String, into: List<String>) {
    var file_path: Path? = path
    crash file_path
    var file = File(file_path)
    var text = file.read_as_string()
    fallback text
    into.append(path)
    loaded.append(text)
}

func tick_each(amount: Integer) {
    loaded.append("tick {amount}")
}
```
```gdscript title=asking_functions/asking_functions.spite entry
var console = Console()

func AskingFunctions() {
    var loading = Loader.functions["load_each"]
    if loading {
        console.print("load_each can wait:", loading.is_resumable)
        console.print("it changes 'into':", loading.arguments[1].is_mutated)
        console.print("it changes 'path':", loading.arguments[0].is_mutated)
    }
    var ticking = Loader.functions["tick_each"]
    if ticking {
        console.print("tick_each can wait:", ticking.is_resumable)
    }
    console.print("a Loader has state:", Loader.is_stateful)
}
```
```output
load_each can wait: true
it changes 'into': true
it changes 'path': false
tick_each can wait: false
a Loader has state: true
```

`is_resumable` is true when a function can reach a wait (here the file read), so it is also compiled as a state
machine that pauses there; the compiler asks it to start such a call in a frame loop as a state machine of its own,
so the frame goes on while it waits ([concurrency.md](concurrency.md#a-wait-in-a-frame-does-not-hold-the-frame)). `is_mutated` follows every call, however deep:
`into.append(path)` changes the list passed as `into`, and nothing changes `path`.

The attributes a function reads and writes are two lists of declarations, following every call it makes, into its
own class and into others ([reflection.md](reflection.md#what-a-function-reads-and-writes)):

```gdscript
var update = Movement.functions["update_each"]
fallback update
var written = update.writes.map_names()
var read_count = update.reads.count()
```

Who calls whom is two lists of declarations too, direct calls only: `update.calls` the functions its code calls,
`remember.called_by` those whose code calls it ([reflection.md](reflection.md#who-calls-whom)), answered while
compiling and kept in the executable only when read while running.

Whether a class can stand in for a type is a question that takes an argument, the type's name:
`attribute.class.satisfies_type(Number)` in a walk is `true` in the copies for numbers and `false` in the others, so
a walker branches on numbers with no test left at run time. It takes a `type`, a union, a class or
`Number`, the compiler's own type of the operators a number answers, which every number class and a program's own
number class satisfy ([reflection.md](reflection.md#whether-a-class-satisfies-a-type)):

```gdscript
func write_number(attribute: AttributeDeclaration) {
    if attribute.class.satisfies_type(Number) {
        columns.append(attribute.name)
    }
}
```

**A question that means a program is wrong is a `crash`**, and a `crash` whose condition is decided while compiling
and is false is a compile error where the program reaches it every time the function runs. One under a condition only the run decides is
left to the run. A library writes the
rule it keeps, and a class that breaks it fails the build at the line that breaks it, not the run:

```gdscript
func run_between_frames(system: $system_type) {
    var update = $system_type.functions["update_each"]
    crash update
    crash not update.arguments[0].is_mutated
}
```

The two sides of an `and` are checked one at a time, as two `crash` lines would be: in `crash update and ready`,
the `update` side is decided on its own and fails the build when it is false, whatever `ready` holds at run time.

A `fallback` on a condition decided while compiling folds the same way, in every build, `--development`,
`--hot-reload` and the REPL builds included. When it holds, nothing is written for it. When it does not, the
`fallback` answers what the function's answer type builds with no arguments, as any `fallback` does
([failure.md](failure.md#a-fallback-returns-what-its-answer-type-builds-with-no-arguments)), and the statements after
it in that block are not compiled for that class. So `fallback $slot_type == Entity` followed by `return value.id`
works in a function answering `Integer?` or `Integer` alike.

A program checks its own shape the same way: names, classes and counts over known classes fold, so a walk over the
program's folders that finds a broken one fails the build, and one that finds none costs nothing at run time:

```gdscript
func check_a_folder(folder: Class) {
    fallback folder.name_with_outer_classes.starts_with("Game.Rules.")
    var names = folder.nested_classes.map_names()
    var has_a_validator = names.contains("Validator")
    crash has_a_validator
}
```

with `Class.instances.each(check_a_folder)` where the program starts.

In a generic class, `$T` is a constant too, so a question on it folds for each class the generic is given, and the
branch it rules out may call what that class does not have:

```gdscript title=generic_questions/caller.spite
generic $target_type

func call(target: $target_type): String {
    var run = $target_type.functions["run_each"]
    if run {
        target.run_each(3)
        return "{$target_type.name} runs"
    }
    return "{$target_type.name} has no run_each"
}
```
```gdscript title=generic_questions/walker.spite
var steps = 0

func run_each(amount: Integer) {
    steps = steps + amount
}
```
```gdscript title=generic_questions/rock.spite
var weight = 3
```
```gdscript title=generic_questions/generic_questions.spite entry
var console = Console()

func GenericQuestions() {
    var walker = Walker()
    var walkers = Caller<Walker>()
    var walked = walkers.call(walker)
    console.print(walked, walker.steps)
    var rock = Rock()
    var rocks = Caller<Rock>()
    var rocked = rocks.call(rock)
    console.print(rocked, rock.weight)
}
```
```output
Walker runs 3
Rock has no run_each 3
```

`Caller<Rock>` keeps only its last `return`, so `target.run_each(3)` is never compiled for a `Rock`. The question is
kept in a `var` and tested by name (`if run {`), which narrows it like any `T?`.

## Templates: when the name says what it is given

A walk is for "every member". A **template** is for one member named at the call, where the name reads as well as
an argument would: `show_health(troll)` reads like `show(troll.health)`, and `filter_alive()` like "those that are
alive". A parameter whose name is a word of its own function's name makes the function a template, and the parameter's
type says what it ranges over:

| Parameter type | The function ranges over | Inside, the parameter is |
|---|---|---|
| `AttributeDeclaration` | the attributes of a class (and its functions that take no arguments) | the constant declaration of that member |
| `FunctionDeclaration` | the functions of a class whose names fit a pattern | the constant declaration of that function |
| `Argument` | the arguments of a function | the constant argument |

There is no `Symbol<...>` to write: the name of the parameter is the signal, and the context says the rest.
`show_attribute(attribute: AttributeDeclaration, monster: Monster)` answers `show_name` and `show_health`, one
copy for each name a program calls. Inside, `attribute` is the constant declaration of that member (the instance
comes as its own argument), so `attribute.class` is its type, and `monster.attributes[attribute].value` is that member
of the `Monster` passed in, read or written, while `monster.attributes[attribute]` alone is the `Attribute`, as
anywhere else ([reflection.md](reflection.md#an-instance-indexed-by-a-declaration)). There is no shorter form:
`monster[attribute]` is `monster.get_at(attribute)`, as every `[ ]` is, and a class without `get_at` refuses it. The member may also be a function that takes no arguments: the read is then a call to it.

The **class a template walks is not written on the parameter: the body says it**. It is the class of the value the
body reads the declaration on, so `monster.attributes[attribute].value` makes this a template over `Monster`, and a body that reads it
on a `Label` and a `Monster` walks the attributes they both have. The value must be known from its declaration: a
parameter, an attribute, or a local declared with its type or made by a constructor. A value whose class is not
known that way, or a body that reads the declaration on nothing, is an error that says what to write.

The rest of the rules for which class a body means are few:

- A value counts as known when it is a parameter, an attribute, a local declared with its type or made by a
  constructor, an own function's answer, or an element of a list so known.
- Reads on parameters count before the others, so when a body reads a parameter `monster` and a local `rock`, the
  declaration (and `attribute.class`) is `Monster`'s. When it reads several classes, the template walks the
  attributes they all have, in the first class's order; two classes with nothing in common is an error.
- A body that only hands the declaration to another function takes the class that function reads it on, and with no
  such function it is an error, even if the template has a parameter of a class: nothing is guessed from it.
- A nullable parameter (`Monster?`) is walked as nothing: the template answers no name.
- A class reads its own members as `attributes[attribute].value`; `this.attributes[attribute]` is refused, as `this.name` is
  anywhere in a class.
- Writing the class on the parameter, `attribute: AttributeDeclaration<Monster>`, is an error saying to read the
  declaration on a value of `Monster` instead; `Attribute<Integer>` names the value an attribute holds, not its
  class.
- A walk or a template sees private attributes (`_count`), and reads and writes them through the walked attribute;
  naming `_count` outside its class is still the private-name error.
- Reading `label.attributes[attribute].value` counts as using that attribute. `attribute.name` and `attribute.class` only describe
  it, so an attribute that nothing but those look at is still the unread-attribute error.
- A template that would make a function its class already has is an error naming both (`the template
  'store_attribute' makes 'store_row' ..., which is already a function of 'Row'`): rename the function or the
  template.

```gdscript title=name_templates/label.spite
var text = "fragile"
var copies = 2

func urgent(): Boolean {
    return copies > 1
}
```
```gdscript title=name_templates/name_templates.spite entry
var console = Console()

func NameTemplates() {
    var label = Label()
    show_text(label)
    show_urgent(label)
    double_copies(label)
    show_copies(label)
}

func show_attribute(attribute: AttributeDeclaration, label: Label) {
    console.print(attribute.name, "is", label.attributes[attribute].value)
}

func double_attribute(attribute: AttributeDeclaration, label: Label) {
    label.attributes[attribute].value = label.attributes[attribute].value * 2
}
```
```output
text is fragile
urgent is true
copies is 4
```

A template over a class's own members is how a class answers `set_age`, `get_age` and the rest without writing
each one. Inside the class, `attributes[attribute].value` is a member of the template's own class. An exact function always wins over a
template, for that one name and direction:

```gdscript title=own_accessors/person.spite
var age = 0
var name = ""

func set_attribute(attribute: AttributeDeclaration, value: attribute.class) {
    attributes[attribute].value = value
}

func get_attribute(attribute: AttributeDeclaration): attribute.class {
    return attributes[attribute].value
}

func set_name(new_name: String) {
    attributes["name"].value = new_name.upper_case()
}
```
```gdscript title=own_accessors/own_accessors.spite entry
var console = Console()

func OwnAccessors() {
    var person = Person()
    person.name = "ann"
    person.age = 30
    console.print(person.name, person.age)
}
```
```output
ANN 30
```

Writing `person.name` goes through `set_name`, while reading it goes through the `get_attribute` template, since no
exact `get_name` exists. Inside the class, `attributes[attribute].value` is that member of the object the function runs
on, read or written directly, so the template never calls itself. The templates answer inside the class too, in
the constructor included, for every attribute without an exact function
([functions_and_operators.md](functions_and_operators.md#every-attribute-has-a-setter-and-a-getter)); a template
that only stores or only answers `attributes[attribute].value`, like these, costs nothing there.

A parameter of the bound types, `Attribute<Value>` (an attribute bound to one object holding a `Value`: its
`declaration` and its `value`) or `Function`, makes no template. It is an ordinary parameter, and the function is an
ordinary function that a walk over an instance's members calls, or a caller hands a value to. A template is written
over the declaration, with the object as a parameter of its own.

Inside a copy compiled for one attribute of a walk, the parameter is that attribute's reflection object: what is
read from it, such as `attribute.name`, is known while compiling, and used whole, `kept.append(attribute)` in a
walker, it is the object `Monster.attributes["health"]` (or the instance's `Attribute`), made where it is
used. A template's parameter is its member's declaration the same way: `Monster.attributes["health"]`, or
`Monster.functions["alive"]` for a member that is a function, or, for a member of a `type` or a union, a
`AttributeDeclaration` made for it.

### Templates over functions

The same idea ranges over the functions of a class. A parameter typed `FunctionDeclaration` and named by a
word of its function's name makes the function a template over the functions of a class whose names have that word as
a hole. The pattern is the template's own name from that word on, so `run_phase_each` walks the `<phase>_each`
functions, and the class is the one the body calls a function on with the word in its name:

```gdscript title=function_templates/mover.spite
var steps = 0

func update_each(amount: Integer) {
    steps = steps + amount
}

func render_each(amount: Integer) {
    steps = steps + 10 * amount
}

func reset() {
    steps = 0
}
```
```gdscript title=function_templates/runner.spite
generic $system_type

var console = Console()

var system = $system_type()

func run_all(amount: Integer) {
    run_phases_each(amount)
}

func run_one(amount: Integer) {
    run_render_each(amount)
}

func run_phase_each(phase: FunctionDeclaration, amount: Integer) {
    console.print("running", phase.name, "for", phase.hole, "at place", phase.index)
    system.phase_each(amount)
}
```
```gdscript title=function_templates/function_templates.spite entry
var console = Console()

func FunctionTemplates() {
    var all = Runner<Mover>()
    all.run_all(2)
    console.print(all.system.steps)
    var one = Runner<Mover>()
    one.run_one(2)
    console.print(one.system.steps)
}
```
```output
running update_each for update at place 0
running render_each for render at place 1
22
running render_each for render at place 1
20
```

`run_phase_each` says the pattern and `system.phase_each(amount)` the class: the functions of the system's class
named `<something>_each`, with `phase` standing for the part that varies. `run_phases_each` runs the template for every
function that fits, in the order they were made, and `run_render_each` for the one named. The hole is any part of the
name between the pattern's fixed words, with no enum behind it, so `phase_each` would also walk a `sum_each` the class
happened to have; a name that fits nothing (`run_rendr_each`) is an error that lists the functions that fit. Inside the
copy, `phase.name` is the function's name (`update_each`), `phase.hole` the text that took the place of `phase`
(`update`), and `phase.index` its place; `phase.argument_count()` stays. Used whole, `phase` is the function's
declaration, `Mover.functions["update_each"]`: a copy or a list keeps it, a hole shows its name, and
`phase.upper_case()` is the error `a Spite.FunctionDeclaration has no attribute or function 'upper_case'`. The class can also come from a pattern
written as text on a class value: `$system_type.argument_count("<phase>_each")`. No call decides the pattern, whichever
comes first in the body, so a template always walks the functions its name describes. Another name with `phase` in it,
in the template or in a function it is passed to, is filled with the hole: in the copy made for `update_all`,
`system.phase_each(...)` calls `update_each`. A class without that function is the error `a System.Move has no
function 'phase_each': 'phase' came from the '<phase>_all' range, standing for 'update_all' here, so 'phase_each'
cannot be filled from it: walk the '<phase>_each' functions from a template of their own`.
A class that also has a function written `phase_each` of its own would make that call name two functions, so in
every copy where the filled name differs it is the error `'phase_each' names two functions of 'Move' here: the template
fills 'phase' and calls 'update_each', and 'phase_each' is a function of its own: rename that function or the
template's parameter 'phase'`.

### Templates over arguments

A parameter typed `Argument` ranges over the arguments of a function. A template over arguments is called as the
**plural** of its name, and it is spread into the call of the function it fills:

```gdscript title=argument_templates/mover.spite
var console = Console()

func update_each(amount: Integer, label: String, scale: Float) {
    console.print("update", amount, "'{label}'", scale)
}
```
```gdscript title=argument_templates/filler.spite
generic $system_type

var console = Console()

var system = $system_type()

func run(start: Integer) {
    system.update_each(made_arguments(start))
}

func made_argument(argument: Argument, start: Integer): argument.class {
    console.print("making", argument.index, argument.name, "as", argument.class)
    if argument.class == Integer {
        return start
    }
    return argument.class()
}
```
```gdscript title=argument_templates/argument_templates.spite entry
func ArgumentTemplates() {
    var filler = Filler<Mover>()
    filler.run(7)
}
```
```output
making 0 amount as Integer
making 1 label as String
making 2 scale as Float
update 7 '' 0
```

`made_arguments(start)` is `made_argument` once for each argument of `update_each`, in order, and its answers are the
call's arguments; each answer is typed by its own argument (`argument.class`), so the call is the plain call
`system.update_each(start, "", 0.0)`. The function is the one the plural is spread into or, inside a template over
`FunctionDeclaration`, the function that template stands for. Written anywhere else the plural is an error that
says to spread it into a call. A walker over arguments, called by `each`, may take a name without the word
(`describe_taken(argument: Argument)`) or with it (`show_argument`). Without the word it is no template, so
its plural is refused with the name to write: calling `streamed_rows(found, entity)` when only
`streamed_row(argument: Argument, rows: List<Integer>, entity: Integer)` exists is `this class has no function
'streamed_rows': 'streamed_row' exists but is not a template, because its parameter 'argument' is not a word of its
name: name it 'streamed_argument' and call 'streamed_arguments'`.

### Walking a folder or an enum

Walks over the classes of a folder and the values of an enum are ordinary code on the reflection objects, unrolled
while compiling. `Shop.Tools.nested_classes.each(make)` makes one copy of `make` for each class of the folder, in which
`part` is the class itself: a type (`Column<part>()`), a constant for `part.name` (the short name; `part.name_with_outer_classes` is the dotted one), and the class object where a value
is wanted. `Phase.values.each(run)` calls `run` once for each value. A walker takes one parameter, and state it needs
goes in attributes. It may be a function of another object, `Shop.Tools.nested_classes.each(registry.add)`: the copies are
then made in that object's class and called on it. A folder's class is a `Class` like any other, so
`class.outer_class.nested_classes` and `Class.instances` are the lists to walk
([reflection.md](reflection.md#known-while-compiling)). `Class.instances.each(bind)` walks every class of the
program the same way, one copy per class, folders' classes included, and inside a copy `folder.nested_classes.each(bind)`
is again a copy per nested class. A class written as an argument is a constant too: `window.register_classes(Theme)`
with `func register_classes(folder: Class) { folder.nested_classes.each(register) }` makes a copy of
`register_classes` for `Theme`, and its walk is a copy of `register` per class nested in `Theme`. Inside a copy
`value.class == part` narrows `value` to the walked class.

In a copy, `part.has_function("name")` and `part.function_waits("name")` are decided for that class, so the branch
that does not apply is never compiled and may call what the class lacks. A folder's class the program has no folder for is
an unknown name, like any other. Inside a copy, a call of a function with a constant argument (a walked attribute or function declaration
included) is compiled once for that argument, however deep the calls go, so a check split into helper functions decides as one written in a single
function does. The copies end because each is made once per function and constant, and a constant is only ever read
from the program (a name, a number, a list of its classes), never built from another. A walk over an
empty list calls nothing.

### Member templates

The standard library's list functions `filter_<member>()`, `sum_<member>()`, `count_<member>()` and the rest are
templates over the element's members ([collections.md](collections.md)), written in Spite in `common/spite/list.spite`
with a parameter `member: AttributeDeclaration`, so `item.attributes[member].value` reads a member of an element (the body
reads it on a `$element_type`, which is how it says the template ranges over that class's attributes). A generic class writes its own the same way:

```gdscript
func average_member(member: AttributeDeclaration): Float? {
    if item_count == 0 {
        return null
    }
    var total: Float = sum_member(member)
    return total / item_count
}
```

A member template chains through a function of the member: `filter_<member>_<function>(arguments)` keeps the
items whose `member` answers `function(arguments)`, so `players.filter_name_starts_with("a")` keeps the players
whose `name` starts with `a`, and `functions.filter_name_ends_with("_each")` does the same for functions. Nothing in
it is special to reflection.

**A template that collects the members' values names the member in the plural**, because that is what it gives
back. Every other template keeps the member singular, because its name asks a question of each element:

| Template | Member | Reads as |
|---|---|---|
| `map_<members>` | plural | "the names": `classes.map_names()` answers a `List` of names |
| `filter_<member>`, `remove_where_<member>` | singular | "those that are alive": `filter_alive()` |
| `count_<member>`, `any_<member>`, `all_<member>` | singular | "how many / any / all are alive" |
| `sum_<member>` | singular | "the sum of health": `sum_health()` |
| `find_by_<member>`, `sort_by_<member>` | singular | "find by name", "sort by health" |

The plural comes from `String.pluralize()`, the rules every English plural follows plus a table of irregular and
uncountable words a program can add to by reopening `String`: `map_names` is
`name`, `map_people` is `person`, and `map_health` is `health`, its own plural. A question is never collected:
`monsters.map_is_alive()` is an error pointing at `filter_is_alive()`, `count_is_alive()`, `any_is_alive()` and
`all_is_alive()`, which are what a question is asked for. A value worth collecting that is not already a member
becomes one: a get-only attribute of the element's class, collected with its plural.

A question member may be asked without its `is_`. The templates that ask something of each element (`filter_`,
`count_`, `any_`, `all_` and `remove_where_`) read `filter_alive()` as `filter_is_alive()` when the element has an
`is_alive` and no member named `alive` of its own; both spellings are the same template.

The plural is never guessed. A collecting template written in the singular is an error naming the plural (`'map_name'
answers every 'name', so it is written in the plural: 'map_names'`), and so is a plural `pluralize()` would not
spell (`map_persons` for `person` names `map_people`) and a template of your own that answers
`List<member.class>` declared in the singular (`collect_member` names `collect_members`), and two members whose names share one plural,
`person` and `people`, are an error asking you to rename one. When `pluralize()` gets a word wrong, add the word to
the program's own `irregulars` or `uncountables` ([standard_library.md](standard_library.md#plural-and-singular)),
or rename the member.

A list of a union keeps one member class with that class in the plural, and narrows to it, while an attribute every
member has is templated as on any list:

```gdscript
var entries = Directory("levels").entries()
crash entries
var files = entries.filter_files()
var sources = entries.filter_path_ends_with(".spite")
var paths = entries.map_paths()
```

`entries()` is a `List<Directory.Entry>?`, a union of `Directory` and `File` (`null` when the folder cannot be
opened); `filter_files()` answers a `List<File>`, and `path` is the member both classes have.
The other templates take a member class the same way: `entries.count_files()`, `any_directories()`,
`all_files()` and `remove_where_directories()`. A name that could be a member class or an attribute every member has
(`things.count_wheels()` over a `Wheel` member and a `wheels` attribute) is an error, never a guess: `'count_wheels'
could keep the 'Wheel' members of 'Part' or ask each member its 'wheels': ...`, so rename one of them.

### Templates and walks, side by side

A template is not a loop in disguise. "Every attribute" is a walk, `Label.attributes.each(describe)`, and "this
attribute" is a template, `show_copies(label)`; there is no third form. The two meet in the same function: a
function taking a `AttributeDeclaration` is a template when its parameter is a word of its name and is called by
the member's name, and an ordinary function when a walk calls it. Either way it is compiled once per member it is used
for, a member of each class, type or union apart, and inside, the parameter is that member's declaration object. The
same holds for a function declaration or an argument a template hands on (`report(phase)` inside `run_phase_each`):
the callee gets a copy for that one member, so `Mover.update_each` and `Jumper.update_each` each get their own, and
an argument template gets one copy per function it fills.

## Generics and codegen values (`$`)

`$name` means "replaced at code generation", and it is for generics only. A class declares each one on a
`generic` line of its own at the top of the file, and a caller gives the values positionally, in the order of
those lines: `Pair<String, Long>(...)`. A `$name` with no `generic` line is an error; used as a value, as in
`if $verbose { }`, the error points at [`Environment`](programs.md#run-time-settings-environment), which is where
a program's settings live.

```gdscript title=generics_basics/pair.spite
generic $left_type
generic $right_type

var left: $left_type
var right: $right_type

func Pair(new_left: $left_type, new_right: $right_type) {
    left = new_left
    right = new_right
}

func describe(): String {
    return "{left} and {right}"
}
```
```gdscript title=generics_basics/generics_basics.spite entry
var console = Console()

func GenericsBasics() {
    var scoreboard = Pair<String, Long>("Aria", 42)
    var description = scoreboard.describe()
    console.print(description)
    var inferred = Pair("Hero", 7)
    var inferred_description = inferred.describe()
    console.print(inferred_description)
}
```
```output
Aria and 42
Hero and 7
```

One line declares one value, and the lines sit at the top of the file, so skimming it shows what a class
accepts. Every hole is filled at every call: there are no defaults, and the wrong number of values is an error
that lists the class's values in order (the second program below). A generic class needs no constructor
(`common/spite/list.spite` is `generic $element_type` and its functions), and when the constructor's arguments say
every value, the `<...>` may be left out: `Pair("Hero", 7)` is a `Pair<String, Integer>`, in a local and in an attribute's default alike (`var still = Vector3(0.0, 0.0, 0.0)` is a `Vector3<Float>`).
When those arguments are all literals the `<...>` says nothing they do not, so the compiler removes it with a
`fixed:` line (`Pair<String, Integer>("Hero", 7)` becomes `Pair("Hero", 7)`,
[values_and_types.md](values_and_types.md#a-literal-says-its-own-type)); it stays where it says more, as
`Pair<String, Long>("Aria", 42)` makes the `42` a `Long`, and where an argument is not a literal. `Pair` declares `var left: $left_type` with no default, since its constructor gives it its value
([classes_and_files.md](classes_and_files.md#an-attribute-the-constructor-fills-has-no-default)), whatever type is
given for `$left_type`; `var left: $left_type = $left_type()` is a default only when every type given is made with
no arguments.

The `generic` lines come first in the file, after a `singleton` line if there is one and before everything else, one
value per line: `generic $left_type, $right_type` is an error asking for two lines, and so is a `generics` list, a
`generic` line inside a function, and `func Pair<$left_type>(...)`. The values may be left out when every one of
them can be read from the constructor's arguments: a parameter typed `$name`, `$name?` (a `T` or a `T?` argument both
give `T`), `List<$name>`, `Dictionary<$key_type, $value_type>`, or a `Function<...>` that mentions it. A `null`
argument says nothing, and when a value is still unknown the error asks for all of them between `<` and `>`.

Calls are positional, so reordering the `generic` lines changes what every call means. When the types given have
different shapes the compiler notices at once, but two that fit alike (a `Pair<Integer, String>` whose lines were
swapped) compile and mean something else, which only tests catch.

The program's entry class cannot declare a `generic` line: a generic class has no one object, and the entry class is the
one that runs.

Only a class has codegen values. A function never lists its own (`func pick<$value_type>(...)` is an error), and
there are no generic functions to write instead: a function that takes any class takes a
`type` of what it uses ([values_and_types.md](values_and_types.md#every-place-names-what-it-holds)), or it belongs to a
generic class.

A codegen value is always a type, never a value like `true` or `10`. A value that picks a branch is an ordinary
constructor argument kept in an attribute: when every object made at a call site is given the same value and nothing
changes it, the compiler splits the class by that value and decides the branch in each copy, so the test costs
nothing and you write nothing special for it:

```gdscript title=codegen_values_doc/weapon.spite
generic $damage_type

var damage: $damage_type
var is_magic: Boolean

func Weapon(new_damage: $damage_type, magic: Boolean) {
    damage = new_damage
    is_magic = magic
}

func hit(): $damage_type {
    if is_magic {
        return damage * 2
    }
    return damage
}
```
```gdscript title=codegen_values_doc/codegen_values_doc.spite entry
var console = Console()

func CodegenValuesDoc() {
    var staff = Weapon(10, true)
    var club = Weapon(2.5, false)
    var staff_hit = staff.hit()
    var club_hit = club.hit()
    console.print(staff_hit, club_hit)
}
```
```output
20 2.5
```

```gdscript title=codegen_count_error/codegen_count_error.spite entry error
var console = Console()

func CodegenCountError() {
    var pairs = List<String, Integer>()
    var pairs_count = pairs.count()
    console.print(pairs_count)
}
```
```diagnostic
takes 1 codegen value(s), in this order: $element_type
```

```gdscript title=codegen_literal_error/codegen_literal_error.spite entry error
var console = Console()

func CodegenLiteralError() {
    var flags = List<true>()
    var flags_count = flags.count()
    console.print(flags_count)
}
```
```diagnostic
a codegen value is a type, and 'true' is a value
```

### Constraining what a generic accepts

A `generic` line may name a `type` after a colon. The class accepts only types that fit it, and a class that does
not is an error where it is named, saying which function or attribute is missing, rather than an error deep inside the
generic's body, the first time some function happens to call what the class lacks.

```gdscript title=generic_constraint/shelf.spite
generic $item_type: Printable

type Printable {
    to_string: Function<String>
}

var items = List<$item_type>()

func add(item: $item_type) {
    items.append(item)
}

func describe(): String {
    var first = items.first()
    crash first
    return first.to_string()
}
```
```gdscript title=generic_constraint/book.spite
var title: String

func Book(new_title: String) {
    title = new_title
}

func to_string(): String {
    return "'{title}'"
}
```
```gdscript title=generic_constraint/generic_constraint.spite entry
var console = Console()

func GenericConstraint() {
    var books = Shelf<Book>()
    var book = Book("Dune")
    books.add(book)
    var numbers = Shelf<Integer>()
    numbers.add(3)
    var book_text = books.describe()
    var number_text = numbers.describe()
    console.print(book_text, number_text)
}
```
```output
'Dune' 3
```

```gdscript title=generic_constraint_error/generic_constraint_error.spite entry error
var console = Console()

func GenericConstraintError() {
    var sounds = Chorus<Rock>()
    var count = sounds.singers.count()
    console.print(count)
}
```
```gdscript title=generic_constraint_error/chorus.spite
generic $singer_type: Singer

type Singer {
    sing: Function<String>
}

var singers = List<$singer_type>()
```
```gdscript title=generic_constraint_error/rock.spite
var weight = 3
```
```diagnostic
'GenericConstraintError.Rock' does not fit type 'Singer', which 'Chorus' requires of $singer_type: it has no function 'sing'
```

The constraint is optional and names a `type`: one the class declares itself, or another class's named through that
class (`generic $item_type: Console.Printable`), as anywhere else. What fits is what the `type` would accept anywhere: a class with
the functions and attributes listed, `String`, a number, an enum, a `List` or `Dictionary` that has what the `type`
needs (a `count(): Integer` is enough for either), the `type` itself, and another `type` that has each of its
members typed the same way (`Shelf<Stocked>` with a `Stocked` that lists `price` too; one without it is refused
like a class, `it has no function 'price'`). Each member is compared by its type as well
as its name, so a `weight` that answers a `String` does not fit a `type` that needs an `Integer`. A `T?` fits when its `T`
does and the `type` asks only for what null answers too, `to_string()` and `to_debug()`, each giving `null`:
`Shelf<String?>` compiles, and a null item prints as `null`, as printing a null anywhere does. A `T?` is refused
for a `type` that needs anything else (`it may be null, and null has no function 'label'`), and so is a function
value. A constraint names a `type`
and nothing else: `generic $count_type: Integer` is an error on the `generic` line.

The check runs once for each class given, wherever the class is made: written between `<` and `>`, or read from the
constructor's arguments (`Label(pet)` is checked as `Label<Pet>` would be). It costs nothing at run time, because the
check is the compiler's, and the class made is the one an unconstrained line would make.

### Asking what a generic was given

When a codegen value is a type, `if $value_type == String { }` asks which class it is. The answer is known when
the class is made, so only the branch taken is compiled, and each branch may use what only that type has. Besides
naming a class exactly, four names ask for a kind: `List`, `Dictionary`, `Null` (any `T?`) and `Enum` (any enum).
A class is never compared with a `type` or a union: whether the class given fits one is asked with
`$value_type.satisfies_type(Named)`, by the rule every fit uses ([values_and_types.md](values_and_types.md#what-fits-a-type)),
and for a union name it is true for any of its members. `$value_type == Named` is rewritten to that question with a
`fixed:` line where it is a condition, a `return`'s or a local's value (`'$value_type == Named' compares a class with
a type, which no class equals: wrote '$value_type.satisfies_type(Named)' in its place, which asks whether the class
fits it`), `!=` to its `not`, and refused anywhere else (`'Named' is a type, not a class, so '$value_type' is never
equal to it: ask whether the class fits it with '$value_type.satisfies_type(Named)'`); the same holds for
`$list_type.element_type == Named` and a walk's `attribute.class == Named`. A class compared with a codegen value
stays a comparison (`value.class == $item_type`, `$value_type == $other_type`) while every copy binds it to a class;
where a copy binds it to a `type` or a union it is rewritten the same way
([control_flow.md](control_flow.md#a-value-narrowed-by-a-type-it-may-fit)), which the class copies answer as `==` did.
A walk's `attribute.class` of an attribute that may be `null` is that `T?`, so it satisfies a `type` only as a `T?`
would fit it: `attribute.class.satisfies_type(Number)` is `false` for an `Integer?`. Bound to a union, the codegen value
asks the union's question: `$value_type.satisfies_type(Named)` is true when every class the union may hold fits
([reflection.md](reflection.md#whether-a-union-satisfies-a-type)).
`$value_type.satisfies_type(Number)` asks whether it answers a number's operators, every number class `Tiny` to
`Double` and a program's own; how a class is stored is never asked, so `$value_type.is_number` is an error that names
`satisfies_type(Number)`. Such a test always folds, in a `--development` build too,
because the branch it rules out would not compile.

What the branch ruled out is not compiled at all, and neither is what only it reaches. Below, `Field<Integer>`
compiles `write` without the `List` branch, never compiles `write_list`, and so never checks its `.count()`
against an `Integer`; the statements after a taken branch that returns are left out the same way. (A class
that is not generic still compiles and checks every function in every build, so a mistake in one nobody calls is
reported: [compiler.md](compiler.md#every-function-is-checked).) One
generic class can therefore keep a helper per kind:

```gdscript
func write(value: $value_type): String {
    if $value_type == List {
        return write_list(value)
    }
    return write_number(value)
}
```

Inside such a branch the types it was built from are named after the container's own codegen values:
`$value_type.element_type` for a `List<$element_type>`, `$value_type.key_type` and `$value_type.value_type` for a `Dictionary<$key_type, $value_type>`
or a `$value_type?`, and a generic class's own names for one of its instances. They are tested like `$value_type`
itself, `else if $list_type.element_type == Float`, and fold in every branch of the chain. A name the type does
not have is an error listing the names there are (`a List<Integer> has no codegen value named '$value_type'`). An
`and` whose left side folds to `false`, or an `or` whose left side folds to `true`, is decided without its right
side, so the right may ask what only the left makes sure of:
`$list_type.element_type == List and $list_type.element_type.element_type == Float`.

```gdscript title=describe_kind/kind.spite
generic $kind_type

func name(): String {
    if $kind_type == String {
        return "text"
    } else if $kind_type == Integer {
        return "a whole number"
    } else if $kind_type == Null {
        var inner = Kind<$kind_type.value_type>()
        var inner_name = inner.name()
        return "{inner_name}, or nothing"
    } else if $kind_type == List {
        var element = Kind<$kind_type.element_type>()
        var element_name = element.name()
        return "a list of {element_name}"
    } else {
        return "something else"
    }
}
```
```gdscript title=describe_kind/describe_kind.spite entry
var console = Console()

func DescribeKind() {
    var nested = Kind<List<List<Integer>>>()
    var nested_name = nested.name()
    console.print(nested_name)
    var maybe = Kind<String?>()
    var maybe_name = maybe.name()
    console.print(maybe_name)
    var flag = Kind<Boolean>()
    var flag_name = flag.name()
    console.print(flag_name)
}
```
```output
a list of a list of a whole number
text, or nothing
something else
```

A class test on a value folds the same way inside a generic. In `Detector<Label>`, `item.class == Health` can never be
true, so it is `false` and its branch is removed from that copy, while `Detector<Health>` keeps it. Outside a
generic the same never-true test is an error, since there it is always a mistake; inside one, code a particular
copy cannot use is what tree shaking is for ([control_flow.md](control_flow.md#valueclass--class)).

```gdscript title=generic_never_true/detector.spite
generic $item_type

func is_health(item: $item_type): Boolean {
    if item.class == Health {
        return true
    }
    return false
}
```
```gdscript title=generic_never_true/health.spite
var points = 3

func total(): Integer {
    return points
}
```
```gdscript title=generic_never_true/label.spite
var text = "fragile"

func shown(): String {
    return text
}
```
```gdscript title=generic_never_true/generic_never_true.spite entry
var console = Console()

func GenericNeverTrue() {
    var labels = Detector<Label>()
    var healths = Detector<Health>()
    var label = Label()
    var label_answer = labels.is_health(label)
    var health = Health()
    var health_answer = healths.is_health(health)
    console.print(label_answer, health_answer)
}
```
```output
false true
```

A codegen value that is a type reads as its class wherever a class name would: `$component_type.name` is the
bound class's name the way `Health.name` is, and `$component_type.attributes` its attributes, with no value of
the type made to ask.

```gdscript title=codegen_class_name/column.spite
generic $component_type

func label(): String {
    var name = $component_type.name
    return "a column of {name}"
}
```
```gdscript title=codegen_class_name/codegen_class_name.spite entry
var console = Console()

func CodegenClassName() {
    var words = Column<String>()
    var label = words.label()
    console.print(label)
}
```
```output
a column of String
```

### Asking whether a class is fixed size

`$component_type.is_fixed_size` asks, while compiling, whether a class's size is known: only numbers, `Boolean`s,
enums and `String`s, nothing a list or another object makes grow. A generic can branch on it, and the branch not
taken is never compiled:

```gdscript title=fits_vector_doc/store.spite
generic $component_type

var inline = $component_type.is_fixed_size

func describe(): String {
    var kept = List<$component_type>()
    var kept_count = kept.count()
    if $component_type.is_fixed_size {
        return "fixed size, {kept_count} so far"
    }
    return "grows, {kept_count} so far"
}
```
```gdscript title=fits_vector_doc/fits_vector_doc.spite entry
var console = Console()

func FitsVectorDoc() {
    var points = Store<Vector3<Float>>()
    var point_answer = points.describe()
    var lists = Store<List<Integer>>()
    var list_answer = lists.describe()
    console.print(points.inline, point_answer)
    console.print(lists.inline, list_answer)
}
```
```output
true fixed size, 0 so far
false grows, 0 so far
```

How a `List` of them is stored is not this question's to answer: the compiler chooses that
([collections.md](collections.md#one-list)).

Inside a walk of attributes, `attribute.class.is_fixed_size` asks the same of each attribute, and
`attribute.index` is the attribute's place in the walk, 0 for the first: together they let a runner keep a
sparse set per component and fill a row of borrowed items from it
([memory.md](memory.md#a-row-of-items-for-one-call)).

## Function wrappers

A function declaration carries a list of **wrappers**: functions that run around every call of it. A package adds
to the list while compiling, with the same walks this page teaches, so it can hear a call without the class it
wraps knowing about it. A networking package, for example, adds an intention wrapper to every public function of
a class that has `controlled_by()`. The list is decided entirely while compiling, a wrapper is an ordinary
function, and a function nobody wraps is compiled exactly as it would be without this section. Only a declaration
has wrappers: a function value has none, and nothing is ever written on a declaration to wrap it. Spite has no
decorators or annotations; a package adds its wrappers in its own code.

```gdscript title=function_wrappers_doc/door.spite
var opened = 0

func controlled_by(): Integer {
    return 7
}

func open(amount: Integer): Integer {
    opened = opened + amount
    return opened
}
```
```gdscript title=function_wrappers_doc/logbook.spite
singleton

type Controlled {
    controlled_by: Function<Integer>
}

var console = Console()
var calls = 0

func Logbook() {
    Class.instances.each(wrap_controller)
}

func wrap_controller(controller: Class) {
    fallback controller.has_function("controlled_by")
    controller.functions.each(wrap_public)
}

func wrap_public(function: FunctionDeclaration) {
    fallback function.name != "controlled_by" and function.name != "equals"
    function.wrappers.append(logged)
}

func logged(wrapped: Function, call: Call<Controlled>): wrapped.returns {
    var target = wrapped.instance
    var controller = target.controlled_by()
    console.print("before", wrapped.name, "for", controller)
    calls = calls + 1
    if wrapped.returns == Nothing {
        call.call()
        return
    }
    var answer = call.call()
    console.print("after", wrapped.name, "answered", answer)
    return answer
}
```
```gdscript title=function_wrappers_doc/function_wrappers_doc.spite entry
var console = Console()

func FunctionWrappersDoc() {
    var logbook = Logbook()
    var door = Door()
    var opened = door.open(2)
    console.print(opened, "after", logbook.calls, "call")
    var opening = Door.functions["open"]
    if opening {
        var names = opening.wrappers.map_names()
        var joined = names.join(", ")
        console.print("open is wrapped by", joined)
    }
}
```
```output
before open for 7
after open answered 2
2 after 1 call
open is wrapped by logged
```

### Adding a wrapper

`function.wrappers.append(wrapper)` adds one, and the compiler does it while compiling, where the function holding
it is reached; it writes nothing into the program, so the walks above cost nothing when it runs. Three things hold
for every append:

- It is written in a function of a `singleton` class (a package's own class), since a wrapper runs on the one
  object of its class.
- `function` is a function declaration known while compiling: a walk's parameter over a class's `.functions`, as
  above, or `Door.functions["open"]`. A function value (`door.open`, or an instance's `.functions`) has no
  wrappers, so it has no list to append to.
- `wrapper` is a function of that singleton, named bare.
- It is written at the top of its function, never inside an `if`, `while` or `switch`: a walk picks the functions
  it wraps with a `fallback` before it, as `wrap_controller` does.

An append in code nothing reaches adds nothing, and appending a wrapper a function already has adds nothing either.
Reflection stays read-only everywhere else ([reflection.md](reflection.md#reflection-is-read-only)).

### The wrapper's signature

```gdscript
func logged(wrapped: Function, call: Call<Controlled>): wrapped.returns
```

A wrapper is compiled once for each function it wraps, as a walker is for each member it walks:

- `wrapped` is the wrapped function itself, a [function value](functions_and_operators.md#functions-are-values)
  bound to the object the call runs on. `wrapped.instance` is that object, `wrapped.name` is text in the copy,
  `if wrapped.returns == Nothing` keeps one branch, and `wrapped.declaration` is its declaration, for any other
  question. Calling it, `wrapped(amount * 2)`, runs the next wrapper, or the function's own body after the last one,
  with the arguments given; passed on as a value, it is the wrapped function like any other.
- `call` is the call itself ([reflection.md](reflection.md#a-call-built-before-it-runs)), a `Call` of the type
  the wrapper serves: any class or `type` the wrapped function's class fits. `call.arguments["amount"]` reads an
  argument, and assigning it replaces the argument the call runs with. `call.call()` runs the next wrapper, or the
  body, with the call's arguments, and answers what it answers.
- The wrapper answers what the wrapped function answers. It may answer without calling on, which skips the call,
  or answer something other than what the next one gave, which changes the call's answer.

### What a wrapped call does

Every call of a wrapped function runs through its wrappers, wherever it comes from: a direct call, a function value,
a `Call`, or a walk. The first wrapper of the list runs first and the body runs after the last; the list is in the
order the compiler reached the appends. A declaration's `.wrappers` is a `List<Function>`: each wrapper function,
so `.name` and `.declaration` answer about it; reading the list never makes the wrapper's singleton, so the singleton
that adds a wrapper may walk the declarations it wraps while it is being made; like
`.calls` it is kept in the executable only when the program reads it while running
([reflection.md](reflection.md#spitefunctiondeclaration)).

A wrapper nothing wraps is never compiled, and a function with no wrappers is compiled exactly as before. A
constructor is not one of a class's `.functions`, so it is never wrapped.

The mistakes are compile errors at the append:

- an append inside a branch: `'wrappers.append' is done while compiling, so it is written at the top of its function,
  never inside an 'if', 'while' or 'switch' the run would decide: pick the functions with 'fallback' before it`;
- an append outside a singleton: `a wrapper runs on the one object of its class, so 'wrappers.append' is written in
  a singleton class: 'Probe' is not one`;
- an append on something that is not a function declaration known while compiling, a function value
  included: `'knocking.wrappers.append' adds a wrapper while compiling, so 'knocking' must be a function declaration
  known while compiling, a walk's parameter over 'Class.functions' or 'Class.functions["name"]': a function value
  has no wrappers`;
- a wrapper without the signature above: `'traced' is not a wrapper: a wrapper is written 'func traced(wrapped:
  Function, call: Call<Target>): wrapped.returns'`;
- a target the wrapped class does not fit: `'traced' wraps a function of 'Door', which does not fit its call's
  target 'call: Call<Rock>'`;
- a wrapper appended to itself: `'traced' would wrap itself, so every call of it would run it again: leave it out
  of the functions it wraps`.

## Markup is metaprogramming too

A language can give markup, a tree of tags with children, a grammar of its own, and then give that grammar settings
for what it turns into. Spite does neither. The compiler turns tags (JSX) into ordinary statements before it
resolves a name, a construction, an assignment per attribute and one assignment of `children` as a list; in a
component's constructor they attach to the component, and the code whose result reaches a tag becomes ordinary
functions that run again when what they read is written, so nothing after that knows they were tags
([markup.md](markup.md)). Without tags, the same tree is ordinary calls
that a library answers with the function and template features this page teaches: a tag becomes a function of the
library, its children are variadic arguments, a component is picked by the shape of what it is given, and an event
handler is a function bound to its instance. Either way there is nothing to configure below the source, so the markup
in one project means what it means in every other.

## Tree shaking

Spite removes what a program does not use, and it can do so exactly, because everything it generates is decided
at compile time:

- A **condition on a codegen value** or on a [`Build`](programs.md#compile-time-settings-build) field is decided
  while compiling, and the branch not taken is never generated: `Shelf<Integer>` and `Shelf<String>` are two classes,
  and each keeps only the branch of `if $item_type == Integer { }` that it takes. A value given to the constructor
  and never changed decides its branches the same way: the compiler splits the class by the values its objects are
  made with.
- A **template** is compiled only for the names a program calls: a program that never calls `sum_price()` has no
  `sum_price`.
- **Reflection on a constant** folds: a question is `true` or `false`, a walk is unrolled into one call per member,
  and each function a walk calls is compiled once per member. No list of attributes, functions, classes or enum
  values exists at run time, and a program that walks nothing carries nothing.
- **Reflection at run time** is built only where it is read, for the classes such a read can reach
  ([reflection.md](reflection.md#known-only-at-run-time)): a class's `.call_declarations`, the constructions its
  source writes, are in a program only when something reads them
  ([reflection.md](reflection.md#the-calls-written-in-the-source)), and a generic class such as
  [`JsonWriter` and the rest of json.md](json.md) exists only for the types a program uses it with.
- A **wrapper** is compiled only for the functions the program reaches that it wraps, and the appends that add
  it write nothing ([Function wrappers](#function-wrappers)); a function's `.wrappers` list exists only where it is read.
- A **generic class** exists only for the values a program gives it, and each of its functions is compiled for one
  set of values only when surviving code calls it; a [constraint](#constraining-what-a-generic-accepts) is checked
  by the compiler and emits nothing.
- A **function that takes a `type`** or a union is compiled once for each class that reaches it, and a
  value whose class is known only at run time picks its copy by a `switch` over the classes the program admits to
  that `type` ([values_and_types.md](values_and_types.md#inline-types-and-duck-typing)). A class that
  never reaches the function has no copy of it.
- In a production build, a **function or class** nothing reachable uses is not emitted
  ([optimizations.md](optimizations.md#tree-shaking)).
- The **concurrency machinery** (the state machines of waiting work and the loop that runs them, the thread pool,
  atomic reference counts) exists only in a program in which the compiler finds work to run at once, or that is
  built with `--repl-port` or `--hot-reload`
  ([optimizations.md](optimizations.md#concurrency-machinery-only-where-it-is-used)).

This is tree shaking over the program's own model.

Every inspectable build (`--development`, `--hot-reload`, `--repl` or `--repl-port`) builds the functions reachable from
the entry constructor, as a plain build does, and keeps the run-time tables of every class; a build that swaps code
builds a function the first time a reload or a REPL line reaches it
([compiler.md](compiler.md#development-builds-and-tree-shaking)). What is decided while compiling is decided there
too: templates are still generated only for the names called, and conditions on codegen values still fold. Every optimisation the compiler makes on its own, and the builds it applies in, is listed in
[optimizations.md](optimizations.md).

---

Next: [Reflection](reflection.md), the `Spite` classes every class and function is an instance of.
