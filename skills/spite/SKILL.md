---
name: spite
description: Use when writing, reviewing, fixing or explaining Spite code (.spite files), or when choosing how to build, run or debug a Spite program.
---

# Writing Spite

Spite is a small language with one way to do each thing. The compiler is also its formatter and its linter, it
never warns, and every error names the fix. So the fastest way to write correct Spite is to write the plain
version, compile, and do exactly what the compiler says. Where a mistake has exactly one fix, the compiler makes it
in your file and prints a `fixed:` line.

The whole language, every rule the compiler enforces and the habits from other languages it rejects, is in
[reference.md](reference.md) beside this file. Read it before writing more than a few lines of Spite: each habit
it lists costs a compile round trip to rediscover. The full documentation is
[docs/](https://github.com/Spite-Language/spite_documentation/blob/master/README.md).

## The flow: one running program, every change through it

This is the only way to work on a Spite program. Agents that skip it waste minutes per change and machine memory.

1. **Start the program once, and keep it running:** `spite --hot-reload --repl-port=<port>` in its folder. One live
   program per project: every agent or person working on it shares it, never one compile each. The program starts
   at once; the compile server proves it right after, and its proof report follows on the program's console
   (`spite: the proofs after the start refuse ...`, nothing when all hold).
2. **Edit and save.** The reload compiles what changed, writes its fixes into your files and swaps the new code into
   the running program. That is the validation: no separate `--check`, no fresh build.
3. **Send a line and read its answer:** `spite --connect=<port> --command="..."`. A line first swaps in every save,
   so its answer tells you whether your save compiled (the compiler's error, with the fix to write) and what the
   code now does. Drive the program's own checks and tours this way.
4. **Read your file back** before editing it again: the reload may have rewritten it with a `fixed:` line.
5. **Before calling the work done:** one fresh full run and the tests.

Never reach for `spite --check` or a full build to validate a change while a program can run. They compile
everything the program loads, every time. If the loop fails (a reload refuses what `--check` accepts, hangs, crashes,
or is slower than `--check` would be), that is a compiler bug: report it to the Spite compiler with the program,
the command, the time and the memory, then use the slower way only until it is fixed.

## How to iterate: keep the program running

Do not compile the whole program after every change. Start it once with live reload and a REPL, and let every save
swap into the running program:

```
cd game
spite --hot-reload --repl-port=4000
```

It keeps running, even after its entry constructor returns, until a line ends it (`Program().exit(0)`). Then, for
each change:

1. **Edit and save the file.** The watcher compiles the program again and swaps in every function whose code
   changed, keeping every object's state. A `--hot-reload` build accepts every program a plain `--check` accepts
   once its server has proved it (the program starts first, and the server's proof report follows on its console);
   a save that breaks what an unchanged file was proven with is refused, naming that file, and the program keeps
   running its old code. A save that changes function bodies, defaults or adds a private attribute swaps in within
   seconds (a compile server started beside the program translates just those functions; the program asks it over its
   port, starting no compiler per save), and so does a typed line
   that keeps no `var` (a typed line with a mistake is refused at once, with the full compile's words); the server compiles any other save or line in full first (the program never starts a
   compiler: before the server listens a save waits and a line waits for it). The server proves the new code right
   after the swap: a refusal is printed on the program's console (`spite: the checks after the swap refuse the code
   now running`) and stays until a save fixes it. A save whose new code crashes right after the swap is reported and
   taken back (`spite: the new code crashed right after the reload, so the program goes on with the code it ran
   before`): fix it and save again, no restart. Starting the program again with nothing changed runs the last build at once; `.spite/build/<program>.build_kept`
   says on every run whether it did, or why it built again (no kept build, the compiler changed, a file changed).
   Its compile server rests when the program ends and the next run of the same build takes it, so the first typed
   line after a restart answers in seconds; an unused server ends by itself after five quiet minutes.
   Every build on the machine shares one cache of what it read (`%LOCALAPPDATA%\Spite\cache` on Windows,
   `~/.cache/spite` on Linux, `SPITE_CACHE` to point elsewhere), so a library or engine another program already
   loaded is read again only when its files change; it never changes a result, and deleting it only costs time.
   The program's machine code is written at each function's first call by that server, so a start writes only what
   runs first; behaviour is the same as a full build's. Never run `.spite/build/<program>.exe` of a `--hot-reload`
   run alone: it needs its server (use `--build` for an executable that runs alone).
2. **Ask the program instead of printing**, with lines of Spite: `spite --connect=4000 --command="goblin.roar()"`.
   A line sent while the constructor still runs waits until what it reads is set, never running against a
   half-built program (`'snapshot' is not set yet at this point` once the constructor has returned without it).
   A line first swaps in every save the watcher has seen, so it runs against the new code: never poll, never sleep.
   A line that crashes answers `{"ok":false,"error":"the line crashed, and the program goes on:\n<report>"}` and the
   program keeps running: read the report and send the next line.
   Every answer is one line of JSON, `{"ok":true,"value":"Goblin roars!","type":"String"}`, or `{"ok":false,"error":...}`
   with the compiler's error when the line, or the saved code, does not compile.
   - A line is ordinary code run in the program: an expression answers its value, a statement runs. `program` is
     the entry instance and its attributes and functions are named bare (`player.health`, `World().entity_count()`).
   - `var strongest = monsters[1]` and `func healthy(): Integer { ... }` stay for later lines.
   - Reflection answers questions about the program: `Monster.attributes`, `Monster.functions`,
     `Program().live_allocations()`.
   - A line that only calls a function of the entry with literals (`shot("intro", 2)`, `step(3)`) compiles nothing
     while no file changed: it answers in the time the call takes. Give the entry small functions taking
     `String`, numbers and `Boolean` for what you drive often.
   - A line never rewrites a file of the program; `spite --connect` passes `\"` inside a quoted argument through as `"`.
3. **Attribute changes reload too.** A new, removed or retyped attribute moves every live object in place: kept
   attributes keep their values, new ones take their defaults. Adding, removing, moving or wrapping tags in a
   constructor assembles its running components again: each tag takes back the object it made (by its place among
   the tags of its name, with its state), a new tag is made, a removed one leaves the tree; only a constructor doing
   more than tags after its first tag still refuses it. A changed literal number, `Boolean`, enum value or text
   default reaches every object still holding the old default. An enum's values changed other
   than by adding new ones last are refused, and so is a class that gains more attributes than its objects have room
   for: the answer says to start the program again. Send `Program().exit(0)` and start it again.

There are no commands and no breakpoints: to see a value, send a line; to stop somewhere, add a print and save.

Leave the loop only when you need to:

- `spite --check` formats and compiles every file of the program and of everything it loads, without building or
  running: for a program that cannot stay running, or a whole-tree proof before a merge, never to validate one edit, (on a terminal it shows a progress line while it reruns, gone before the list); `spite --build` writes the executable without running it.
  Every compile formats first; there is no `spite format`.
- A full run from a fresh start, and the tests (`spite` in `tests`, [docs/testing.md](https://github.com/Spite-Language/spite_documentation/blob/master/testing.md)),
  before you call the work done.
- A `--hot-reload` or `--repl` build proves only locals present, never attributes (a running object may hold a
  `null` an older version stored), so an attribute a normal build proves present is narrowed as usual there.
- Measure speed only on a production build: no `--repl`, `--repl-port`, `--hot-reload` or `--debug-memory`.
  `--optimized` only sets `Build.optimized`; it does not make the program faster.
- To see what a program runs, sugar included, write its final classes: `spite --final-classes=.spite/final --check`
  prints every class desugared (tags as their calls, live blocks as their `_live_*` members, the setters the compiler
  adds, reopenings merged with a link to the file that supplied each member), the library's classes under `library/`
  for reading; add `--desugar` to also see every operator as the call it makes (`a + b` as `a.sum(b)`, `a[x]` as
  `a.get_at(x)`) and every attribute's generated `set_`/`get_` accessor (or set `var final_classes = ".spite/final"` and `var desugar = true` in `spite/build.spite`). The printed folder builds and runs as the same program, tags and live blocks included, and compiling it
  rewrites nothing (it is printed by the formatter's own printer).
- A loaded package may reopen `Build` in its own `spite/build.spite`; a field both it and the program declare is the one
  loaded last's (the package's), so a package names its fields after itself (`assets_cooked`, never `production`).

Every compile, a reload included, rewrites your files into the one style first: read a file back before editing it
again. Every error comes as `path:line: error: message (in Class.function)` and says what to write instead: write
that, and nothing cleverer. A compile lists its errors together, at most 25 in the program, followed by `and N more in
the program`, so fix them all before compiling again. A file that does not read lists every mistake in it at once:
its spelling mistakes (a mark, text or number Spite does not read) first, and once it spells right every syntax
mistake, one for each broken statement. A later stage does not run on a broken input: type errors come
once every file reads clean, and the errors that need the whole build (unread names, proven checks, a value that may
be null) once it builds, so a clean list can be followed by a new one. A failure at run time is a `spite: the program stopped at ...` or `spite.fault` line naming the file (from the program's folder, as `shop/orders/cart.spite`), the line
and the values there: open that line, and do not add logging. The REPL is in
[docs/repl.md](https://github.com/Spite-Language/spite_documentation/blob/master/repl.md).

Write the plain, readable version first. Do not hand-optimise: the compiler fuses chains, specialises generics,
places memory, removes what is unused and gives freed memory back to the system on its own (never pool or reuse
objects by hand to save memory; an empty `List()` costs only the list until its first item, so make lists freely;
an object of a class no union or `type` holds and no `.class` test names carries no class word, only its count and
attributes).

## Bind a library instead of rewriting it

When a mature library already does the job (compression, a database, a codec, physics, a graphics API), bind it
rather than rewriting it in Spite; rewrite only what is small or what the program is about. Any library with a C ABI
can be bound: C as it is, C++ through `extern "C"`, Rust through `extern "C" fn` in a `cdylib`, Zig through
`export fn`, Go through `//export` in a `c-shared` build.

- Make a `DynamicLibrary()` (a plain class), open the file in the wrapper's constructor with `var opened =
  library.load_file("libpack.so")` (answers whether it opened; `crash opened` or handle `false`), and write each function
  the program calls into `library.declarations` there: `library.declarations["pack_block"] =
  DynamicLibrary.FunctionDeclaration("pack_block", [DynamicLibrary.Argument("packer", DynamicLibrary.CPointer),
  DynamicLibrary.Argument("input", Buffer)], DynamicLibrary.CInt)`. The key is the Spite name, the first argument the
  C name (or a `DynamicLibrary.Export`), then C's arguments in C's order and its answer (`Nothing` for `void` or an
  unread answer). One name written with two different declarations is a compile error.
- Name C's types with the C classes, each made from a Spite value by a cast and cast back: `CString` (`String`),
  `CWideString` (Windows UTF-16 `String`), `CBool` (`Boolean`, 4 bytes), `CInt` (`Integer`), `CLong` (32 bits on
  Windows, 64 on Linux), `CSize` and `CPointer` (`Long`). A plain number, `String`, `Buffer`, list of numbers or
  number-only `type` (by address; `DynamicLibrary.CValue<Point>` passes it by value, and an answer declared
  `CValue<Point>` is a new `Point`) still crosses as it does. A C enum is a Spite enum with every value numbered
  (`'r8g8b8a8_unorm' = 37`); an answer it does not list halts at the call. No headers, no C constants: write the number.
- Call it like a `Call`: `var call = DynamicLibrary.Call(library.declarations["pack_block"])`, then
  `call.arguments["packer"] = packer` for every argument (cast to its declared class), then `return call.call()`. An
  entry is not callable itself. An entry written only on some paths (inside an `if`, or outside the constructor) is
  read into a variable and guarded first: `var declared = library.declarations["x"]`, `fallback declared`,
  `DynamicLibrary.Call(declared)`. `library.pack_block(...)` by its C name is a compile error whose words write the
  declaration. A function is looked up at its first call; a missing one halts there, naming the function and file.
- `library.exports` is a `List<DynamicLibrary.Export>` (`name`, `address`): `exports.find_by_name("lstrlenA")`
  asks whether a function is there. A declaration can name an `Export`, found there or made from an address C hands
  out (`DynamicLibrary.Export("add", address)`), and the call goes through that address.
- Memory C writes into is a room: `DynamicLibrary.CBuffer(size)` (bytes; set `room.count` to what C wrote, then cast
  into `Buffer`, or into `String` for the text before the zero) or `DynamicLibrary.CWideBuffer(size)` (Windows UTF-16,
  cast into `String`). Write the retry in Spite: call, and while C answers that the room was short, make a bigger one
  and call again. Never `Buffer(size)` or `take_written` in a program.
- Memory C hands out (a mapped Vulkan buffer) is a `DynamicLibrary.CMemory(size)` passed where C writes the address,
  or a `CPointer` answer cast into a `CMemory` with its `size` set; `var bytes: Buffer? = memory` is a `Buffer` over
  C's memory, written in place with no copy, never freed by Spite, a write past its size halting.
- The standard library's own system calls are public singletons per library in each system's folder:
  `Windows.Kernel32`, `Windows.Ucrt`, `Windows.Ws2`, `Windows.Bcrypt`, `Windows.Icu`, `Linux.Kernel`
  (`var kernel = Windows.Kernel32()`, `kernel.move_file(from, to, 0)`). Naming `Windows.` builds only for Windows.
- Wrap it in a class of its own, and let nothing else touch the `DynamicLibrary`. Only Spite shapes come out: full
  word snake_case names, a Spite enum for each status (map each C number with an `if` per number, then a bare
  `crash`, so a number it does not list halts at the boundary), `T?` instead of a null handle or a not-found code,
  an object that holds the handle and gives it back in `drop()`, and `String` for text.
- What crosses is numbers, `Boolean`, text, lists of numbers and number-only `type`s; a class instance never does.
  Exceptions, generics, varargs and another runtime's memory cannot cross: wrap them on the library's side.

[docs/foreign_libraries.md](https://github.com/Spite-Language/spite_documentation/blob/master/foreign_libraries.md#a-binding-speaks-spite)

## Rules that matter most

- A file is a class named after the file; a program is a folder whose entry file is named after the folder. A file
  holds declarations only, in a fixed order, and at most 1200 statements (its file content budget: split a concern
  into a file of its own, never cut at the number); every `var` has a default. Its attributes come in three groups,
  one blank line between them: those holding singletons (`var console = Console()`), public, then private (`_name`);
  its functions after the constructor are public, then private. Defaults are given in the order their reads need,
  so a public default may read a private attribute declared below it.
- A folder is a class too, and its file named like it is that class's own file: `framework/framework.spite` is
  `Framework`, `framework/component.spite` is `Framework.Component` (never `Framework.Framework.Component`, rewritten
  with a `fixed:` line). A folder with no such file is an empty class. The entry class is the program's root:
  `game/game.spite` is `Game`, `game/ui/ui.spite` is `Game.Ui` (written `Ui` inside the program, never `Game.Ui`),
  and a file named like a library class (`game/string.spite`) is the program's own `Game.String`, which wins over the
  library's inside `game/` (the library's is then `Spite.String`); the library is reopened only from a loaded `spite/` folder
  beside the program's folder (`repo/game/` and `repo/spite/string.spite`, `repo/spite/build.spite`,
  `repo/spite/environment.spite`), which the entry loads with `load "../spite"`; a `game/spite/` inside the program
  and a root `environment.spite` or `build.spite` are moved to `../spite/` with a `fixed:` line, and the `load` added
  (refused when `../spite/` already holds that name, or when the program's folder is its repository's top: then move
  the source down, `repo/game/game/` beside `repo/game/spite/`); a file in `spite/` that names no library class is refused, and
  `Spite.Internal` and the compiler's own `Spite.Fault`, `Asserts`, `CopyTable`, `Prompt`, `PromptPath` and `Settings`
  are never named or reopened. Every loaded folder is a root class
  named after it (`kal/physics.spite` is `Kal.Physics`; a `package/` without `package.spite` gets an implied
  `Package`), reached through it or by the bare name where nothing nearer has it (a repository's source folder
  named like it, `framework/framework/ui/text_field.spite`, is `Framework.Ui.TextField`, its reflected name too); the library's folders make none
  (every library class is `Spite.<Name>`, `Spite.String` or `Spite.Class`, written `String` and `Class` wherever
  nothing nearer has the name: the compiler rewrites `Spite.Class` to `Class` there with a `fixed:` line). A program's file stays in its root (`game/world.spite` is `Game.World`, never a
  reopening of a loaded `World`); a mod reopens another root's class through a folder named like that root
  (`mods/package/monster.spite` is `Package.Monster`, `mods/game/monster.spite` is `Game.Monster`; written
  `Mods.Package.Monster`, it is the hiding error naming both, so a folder meant as a class of its own takes a name no
  loaded root has), and so does a
  loaded folder named like the root itself (`load "patches/physics_3_d"` after `load "physics_3_d"` reopens
  `Physics3D`'s classes). The last load wins: where several loads declare one member, the one loaded last stays, with no
  error, two versions or pinned commits of one package included; members it does not declare stay. A folder matches in
  either order (loaded first it still reopens, and loses where both declare a name), and `load "fixes/game"` reopens
  the program's own classes, its entry class too. Nesting is naming only (no outer object, no shared attributes). Inside a class,
  every class around it lends its names bare: in `framework/button.spite`, `Component` and the enum `Shade` of
  `framework/framework.spite`; lookup goes own declarations, each outer class nearest first up to its root, then the
  library's root class `Spite` (`Nothing` lives there and cannot be hidden), then the other loaded roots' classes. A
  package's file never reaches the loading program's classes: its bare `Function` is `Spite.Function` even when the
  program declares a `Function`, so write `Function` and `Class` bare in packages too. A class holds one member per name, so an
  `enum Component` beside `framework/component.spite` is an error.
- Full words only: `message`, never `msg`; `Integer`, never `Int`. `snake_case` values and functions, `PascalCase`
  types. No single letters except the axis names `x`, `y`, `z`, `w`.
- No `for`, `break` or `continue`. Prefer the list templates (`monsters.filter_alive().sum_health()`,
  `names.each(say_hello)`); a `while` that only does what a template does is rewritten to the template's line (`fixed:`), except in a generic class or a walk, where it is an error naming it.
- A `while` states how it ends: `while true` (or any condition known to be always true) is an error; loop
  `while running` and set `running = false` where it ends. A `while` whose condition reads only locals the body never
  changes, with no call, `return`, `fallback` or `crash`, is an error too.
- Use the operator, never its function: `a + b`, not `a.sum(b)`; `person.age`, not `person.get_age()`; `list[0]`,
  not `list.get_at(0)`.
- Every attribute has a setter and a getter (the compiler writes plain ones where the class writes none, and compiles
  them back to the plain field), and every write and read runs them, inside the class and in the constructor too: a
  bare `age = 1` calls `set_age(1)`, a bare `age` calls `get_age()`. The one way past them is the storage,
  `attributes["age"].value`, which is also the only way `set_age` and `get_age` reach their attribute (a bare `age`
  there is refused, and fixed to it). A private `_open` goes through `_set_open` / `_get_open`. The ones the compiler
  writes are functions like written ones: `has_function("set_age")` is true, `.functions` lists `get_age` and `set_age`
  after the written ones and the `equals` the compiler gives, and a call by name (`thing.set_age(3)`, a bare
  `get_age()`) is fixed to the write or read it stands for, as a written one's is.
- Metaprogramming is ordinary code on reflection objects, run while compiling: `Monster.attributes.each(describe)` with
  `describe(attribute: AttributeDeclaration)`. A function with a parameter named by a word of its own name is a
  template over that kind of member: `AttributeDeclaration` (read as `monster.attributes[attribute].value`),
  `FunctionDeclaration` (`run_phase_each(phase: ...)` walks the `<phase>_each` functions its name says, called as
  `system.phase_each(...)`, which the copy for `update_each` fills to `update_each`, refused if the class also has a
  `phase_each` of its own; used whole, `phase` is that function's `FunctionDeclaration` and a member
  parameter its member's declaration, with `.name` the text) or `Argument` (spread as
  `system.update_each(made_arguments(row))`); the body says which class. A class's `.name` is always its short name
  (a generic copy's with its classes, `Custom<Glow>`, which is also its key in `Class.instances`; the bare
  generic `Custom` is no class there, so any copy is matched with `kind.shares_same_generic_template(Custom<Glow>)`) and `.name_with_outer_classes` the dotted one; `.outer_class` is the folder's class it sits in (`null` at the root),
  `.nested_classes` a folder class's classes; `.source_files` lists the files that declare it; `.call_declarations` lists every construction of it the source writes, each with its arguments as written (`.value`, unless `.is_computed`) and its `.source_file`, `.source_line` and `.function_declaration` (the constructor it calls, whose `.source_file` and `.source_line` name the version the program runs), so an asset cook walks `Framework.Psd.call_declarations`. To save or send a class or a function, use its `.fingerprint`: a `Long` (64-bit FNV-1a of `.name_with_outer_classes`, plus `.` and the function's name), the same in every build and every program while the name is, a number in the code when the class is known while compiling; a clash inside one program is a compile error, and a rename changes it. Find classes by walking,
  never by registering them: `Class.instances.each(bind)` (folders' classes included), `Theme.nested_classes.each(bind)` and
  `window.register_classes(Theme)` each make a copy of the walker per class, where the class is a type
  (`Binding<part>()`, `value.class == part` narrows). That proof is followed through the call: `closest(this, Camera)`,
  whose every non-`null` `return` is a local proven by `above.class == wanted`, answers a `Camera?` where it declares a
  `Piece?` (a `Camera` for a `Piece`), with no check at the call (a `type` the same way: `wanted: Type` and
  `above.class.satisfies_type(wanted)` make `closest(this, Zoomed)` a `Zoomed?`); one unproven `return`, or a class known only while
  running, keeps the declared answer. Any copy keeps what it proved: `first_item(items: List<Console.Debuggable>):
  Console.Debuggable?` returning `items[0]` answers a `Crate?` when handed a `List<Crate>` (and an `Integer?` for
  `[4, 5]`), so write the function once for the widest type, never as a generic. A build reads only the files something names, packages' included, so a file
  nothing names is not checked by `--build` (`--check` reads and checks every file of the program and its packages), and a walk reads only what its next step keeps (`Theme.nested_classes["Dark"]`
  reads `dark.spite` alone). An instance's attributes are typed by what they hold,
  `Attribute<Integer>`, and reached by a name written in the code (`troll.attributes["health"]`, a name the class
  lacks is a compile error), a declaration kept in a `var`, or a walk: `held.attributes.each(set_integers)` with
  `set_integers(attribute: Attribute<Integer>)` reaches only the `Integer` attributes (a class, a union or a
  `type` such as `Console.Printable` names which; a nullable attribute needs a nullable one; a walk nothing fits is an
  error), and a function reading every attribute whatever it holds takes `AttributeDeclaration`. A bare
  `Attribute` is refused, and so is listing an instance's attributes as a value (`var attributes =
  held.attributes`, `.values()`, `.keys()`, a run-time name): walk them, and take names from the class
  (`Monster.attributes.keys()`). `.value = x` writes through the attribute's own class only; `.instance` (the walked object) exists only in a
  walk. `Call` of a declaration known only while running fills no arguments, and `part()` of a class known only
  while running answers a `Console.Debuggable`.
- A function declaration carries a list of wrappers that run around every call of it. A package adds one while
  compiling, from a function of its `singleton` class: `function.wrappers.append(logged)` on a function declaration known while
  compiling (a walk's parameter over `Class.functions`, `Door.functions["open"]`; a function value has no wrappers), usually inside a walk such as `Class.instances.each(wrap)`, at the top of its function (pick with `fallback`, never an `if`).
  A wrapper is `func logged(wrapped: Function, call: Call<T>): wrapped.returns`, compiled once per wrapped function:
  `wrapped` is the wrapped function bound to the call's object (`wrapped.instance`, `wrapped.name`, `wrapped.declaration`),
  `call.arguments["amount"]` reads or replaces an argument, `call.call()` (or `wrapped(arguments)`) runs the next wrapper
  or the body, and not calling on skips the call. A branch `if wrapped.returns == Nothing` that runs `call.call()` and returns
  serves functions that answer nothing. A declaration's `.wrappers` is a `List<Function>` of the wrapper functions, the first to run first. Spite never has decorators or annotations: wrappers are added only by code. A function nobody wraps costs
  nothing more. [metaprogramming.md](https://github.com/Spite-Language/spite_documentation/blob/master/metaprogramming.md#function-wrappers)
- No exceptions and no error values. Absence is a `T?` the caller must narrow (`if`, `fallback`, `crash`, `switch`).
  `null` only goes where a `T?` is wanted: given to any type without `?` (assigned, passed, appended, answered or
  declared) it is a compile error, never a silent `0`, `""`, first enum value or default object.
  `fallback condition` ends the function with what its answer type builds with no arguments (`null` for a `T?`,
  `0`, `false`, `""`, an empty list, or a fresh object of a class made with no arguments; an enum or a class whose
  constructor takes arguments has none, so a `fallback` there is an error: answer `T?` or `crash`); answer a `T?` when a
  caller must tell that from a real answer. `crash condition` halts on
  a developer mistake. Neither takes a message: the crash report shows the values, then a `spite.frame` per
  function on the stack, the ones the compiler writes included (an attribute's getter or setter at the attribute's
  line, `to_debug`, `to_json` or `_attribute_defaults` at its class's file and line 1).
  An `if` with no `else` that only returns what a `fallback` would is rewritten into that `fallback` (`fixed:`), its
  condition turned around: `<` becomes `>=` only between whole numbers (`fallback count >= 0 and count <= limit`), and a
  comparison of decimals stays under `not` (`fallback not (scaled > limit)`), since NaN fails every comparison.
- `crash flag` and `fallback flag` on a `Boolean?` pass only when it is there and `true`: `crash flags[index]` on a
  `List<Boolean?>` halts on `false` too. To test that it is there alone, write `crash flag == true or flag == false`.
- A narrowing, a `[]` proof included, lasts until a write or a call that may undo it or shrink the list (the compiler follows the call, whatever its answer is used for). Narrow again after
  one: the new check stays and tests at run time. A write or a call inside a branch that returns leaves it standing
  below the branch. A call in a condition counts too: `if rack.item and clear(rack)` proves nothing about `rack.item`
  when `clear` may write it; `if clear(rack) and rack.item` does. A proof made before a `while` and read in its
  body is undone by such a call anywhere in the body, since the next pass reads after it: prove it inside the loop.
  A call earlier in the same statement counts too (`clear_count(rack) + rack.item.number` is refused; read first),
  and a `then` never undoes its `else`. A `[]` proof also falls to a shrink through a local or parameter that may be
  the same list (`var alias = items`, `alias.clear()`) and to a count kept in a `var` before a shrinking call.
  A call through a function value reaches only the functions that can flow into it, a function value handed to a
  function that never calls it (an `==` of two function values) counts as nothing, and one handed to a
  function that only calls it counts as called where it is handed: `apply(this.listener)` undoes a proof the listener
  may change, so a read of it past that line is refused until you prove it again.
- Narrow a path itself, never a local copied from it: `var cu = bunda.cu` then `fallback cu` is rewritten to
  `fallback bunda.cu` unless something may change `bunda.cu` before a read of `cu`. A call handed anything on the
  path (`clean(bunda)`, `bunda.clean()`) always counts as one that may, so that copy stays, and so does a second
  `fallback bunda.cu` after it; `clean(cu)`, and an own `clean()` after copying an own attribute (`this` is not
  counted), are followed like any call.
- Only a path with no call in it narrows: `if thing.pop().held` proves nothing about a second `thing.pop().held`
  (it calls again); write `var held = thing.pop().held` and narrow `held`. A getter path (`thing.reading`, running
  `get_reading()`) narrows while the getter only reads; if it may write anything, a second read after the check is an
  error: hold it in a `var` the same way. `thing.pop().class == Thing` still calls `pop` once.
- `while given and turns < 2` narrows `given` in the body like an `if`, and each pass tests it again, so the body may
  write it. An `or` narrows nothing inside, except an `or` of class tests of one value: `if value.class == String or
  value.class == Integer { }` compiles the block once per class, each copy narrowed to its class, and a use is refused
  only where one of them does not fit (`a Holder cannot be used where an Integer is needed: ...`). A class is never
  compared with a type: `if value.class.satisfies_type(AnyCustom) { value.key }` asks whether the class fits it and
  narrows a value held as a `type` or a union to that type (`value.class == AnyCustom` is rewritten to it or refused,
  in generic code, walks and code no copy builds too, and `item.class == $wanted_type` where a copy binds it to a type,
  a `switch` case is never a type, and a value of a `type`, `Component?` too, is not switched on); in a generic, `$item_type.satisfies_type(Named)`, never `$item_type == Named`,
  and `Pet.satisfies_type(Named)` is true when every class of the union `Pet` fits. `if amount > 100 or
  amount < 0 { return 1 }` proves both sides below it.
- A number that may be null is narrowed before arithmetic, a comparison, an argument or a `return`, whatever its width; only `==` and `!=` take it as it is, and `var zeroed: Integer = pair` on its own line is 0 when `pair` is null.
- A comparison is a call on its left side (`a == b` is `a.equals(b)`, `a < b` is `a.less_than(b)`), so the right side goes into the left's type like any argument: write the wider number on the left, `total > count` with a `Long` `total`, `color_type == buffer[0]` with an `Integer` `color_type` (a `Byte?`; a missing byte equals no number). The other order is swapped by the compiler with a `fixed:` line when the swapped form fits, and refused naming both fixes (narrow by hand on its own line, or swap the sides) where it cannot rewrite the line. Where neither order fits (an `UnsignedInteger` or `UnsignedLong` beside a signed number) it is the assignment's error: narrow one side first. Arithmetic also wants the wider operand first.
- A number put into a narrower one is `null` when it does not fit: `var small: Tiny? = count`, then narrow `small`; `var small: Tiny = count` compiles only where the compiler proves it fits: inside `if count >= smallest and count <= largest { }`, or past `fallback held and held <= largest` for a `T?` local `held`. A decimal into a whole number or a `Double` into a `Float` is written only on its own line, `var whole: Integer? = reading`, or `var whole: Integer = reading` where a condition that holds bounds it on both sides (`if reading >= smallest and reading <= largest { }`); `if reading > largest or reading < smallest { return 0 }` does not bound a decimal, since `nan` fails every comparison and gets past it.
- A whole number of three or more digits (not a power of ten or two) is named by a private attribute
  (`var _days_in_400_years = 146097`), except the answer a test compares in its `crash`: `crash boxes.count() == 1001`
  inside a `test_...` function stands as written, and so does a number that is a tag attribute's whole value
  (`attack_speed={1.2}`, `width={146}`, `key={146}`: the prop names it, in a `--hot-reload` build too; `width={146 * scale}`
  still needs a name, and a private attribute read only as one prop's whole value is inlined into the brace for you, `fixed:`).
- Never write defensive code: a check on a value the compiler already proves is removed, and says so.
- A local or attribute nothing reads is an error (or removed for you when making it does nothing); a function nobody
  calls and a `type` member nothing reads are not, since other code or packages may use them. Never add a read only
  to silence the check.
- A `crash` whose condition the compiler decides is false, in a function the program always reaches, refuses the build.
- No lambdas, no destructuring, no overloading, no `async`/`await`. Pass a named function; one name is one
  function; the compiler decides what runs at once. A function is passed by its name alone (`_set_body`, never
  `_set_body(null)`, which is a call), and one taking `T?` fits where one taking `T` is needed: write no helper for it.
- A call or a constructor is never an argument of another call: compute it into a named `var` first.
- A user interface tree may be written as tags (JSX), after `return` or `var name =`, or on its own line in a
  constructor that takes no arguments: a top-level tag is the component's own tree (`child.parent = this`,
  `this.children.append(child)`, in written order), and the tags inside a tag are passed to it as one more
  attribute, `tag.children = [...]` once through `set_children` (each `child.parent = tag` first); there an
  `if`/`while`/`switch`/`var` line among a tag's children is a statement whose tags are passed to that tag. Each tag is a construction
  with no arguments, each attribute an assignment, and the children one assignment of a list, `view.children =
  [text, badge]` (each nested tag or `{value}` one entry, typed by the `children` attribute, through `set_children`
  when declared; a whole list is `children={list}`); a lowercase tag calls the function of its own name with its
  attributes as the parameters, by name (`<weapon grade={1} />` is `weapon(1)`), and takes no children. A `{list}`
  on its own line at a constructor's top level attaches the list's entries to `this`, in order, as inside a tag. A tag names a class as
  code does: `<ClassPicker />` inside `sidebar/`, never `<Sidebar.ClassPicker />` (rewritten with a `fixed:` line). A component
  is built from its constructor, with a plain `while` for repeated children, and the code there whose result reaches
  a tag runs again when what it reads is written; `render()` is an ordinary function and there is no fragment. A class that declares `var node = Node(this)` (no tree type written: the compiler gives every
  such node the type `Spite.Tree.Placed`; a library names its own, `Node<Slop.Component>(this)`) places its tags
  through `node` instead (`holder.node.append(child)`, no `parent`/`children`), and `node.closest(Kind)`,
  `find(Kind)` and the other lookups take a class or a `type` and answer the objects as asked for; where every tag
  placing the class has `Kind` above it, `closest(Kind)` is proven present, and where that `Kind` is always the same
  number of parents up it reads that many parents, no walk. In such a tree a wrapper writes `{children}` where its
  written children go (nothing declared, no `set_children`): they are made right there, so their `parent` is the
  brace's tag and `closest(Camera)` is proven through it; props keep the writer's scope and re-run on every set made,
  and a loop counter or other block local they read is kept per tag (its type read from its declaration). A live
  `if`/`while` among them matches its tags by `key` or position in each set, like any live block, and a `var`
  written among them before it is a local it reads. While a brace or live block runs, a tag it makes, even in a
  function it calls (`{rows()}`), takes back the object that tag made on its last run (by `key`, else position), so
  rows keep their state. Where tags are placed, an `if`/`else` may sit directly inside a
  branch of another `if`/`else` when its branches place tags (`if themed { if disabled { <Grey /> } else { <Lit /> } }
  else { <Plain /> }`); anywhere else, and for an inner choice that only picks a value, that nesting is an error:
  name the inner choice in a function. A live piece
  only reads: a brace or live block that assigns an attribute, writes through one or changes a list it holds is
  refused (write in a handler). See the markup section of [reference.md](reference.md).
- A comment is one line outside functions and nothing but a link to a markdown heading, relative or
  `https://github.com/Spite-Language/<repository>/blob/master/<page>.md#<anchor>`. Function bodies hold no
  blank lines: name the part and call it.
- Every object is a reference counted by the compiler. Two objects that hold each other (a parent and its
  children) are plain references: the compiler finds the back reference and frees the cycle. Keep the back
  attribute nullable (`var parent: Parent? = null`), set where the child is made or stored (through any number of
  calls and attributes); it may hold a union or a `type` when every class it may hold keeps the child the same way. A
  plain `var parent: Parent` frees only when no child outlives its parent: made by it (`Child(name, this)`), kept only
  in its list, used only while the parent is held by `this`, a parameter or an outer-block local never assigned again;
  never returned, stored elsewhere, copied or handed to a function value, and neither class's `drop()` reads the list
  or `parent`. Every other cycle is freed too, with nothing written or cleared: the compiler marks where a cycle can be
  closed (never a store into an object nothing else holds yet, such as a tree a function builds before handing it on) and frees it at a drop point (the one that lets it go while such objects are few, later as they grow, at the latest once they have grown fourfold), all its `drop()`s before any of its memory, in a program that
  runs work on threads too (checked where no other thread runs the program's code). Two objects made side by side and linked to each other directly are freed when
  neither leaves that function, through one `partner` attribute both ways too (the compiler clears the slot that
  closed the cycle as the names go, so that `drop()` sees `null`), and so is a pair where one is reached through an
  attribute of an object the function made (`last.first`) and the other is held by an outer-block `var`, even when
  another function links them, as long as nothing the function made leaves it and that function is called nowhere
  else (the one reached through the attribute points back); when one leaves it, another function called from
  elsewhere too links them, or a function that calls itself links the pair the other way one attribute deeper, the
  pair is freed by that count instead. A function that calls itself one attribute deeper each call (`pair_down(link.next, second)`) links a pair
  like any other function. An attribute whose default names its own function (`var act:
  Function<Nothing> = rest`) is freed with its object when it is only called, narrowed or set to `null`;
  `copy()` binds the copy's value to the copy. Freeing takes no stack per level: a structure a million levels deep
  frees wherever its depth is (first child, `left`, last link), so build it the way that reads best.
- Singletons are bound once beside the attributes (`var console = Console()`), never called inline.
- `console.print` and `console.error` end a line; `console.write('output', "", text)` writes without one (`'error'` for the
  error stream). Color a piece with `Console.Styled(value, look)`: on a terminal only, so output and tests stay plain.
- An attribute the constructor fills on every path has no default (`var pet: Pet`), written below the attributes
  with one; nothing may read it before the constructor gives it (no earlier line, called function, `this` or
  default; a default only naming a function, `var act: Function<Nothing> = rest`, reads nothing until
  something calls `act`); every other attribute has a real default, never `var pet: Pet = null` (`null` only goes where a `T?` is
  wanted).
- Files the program carries in its executable are preloaded, never read beside it at run time: `preload "assets"`
  (written like `load`, a folder or one file) and `var assets = Volume("assets")` beside the attributes, named by the
  last folder as spelled on disk; `assets.file("levels/first.txt")` is a read-only `File` whose path is
  `assets://levels/first.txt`. A `preload` no `Volume` reads, or a `Volume` nothing preloads, is an error.
- Write the literal, not its type: `var grow = 0.0`, `var count = 0`, `var scale = 1.0` (a `Float`/`Integer` written
  beside a literal that already says it is removed with a `fixed:` line, `var scale: Float = 1` becoming
  `var scale = 1.0`; `Long`, `Double`, `T?`, a `type` or a union stay), and leave out the `<...>` literal arguments
  decide: `Vector3(1.2, 1.3, 1.8)`, not `Vector3<Float>(...)` (rewritten the same way); `List<Integer>()` and a
  construction with a non-literal argument keep theirs. Neither is fixed in a generic class, a walk's copy or a file
  with markup.
- An attribute's type may be left out when the compiler reads it from the default's signatures, as a local's: a literal,
  a list or dictionary literal (a literal is the library's type whatever the class is named), a constructor (a generic
  one's `<...>` read from its arguments, `var still = Vector3(0.0, 0.0, 0.0)`), a class's function (`var full = Thing.Full()` is what `Full` answers),
  another attribute, a member read (`class.source_files`), a `[ ]` read or a chain of calls whose functions declare their
  answers (`var texture = _source.with_layer("a").texture()`). A default that reads its own type through other
  attributes (`var a = b.next()` beside `var b = a.next()`) is an error naming the circle, and one answering nothing or
  only `null` needs `var base: Thing = ...`.
- `JsonWriter<T>()` writes a value by calling its `to_json()`, which every type answers (a class without one answers
  the object of its attributes; declare `func to_json(): String` to write it your way), so a union whose members all
  answer it is written too, `Json.Value` included: `JsonWriter<Json.Value>()` writes back what `JsonReader<Json.Value>()`
  read.
- Between Spite programs and for saves, `BinaryWriter<T>()`/`BinaryReader<T>()` carry every value a message holds
  with no code of yours: an enum as its number (number an enum's values with `=` so saves survive reordering), `T?`,
  lists and dictionaries of them, a `Class` as its `.fingerprint` (read back from `Class.instances`, the program's own
  classes), and a value held through a `type` of attributes as those attributes (read back as the `type`'s object). Not
  a union, a function value, or a `type` asking for a function; the reader makes a class with constructor arguments
  only when its constructor just stores each parameter in a public attribute (`Vector3<Float>`, `Color`). An attribute holding another object crosses as a copy; to name
  an object the other end has, give it a number and write that. What to send, when and to whom is the program's.
- A `[` on a new line starts a list literal, never an index into the line above: `[Root].each(registry.register)`
  is a statement of its own.
- Every place names what it holds: an attribute, a parameter, an answer, a local and a generic's value are a class, a
  union of classes, a `type` of what the value is used through, or a `$name`. `Anything` is not part of Spite and
  writing it is an error naming the place (`'Anything' is not a type: say what the parameter 'held' holds, ...`); a
  `type` or union with no members is an error too (only `Nothing` is empty). For "any object" write a `type` of what
  you use: every class answers `to_debug()`, so `type Shown { to_debug: Function<String> }` takes any object,
  numbers too, and a component is a `Component`. `Class.instances` lists the program's classes. The language's own
  classes name what they hold too (no type only the compiler fills): `Attribute<Value>.value` is a `Value`, and a
  hole or `to_string()` on a value of a `type` needs each class reaching it to have its own (`'Crate' does not fit type
  'Printable': it has no function 'to_string'`); one holding none shows `null`. `troll.attributes[declaration]` is troll's `Attribute<...>`
  everywhere, in a walk or a template too: read and write the field through `.value`
  (`copy.attributes[attribute].value = price.attributes[attribute].value`); any other declaration as the key, in a
  walk too, must be of troll's own class and kept in a `var` given once, and `troll.attributes[health].value` read
  straight off it is troll's `health` with its own type (an `Integer` adds and prints), as is `.value` off a literal
  name and off a `Attribute` kept in a `var` given once from either (`var bound = troll.attributes[health]`, the
  field as it was then). Inside its own class it is bare,
  `attributes[declaration]`, as for its own attributes (`this.attributes` is refused). `troll[attribute]` is `troll.get_at(attribute)` there too, refused on a class without `get_at`.
- A function taking a `union` or a `type`, or a generic of one (`List<Shown>`, `List<Named>`), is compiled once per
  argument type a call hands it, and each copy is checked as if written for that type: `shown(healths)` with a
  `List<Health>` compiles while the body only does what a `List<Health>` can, and `items.append(sword)` in it is
  `a Sword cannot be used where a Health is needed: ..., in its copy for (List<Health>) that the call at line 3 in
  Armory.Armory makes`. A list is never cast: a value whose class is known only while running reaches the function as written. Constructors are copied too, and a variadic parameter whose values are all of one class.
- `list.sum()` adds the members with their own `+` (numbers, text, any class with `sum(other)`) and answers a `T?`,
  `null` when empty; `list.sum_by(measure)` adds what a function answers for each, in the number class it answers (`Float`, `Long`, `Integer`, ...).
- Bytes are a `Buffer` (`Buffer()`, `append(byte)`), never a list: `List<Byte>` is an error, written or made (a literal
  of `Byte` items, a call answering one such as `map_<plural>` over a `Byte` attribute, a generic class of yours bound
  to `Byte` that keeps a list of it).
- One character of a text is a `Rune`, not a `String`: `text[index]` answers a `Rune?` (byte index; `null` inside a
  character), `rune.unicode` is its number, `Rune(233)` makes one, and `rune.to_string()` is its text. `letter == "/"`
  compares runes: `==` becomes `equals`, and `"/"` casts through `Rune(from: String)` (one character; other text halts).
- A `String` is immutable: no function writes into it, each answers a new text. Build text by assigning the name a new
  one: `text = "{text}{piece}"`, `text = text + piece`, one character from its number `text = "{text}{Rune(code)}"`
  (appended in place when nothing else holds the text, so a loop of these is linear). `second = first` names the same
  text; `second = "{second}A"` leaves `first` as it was. Bytes become text with `buffer.read_as_string()`.
  `append_code` is private (`'append_code' is private to 'String', as '_append_code'`), refused and never rewritten
  (a rewrite would change what another name holding the text sees).
- `a == b` and `a != b` are `a.equals(b)`: `b` casts to what `equals` takes (the class itself without an `equals`),
  so comparing a `Price` with `"cost"` is a compile error naming `Price(from: String)` unless that cast exists; a text is
  no exception. With a `to_string()` and no such cast it is refused naming the fixes: `"cost" == price` or
  `price.to_string() == "cost"`. Never expect a comparison across types to be `false`.
- Every class has `equals`: one without its own compares every attribute with that attribute's `==` (private ones
  too, back references such as `parent` included; cycles never loop), so two `Point(1, 2)` are equal, a deep copy
  equals its original, and `list.contains(item)` finds an equal item. A value typed by a `type` or a union
  compares through the class it holds: the same class calls its `equals`, different classes are not equal, two `null`s
  are equal and `null` never equals a value. Two function values are equal when they are the same function on equal
  instances (`reader.changed == other_reader.changed` asks `reader == other_reader`; another function is never equal),
  so `handlers.index_of(screen.show)`, `contains` and `handlers.remove(screen.show)` find and remove a handler in a
  `List<Function<...>>`, generic code too; `===` on them asks for the same function on the very same instance.
  `==` always means `equals`. To ask whether two names hold the very same object write `a === b` (`a !== b` for
  not), and only where that is truly meant (a copy is a new object, a back reference points at this very node): it
  pins the object, so the compiler can no longer share a copy with its original. `===` works on objects of one class,
  on a `type` value and on a union of classes with no narrowing first (`part === wanted` with a `Part`
  from a list), and a `T?` side needs none (two missing are the same); on a number, `Boolean`, `String` or enum it
  is an error naming `==`, and `a.is_same_instance(b)` written is refused naming `a === b`. A `Dictionary` keyed by an object still keys by identity.
- Only a generic class takes `<Type>`: `Phase<Integer>` on an enum, a union, a `type` or a number is an error. The
  entry class is never generic; put what needs `generic` lines in a class it makes.
- A union or `type` that two classes of a folder declare alike is moved by the compiler to the folder's class
  (`bunda/bunda.spite`, created if missing); every class inside the folder writes `Pet`, a class outside `Bunda.Pet`.
- A union lists classes directly: a `type` or another union as a member is an error at its line; a class written
  with its codegen values (`Bunda<Cu>`, `List<Integer>`) is a class of its own and a member like any other, and a
  `switch` names each copy with its values (`Bunda<Cu>:` and `Bunda<Glow>:` are two cases). Write the
  inner union's classes into the outer one; for a `type`, list the classes that fit, or take the `type` itself where
  any class that fits will do (a function taking one is copied per class). Every member
  error points at the member's own line, and a union in a generic class nothing makes is checked all the same.
- Name another class's union or `type` through its class, never bare and never by declaring a copy: `Sibling.Type` in
  the same folder, `Folder.Class.Type` from elsewhere, bare only inside the declaring class and the classes nested in
  it (`func shown(component: Framework.Component)`). It compiles
  exactly as a copy declared in your own class would, so a shared `type` serves wherever several classes meet.
- A class of the file's own folder is written plain, never through that folder: inside `sidebar/`,
  `Picker()`, `List<Picker>`, `Picker.Mode`, `<ClassPicker />`. `Sidebar.Picker` there is rewritten to `Picker` with a
  `fixed:` line, unless the class itself declares a `Picker` (then the path is what tells them apart).
- The compiler fixes what has one fix, and prints `fixed:` for each: declarations out of order, a local or parameter
  with one right spelling, a file or folder of the program with one right spelling (renamed on the disk with every
  `load` naming it: `ToolHelper.spite` becomes `tool_helper.spite`), a keyword one letter off, `import "folder"` or `require "folder"` on its own line inside a function (becomes `load "folder"`), a local or attribute that does nothing and is never read, a
  `load` nothing names (a name in any file of a loaded folder counts, reached or not), a `load` of the standard library (every program has it with no `load`; `--standard-library-path=<folder>` names another), a line ending in `\r\n` or `\r` (a
  Spite file ends every line with `\n`), a check on a proven value, an `if` or `while` decided while compiling, statements after a `return`, borrowed syntax with one Spite spelling (`+=`, `++`, `&&`, `||`, `!`, a line-ending `;`, `&Type`, `let`/`const`, `fn`/`def`, `nil`, `elif`, `new X(`, `this.name`, `assert`, `load("x")`, `2.5e3`, `1__000`), `value[attribute]` in a template over attributes (becomes `value.attributes[attribute].value`), old and abbreviated spellings (`Int`, `Bool`, `LocalDate`, `sqrt()`, `abs()`, `upper()`, a number's `text()`), `'word'` where text is wanted, an unknown type with one class it can mean, a class's `type` named outside it, an operator's function called by name (`a.sum(b)`, `names.get_at(0)`, `negate()`), `creature == Fish` (becomes `creature.class == Fish`), a getter or setter called by name, a conversion by name the place already makes, `<...>` on a class that is not generic, an empty constructor, `is_singleton()`, `"a " + name` (becomes `"a {name}"`), an `if` holding only an `if`, a local only returned, and a member named outside snake_case (renamed in every file). A choice stays
  an error. Fixes are written only inside the root's namespace (the program's folder and the `spite/` beside it): a
  loaded package, a loaded folder, a repository pinned to a commit and the standard library are never rewritten, so a
  mistake with one fix there is the error naming the package's file, which the package's own compile (`--check` in its
  folder) fixes, except the order of a file: one of the program's own repository (nearest `.git` at or above the
  program) is grouped wherever it sits, one outside it is never refused over its order; what the compiler removes only because of this program's reach (a copy or check across any call or
  through a getter, a value proven present only in this program) stays in the package with no error, so a loaded file
  is judged the same whoever loads it. A check or `if` it would remove because of a narrowing
  stays when a later call or loop pass takes that narrowing back: the compile fails on that instead.
- To tell readers that something changed, hold an `Observer<Value>`: one per watched field, private and named after
  it (`_helmet_observer`), told with `notify(value)` after the field changes; readers `subscribe` one of their
  functions. A `List` or a `Dictionary` tells its own changes (`names.subscribe(rows.changed)`, a `ListChange<T>`
  with `kind`, `index` and `item`). Never keep your own list of function values for this, and never guard a `notify`:
  an observer type nothing subscribes to is left out by the compiler, field and calls. A subscribed function never
  keeps its reader alive, and subscribing thousands costs the same per call as subscribing one.

## Installing this skill in a project

Copy this folder (`SKILL.md` and `reference.md`) into the project's `.claude/skills/spite/`, or into
`~/.claude/skills/spite/` for every project.
