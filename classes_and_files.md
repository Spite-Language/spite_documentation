# Classes and files

Every `.spite` file is exactly one class, named by PascalCasing the file name: `person.spite` is `Person`,
`repository_list.spite` is `RepositoryList`. The compiler spells it with `String`'s own `pascal_case()`
([standard_library.md](standard_library.md#snake-camel-and-pascal-case)), so a file and its class follow the one
casing rule a program uses. This cannot be changed: there is no `class` keyword and no way to
put two classes in one file. Every other file of the program is another class, and a folder is a class too, the one whose own
file is named like it ([below](#a-folder-is-a-class), [packages.md](packages.md)).

## Names

The shape of a name says what it is. `lower_snake_case` names a variable, an attribute, a function or a folder;
`PascalCase` names a class, a `type` or an enum, and the whole standard library is written that way. Text is
`"in double quotes"` and nothing else: single quotes are for enum values (`'mage'`), and a `'text'` written for a
string is refused. A comment starts with `#` and runs to the end of the line. A newline ends a statement and
separates the entries of a list, an enum, a union or a `type`; on one line, commas do.

A `$name` is a codegen value, replaced when the code is generated ([metaprogramming.md](metaprogramming.md)). A
name starting with `_` is private ([below](#private-names)).

The keywords are `var func return if else while switch type enum union generic fallback crash and or not null true
false this`, and none of them can name anything. `load` is a keyword only at the start of a statement, written
without parentheses (`load "engine"`), and it cannot name a function, a variable or a parameter; `preload` is the same. `singleton` is a
keyword only as the first line of a file, and `type` and `singleton` are never a name, so `var union = 1` stops at
"expected the name of a variable and found 'union'". `generics` is reserved only so that a header list gets an
error that shows the right form: `there is no 'generics' list: a class declares each codegen value on its own line
at the top of the file, like 'generic $value_type'`.

Words from other languages get an error that shows the Spite form, and stay usable as names:

| Written | Error says |
|---|---|
| `do` | an `if` on a value that may be null narrows it in place, `if value { ... } else { ... }` |
| `let total = 1`, `const` | rewritten to `var total = 1` with a `fixed:` line when it starts a declaration; anywhere else `Spite has no 'let': a variable is declared 'var name = value'` |
| `class Name {` | `there is no 'class' keyword: a file is a class, named after the file, and its attributes and functions are written at the top of that file` |

Reflection gives every object a few names, so no attribute or function of yours may be called `class`,
`attributes`, `functions`, `instances` or `memory`: one of its own would hide the one reflection gives
([reflection.md](reflection.md)). `class` written bare inside a function is the instance's own `Class`.

## A misnamed file or folder is renamed

Every file and folder is named in `snake_case` (`tool_helper.spite`, `bad_folder/`). When a file or folder of the
program has another name with one right spelling, the compiler renames it on the disk, rewrites every `load` that
names it, says so, and compiles again:

    ToolHelper.spite: fixed: 'ToolHelper.spite' was not named in snake_case, every file is lowercase words joined by '_'; renamed it 'tool_helper.spite'
    BadFolder: fixed: the folder 'BadFolder' was not named in snake_case, every folder is lowercase words joined by '_'; renamed it 'bad_folder'
    game.spite:5: fixed: 'load "Engine-Plugin"' named the folder 'Engine-Plugin', which is renamed 'engine_plugin'; changed it to 'load "engine_plugin"' (in Game.Game)

The right spelling is the name's `snake_case()` ([standard_library.md](standard_library.md#snake-camel-and-pascal-case)),
its words in lowercase, joined by one `_`: `ToolHelper`, `toolHelper`, `tool-helper`,
`tool helper`, `tool.helper`, `tool__helper` and `tool_helper_` are all `tool_helper`. A class name needs nothing,
since `ToolHelper` names `tool_helper.spite` either way, and only the last folder of a `load` is read as a root, so
only that last segment is rewritten. The renames are done together with every other fix of that compile, once
every class is read, so a compile that stops earlier renames nothing.

Capitals in a row are one word ([below](#capitals-in-a-row-are-one-word)), so `HTTPHelper.spite` is renamed
`http_helper.spite`, and a `snake_case` name that spells such a word one letter at a time is renamed too:

    x_y_plot.spite: fixed: 'x_y_plot.spite' names the class 'XYPlot', which is 'xy_plot' in snake_case, since capitals in a row are one word; renamed it 'xy_plot.spite'

The name stays an error, `'2kit.spite' is not named in snake_case: ...`
or `the folder 'BadFolder' is not named in snake_case: ...`, when the compiler cannot know the rename is right:

- the right spelling is still not `snake_case` (`2kit`);
- something already has the new name in that folder, compared without case, since a Windows disk does not tell
  `Bad_Folder` from `bad_folder`;
- it is not the program's own: a folder outside the program's folder, the standard library, a pinned copy or
  anything under `.spite/`, or the compiler's own tree;
- a file it holds is never fixed (a generated class);
- a `load` that cannot be rewritten names it: one in a file the compiler never fixes, or one whose path only runs
  through the folder (`load "BadFolder/inner"`, `load "BadFolder/.."`), since a `load` names one folder by its last
  segment.

The program's own folder, the one being compiled, is never renamed.

## Capitals in a row are one word

`XYPlot` is the words `xy` and `plot`, and `HTTPHelper` is `http` and `helper`: capitals in a row are one word, and
the capital in front of a lowercase letter starts the next. So the file of `XYPlot` is `xy_plot.spite`, and writing
`XYPlot` or `XyPlot` names the class of `xy_plot.spite`, which the compiler calls `XyPlot`, its file's name in
`pascal_case()`. The rule is the library's `snake_case()`, which anyone can call
([standard_library.md](standard_library.md#snake-camel-and-pascal-case)): `"XYPlot".snake_case()` is `"xy_plot"`.

```gdscript title=capitals_in_a_row/capitals_in_a_row.spite entry
var console = Console()

func CapitalsInARow() {
    var name = "XYPlot"
    var words = name.snake_case()
    console.print(words)
}
```
```output
xy_plot
```

## A folder is a class

A folder is a class too, and the file inside it named like the folder is that class's own file:
`framework/framework.spite` is the class `Framework`, and `framework/component.spite` is `Framework.Component`, a class
nested in it. A folder with no such file is a plain empty class of its name, made by the compiler, so `Pack.Widgets`
is a class whether or not `pack/widgets/widgets.spite` exists; constructing it makes an object with nothing in it.
Nesting is naming only: a nested class holds no object of the class around it, reads none of its attributes, and a
private name stays private to the class that writes it.

Inside a class, the names of every class around it are reached by their bare name: in `framework/button.spite`,
`Component` is `Framework.Component`, and `Shade` is the enum `framework/framework.spite` declares. From anywhere else
they are written through the class, `Framework.Component` and `Framework.Shade`, never through the folder twice.

```gdscript title=folder_class/framework/framework.spite
enum Shade {
    'light'
    'dark'
}
```
```gdscript title=folder_class/framework/component.spite
var name = "component"
```
```gdscript title=folder_class/framework/button.spite
var shade: Shade = 'light'

func label(): String {
    var component = Component()
    return "{component.name} button"
}
```
```gdscript title=folder_class/folder_class.spite entry
var console = Console()

func FolderClass() {
    var button = Framework.Button()
    var label = button.label()
    var shade: Framework.Shade = 'dark'
    button.shade = shade
    console.print(label, button.shade)
}
```
```output
component button dark
```

A class holds one member of each name: its attributes, functions, enums, unions, types and nested classes share
one set of names, so an `enum Component` in `framework/framework.spite` beside `framework/component.spite` is an
error naming both. Case keeps most apart: `Framework.name` is an attribute, `Framework.Name` a class or a type.

The language's own names live in the standard library's root class `Spite`, which every class falls back to after
its own names and those of the classes around it: `Nothing` is declared there, written plainly anywhere, and a name
of your own cannot hide it.

A path written the old way, naming a folder and then its own file, is rewritten by the compiler
([style.md](style.md#the-compiler-fixes-what-has-one-fix)):

```
game.spite:4: fixed: 'Framework.Framework.Component' names 'Framework' twice, and a folder is its own class: wrote 'Framework.Component'
```

The program's entry class is the program's root: `game/game.spite` is `Game`, and every other class of the program
is nested in it, `game/ui/ui.spite` is `Game.Ui` and `game/bunda/cu.spite` is `Game.Bunda.Cu`. Nothing is written
with that prefix: a bare name looks from the inside out, so `Game.Bunda.Cu` writes `String`, `Player` and `Ui`
plainly. Every loaded folder is a root class of its own too: `kal/kal.spite` is `Kal` and `kal/physics.spite` is
`Kal.Physics`, and a loaded folder with no file of its own gets an implied class of its name, as any folder does
(`load "package"` holding `package/engine/` makes `Package.Engine`), so its classes are reached as `Engine` or
`Package.Engine` wherever nothing nearer has that name ([packages.md](packages.md)). The standard library's folders
make no root class: every class of the library is nested in `Spite` (`Spite.String`), which every name reaches last,
so `String` is the library's wherever nothing nearer is called `String`
([packages.md](packages.md#the-spite-class-holds-the-library)). A file of the program stays in the program's root
(`game/world.spite` is `Game.World`) and never reopens a loaded folder's `World`, and the same holds for a file or
folder named like a class of the standard library: `game/string.spite` is `Game.String`, a class of the program that
hides the library's `String` inside `game/`, and so is a `game/spite/` folder, which the compiler moves beside the
program. The library is reopened only from a loaded `spite/` folder, the one beside the program's folder
(`spite/string.spite` with `load "../spite"` reopens `String`, [below](#reopening-a-class)), since every root reaches
one shared library.

## What a file holds

A file contains only declarations, in this order:

1. a `singleton` line, when the class has one instance ([below](#singletons));
2. `generic $name` lines, one per codegen value a caller supplies, each optionally constrained by a `type`
   (`generic $name: Printable`, [metaprogramming.md](metaprogramming.md#generics-and-codegen-values-));
3. `enum`, `union` and `type` declarations, which belong to the class: plain `Job` inside it, `Player.Job`
   everywhere else ([packages.md](packages.md)). An enum always lives inside the class that uses it: a file
   holding nothing but an enum, a union or a type of its own name is an error; a union or a type is declared in
   the class that consumes it, other classes name it through that class (`Shelter.Pet`, [below](#naming-another-classs-union-or-type)),
   and one that two classes of a folder declare moves to the folder's class
   ([below](#a-union-or-type-two-classes-declare)). Other classes give an enum's values by their short form
   (`'mage'`) and write `Player.Job` only where a variable must hold one;
4. `var` declarations, the attributes, in three groups: those holding a singleton (`var console = Console()`), then
   public ones, then private ones (`_name`), with one blank line between two groups and none inside one;
5. the constructor;
6. the other `func`s: public ones, then private ones.

A file of yours out of that order is put back in order by the compiler, which says so with a `fixed:` line, and so is
a file of your repository the program loads from past its folder; one outside your repository (the library, a
package, another repository) is never refused over its order, since only its own compile can put it back
([packages.md](packages.md#a-file-of-the-programs-repository-is-grouped-by-its-compile)).
There are **no file-level statements**: no loop, `if` or call outside a function. Move the statement into a
function, or into the constructor:

```gdscript title=file_scope_error/file_scope_error.spite entry error
var console = Console()

console.print("not allowed")

func FileScopeError() {
    console.print("a statement inside a function is fine")
}
```
```diagnostic
a file holds declarations and nothing else
```

A whole file in order, with a codegen value, an enum and a `type`:

```gdscript title=ordered_file/inventory.spite
generic $item_type

enum Sorting {
    'by_name'
    'by_count'
}

type Counted {
    count: Integer
}

var items = List<$item_type>()
var sorting: Sorting = 'by_name'

func add(item: $item_type) {
    items.append(item)
}

func total(): Integer {
    return items.sum_count()
}
```
```gdscript title=ordered_file/crate.spite
var count: Integer

func Crate(new_count: Integer) {
    count = new_count
}
```
```gdscript title=ordered_file/ordered_file.spite entry
var console = Console()

func OrderedFile() {
    var inventory = Inventory<Crate>()
    var small_crate = Crate(3)
    inventory.add(small_crate)
    var large_crate = Crate(4)
    inventory.add(large_crate)
    var total = inventory.total()
    console.print(total, inventory.sorting)
}
```
```output
7 by_name
```

### An attribute takes the type of its default

An attribute whose type is not written takes it from its default, read from the signatures the default calls, as a
local's is: a literal, a list or dictionary literal, a constructor, a function of a class (`var full =
Thing.Full()` is what `Full` declares it answers), another attribute above it (`var copy = _source`), a member read
(`var folder = class.source_files`), a `[ ]` read, a comparison, arithmetic on two values of one type, and a chain of
calls on any of those whose functions declare their answer types. With `func size(given: Integer): Thing`,
`var base = Thing().size(2).size(3)` is a `Thing`, and `var texture = _source.with_layer("a").texture()` is what
`texture()` answers. A type is read wherever the attribute is
read, a tag's prop included. A literal's type is the library's whatever the class is named: `var amount = 0.5` in a
class `Uniform.Float` is a `Spite.Float`, not the class itself. A constructor of a generic class left without its
`<...>` takes them from its arguments, as in a local: `var still = Vector3(0.0, 0.0, 0.0)` is a `Vector3<Float>`.

A default whose type depends on its own attribute's type has no type to read, and the error names the circle:

```diagnostic
the type of '_first' is not written, and its value reads its own type (_first -> _second -> _first): write it, 'var _first: Type = ...'
```

A default whose answer is nothing or only `null` (`var base = Thing().reset()` with a `reset()` that answers nothing)
needs its type written too:

```diagnostic
the type of 'base' is not written, and its value is not one the compiler reads before the functions: write it, 'var base: Type = ...'
```

### Naming another class's union or type

A union or a `type` belongs to the class that declares it, and another class names it through that class, as it
names an enum: `Shelter.Pet` from a class of the same folder, `Zoo.Shelter.Pet` from anywhere
else, and plain `Pet` from a class nested in `Shelter`. Naming it shares the declaration, not a value at run time: each use is still compiled
for the classes that actually reach it, so a function taking `Shelter.Pet` compiles as one taking a copy declared in
its own class would.

```gdscript title=named_through_its_class/shelter.spite
union Pet {
    Cat
    Dog
}

var taken = List<String>()

func take(pet: Pet) {
    var name = pet.name()
    taken.append(name)
}
```
```gdscript title=named_through_its_class/cat.spite
func name(): String {
    return "cat"
}
```
```gdscript title=named_through_its_class/dog.spite
func name(): String {
    return "dog"
}
```
```gdscript title=named_through_its_class/named_through_its_class.spite entry
var console = Console()

func NamedThroughItsClass() {
    var shelter = Shelter()
    var cat = Cat()
    var pet: Shelter.Pet = cat
    shelter.take(pet)
    var name = named(pet)
    var taken = shelter.taken.count()
    console.print(name, taken)
}

func named(pet: Shelter.Pet): String {
    return pet.name()
}
```
```output
cat 1
```

The plain name stays the declaring class's own. Written bare in another class it is an error naming the path to
write: `'Pet' is declared by the class 'Shelter' and belongs to it: outside that class, name it through the class,
'Shelter.Pet'`. Each class used to declare its own copy of a union or type it took from another class, and naming
another class's was an error; that rule is gone, and a copy declared alike is now moved away as a repeat (below).

### A union or type two classes declare

Declare a union or a `type` in the class that takes, holds or switches on it, and leave it there. When two classes
of one folder declare the same union, with the same name and the same members (in any order), the compiler
moves it for you: it goes to the folder's class, its file named like the folder (`bunda/bunda.spite`, the class
`Bunda`), it creates that file if the folder has none, and every class inside the folder names the union plainly,
`Snack`, as before. Each move is a `fixed:` line.
A union declared by classes in different folders goes to the lowest folder that holds every copy, and a class
outside it names it through that folder's class like any other class's, `Bunda.Pet`. Only the same name
with the same content counts: the same members under another name are another union, since they may mean another
thing, and a union with fewer members is a different one too. A `type` moves the same way: two classes of one
folder declaring a `type` of one name, with the same fields and functions of the same types (in any order),
share one in the folder's class.

Nothing moves between the program, a package and the library; each keeps its own. The compiler refuses, with
every declaring class named, what it cannot move: two different unions of one name landing in one class, a
name that already means a class there (a union `Bunda` repeated inside `bunda/`), a landing class that is generic,
a copy in files the compiler does not write (the library, a pinned package, or any package loaded by the leading `load`
lines of the entry function, which count as library: a pair of classes in one of those that repeats a union is told to
move it by hand), and a root class whose new file
would take a name its folder already reaches. The fix for the refusal is a rename or moving the union by hand.

## Constructors

A function named exactly like its class is the constructor:

```gdscript title=person_basics/person.spite
var age: Integer

func Person(new_age: Integer) {
    age = new_age
}
```
```gdscript title=person_basics/person_basics.spite entry
var console = Console()

func PersonBasics() {
    var person = Person(30)
    console.print("age", person.age)
}
```
```output
age 30
```

A class with no constructor is made from its defaults with `Member()`, and an empty one is removed, because it
says nothing. A generic class needs no constructor either:

```gdscript title=team_roster/member.spite
var name = "unnamed"
var level = 1
```
```gdscript title=team_roster/team_roster.spite entry
var console = Console()

func TeamRoster() {
    var members = List<Member>()
    var first_member = Member()
    members.append(first_member)
    var second_member = Member()
    members.append(second_member)
    var members_count = members.count()
    console.print("count", members_count)
    crash members.count() == 2
    console.print("first name", members[0].name, "level", members[0].level)
}
```
```output
count 2
first name unnamed level 1
```

```gdscript title=empty_constructor_error/holder.spite
var held = 0

func Holder() { }
```
```gdscript title=empty_constructor_error/empty_constructor_error.spite entry
var console = Console()

func EmptyConstructorError() {
    var holder = Holder()
    console.print(holder.held)
}
```

The compiler deletes it: `fixed: 'Holder' had an empty constructor, and a class without one is made from its
defaults; removed it`. A constructor that takes parameters and does nothing with them stays the error, `'Holder'
has an empty constructor: delete it`.

Every `var` is written with its default, so an object made with no arguments is already complete: a fresh
`Member()` has every field at its declared default. There is no `null` for anything but a `T?`
([failure.md](failure.md)). A constructor is setup, not logic: `fallback` is not allowed in one, and `crash` is how
it says something is a bug ([failure.md](failure.md#fallback-is-not-allowed-in-a-constructor)). There is no `new`:
`Person(30)` makes one.

### An attribute the constructor fills has no default

An attribute the constructor gives a value on every path is declared with its type and no default, below the
attributes that have one, so it sits next to the constructor that fills it:

```spite
var score = 0
var target: Pet

func Hunt(given: Pet) {
    target = given
}
```

Every path of the constructor gives it a value before it ends: one on each side of an `if`, or before a `return`.
A path that leaves it without one is an error that names the attribute and the path:

```diagnostic
the attribute 'target' has no default, so the constructor gives it its value, but the 'if' at line 5 gives it one on one side only: give it a value on every path of the constructor, or write a default
```

Nothing reads it before then. A line of the constructor that reads it before giving it its value, a call to a
function of the class that uses it, or `this` handed out before it has one is an error naming the line:

```diagnostic
the attribute 'target' has no default, so the constructor gives it its value, but line 5 calls 'described', which uses it, before it has one: give it its value before anything reads it, or write a default
```

The defaults run before the constructor, so a default that reads it, directly or through a function, is an error
too: `the default of 'label' reads 'target', which has no default: the defaults run before the constructor gives
'target' its value, so give 'label' a default that does not read 'target' and set it in the constructor`.

A default that only names a function of its object, a function value, reads nothing: nothing calls it while the
defaults run, so it may name a function that reads an attribute the constructor fills:

```gdscript title=default_names_a_function/holder.spite
var console = Console()

var act: Function<Nothing> = rest
var name: String

func Holder(given: String) {
    name = given
}

func rest() {
    console.print(name, "rests")
}
```
```gdscript title=default_names_a_function/default_names_a_function.spite entry
func DefaultNamesAFunction() {
    var holder = Holder("ivy")
    holder.act()
}
```
```output
ivy rests
```

What calls it reads what the function reads: a later default calling `act()`, directly or through a function, or
handing `act` on, and a line of the constructor calling it before `name` has its value, are the errors above.

When a later file reopens the class and replaces its constructor, that constructor is the one that builds every
object, so it gives a value to every attribute without a default, whichever file declares it; one it leaves
without a value is the same error, saying `the class is built by the constructor in another of its files`.
When the program's file reopens a class of the standard library, such as its own `class Volume`, and its
constructor leaves one of the library's attributes without a value, the error is placed at that constructor in the
program's file and names the library's declaration as its second place: `the attribute 'name' has no default, so
the constructor gives it its value, but the attribute is declared at spite_standard_library://common/spite/volume.spite:3
and the class is built by this constructor, where the constructor never gives it one`.
`JsonReader` and `BinaryReader` make the object with its constructor without parameters before they fill it, and
refuse a class whose constructor takes arguments, so they never leave such an attribute without a value either.

Inside its group (singletons, public, private), an attribute without a default written above one with a default
is moved below it (a `fixed:` line), since a file is ordered: the singleton line, generic lines, enums, unions,
types, variables holding singletons, public variables, private variables (each with a default before those without
one), the constructor, conversions, presets, public functions, then private functions. In a generic class this is
how an attribute of `$held_type` is declared, `var held: $held_type`, whatever type is given.

#### A class of a fixed layout keeps its order

The standard library's `Buffer`, `ForeignCallback` and `Spite` reflection classes are laid out in memory in the
order their attributes are written, and the compiler builds and reads them by that layout. Their attributes stay
where they are written: one without a default may sit above one with a default, a private one above a public one,
and nothing moves them or the blank lines between them. Their functions are ordered like any class's.

### A default the constructor replaces is removed

A default the constructor always replaces before anything reads it is removed, and the attribute is declared with
no default instead (a `fixed:` line):

```spite
var values = List<Integer>()

func Holder(start: Integer) {
    values = List<Integer>()
    values.append(start)
}
```
```output
fixed: the default of 'values' was made and then replaced by the constructor on every path; removed it, 'var values: List<Integer>'
```

It applies when the default makes nothing else (a number, a text, `true`, `false`, an enum value, `null` for a `T?`,
or an empty `List` or `Dictionary`), no other default reads it, directly or through a function of its object it
calls or names, and the constructor assigns it among its first plain assignments,
before any statement that reads it, names `this` or calls a function of its own class. A default whose making can
do more, such as `Pet()`, stays and runs as written; write the attribute without a default yourself when the
constructor fills it.

### Defaults are given in the order their reads need

The compiler gives the attributes their defaults in the order their reads need, not the order they are written: a
default that reads or writes another attribute, directly or through a function of its object it calls, runs after
that attribute's own default. So the file stays grouped for reading (singletons, public, private) and a public
default may read a private attribute declared below it; nothing is moved and nothing is refused for the order.
Defaults that need nothing from each other run in the order they are written:

```gdscript title=default_order/default_order.spite entry
var console = Console()

var tripled: Integer = _hundred * 3

var _hundred = 100

func DefaultOrder() {
    console.print(tripled)
}
```
```output
300
```

A write counts the same way. Here `start()` sets `_ready`, so `_ready` is given its default `false` first and the
write in `started`'s default comes after it, instead of being undone by it:

```gdscript title=default_write_order/default_write_order.spite entry
var console = Console()

var started: Boolean = start()

var _ready = false

func DefaultWriteOrder() {
    console.print(started, _ready)
}

func start(): Boolean {
    _ready = true
    return true
}
```
```output
true true
```

The same holds across the files of a reopened class and for a default in a file the compiler never rewrites: the
order is the compiler's, decided on every compile, so a normal, a `--development` and a kept-slot build read the
same values. The singletons the defaults make are made in that order too, and destroyed newest first
([below](#singletons)).

When no order can work it is an error. Defaults that read or write each other in a circle, or a default reading or
writing its own attribute, could never run:

```gdscript title=default_circle/default_circle.spite entry error
var console = Console()

var _first: Integer = _second + 1
var _second: Integer = _first + 1

func DefaultCircle() {
    console.print(_first, _second)
}
```
```diagnostic
the default of '_first' reads '_second', whose default reads '_first': the defaults are given in the order their reads need, and these need each other in a circle, so none of them can come first: give one of them a default that reads or writes none of the others
```

The words say `writes` where the default only writes the attribute: `the default of 'started' writes '_ready',
whose default reads 'started': ...` for a circle through a write, and `the default of '_count' writes '_count'
itself, and '_count' has no value until its default is done: give it a default that does not write it` for a
default whose function sets its own attribute, a write its default would undo.

There is one function per name. A file declaring a name twice is an error, `'DuplicateFunction' declares 'twice'
twice: a later file may reopen a class and replace a declaration, but one file declares each name once`, and there
is no overloading: an argument is cast to the parameter's type instead
([functions_and_operators.md](functions_and_operators.md)).

### A constructed object is kept and used

A constructed object is kept and used. A constructor call written as a statement of its own, `Report(text)`,
makes an object and throws it away. The construction was the whole point, so it is an error saying to write a
function instead. `Box(3)` on a line of its own is the same error. An object stored in a variable that
nothing reads is already the unused-name error, and a singleton is exempt, since it is bound as an attribute:

```gdscript title=dropped_report/report.spite
var console = Console()

func Report(text: String) {
    console.print("report: {text}")
}
```
```gdscript title=dropped_report/dropped_report.spite entry error
func DroppedReport() {
    Report("the door opens")
}
```
```diagnostic
'Report("the door opens")' makes a 'Report' and drops it: a constructed object must be kept and used, so a class whose construction is the whole point should be a function instead
```

### Objects that make each other in a circle

A default runs every time its object is made, and so does every line of a constructor up to its first `if`, `while`,
`switch`, `return`, `fallback` or `crash`. When those make objects that come back round to the first one, making any
of them never ends, so it is an error at the line that begins the circle, naming every class on it:

```gdscript title=making_circle/flow.spite
var grid = Grid()

func grid_name(): String {
    return grid.name
}
```
```gdscript title=making_circle/grid.spite
var name = "grid"
var flow = Flow()

func flow_grid_name(): String {
    return flow.grid_name()
}
```
```gdscript title=making_circle/making_circle.spite entry error
var console = Console()

func MakingCircle() {
    var flow = Flow()
    var name = flow.grid_name()
    console.print(name)
}
```
```diagnostic
'MakingCircle.Flow' makes 'MakingCircle.Grid', which makes 'MakingCircle.Flow': objects that make each other in a circle never finish being made, so one of them has to be handed in through a constructor or made only where it is needed
```

A circle is followed through a constructor's lines the same way (`chicken = Chicken()` in `Egg()`, whose default is
`var egg = Egg()`), and one class whose default makes itself is a circle of one. It is not a circle when something
can stop it: a default left `null` (`var grid: Grid? = null`, set later), a making under an `if` (a `Branch` that
makes a smaller `Branch` while levels are left), or an object handed in through a constructor instead of made. A
circle through a singleton is the singleton's error ([below](#singletons)).

## Constructors, conversions and presets

A class is built in three ways, and each has a fixed shape so it can't be mistaken for another:

| Kind | Shape | Who calls it |
|---|---|---|
| **constructor** | named after the class, no return type, fills `this` | the program: `Meters(42195)` |
| **conversion** | named after the class, one parameter named `from`, returns its class's `?` | the compiler, wherever a value of the `from` type meets the class |
| **preset** | a PascalCase name of its own, no parameters, returns exactly the class | the program: `Meters.Marathon()` |

```gdscript title=distances/meters.spite
var amount: Integer

func Meters(starting_amount: Integer) {
    amount = starting_amount
}

func Meters(from: String): Meters? {
    var read: Integer? = from
    fallback read
    return Meters(read)
}

func Marathon(): Meters {
    return Meters(42195)
}
```
```gdscript title=distances/distances.spite entry
var console = Console()

func Distances() {
    var run = Meters.Marathon()
    console.print(run.amount)
    var walked: Meters = "1200"
    console.print(walked.amount)
}
```
```output
42195
1200
```

**A conversion** lives in the class it builds, so `String` knows nothing of `Meters`, `IpAddress` or `Color`. It
always answers its class's `?`, and one written without it is a compile error: `Meters(from: String): Meters?` answers
`null` for text that isn't a number, and the caller narrows it. A literal needs no narrowing: `var walked: Meters = "1200"` is read while compiling, and
`var walked: Meters = "far"` is a compile error (`the literal "far" does not convert: 'Meters(from: String)' answers null
for it`). Text held in a local, or with a hole in it, is read at run time. A conversion that does more than work out its
answer (it prints, reads the system, changes a singleton) always runs at run time, literal or not, and stays a `T?`. A
conversion with no `null` path needs no narrowing. A class has at most one conversion from each type. It is never
called by name: where a `String` is given and a `Meters?` is wanted, the compiler calls it, and writing the call
yourself is not kept. `var walked: Meters? = Meters("1200")` is rewritten to `var walked: Meters? = "1200"` with
`fixed: 'Meters("1200")' is what writing '"1200"' here already does, since its place casts it; wrote '"1200"'`, and
`var walked = Meters("1200")`, where nothing wants a `Meters`, asks for a place that does, `var converted: Meters? =
"1200"`. The same holds for numbers and enums: `Float(count)` and `Mood(text)` are written `count` and `text` where a
`Float` or a `Mood?` is wanted. An enum or a union declared in a class gets its conversions in that class, named by the type
alone (`func Job(from: String): Job?`). Text already converts to an enum by its values with nothing written. A
generic class names its filled self in a conversion, `func Wrapper(from: $held): Wrapper<$held>?`, and the compiler
calls it wherever a value of the filled type meets that copy (`var wrapped: Wrapper<Integer> = 5`).

**A preset** names a special value of its class: `Float.Pi()`, `Integer.Largest()`. It builds a fresh
value on each call, so nobody can change a shared one. Its body is a single `return` of literals (`null` among them),
other presets or a constructor call on literals: it does no work but building. The compiler folds a preset into one
value made while compiling only when the constructor it calls reads nothing; one whose constructor reads the system
runs at each call. `Random.Unpredictable()` is `return Random(null)`, and `Random`'s constructor seeds itself from
`SecureRandom` when given `null`, so each call answers a different generator.

A conversion and a preset answer with `return` and never assign `this`. Only these three shapes build a class.

## Singletons

A file whose first line is `singleton` has one instance: calling its constructor anywhere answers that same
instance, made the first time it is asked for (one instance *per argument values* when the constructor takes
arguments, [below](#one-instance-per-argument-values)). `Console`, `Program`,
`Environment`, `Build`, `Clock` and the system libraries (`Windows.Kernel32`, `Linux.Kernel`, ...) are singletons; `File`, `Directory` and `Process` are not, since
several may exist at once.

```gdscript title=singleton_basics/scoreboard.spite
singleton

var points = 0

func score(amount: Integer) {
    points = points + amount
}
```
```gdscript title=singleton_basics/singleton_basics.spite entry
var console = Console()
var home = Scoreboard()
var away = Scoreboard()

func SingletonBasics() {
    home.score(2)
    away.score(3)
    var is_singleton = Scoreboard.is_singleton
    console.print(home.points, home == away, is_singleton)
}
```
```output
5 true true
```

Call sites never change: `var console = Console()` reads the same whether or not the class is a singleton, and
the class file is where that is said. `.is_singleton` is answered by `Class` for every class, from the
line. A `func is_singleton()` that returns `true` in a class of your own is removed and `singleton` written as
the file's first line, with a `fixed:` line, and declaring it in a reopening of `Class` (`spite/class.spite`) is an error too,
since a reopening cannot replace a reflection function ([packages.md](packages.md#the-spite-class-is-reserved)).
A later file may reopen a class and add the `singleton` line, and the class is then a singleton everywhere.

A singleton lives until the program ends, and its `drop()` runs then, newest singleton first, so a `drop()` may
use any singleton its class keeps in an attribute. A singleton counts as made when its constructor finishes, so the
ones its attributes make are made before it and outlive it. At exit the calls a frame loop started finish first,
the output is flushed, and the singletons are destroyed; a `DynamicLibrary` closes when the object holding it goes,
after that object's `drop()`, so a `drop()` may call a library it keeps. A `drop()` that fetches a singleton made after its own, which is already gone, halts
with `spite: a drop() at exit used the singleton Archive after it was destroyed`, and says to keep that singleton
in an attribute of the one whose `drop()` uses it. A native fault's report is the one exception: it uses the
ordinary `Console`, and a fault after `Console`'s turn makes it again to print its `spite.fault` line
([failure.md](failure.md#what-a-native-fault-reports)). A singleton first made inside a `drop()` is destroyed right after
that `drop()`. A singleton is destroyed at its turn whatever still points at it: its `drop()` runs and what it holds
is let go, so a leaked object that still points at one does not keep it alive, and a `--debug-memory` build still
reports the leaked object. Its memory goes back only after the last collection at exit, so an object freed after its
turn (a cycle of objects a destroyed singleton held, which that collection frees) still finds it: its numbers as they
were and its other attributes `null`. A singleton
that holds nothing (no attributes the compiler cannot fold, no `drop()`) is one static object in a production build, and
in an inspectable build an ordinary one that may be made again if something destroyed after it still asks for it, so
it never halts with the message above. Nothing is read from or written to freed memory either way. What one costs at run time is a static slot, filled the first
time it is asked for: fetching it is one load, it is never reference counted, and a program never pays for a
singleton it does not reach ([optimizations.md](optimizations.md#a-singleton-is-made-on-first-use-by-a-function-of-its-own)).
Work the compiler runs at once never shares a singleton one of them writes, so a singleton needs nothing written
for threads ([concurrency.md](concurrency.md#no-lock-to-write)). The sections below
give the rest.

### One instance per argument values

**A singleton constructed with different argument values is a different instance**. `Singleton(1)` and
`Singleton(2)` are two objects; `Singleton(1)` asked for again, anywhere in the program, is the first one. So a
singleton is not "one object of this class" but "one object per value of its arguments": the arguments are the
instance's name. Two bindings with the same values are the same object, and a write through one is seen through
the other; bindings with different values share nothing but the class.

```gdscript title=radio/channel.spite
singleton

var messages = List<String>()
var number: Integer

func Channel(channel_number: Integer) {
    number = channel_number
}
```
```gdscript title=radio/radio.spite entry
var console = Console()
var news = Channel(1)
var music = Channel(2)
var news_again = Channel(1)

func Radio() {
    news.messages.append("storm tonight")
    music.messages.append("song")
    news_again.messages.append("roads closed")
    var news_count = news.messages.count()
    var music_count = music.messages.count()
    var music_number = music.number
    console.print(news == news_again, news == music, news_count, music_count, music_number)
}
```
```output
true false 2 1 2
```

`news` and `news_again` are one channel, so both messages land in it; `music` is a second channel with its own
list. The constructor runs once per argument values, the first time those values are asked for, and each instance
lives until the program ends like any singleton.

**The arguments are literals** the compiler reads while compiling: strings, numbers (a leading minus
included, decimals too), `true`, `false` and enum values. Each distinct argument list is its own instance, made once and found
again without looking anything up at run time. Anything else is an error that names the rule:
`var registry = Registry(starting_name)` is "'starting_name' is not a literal: a singleton's arguments are literals
the compiler reads, because each distinct argument list is its own instance of 'Registry', made the first time it
is asked for".

Only a generic class takes a type in `<>`. An enum, a union, a `type`, a number or a codegen value written with one has
one fix, so the compiler removes the `<...>`: `var phase: Phase<Integer> = 'idle'` prints "fixed: 'Phase' is not a
generic class, so it takes no type in '<>'; wrote 'Phase' alone", and `$held<Integer>` inside a generic class becomes
`$held` the same way. In a file the compiler does not rewrite it stays the error "... : write 'Phase' alone".

A singleton with `generic` lines has one instance per set of codegen values: `Column<Health>()` is the same object
everywhere, and `Column<Label>()` is a second one. This is what per-type storage is written with.

```gdscript title=generic_singleton/column.spite
singleton

generic $component_type

var values = List<$component_type>()
```
```gdscript title=generic_singleton/generic_singleton.spite entry
var console = Console()
var numbers = Column<Integer>()
var again = Column<Integer>()
var words = Column<String>()

func GenericSingleton() {
    numbers.values.append(1)
    again.values.append(2)
    var number_count = again.values.count()
    var word_count = words.values.count()
    console.print(numbers == again, number_count, word_count)
}
```
```output
true 2 0
```

A singleton is bound once, as an attribute beside the others, and used through that name, so every singleton a
class uses is visible at the top of its file. A binding written as a local inside a function is moved there for you
(`fixed: 'Build()' is a singleton, and was bound here as a local; bound it once beside the attributes, 'var build =
Build()'`), unless its name is taken by something else, which stays the error `'Build' is a singleton, bound here as
a local: bind it once beside the attributes`. The one exception is a class that is a
value, `String`, the numbers, `List`, `Dictionary` and `Buffer`: an attribute there would be carried by every text, list or buffer,
so a function you add to one of them binds the singleton as a local `var`. It is made the first time that `var`
runs, like any singleton the first time it is asked for, and every later run of the line finds the same one. A generic singleton whose codegen values come from the
function's own metaprogramming (`Query<argument.class>()`) stays a local too, since no attribute can name that type.

Reading or calling a member on the constructor call itself, passing it (`greet(Console())`), returning it,
assigning it, using it in an operation, writing it as a statement of its own (a bare `Console()`) or storing it
anywhere but a `var` of its own has one fix, so the compiler makes it: it binds the singleton once beside the
attributes, named for its class in snake_case (`var console = Console()`), and uses that name in place of the call.
A generic singleton such as `Column<Health>()` is bound the same way (`var column = Column<Health>()`). When the name
is already taken by something else (another attribute, a function, a parameter or a local of the class), it stays
an error naming the binding to write, in a function nothing calls too. A binding nothing reads is an error everywhere, a loaded package included: `the attribute 'world' is never
read: remove it`.

```gdscript title=singleton_inline_error/singleton_inline_error.spite entry
var console = Console()

func SingletonInlineError() {
    console.print("built for {Build().target_operating_system}")
}
```
```diagnostic
fixed: 'Build()' is a singleton, and was made here; bound it once beside the attributes, 'var build = Build()', and used 'build'
```

Singletons may bind each other in a circle, `var grid = Grid()` in the singleton `Flow` and `var flow = Flow()` in the
singleton `Grid`, as long as none of them reads the other while it is being made. Whichever is asked for first is
made first; when its defaults reach the other, that one is made and binds the first as it is so far, and the first
then finishes. The same holds through a generic singleton or an ordinary object whose attributes bind one, and through
an attribute given a literal its class is made from (`var home: Path = "home"` makes a `Path`). What
counts as reading is any use of the attribute that closes the circle in a default or a constructor, directly or
through a function of the class they call; a circle where one of them reads is refused at the attribute that begins
it, since that read would see an object only half made: `singleton 'World' binds 'Column<Entity>', which binds
'World': singletons initialise each other in a circle, so one of them has to reach the other some other way`.
("makes" replaces "binds" where the link is an ordinary object.) Read the other later, in a function called once
both are made. A circle only a constructor body closes is not followed at compile time; it halts the program when
it runs, naming the singletons, as `spite: singleton 'Registry' binds 'Catalog', which binds 'Registry': singletons
initialise each other in a circle`; one singleton reaching itself that way reads `singleton 'Solo' binds 'Solo'`. The
fix is to bind one of them in the class that uses both, or to reach it some other way. A program that starts threads still
makes a singleton once, whichever thread asks first.

## Classes are references

A scalar (`Integer`, `Float`, `Boolean`, an enum value) is passed by value, copied at the call site. Everything else
(a class instance, `List<T>`, `Dictionary<Key, Value>`, `String`, a union, an object literal) is a reference: passing one
shares the exact same object, so a function can change it and the caller sees the change. There is nothing
special to write at the call site or in the parameter's type ([memory.md](memory.md)):

```gdscript title=level_up/member.spite
var level = 1
var name: String

func Member(new_name: String) {
    name = new_name
}
```
```gdscript title=level_up/level_up.spite entry
var console = Console()

func LevelUp() {
    var hero = Member("Aria")
    bump_level(hero)
    console.print("name", hero.name, "level", hero.level)
}

func bump_level(member: Member) {
    member.level = member.level + 1
}
```
```output
name Aria level 2
```

Two names can hold the same object, and a change through either shows up through the other. `copy()` makes an
independent object with the same field values when that sharing is not what you want
([memory.md](memory.md#do-call-copydeep_copy-for-an-independent-object)):

```gdscript title=shared_member/member.spite
var level = 1
```
```gdscript title=shared_member/shared_member.spite entry
var console = Console()

func SharedMember() {
    var original = Member()
    var alias = original
    var independent = original.copy()
    alias.level = 5
    independent.level = 9
    console.print("original level", original.level)
    console.print("independent level", independent.level)
}
```
```output
original level 5
independent level 9
```

## `this`

A class reads and calls its own members by name: `level`, `score(2)`. There is no `self.` to write, and writing
`this.level` is rewritten to `level` with a `fixed:` line (unless a local or parameter of the function is named
`level`). What `this` is for, in every class, is handing the instance itself
to something else or returning it:

```gdscript title=this_basics/registry.spite
var names = List<String>()

func record(drink: Drink) {
    names.append(drink.name)
}
```
```gdscript title=this_basics/drink.spite
var name: String

func Drink(new_name: String) {
    name = new_name
}

func join(registry: Registry) {
    registry.record(this)
}
```
```gdscript title=this_basics/this_basics.spite entry
var console = Console()

func ThisBasics() {
    var registry = Registry()
    var tea = Drink("tea")
    tea.join(registry)
    var coffee = Drink("coffee")
    coffee.join(registry)
    var joined_names = registry.names.join(", ")
    console.print(joined_names)
}
```
```output
tea, coffee
```

Inside a function of a number class, `this` is the number itself ([values_and_types.md](values_and_types.md#numbers-are-classes)).
Likewise `class`, written bare inside any function, is the instance's own `Class`
([reflection.md](reflection.md)).

## Printing a class

`console.print` writes each value's `to_string()`, so a class prints once it says how, and printing one that does
not is a compile error naming `to_string`. `console.debug` needs nothing: every class has a `to_debug()` that shows
its name and attributes ([standard_library.md](standard_library.md#console)).

```gdscript title=printing_a_class/lamp.spite
var lit = false
var room: String

func Lamp(starting_room: String) {
    room = starting_room
}

func to_string(): String {
    return "the {room} lamp"
}
```
```gdscript title=printing_a_class/printing_a_class.spite entry
var console = Console()

func PrintingAClass() {
    var lamp = Lamp("hall")
    console.print(lamp)
    console.debug(lamp)
}
```
```output
the hall lamp
Lamp { lit: false, room: "hall" }
```

## Private names

A name starting with `_` is private: it is read, written or called only inside its own class (a reopening of
the class counts as inside), and using it from anywhere else is an error that names the getter when there is
one: `'_hidden' is private to 'Secret': a name starting with '_' is used only inside its own class, and 'hidden'
reads it from outside`. A private function with no getter gets the same error without that last clause, and so does a call
of its name without the `_` from outside, `secret.compute()` for a private `_compute` of the program's own class:
`'compute' is private to 'Secret', as '_compute': ...`. A library class's private functions are no part of the
language, so a call of such a name says the class has no such function, except
[`String`'s `append_code`](standard_library.md#string), which names its private `_append_code` and says to build a
new text. A
private attribute's setter and getter are private too, `_set_open(value)` and `_get_open()`, and a bare `_open`
inside the class goes through them ([functions_and_operators.md](functions_and_operators.md#settergetter-interception)). On a parameter, and only there, the prefix says
instead that the body ignores it on purpose; a private attribute nothing reads is an error like any other, and
no spelling silences it ([style.md](style.md#nothing-unused)).

## Reopening a class

A second file of the same class, in a later loaded root, **reopens** the class instead of colliding with it (a
later root holds it under a folder named like the root it reopens, `mods/package/monster.spite` for
`Package.Monster`, or is itself a folder named like that root, `patches/package/monster.spite` loaded with
`load "patches/package"`):
its functions and attributes replace the earlier ones of the same name and add the rest. The last load wins, with
no error, also between two versions of one package ([packages.md](packages.md#replacing-a-loaded-class)); within
one file each name is declared once. That is how a program
adds settings to `Environment`, a member template to `List`, a function to `Integer`, and how a mod changes a game
([packages.md](packages.md#monkey-patching-mods)). A class of the standard library is reopened from a loaded
`spite/` folder alone, the one beside the program's folder that the entry loads with `load "../spite"`
([packages.md](packages.md#the-spite-folder-beside-the-program)): `spite/integer.spite` there adds to `Integer`,
while `integer.spite` at the program's root is the program's own `Game.Integer`. A call the library's class lacks, when the program has a root file named like it,
says where that file belongs: `an Integer has no attribute or function 'doubled': 'integer.spite' is the program's
own class 'Game.Integer', since a file named like a class of the standard library makes a class of its own; to add
'doubled' to Integer, move that file to '../spite/integer.spite', beside the program's folder, and load that folder with
'load "../spite"'`. A root `environment.spite` or `build.spite` is moved to `../spite/` with a `fixed:` line, and
the `load` added, since its settings would never be read
([programs.md](programs.md#run-time-settings-environment)). The program's entry class is reopened only by a loaded
folder named like the program (`load "fixes/game"` holding `fixes/game/game.spite`), and it cannot declare a `generic`
line, since it is the class that runs.

A reopening sees every function of the class, wherever it is declared, so a local, a parameter or an attribute it
names like one (`var absolute = this * 2` in a reopening of `Integer`) is the same error as in the class's own file.
An attribute replaced this way keeps its type: a reopening changes its default, never its type, however each file
gives it (`var level = 1`, then `var level = "one"`, is `'level' is an Integer where the class first
declares it, and this reopening makes it a String: a reopening replaces an attribute's default, never its type, so
give the new attribute a name of its own`). A function replaced this way keeps what it answers, for the same
reason: the class's other functions call it expecting the first answer (`func level(): Integer`, then
`func level(): String`, is `'level' answers an Integer where the class first declares it, and this reopening makes
it answer a String: a reopening replaces a function's body, never what it answers, so give the new function a name
of its own`), and what it takes: the same parameters, in the same order, with the same names and types (a leading
`_`, which only says the body ignores the parameter, does not count, and an unread one is renamed `_damage` for you)
(`func hit(damage: Integer): Integer`, then `func hit(damage: String): Integer`, is `'hit' takes (damage: Integer)
where the class first declares it, and this reopening makes it take (damage: String): a reopening replaces a
function's body, never what it takes, so give the new function a name of its own`). A replaced constructor keeps its
parameters too (`'Hero' takes (starting_level: Integer) where the class first declares it, and this reopening makes
it take (starting_level: Integer, bonus: Integer): a reopening replaces a constructor's body, never what it takes, so
build the class from another value with a conversion of its own, named 'Hero' with one parameter named 'from'`). Every
class has a constructor: one its first file writes, or `Hero()`, which the compiler makes from the defaults when it
writes none. So a reopening that adds `func Hero(starting_level: Integer)` to a class written without one changes that
constructor (`'Hero' takes nothing where the class first declares it, since its first file writes no constructor and
the compiler makes 'Hero()', and this reopening makes it take (starting_level: Integer): ...`, naming the first file
when it is the library's, `since its first file, spite_standard_library://common/spite/plane.spite, writes no
constructor`), and a reopening that writes `func Hero()` replaces it. A
conversion the class did not have, such as `func Hero(from: String): Hero?`, is new, and a reopening may add it.
These checks run on every reopening, whether or not anything uses the class: the reopening itself is
the mistake, so the error is at the reopening's line. Like the other rules that refuse code that would otherwise
build, they are told once the program is built, after any mistake of a type or a name, except on the program's
reopenings of a library class: those are told before anything is built, since the library's own code built on the
changed declaration would fail in the library's file, and the words name the library's declaration as the second
place (`'name' is a String where the class first declares it, at spite_standard_library://common/spite/volume.spite:3, and
this reopening makes it an Integer: ...`). A reopening may also add the `singleton` line.

Reopening a class of the standard library adds what it lacks; it does not copy what it has. A function that
rewrites the object from two values of its own class, beside the library's `*`, is an error that tells you to write
`target = left * right`: the compiler builds that answer in `target`'s place. A function that only reads the object,
or that takes no other value of its class, stays legal.

## There is no `static`

Other languages need `static` for a function that belongs to the class and not to an instance. In Spite a class is
itself an instance of `Class` ([reflection.md](reflection.md)), so a function that works on the class is an
ordinary member of that class object: `Class` declares it, and the class file overrides it. There is nothing
for a keyword to say, so there is no keyword.

## A class name means one class

A class may not hide another class. If `physics/plugin.spite` (`Physics.Plugin`) sat beside a root
`plugin.spite` (`Plugin`), the name `Plugin` would mean one class inside `Physics` and the other everywhere else,
and a reader would have to work out which one each line reaches. So that is an error naming both, asking for a
clearer name: `the class 'Physics.Plugin' hides the class 'Plugin' (its file): inside 'Physics' the name 'Plugin' would mean
this class, so give one of them a clearer name`. It holds against the classes of a package the program loads, between
two packages. A class of the standard library is the one exception: a class of the program named like it wins
where both are reachable (`game/tcp/connection.spite` is `Game.Tcp.Connection` inside `game/`, and the library's is
`Spite.Tcp.Connection` there), since `Spite` is the namespace every name reaches last
([packages.md](packages.md#the-spite-class-holds-the-library)). Two classes of one name in folders side by side,
`Physics.Plugin` and `Audio.Plugin`, hide nothing, a folder's class with no file of its own hides nothing, and neither does an `enum`, a `union` or a `type` declared inside a class, which is named through that
class.

A folder of a loaded root named like another loaded root, `framework/projectile/` beside a loaded `projectile/`, is
not a class of its own: it reopens that root ([packages.md](packages.md#monkey-patching-mods)), so `Projectile.Spot`
is the class of `framework/projectile/spot.spite`. Written through the root that holds the folder,
`Framework.Projectile.Spot`, the name is the same mistake as hiding, at the line that writes it, with no suggestion:
`the class 'Framework.Projectile' (framework/projectile) hides the class 'Projectile' (projectile): inside
'Framework' the name 'Projectile' would mean this class, so give one of them a clearer name; until then the folder
reopens 'Projectile', a root named like it, and 'Framework.Projectile.Spot' names no class`. A folder meant as a
class of its own gets a name no root has (`framework/missile/`).

A class of your own may be named like a library class: `geometry/vector3.spite` is `Geometry.Vector3`, and the
library's `Vector3` is written `Spite.Vector3` wherever yours is nearer.

Names that all start with the same word say the same thing: `HighBlock`, `HighFunction`, `HighValue` are a
folder written into each name. Make it a folder instead, `high/block.spite` and the rest, and the classes are
`High.Block`, `High.Function` and `High.Value` outside it and `Block`, `Function` and `Value` inside it, where a
reader already knows which folder they are in. Three or more such names in one folder are an error naming the
folder to move them into, listing the first three and `(and 9 more)` for the rest. The shared word must be a whole
word of each name: `Higher` and `Highway` beside `HighBlock` and `HighValue` are not four matches, and two matches
are allowed. A class named for the word alone, `High`, counts as one of them. Only the program's own classes count: a
folder that reopens a library folder (a loaded `spite/function.spite`, adding to `Function`) does not count the
library's `FunctionDeclaration`, and a class reopened there counts once. A folder's own file
(`backend/backend.spite`, the class `Backend`, beside `BackendBlock` and `BackendValue`) does not count: its name
is the folder itself, not a word repeated in it. And name the folder for what it holds: `High` alone does not
say high what.

```gdscript title=own_vector/geometry/vector3.spite
var height = 2.5
```
```gdscript title=own_vector/geometry/meter.spite
var console = Console()

func measure() {
    var mine = Vector3()
    var theirs = Spite.Vector3(1.0, 2.0, 3.0)
    console.print(mine.height)
    console.print(theirs.z)
}
```
```gdscript title=own_vector/own_vector.spite entry
func OwnVector() {
    var meter = Geometry.Meter()
    meter.measure()
}
```
```output
2.5
3
```

---

Next: [Programs](programs.md), the entry file, the standard library every program has, and its settings.
