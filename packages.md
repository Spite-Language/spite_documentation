# Packages, folders, and mods

There are no imports. Every class is named by the folders it sits in, and a program brings in more by loading folders
(an `import "folder"` or `require "folder"` on its own line inside a function is rewritten to `load "folder"` with a
`fixed:` line):

```gdscript
func Game() {
    load "package"
    load "cookie_clicker"
}
```

- The program's own folder is a root like any loaded one: every folder inside it is a class, recursively,
  with no `load` needed ([programs.md](programs.md)). Its entry class is the program's root, so its classes are
  `Game.Engine`, `Game.Ui`, written without the prefix inside the program
  ([classes_and_files.md](classes_and_files.md#a-folder-is-a-class)).
- Every loaded folder is a root class too, named after its folder, and one with no file of its own is an implied class.
  `kal/kal.spite` is the class `Kal` and `kal/physics.spite` is `Kal.Physics`;
  a loaded `package/` with no `package.spite` is an implied class `Package`, as any folder without its own file is
  ([classes_and_files.md](classes_and_files.md#a-folder-is-a-class)). A root's classes are reached through it
  (`Package.Engine.Renderer()`) or by their own name where nothing nearer has it (`Engine.Renderer()`), and every
  folder inside is a class whose own file is the one named like it: `package/engine/physics/body.spite` is
  `Package.Engine.Physics.Body`, and `package/engine/physics/physics.spite` is the class `Package.Engine.Physics`
  itself. A folder with no such file is an empty class of its name. A file and a folder of one name side by side,
  `engine/renderer.spite` beside `engine/renderer/`, would make `Engine.Renderer` two classes in one place, so that is
  an error that says to move the file into the folder. A folder or file named like a class of the standard library
  is a class of the program like any other: `game/color/` is `Game.Color`, and the library's is `Spite.Color`
  ([below](#the-spite-class-holds-the-library)). The standard library's own folders make no root class: every
  class of the library is in its `spite/` folder, so it is `Spite.String` or `Spite.Class`, written `String` and
  `Class` wherever nothing nearer has that name.
- A `load` works in any file, not only the entry file: every file of the program's folder and of a loaded folder
  has its `load` lines followed, the entry file's first, so a sibling file's `load "tools"` loads `tools/` as a
  package. A folder that some file names in a `load` is a root of its own and is never also a class of the
  folder around it: a `kitchen/` whose file loads `"garnish/pepper"` gets `kitchen/garnish/pepper/` as a package,
  not as `Garnish.Pepper`, so its `topping.spite` is `Topping` and `Garnish.Pepper.Topping` is an unknown type. That holds even for a `load` under an `if` the build decides the other way, which leaves
  the folder neither a package nor a class.
- `load` takes literal text on its own line: a folder's path relative to the file it is written in, or, with an
  `@` in it, a repository pinned to a commit ([below](#loading-a-repository-pinned-to-a-commit)). A variable or
  expression there is an error, so the compiler always knows every bundle statically. `load ""` names no folder and is an error. A `load` may sit under an `if` on a `Build` field the compiler already knows.
  The standard library is never loaded: every program has it ([programs.md](programs.md#the-standard-library-needs-no-load)).
- Folder names are always lowercase `snake_case`, package roots included: `window_plugin`, never
  `window-plugin`. A folder of the program with one right spelling is renamed by the compiler, with every `load`
  that names it ([classes_and_files.md](classes_and_files.md#a-misnamed-file-or-folder-is-renamed)); any other
  folder that is not is an error before anything compiles, naming the spelling to use
  (`the folder 'BadFolder' is not named in snake_case: ... so rename it 'bad_folder'`). A name is `snake_case` when it is
  a lowercase letter, then lowercase letters, digits and single `_`, not ending in `_`: `kit_2` is fine, and
  `kit__x`, `kit_` and `2kit` are not. The rule covers the program's folder and every folder inside it that holds
  a `.spite` file, however deep, and the same inside a loaded folder: a folder of notes or images with none, `Notes
  And Things/`, is never read. Of the folders a `load` names, only the last
  one is read as a root, so only it is held to the rule: `load "../../Old Tools/render_vulkan"` is fine, and
  `load "../../plugins/RenderVulkan"` is refused for `RenderVulkan` at the line that writes it, before the
  folder is looked for. `.` and `..` are not folder names, so the last folder is the last one that is neither.
- Resolving a bare `Name` from inside a class tries, in order: what that class declares (its `enum`, `union`
  and `type`), then each class around it from the nearest out (the classes nested in it and what it declares), up to
  its root, then the class `Spite`, which holds the standard library
  ([below](#the-spite-class-holds-the-library)), then the classes of the other loaded roots. The nearest class wins:
  a class of the program hides a class of the library with the same name, and the library's is then written
  `Spite.Color`.

  A loaded package's file never reaches into the
  program that loads it: inside `kit/pipe.spite`, `Function` is `Kit.Function` when `kit/` has one and `Spite.Function`
  otherwise, even when the program declares its own `Function` (the program's is `Game.Function`, since its classes
  are named after its folder like any root's). So a package is written the same whoever loads it, with
  `Function` and `Class` bare like in a program.
  A dotted `Component.Requested` is looked up level by level the same way, as a whole path, and so is
  every name wherever it is written: a constructor call, a parameter, a return type, an attribute or local
  annotation, a generic argument (`Remove<Component.Requested>`), a `type` or `union` member, a `==` class test
  and an enum inside a class (`Component.Requested.Size`), so from `window/system/` the name reaches
  `window/component/requested.spite` without writing `Window.`.
  A folder's class is where its own walk starts, so `click_test/click_test.spite` (the class `ClickTest`) reaches
  `click_test/system/verify.spite` as `System.Verify()`.
- An `enum`, a `union` and a `type` belong to the class that declares them, like its attributes and functions:
  plain `Job` inside `player.spite` and inside every class nested in it, and `Player.Job` (or `Game.Player.Job`
  from outside `game/`) everywhere else. A plain `Job` in another class is an error naming `Player.Job` (when two
  classes declare a `Job`, it names both and the name to write for each), and so is `Game.Job` when `game/game.spite`
  does not declare it, which looks for it in the class `Game` instead of the class that holds it.
- A name the walk does not find is `unknown type 'Server.Component.Eye'` at the line that writes it, wherever a type is
  written. When dropping the leading parts names a class, or a plain name is the last part of exactly one class, the
  error says which: `unknown type 'Eye': did you mean 'Component.Eye'?`. The usual slip is the folder of the machine
  or the repository written into the name. Two roots that each hold a class of one name (`Package.Monster` and
  `Mods.Monster`) are two classes, and a bare `Monster` is the first loaded root's.
- A generic class is found the same way, so it may live in any folder: `Asset.Pack<Asset.Texture>("textures")`
  and, from inside `game/`, `Pack<Rule>("rules")` for `game/pack.spite` both work.
  A generic name that finds nothing is one error, and the lines that
  use what it would have made are not reported again.
- What the using class declares comes first, before every class. So `type Healing` in
  `system/regenerate.spite` is what `Healing` means there, even when the program's entry class is also `Healing`.
  The library is held to the same rule, so a program's own class `Entry` does
  not hide the union `Entry` that `Directory` declares, which the program names `Directory.Entry`:

```gdscript title=own_entry_class/entry.spite
var name = "mine"
```
```gdscript title=own_entry_class/own_entry_class.spite entry
var console = Console()

func OwnEntryClass() {
    var entry = Entry()
    console.print(entry.name)
}
```
```output
mine
```

- From outside its class, an enum, a union or a `type` is named through its owner: `Player.Job`, `Shelter.Pet` from a
  class of the same folder, `Game.Shelter.Pet` from anywhere else; the plain name alone is the owner's and its
  nested classes' ([classes_and_files.md](classes_and_files.md#naming-another-classs-union-or-type)). A folder's
  class, its file named like it (`bunda/bunda.spite`), holds what the folder shares: every class inside the folder
  names it plainly, `Pet`, and a class outside writes `Bunda.Pet`. Two classes that declare one
  name with one content have it moved there by the compiler, which creates the file when the folder has none; a
  class outside the folder that declared a copy too has all of them moved up to the folder holding both.
  Two declarations that stay apart, a library's and a
  program's `type Buildable`, are one type when their members are the same, so a `List<Buildable>` of one goes where
  the other's is wanted.

## A class of its own folder is named plainly

Inside a folder, its own classes are written without it: `sidebar/editor.spite` makes `Picker()` for
`sidebar/picker.spite`, never `Sidebar.Picker()`. A path that spells the folder the class is in is rewritten to
the plain name with a `fixed:` line, wherever it is written: a construction, a type, a generic argument
(`List<Picker>`), a union member, a member read (`Sidebar.Picker.Mode` becomes `Picker.Mode`) and a tag
(`<Sidebar.ClassPicker />` becomes `<ClassPicker />`, [markup.md](markup.md#what-a-tag-becomes)). The whole path of
the folder goes the same way: `Game.Sidebar.Picker` inside `game/sidebar/` is `Picker`, and
`Sidebar.Parts.Badge` is `Parts.Badge`.

```
sidebar/editor.spite:2: fixed: 'Sidebar.Picker' is written inside the class 'Sidebar', where 'Picker' already names it; wrote 'Picker' (in Editor)
```

The path stays where the plain name would mean something else: a name the class declares itself (an `enum`, a
`union`, a `type`, an attribute or a function, a preset `Picker()` included). A class of the standard library loses
its `Spite.` the same way, where nothing nearer has its name (`Spite.Function` becomes `Function`, and stays
`Spite.Function` beside a class of the program named `Function`; [below](#the-spite-class-holds-the-library)), and a
class of an enclosing folder is left as written (`Game.Picker` inside
`game/sidebar/`). A path that names a folder and then its own file, `Sidebar.Sidebar.Mode`, is rewritten to
`Sidebar.Mode` ([classes_and_files.md](classes_and_files.md#a-folder-is-a-class)).

## Monkey patching (mods)

A loaded folder is a root class named after its folder, so a mod reopens a class of another root by holding a
folder named like that root: `mods/package/monster.spite`, in a `mods/` loaded after `package/`, is the class
`Package.Monster` again, and it **reopens** it instead of colliding with it. A later `func`/`var` of the same name
replaces the earlier one (in load order), and a name not seen before is simply added. A `union`, `type` or `enum`
declared again replaces the earlier declaration the same way ([below](#reopening-an-enum-replaces-it)). This is how
game mods work.

```gdscript title=package_demo/package/monster.spite
func describe(): String {
    return "a wild monster"
}
```
```gdscript title=package_demo/package/engine/renderer.spite
func render(): String {
    return "rendering the scene"
}
```

`mods` is loaded after `package`, so the `describe` below replaces `package/monster.spite`'s own, and `taunt`
is a name that class never had. That is the whole of monkey patching.

```gdscript title=package_demo/mods/package/monster.spite
func describe(): String {
    return "a modded monster"
}

func taunt(): String {
    return "the modded monster taunts you"
}
```
```gdscript title=package_demo/package_demo.spite entry
var console = Console()

func PackageDemo() {
    load "package"
    load "mods"
    var renderer = Engine.Renderer()
    var rendered = renderer.render()
    console.print(rendered)
    var monster = Monster()
    var description = monster.describe()
    console.print(description)
    var taunt = monster.taunt()
    console.print(taunt)
}
```
```output
rendering the scene
a modded monster
the modded monster taunts you
```

A reopening file declares only the names it adds or replaces. A `var`'s replacement keeps the same type, and a
function's or constructor's keeps its exact signature, its parameters (count, order, names, types) and its answer: a
reopening replaces a body, never what it takes or answers, and the constructor the compiler makes for a class that
writes none (`Hero()`) counts as written. A conversion the class lacks (`func Hero(from: String): Hero?`) may be added
([classes_and_files.md](classes_and_files.md)). Within one file each name is declared once; replacing is what a
*later* file does.

A folder named like a loaded root is that root's, not a class of the root around it, so `mods/package/` is never `Mods.Package`: `Mods.Package.Monster` names no class, and is refused
as the class `Mods.Package` hiding `Package` would be
([classes_and_files.md](classes_and_files.md#a-class-name-means-one-class)), so a folder meant as a class of its own
gets a name no loaded root has.

A file directly in a root is that root's own class and reopens nothing: `mods/monster.spite` is `Mods.Monster`, a
class of its own beside `Package.Monster`. The program's classes sit inside its root class the same way, so a file
of the program's own folders is never a reopening of a loaded folder's class: `game/world.spite` is `Game.World`,
whatever a loaded folder holds. A loaded folder
reopens a class of the program by holding the program's folder: `mods/game/monster.spite` is `Game.Monster`, merged
with `game/monster.spite`. To replace something a loaded folder declares, put the replacement in a folder loaded
after it, as `mods` is above. Only the standard library is shared by every root (below).

### Replacing a loaded class

To replace any class, of a package or of another root, make a folder whose path matches the class's namespace and
load it like any package. A loaded folder takes its root's name from its own name, so `patches/physics_3_d/`,
loaded with `load "patches/physics_3_d"`, is a second folder of the root `Physics3D`, and its `world.spite` reopens
`Physics3D.World` exactly as `mods/physics_3_d/world.spite` in a loaded `mods/` would. Any number of loaded folders may
carry one root's name, two versions of one package and [two pinned commits](#two-versions-of-one-repository) of one
repository included, and they make one root.

**The last load wins.** A class keeps every member any of its folders declares; where several declare one name, the
declaration of the folder loaded last is the one that stays, with no error, also between two versions of one
package: replacing is what the later folder is for. Load order is the order the compiler meets the `load` lines, the
program's own from top to bottom and each loaded folder's own right after it. A folder matches in either order, so
`mods/physics_3_d/` in a `mods/` loaded before `physics_3_d/` is still `Physics3D`'s, and the order only picks the
winner: a patch loaded before what it patches loses every name both declare and keeps only what it adds. A folder
that reopens another root's classes never makes a `load` of that root unneeded. A replacing declaration follows the same rules
as any reopening (a replaced function keeps its signature, an attribute its type), and one file still declares
each name once: two `describe`s in `patches/physics_3_d/world.spite` are an error, whatever was loaded before.

```gdscript title=patched_world/.packages/physics_3_d/world.spite
var bodies = 0

func add_body() {
    bodies = bodies + 1
}

func describe(): String {
    return "the package's world of {bodies} bodies"
}

func gravity(): String {
    return "bodies fall"
}
```
```gdscript title=patched_world/patches/physics_3_d/world.spite
func describe(): String {
    return "the patched world of {bodies} bodies"
}
```
```gdscript title=patched_world/patched_world.spite entry
var console = Console()

func PatchedWorld() {
    load ".packages/physics_3_d"
    load "patches/physics_3_d"
    var world = Physics3D.World()
    world.add_body()
    var description = world.describe()
    console.print(description)
    var gravity = world.gravity()
    console.print(gravity)
}
```
```output
the patched world of 1 bodies
bodies fall
```

The library is replaced by the same rule: its classes are `Spite.<Name>`, so a folder matching them is a folder named
`spite`, loaded like any other: the one beside the program's folder ([below](#the-spite-folder-beside-the-program)),
or one inside a loaded folder (`patches/spite/string.spite` in a loaded `patches/`).

The program's root is a root like any other, so a loaded folder named like the program reopens its classes, the entry
class too: in the program `game/`, `load "fixes/game"` makes `fixes/game/world.spite` a file of `Game.World` and
`fixes/game/game.spite` a file of the entry class `Game`, as `mods/game/game.spite` in a loaded `mods/` would. A
loaded `bundle/potion.spite` in the program `potion/` is `Bundle.Potion`, which would hide the entry class `Potion`
inside `bundle/`, so that is an error ([classes_and_files.md](classes_and_files.md#a-class-name-means-one-class)).

A repository that keeps its classes in a folder named like itself, `slop/slop/` loaded with `load "../slop"`
([below](#a-repositorys-folder-named-like-it)), is reopened by mirroring that folder: `Slop.Texture` is
`slop/slop/texture.spite`, so a loaded `patches/` reopens it with `patches/slop/slop/texture.spite`. Loaded by its own
name, `load "patches/slop"` is a second folder of the root `Slop` and reopens it with that same file: in every folder of
the root, the folder named like it holds the classes, and the repository's own `slop/slop/slop.spite` is still the class
`Slop`. A file one folder
off, `patches/slop/texture.spite`, would be a second class named `Slop.Texture` beside the repository's, so it is an
error naming the file to write instead: `this file makes a second class 'Slop.Texture' beside the one in
../slop/slop/texture.spite, since 'Slop' keeps its classes in its folder 'slop': to reopen Slop.Texture, write it at
patches/slop/slop/texture.spite`.

```gdscript title=patched_repository/.packages/kit/kit/texture.spite
var width = 2
```
```gdscript title=patched_repository/patches/kit/kit/texture.spite
func doubled(): Integer {
    return width * 2
}
```
```gdscript title=patched_repository/patched_repository.spite entry
var console = Console()

func PatchedRepository() {
    load ".packages/kit"
    load "patches"
    var texture = Kit.Texture()
    var doubled = texture.doubled()
    console.print(doubled)
}
```
```output
4
```

The standard library is loaded before the program, so the `spite/` folder beside it reopens any class of it the same
way: `spite/environment.spite` adds settings to `Environment` ([programs.md](programs.md#run-time-settings-environment)),
`spite/list.spite` adds a member template to `List` ([collections.md](collections.md#write-your-own-member-template)),
`spite/integer.spite` adds a function to every `Integer` ([values_and_types.md](values_and_types.md#numbers-are-classes)),
and `spite/string.spite` could replace how `String` trims. Your foot to shoot. Each operating system's folder of the
library is built the same way: it reopens the classes that system does differently
([foreign_libraries.md](foreign_libraries.md#each-operating-system-reopens-what-it-changes)).

```gdscript title=spite/string.spite
func shouted(): String {
    var upper = upper_case()
    return "{upper}!"
}
```
```gdscript title=reopen_string/reopen_string.spite entry
var console = Console()

func ReopenString() {
    load "../spite"
    var greeting = "hello"
    var shouted = greeting.shouted()
    console.print(shouted)
}
```
```output
HELLO!
```

### The `spite` folder beside the program

The standard library is the root `Spite`, so the folder that reopens it is named `spite`, and like every folder that
matches a root it is loaded: it sits beside the program's folder, and the entry file loads it with `load "../spite"`.
A repository reads `repo/game/` (the program), `repo/spite/` (its reopenings of the library), `repo/docs/`:
`spite/environment.spite` reopens `Spite.Environment` and `spite/string.spite` reopens `String`, by the rule every
loaded folder follows, with no exception for the library.

- A `spite/` folder inside the program's folder is a folder like any other, so the compiler moves it beside the
  program's folder and adds the `load`, each with a `fixed:` line (and what it holds goes into a `spite/` already
  there):

      game/spite: fixed: 'spite' inside the program's folder is a folder like any other, and the standard library is reopened from a 'spite' folder beside the program's folder, loaded with 'load "../spite"'; moved it to '../spite'
      game/game.spite:3: fixed: added 'load "../spite"': the standard library is reopened from the 'spite' folder beside the program's folder once it is loaded

  It is an error instead when the `spite/` beside already holds a file or folder of that name, since the compiler
  cannot pick which declarations win: `... and '../spite/string.spite' is already there: move what
  'spite/string.spite' holds into it, remove 'spite/', and load '../spite' from 'game.spite'`. It is an error too
  when the entry file holds markup and does not load `../spite` yet: a file holding tags is not rewritten by a fix
  found after reading it ([markup.md](markup.md#how-it-is-written)), so the load cannot be added, and the error
  says so: `... 'game.spite' holds markup, which is never rewritten, so the load cannot be added to it: move it to
  '../spite' and load it from 'game.spite' with 'load "../spite"'`.
- A program whose folder is its repository's top folder (the folder holding `.git`) has nothing beside it inside the
  repository, so its `spite/` is an error that says to move the program's source down into a folder of its own:
  `... and beside 'game' is outside its repository: move the program's source down into a folder of its own
  ('game/game/'), with its 'spite' folder beside it ('game/spite/')`. The compiler's own repository is laid out that
  way: `spite_compiler/compiler/` is the program and `spite_compiler/spite/` its settings.
- Several programs in one folder share the `spite/` beside them: each one that loads it is reopened by it.
- A package reopens the library the same way, from a `spite/` beside its own folder that it loads itself. A loaded
  folder's own `spite/` folder (`patches/spite/` in a loaded `patches/`) reopens the library too, as any loaded
  folder's folder named like a root reopens that root ([above](#monkey-patching-mods)).
- A program's folder named `spite` is an error, `'spite' is reserved for the built-in Spite class: name the folder
  something else`.

### Reopening an enum replaces it

An enum a class declares is open the same way, and like a function it is replaced whole: a reopening file
that declares the enum again lists every value the enum has from then on, in its own order. Nothing is
appended and nothing merged, so a later folder (in the order above: the program's own folder first, then each
loaded folder in load order) that wants to add a value restates the list with the new one in it. An engine's
phases are an enum for exactly this: a mod restates the phases with its own among them, and everything that
walks the enum's values, `Phase.values`
([metaprogramming.md](metaprogramming.md#walking-a-programs-structure)), walks the new list.

```gdscript title=phase_mod/engine/schedule.spite
enum Phase {
    'update'
    'render'
}

var console = Console()

func run_every_phase() {
    Phase.values.each(run_phase)
}

func run_phase(phase: Phase) {
    console.print("running", phase)
}
```
```gdscript title=phase_mod/mods/engine/schedule.spite
enum Phase {
    'input'
    'update'
    'render'
}
```
```gdscript title=phase_mod/phase_mod.spite entry
func PhaseMod() {
    load "engine"
    load "mods"
    var schedule = Schedule()
    schedule.run_every_phase()
}
```
```output
running input
running update
running render
```

A value the reopening leaves out is gone: code that still names it is a compile error, the same `'fog' is not
a value of the enum 'Weather', whose values are ...` as for any value the enum never had. One
declaration is the whole truth about an enum, so a reader never has to add up several files to know its values.
Since the values are walked while compiling, a new one costs nothing at run time beyond what walking it
generates.

## The `Spite` class holds the library

Every class of the standard library is nested in the class `Spite`: `String` is `Spite.String` as `Class` is
`Spite.Class`, since the library keeps every class in a `spite/` folder (`common/spite/string.spite`). `Spite` is the
namespace every name reaches last, so nobody writes the `Spite.` part: `Class`, `String` and `Color` mean the
library's wherever nothing nearer has that name. A class of the program wins over the library's: inside `game/`, with the program's `game/color.spite`, `Color` is `Game.Color`, and the library's
is written `Spite.Color`.

```gdscript title=nearest_class_wins/color.spite
var red = 200
```
```gdscript title=nearest_class_wins/nearest_class_wins.spite entry
var console = Console()

func NearestClassWins() {
    var mine = Color()
    var theirs = Spite.Color(0.0, 0.5, 1.0, 1.0)
    var kind: Class = NearestClassWins
    console.print(mine.red)
    console.print(theirs.green)
    console.print(kind.name_with_outer_classes)
    console.print(theirs.class.name_with_outer_classes)
}
```
```output
200
0.5
NearestClassWins
Spite.Color
```

`Spite.Color` where nothing nearer is called `Color` is shortened to `Color` with a `fixed:` line, and so is every
`Spite.` path that names the same class without it ([above](#a-class-of-its-own-folder-is-named-plainly)). A class
of the library answers its whole name, `Spite.Color`, as `name_with_outer_classes`, and its own name, `Color`, as
`name`.

## The `Spite` class is reserved

`Spite` is the standard library's root class: every class falls back to it for the language's own names
(`Nothing`), and the library's classes are nested in it, the reflection classes among them (`Spite.Class`,
`Spite.Attribute`; see [metaprogramming.md](metaprogramming.md)). A loaded `spite/` folder of your own **reopens**
those classes, which is how a package is tried out before it is upstreamed: `spite/string.spite` reopens `String`, and
is the only way a program reopens a class of the library. It is the rule every root follows, a loaded folder matching
the class's namespace ([above](#the-spite-folder-beside-the-program)).
Inside the class, a reopening reads the private fields (`_name`, `_outer_class`) that the read-only `name` and `outer_class` answer from outside:

```gdscript title=spite/class.spite
func dotted_name(): String {
    if _outer_class {
        return "{_outer_class.name_with_outer_classes}.{_name}"
    }
    return _name
}
```
```gdscript title=reopen_spite_class/reopen_spite_class.spite entry
var console = Console()

func ReopenSpiteClass() {
    load "../spite"
    var console_class_name = console.class.dotted_name()
    console.print(console_class_name)
}
```
```output
Console
```

Every class object in the program answers `dotted_name()` from then on, because there is one `Spite.Class` and
that folder reopened it. A reopening of a reflection class (`Spite.Class`, `Spite.Function` and
the other `Spite` classes that describe the program) adds functions of its own, but it cannot declare one the class
already has, whether by the name the library declares (`get_is_singleton`) or by the name a program reads
(`is_singleton`, `name`):

```gdscript title=spite/class.spite
func is_singleton(): Boolean {
    return true
}
```
```gdscript title=reopened_reflection_function/reopened_reflection_function.spite entry error
var console = Console()

func ReopenedReflectionFunction() {
    load "../spite"
    console.print(console.class.is_singleton)
}
```
```diagnostic
'is_singleton' is a reflection function of Spite.Class, and reflection functions cannot be replaced: a reopening may add functions of its own, so give this one a name the reflection class does not have
```

A *new* class under `Spite` is a diagnostic instead: that class holds the
standard library's own classes, and a class of your own belongs in a folder of your own.

`Spite.Internal` is the one class of the standard library that a program may not name at all: it holds the
machinery under the library (raw memory, threads, locks), and the library offers plain forms instead, such as
`Buffer` and `BinaryReader` for bytes. The compiler's own classes, `Spite.Fault`, `Spite.Asserts`,
`Spite.CopyTable`, `Spite.Prompt`, `Spite.PromptPath` and `Spite.Settings`, are refused the same way (the library's
`spite/` folders hold `Spite.Fault`, `Spite.Asserts`, `Spite.CopyTable` and `Spite.Settings`, which no `spite/`
folder of a program may reopen). Naming any of them
from your own code is a compile error that says which plain form to use, wherever the name is written: a type, a
call, a member of a `union` or of a `type`, a class written in a `spite/internal/` folder, or inside the `{}` of a
text. The message names the class written, or `Spite.Internal` alone when no class follows. A text that merely
holds the words is only text, and a class of your own named like one of the library's internal classes is
yours: the bare name means your class.

## `load` is a bundle boundary

`load` is read while compiling and nothing else: the line compiles to nothing, so it costs nothing when the
program runs, and what it loads is tree-shaken like the rest of the program. Nothing is loaded lazily when the
line runs, because the line never runs.
`load` is a keyword written without parentheses, on a line of its own, and nothing else may be named `load`: a
function that loads something says what, `load_texture`.

`load("level")` alone on its line is rewritten to `load "level"` with a `fixed:` line
([style.md](style.md#the-compiler-fixes-what-has-one-fix)).

A `load` under an `if` is decided while compiling. The condition may read `Build` fields, text, whole numbers,
`true` and `false`, joined by `==`, `!=`, `and`, `or` and `not`, and only the branch it picks is loaded:

```gdscript
var build = Build()

func Engine() {
    if build.target_operating_system == "windows" {
        load "../plugins/windows_renderer"
    }
}
```

This works in every file of the program's folder and of a loaded package, so a package can pick its own plugins.
Each path is relative to the folder of the file it is written in, and only relative: an absolute path such as
`load "D:/projects/engine/core"` would build only on a machine that has that folder, so it is an error that names
the relative path to write instead, like `load "../../engine/core"`. A package from another repository is loaded
by where it sits beside yours, or pinned to a commit (below). A condition the compiler cannot decide, such as
one that reads a setting of `Environment()`, is an error rather than a folder that is quietly left out, and so is
a `load` inside a `while` or a `switch`: a `load` goes on a line of its own in the function, or under an `if`
the build decides. The `if` itself stays in the program, where `Build` folds it again. `Build` is read before the
first package is loaded, so a package cannot add a field that decides a `load`.

Two `load`s whose folders lie one inside the other would read the same files twice, so the later one is an error
that says to load only the outer folder, whose subfolders are already its classes. Loading one folder again by
another path, as two packages that both load a third do, loads it once.

A package that wants something only the program knows, the folder its assets live in, calls a function the
program declares in its own `spite/build.spite` (`build.base_folder()`). That is an error when the program does not
declare it, unless the package gives a default behind `Build.functions["base_folder"]`.

### A loaded package is read as far as it is used

A build, and running, read a file of a package the program loads only once something names it, like the program's
own files ([compiler.md](compiler.md#every-function-is-checked)): a file of the package nothing names, its `tests/`
included, is only looked through for the `load`s it writes, which still apply, and is not checked, so a mistake in it
waits until something names it. `--check` reads and checks every file of the program's folder and of every
package it loads, named or not, so it reports that mistake, and formats the program's own
([below](#a-package-is-fixed-by-its-own-compile)). A function
nothing calls, in a file something names, is checked by every build. The standard library is never read whole: it is
read as far as the program uses it.

A `load` nothing in the program names is removed with a `fixed:` line ([style.md](style.md#the-compiler-fixes-what-has-one-fix)).
Naming a class of the package, an enum through its class, or one of its folders (`Test(Pkg.Tests)`) is a use,
and so is a name that starts inside the package and does not resolve (`Pkg.Missing`): the load stays and the
error names that name. A name counts in any file of the program's folder or of a folder it loads, whether the program
reaches that file or not, since `--check` checks every one of them: a check that loads `monster` and `effect` and names
only monsters keeps `load "../game/effect"` while a monster file it never places names `Effect.Sparks`.

## A package declares its own `Build` fields

A package reopens `Build` in a `spite/build.spite` of its own and declares the fields it reads, so a program built for
production leaves out what only development needs: an assets package whose `var assets_cooked = false` guards its
readers of raw files has them unreachable, and not built, in a program compiled with `--assets-cooked`. Its fields
are the program's settings like the program's own: a flag sets one (`--assets-cooked`), and so does its variable
(`ASSETS_COOKED=true`) or a line of the program's `.env`; the program and the package both read it as
`build.assets_cooked`.

A `spite/build.spite` is a reopening of `Build` like any other, so two that declare one field follow load order: the
program's folder is merged first and the folders it loads after it, so the declaration of the folder loaded last is
the one that stays, a package's over the program's ([monkey patching](#monkey-patching-mods)). A flag still sets
the field whoever declared it. So a package names its fields after itself (`assets_cooked`, `physics_substeps`):
a generic name like `production` or `debug` is one a program or another package will declare too, and then only
one of them decides it.

## A package is fixed by its own compile

A compile writes fixes only inside the namespace it uses as its root: the program's folder (and the `spite/` folder
beside it, which holds the program's reopenings of the library). A loaded package, a loaded folder, a repository
pinned to a commit and the standard library are past that boundary: their files are never rewritten, formatted or
renamed by another program's compile. What has one fix there is told as the error it is, naming the package's file
and line, as a mistake in the standard library always was; the package's own compile (`--check` run in its folder,
where it is the root) fixes it with the usual `fixed:` line ([style.md](style.md#the-compiler-fixes-what-has-one-fix)).
So compiling one program never changes a file another program loads, and a package is not shipped needing a fix.

```
var heard = 1

func pump(): Integer {
    var streamCount = heard + 1
    return streamCount * streamCount
}
```

A program loading `kit` stops on `kit/kit/pipe.spite:4: error: the variable 'streamCount' must be written in
snake_case: ...` and leaves the file as written; `--check` in `kit/kit/` renames the local `stream_count` with a
`fixed:` line, and the program then builds.

A `union` or `type` two classes of a package repeat is moved by the package's own compile; a program that still
names the old place (`Kit.Pipe.Fitting` after `Fitting` moved to `Kit`) gets the unknown-type error naming where it
is now: `unknown type 'Kit.Pipe.Fitting': did you mean 'Kit.Fitting'?`.

The compiler still optimises a package's code as it likes, invisibly: nothing it learns from this program is written
into the package's files, and nothing it would only remove because of what this program does is an error there,
since another program loading the same package may need it:

- a copy made to narrow, or a check of a narrowed value, with any call between the narrowing and the read, or a read
  through a getter: which functions a call reaches depends on the program (the classes a `type` or a union hands it,
  a function value, a callback, a wait while other work runs, what a drop frees), so the copy or the check stays. A
  copy or a check with no call before its read is judged the same in every program, so there it is the error it is;
- a check of a value proven present only because nothing in this program ever stores `null` there: another program
  may.

```gdscript
func pump() {
    var stream = _stream
    fallback stream
    hear()
    stream.flush()
}
```

In a program's own file the copy goes when nothing the program reaches through `hear()` assigns `_stream`; in a
package's file it stays, with no error, since a program that sets `on_heard = pipe.close` reaches a function that
does. So a file is judged the same whoever loads it: a small check loading the package and the whole game loading it
give the same answer. The same holds in the `spite/` folder beside the program, which several programs in one folder
share, and in a folder of the program's own repository past its root
([below](#a-file-of-the-programs-repository-is-grouped-by-its-compile)).

### A file of the program's repository is grouped by its compile

The order of a file ([style.md](style.md#a-file-is-ordered)) is a fix only the compiler makes, so a file is never
refused for it where no compile would put it back. A file past the program's root that sits in the program's own
repository (the nearest folder at or above the program holding `.git`) is the programmer's own: it is grouped like
the program's files, with the same `fixed:` lines, wherever the program sits in the repository (a check program in
`prototype/checks/` grouping the `src/` it loads). The fixes found after reading (a check the proofs made needless,
a loop a member template replaces, a renamed member) are written there as in the program's files; the fixes found
while reading it (formatting, names, prop numbers) are its own compile's. A file outside that repository (a sibling repository, a pinned copy under `.spite/git/`, the
standard library) is never refused over its order: its own compile groups it.

## Why a dependency is a line in `load`

Setting up a project is where many languages become a thousand ways to do one thing: build files, lock files,
manifests, registries and the tools that manage them, each with its own habits. That variety is a cost paid by
everyone who has to read, build or copy the project, and it is why some people pick a language for its tooling
instead of for the language. Spite has one way: a dependency is a git URL with a commit hash in the `load` call,
and the ordinary compile fetches it. Git is the registry, so there is no central index for a competing ecosystem to
copy from or split away from, and no second convention to learn.

## Loading a repository pinned to a commit

A dependency is a repository and a commit, written in the `load` line itself. There is no package
manager, no registry, no lockfile and no fetch step: the ordinary compile fetches what a `load` names, and the pin
lives in the source, which is already versioned.

```gdscript
func Game() {
    load "github.com/example/engine@6c7dca9/core"
    load "../audio@b41e0d2/plugins/ogg_plugin"
}
```

The text is `<repository>@<commit>`, optionally followed by `/<folder inside it>`, which is loaded as a root
exactly as a folder on disk would be; with no folder, the repository's own top folder is the root. The repository
is either a URL, `github.com/example/engine` (fetched over `https://`) or one written with its scheme (`https://`,
`ssh://`, `git://` or `file://`), or a repository on this machine, named by a path that starts with
`./` or `../`, relative to the folder of the file the `load` is written in like any `load`.
Nothing else is a repository, so `load "engine@6c7dca9"` is an error that shows both forms, and a folder
without an `@` is an ordinary folder.

The commit is required, and it is a commit: 7 to 40 lowercase hexadecimal digits. A branch or a tag moves, and a
pin must not, so `@main` is an error, and so is a URL without an `@`. The compiler also asks git what the digits
name, so a branch or tag that happens to be spelled in hexadecimal is refused too. A pinned commit never changes
silently: the compiler checks the commit out once, then compiles from that copy.

A repository on this machine must be the repository's own top folder. `load "../../tests@26e6476/namespaces_load/package"`
names a folder inside a repository, and the error says to name the repository's own folder and the folder inside it
after the commit. The folder after the commit may not start with `..` or be absolute.

**When a pin fails**, the error is on the `load` line and says which step: there is no `git` on the `PATH`, the
repository does not exist or is not one, a URL could not be cloned (git's own first line is quoted), the repository
holds no such commit (`../.. has no commit 0123456`), or the commit has no such folder.

**Where the copy lives.** The first compile that meets a pin checks the commit's files out into `.spite/git/` in the
folder `spite` was run from ([compiler.md](compiler.md#where-the-outputs-go)), as
`.spite/git/<repository name>_<number>/<commit>/`, the number worked out from the repository's whole path or URL,
and prints `fetched <repository>@<commit> into <folder>`. Every later compile finds it there and runs no git at all.
Two compiles started at once take turns at `.spite/git/fetching.lock`, so the second reads the finished copy.
The copy is plain files, with no `.git` in it, kept out of the program's folders, so nothing mistakes it for source
to edit. From a repository on this machine the files are written straight from its objects: its working files, its
index, its branches and its worktrees are left exactly as they were, so the repository you are working in can be
the one you pin. From a URL the repository is cloned once, bare, into `.spite/git/<repository name>_<number>/repository`,
and fetched again only when a pin names a commit it does not hold yet. The compiler runs the `git` on the `PATH`.

**The copy is read-only.** Fetching records every file of the commit beside the copy, and each compile checks the
copy against that record before reading it: a file changed or removed there, or a `.spite` file added, is an error
naming it, never code that quietly differs from the commit. To change a package, change its repository, commit, and pin the
new commit; to fetch a copy again, delete its folder. A copy is never formatted, and live reload never watches it
([repl.md](repl.md#live-reload---hot-reload)): what it holds cannot change while the program runs.

**Pins inside a package.** A fetched package may pin repositories of its own. A relative repository path in it is
read from where the file sits in *its* repository, not in the copy, so an engine at `D:/Projects/engine` that
loads `../../../../spite_truetype@41c09e2/truetype` from `plugins/ui_plugin/ui/` reaches
`D:/Projects/spite_truetype` both when you build the engine itself and when a game loads the engine at a pin. A
package fetched from a URL names the repositories it loads by URL, since a path on its author's machine means
nothing on yours. An ordinary `load` in a fetched package is read from where its copy lies, not from where the file sits in
its repository, so it reaches nothing of the author's machine (the folder is not there, an error); pin the other repository instead. **Two pins of one repository** at different commits are one library ([below](#two-versions-of-one-repository)).

This program loads a folder of the language's specification repository, spite_spec, as it was at a commit. That
repository's runner writes the documentation's programs out into `.spite/docs/<name>/` and builds them there, so
`../../..` is the repository itself:

```gdscript title=pinned_widgets/pinned_widgets.spite entry
var console = Console()

func PinnedWidgets() {
    load "../../..@26e6476/tests/namespaces_load/package"
    var widget = Widgets.Widget("gadget", 3)
    var description = widget.describe()
    console.print(description)
}
```
```output
gadget x3
```

### Two versions of one repository

Two pins of one repository at different commits are one library: every commit's files reopen the same classes, merged the way a [reopening](#monkey-patching-mods) is. A game that pins `engine@6c7dca9` and a
plugin that pins `engine@41c09e2` share one engine, so the physics the plugin runs moves the same bodies the game
draws. A plugin never needs bumping in step with the engine as long as the commits agree.

```gdscript
func Game() {
    load "../engine@6c7dca9/core"
    load "../minimap@b41e0d2/minimap"
}
```
```gdscript
func Minimap() {
    load "../../engine@41c09e2/core"
}
```

What one commit adds, the merged class has, and where both declare one name, **the commit loaded last wins**
([replacing a loaded class](#replacing-a-loaded-class)): the game above loads its engine first and the minimap's after
it, so a `draw` both commits declare is `41c09e2`'s, with no error. A replaced function keeps its signature and an
attribute its type, as in any reopening. To settle the two another way, the program loads a folder of its own named
like the root after both, `load "patches/core"` with `patches/core/renderer.spite`: a `renderer.spite` at the game's
root is `Game.Renderer`, a class of the program's root, not a reopening of `Core.Renderer`. Both commits load as the
one root `Core`, so a class is `Core.Renderer` once in messages, reflection and `--final-classes`.

## A repository's folder named like it

A repository often keeps its source in a folder named like itself, beside its docs: `framework/framework/`, loaded
with `load "../framework"`. The loaded folder is the root class `Framework`, with no file of its own, and the folder
inside it is reached by its own name, as any root's classes are: `framework/framework/ui/text_field.spite` is written
`Framework.Ui.TextField`. That is also the name the class answers: its `name_with_outer_classes`, a generic copy's
(`List<Framework.Ui.TextField>`), an enum's it declares, a test's printed name and compile errors say
`Framework.Ui.TextField`, never `Framework.Framework.Ui.TextField`, and the folder `framework/framework/` itself is
`Framework`. Only a loaded
root's first folder is named this way; a folder named like its own folder deeper down keeps both names.

## Files beside a package's source

A package does not know where the program that loads it lives, so a relative path it opens (`File("shaders/
sky.spv")`) is read from the folder the program runs in, not from the package. A class asks where it
comes from instead: `class.source_files` inside it, `Recipe.source_files` for a class by name, and
`$item_type.source_files` for a generic's class answer a `List<File>`, every file that declares or reopens the class
in load order, and a folder's class answers `source_directories`, a `List<Directory>`, the same way
([reflection.md](reflection.md#the-spite-classes)). The paths are absolute, worked out while compiling, so a plugin
finds the files beside it wherever it is loaded from and whatever folder the program runs in.

Those paths are on the machine that **built** the program. It is the right answer while developing, and the wrong
one for a program shipped to someone else, whose machine has no such folder: a shipped program copies or cooks the
files it needs into its own output and opens them from there. Asking a `Class` held in a variable
(`kind.source_files`, with `var kind: Class = Recipe`) answers the same files when the program runs, and only a
program that asks that way carries the paths of its class objects.

## Final classes

Because patching is dangerous to read silently, `--final-classes=folder` writes every class as it ended up, after
every root is merged and every reopening resolved, as a program that runs the same as the one it was printed from
([compiler.md](compiler.md#inspect-merged-classes)), in the project's own folder structure: `mods/package/monster.spite`
and `package/monster.spite` are one printed `package/monster.spite`. Each winning function and attribute is preceded
by a `#` comment naming the root it came from, so this is the file to read when you are not sure which mod won. The folder holds the
standard library's classes too, platform functions included, and the instances a template made for the names
a program called (and only those).

Some members have no body in the library's source because the compiler supplies it: the raw writes of `Console`,
the memory an object is made in, the bytes of `Buffer`, a number's casts and bit operations, the state machines of waiting work. They are
merged into their classes right after the library's folders, as a later root would, so a program can still reopen
them. A function written with a signature and no block marks such a member, and that is how `--final-classes`
prints it; reading the printed folder back compiles. Anywhere the compiler supplies nothing by that name, a
function with no block is an error, "give it a body".

---

Next: [Concurrency: waiting without colouring](concurrency.md), running work in parallel without marking functions.
