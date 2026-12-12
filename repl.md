# REPL and live reload

`spite --repl` starts your program with a console attached. You type Spite at the `spite> ` prompt, and the line
runs inside the running program: an expression prints its value, a statement just runs. There are no commands to
learn, because every line is ordinary code: to see what a class holds you ask reflection, to print you call
`console.print`, and to make an object you make one.

```text
spite> monsters.count()
2
spite> player_name = "Aria"
spite> player_name
Aria
spite> monsters[1]
Monster { name: "Orc", health: 50 }
spite> var ogre = Monster("Ogre", 70)
spite> ogre.roar()
Ogre roars!
```

`--hot-reload` swaps the code you save into a running program, keeping its state
([Live reload](#live-reload---hot-reload)), and `--repl-port` serves the same lines to a tool or an AI over a local
socket ([Remote](#remote---repl-port)).

The REPL and live reload compile new code into a program while it runs, so they run on Windows: a
Linux build has neither ([compiler.md](compiler.md#linux-builds)). A REPL or live-reload
build is slower on purpose: it trades speed for what it tells you while the program runs. Never measure
performance with one; benchmarks use a production build
([Measure only a production build](compiler.md#measure-only-a-production-build)).

## The program this page uses

```gdscript title=repl_program/monster.spite
var name: String
var health: Integer

func Monster(new_name: String, new_health: Integer) {
    name = new_name
    health = new_health
}

func roar(): String {
    return "{name} roars!"
}

func is_alive(): Boolean {
    return health > 0
}
```
```gdscript title=repl_program/repl_program.spite entry
var console = Console()

var player_name = "Hero"
var player_age = 20
var monsters = List<Monster>()

func ReplProgram() {
    var goblin = Monster("Goblin", 30)
    monsters.append(goblin)
    var orc = Monster("Orc", 50)
    monsters.append(orc)
    console.print("player", player_name, "age", player_age)
    var monsters_count = monsters.count()
    console.print("monster count", monsters_count)
}
```
```output
player Hero age 20
monster count 2
```

A REPL build is an [inspectable build](compiler.md#development-builds-and-tree-shaking): it builds what a plain
build builds and accepts every program a plain build accepts, and every function can still be called from a line,
since a line that calls one the program never called compiles it and adds it to the running program. An attribute the program's own code never reads is still an error
([style.md](style.md#nothing-unused)), which is why `Monster` above has an `is_alive()`.

## Typing Spite into a running program

```
spite --repl
```

The program starts and the prompt appears at once. A line you type runs the next time the program waits (a
`program.sleep`, a file or socket read) or finishes a pass of one of its loops, so it sees the program between two
steps, never halfway through one. Once the constructor has returned, a line runs as soon as you press Enter.

- **An expression prints its value**: text as it is, anything else as `to_debug()` shows it (`3`, `null`,
  `Monster { name: "Goblin", health: 30 }`, `["a", "b"]`). A statement (an assignment, a call that answers
  nothing, an `if`, a `while`) prints only what it prints itself, and so does an expression whose text is empty.
- **`program` is the running entry instance**, and its attributes and functions can also be named bare:
  `program.player_name` and `player_name` are the same thing, an attribute or parameter typed as a union
  included. A name starting with `_`, and a function taking a
  variadic parameter, are reached through their own code, not from a line.
- **A line is ordinary code.** It can call any function, `console.print("a", 1, true)` included, make objects,
  name any class, and reach a singleton by its name, `World().entity_count()`, exactly as the program's own code
  does.
- **`var` and `func` stay.** `var strongest = monsters[1]` keeps `strongest` for every line after it, and
  `func healthy(): Integer { ... }` declares a function the next lines can call. Declaring the same name again
  replaces it. A `var` keeps a number, a `Boolean`, text, an enum value or an object of a class (a `List` and a
  `Dictionary` included), each in a slot the compiler keeps for its name and its class; a value of a `union`, a `type`
  or a function lives only in its own line.
- **A line that opens a block continues** on the next one, under a `...> ` prompt, until its braces close:

```text
spite> func healthy(): Integer {
...>     var total = 0
...>     var index = 0
...>     while index < monsters.count() {
...>         var monster = monsters[index]
...>         total = total + monster.health
...>         index = index + 1
...>     }
...>     return total
...> }
spite> healthy()
80
```

- **A line meets every rule the program's own code meets**: privacy, no call inside an argument, names, nothing
  unused, and the rest. `monsters[0].roar()` is refused, since `monsters[0]` may be missing, and the error's place is
  the line as you typed it, where a file's error names the file and line number (a block or a `func` names its own
  line). A typed line is never rewritten, so a check the compiler would remove from a file (a `crash` on a value that
  cannot be null) is refused, naming the fix. Rules about where things sit in a file do not apply to a line, which
  has no file: a line reaches a singleton by its name, `Program().exit(0)`. The forwarders and storage the compiler
  writes around your line are its own code and are not checked:

```text
spite> console.print(monsters.count())
console.print(monsters.count()): error: 'monsters.count()' is called inside an argument of 'console.print': compute it first into a named 'var' and pass the name
```

- **A line that does not compile** prints the compiler's error, and nothing changes: the session and the program
  are as they were before the line.
- **A line that only calls a function answers at once.** `shot("intro", 2)`, `step(3)` or `total()`: a call of one of
  the program's own functions, handed only literals (text, whole numbers, decimals, `true` or `false`), whose
  parameters are all `String`, `Integer`, `Long`, `Float`, `Double` or `Boolean`, compiles nothing while no file of
  the program changed: the call runs straight away and prints what the function answers. Any other line, or the
  same call after a save the program has not taken yet, compiles as described below.
- **A line never rewrites a file of the program.** A line can reach code the program never ran before, where the
  compiler finds something it would fix in the file (a check that proves nothing); the line compiles with the file as
  it is, and the fix waits for the next build.

Questions about the program itself are lines of Spite too, answered by reflection
([reflection.md](reflection.md)):

```text
spite> Monster.attributes.count()
2
```

`Monster.attributes` and `Monster.functions` describe a class, and `Program().live_allocations()` and
`live_bytes()` answer what the heap holds ([memory.md](memory.md)).

### A line waits for what it reads

A line can arrive while the constructor is still building the program. It runs at a check point only when every
attribute of the program it reads is set there: an attribute declared with a value other than `null` is set from
the start; one that may be `null` and is declared with `null` or without a value is set once it holds a value. The
compiler finds what a line reads, through the program's own functions it calls, and a line reading none of those
runs at once. A line that reads one still unset waits for the next check point, and lines sent after it wait
behind it. If the constructor has returned and it is still unset, the line answers, as an error, instead of
running:

```text
'snapshot' is not set yet at this point
```

So `shot_path("first", 2)` sent while the constructor is still loading runs once `snapshot` is made, and never
against a half-built program. A line that only reads attributes declared with a value, or nothing of the program
(`1 + 1`), runs where it arrives.

### A line that crashes

A line that crashes while it runs (a `crash` that fails, a missing list item, a division by zero) stops only that
line. The report is printed as a plain run prints it, the line's answer says so, and the program goes on from the
check point where the line ran, with what the line changed before it crashed:

```text
spite> third()
spite: the program stopped at shop/shop.spite:12 in Shop.third, site 2b3c125e (item is null)
the line crashed, and the program goes on
spite> names.count()
1
```

Over `--repl-port` the answer is `{"ok":false,"error":"the line crashed, and the program goes on:\n..."}` with the
report (its first line and its `spite.frame` lines). A native fault's report is printed but not repeated in the
answer. A line that overflows the stack is rescued every time it is typed, not only the first.

### Input and ending

While the REPL is open, everything you type is the REPL's. A `Console.read_line()` in the program answers `null`,
as if the input had ended, instead of waiting for the keyboard.

The end of input (Ctrl+Z then Enter on Windows), or a line calling `Program().exit(0)`, ends the program: the end of
input the normal way, with everything released and memory balanced. **Ctrl+C ends it at once**, whatever is
running, your line or the program's own code, with exit code 130.

## Loading what you changed

The REPL does not watch your files: what you are poking at does not change under you because you saved something.
A line is compiled against the files as the program loaded them, and a line typed after a save that was not loaded
yet is refused, naming the file. When you want a change, load it:

```text
spite> load "monster.spite"
rebuilt Monster
spite> ogre.roar()
Ogre roars louder!
```

The path is read from the entry's folder, as a program's `load` reads it, and the file keeps its place in the
load order, so what goes live is what a fresh start would choose
([monkey patching](packages.md#monkey-patching-mods) included). A new file of the program's folders is loaded the
same way. Everything the program held stays: objects, singletons, and the `var`s you typed. What a reload can
change, and what it refuses, is the same as for a save ([What a reload can change](#what-a-reload-can-change)).

If you would rather have every save swapped in as you make it, start the REPL with the watcher too:

```
spite --repl --hot-reload
```

`load` still compiles a file at once when you do not want to wait for the watcher.

## Remote: `--repl-port`

```
spite --repl-port=4000
```

The same lines, sent over a socket instead of typed: a tool, a test or an AI on the same machine drives the running
program with them. Before the constructor runs the program listens on `127.0.0.1:4000` **only**, takes one client
at a time, and there is **no authentication**: anyone who can reach that port on that machine can run any code in
the program. This is a local development tool, never something to expose past `127.0.0.1`. Each line is run where
a typed one is ([Typing Spite into a running program](#typing-spite-into-a-running-program)), in the same session:
a `var` declared over the socket is there for the next line, and for the console when the build has both
(`--repl --repl-port=4000`). When the constructor returns the process stays up, serving lines, until a line ends it
(`Program().exit(0)`) or, with `--repl` as well, the console's input ends. The port is a `Build` field, so changing
it means building again, and a port another program holds stops the program before its constructor runs, with
`error: the REPL could not listen on 127.0.0.1:<port>, which another program holds: build with another --repl-port`.
The run that listens writes its port beside the executable (`.spite/build/<name>.repl_port`). A program that starts
its own executable again, as `Test` does for each test, makes runs that find the port held by a run of the same
program: such a run goes on without the port and says so on its error output (`spite: another run of this program
serves 127.0.0.1:4000, so lines sent there reach that run, not this one`), so lines keep reaching the run you started.
The program's own `Tcp` and `Udp` sockets and the REPL's never disturb each other. `--repl-port` carries the swap
machinery as `--repl` does, and the file watcher only with `--hot-reload`.

Talk to it with the compiler's own client:

```
spite --connect=4000
spite --connect=4000 --command="player_name"
```

With no `--command` it is interactive: a `spite> ` prompt that sends each line and prints the answer as
`value (type)` or `error: message`. With `--command` it sends that line, prints the raw JSON answer, and exits,
which is the form tests and AI clients use. `--connect` runs from any folder, since it builds nothing. Nothing
listening on the port is `error: nothing is listening on 127.0.0.1:4000` and exit code 1, and so is a port outside
1 to 65535: `error: --connect takes a port number from 1 to 65535: spite --connect=4000` (`--repl-port` is refused
the same way, with its own name).

## The wire protocol

One line in, one line of JSON out: `{"ok":true,"value":"...","type":"Integer"}` when the line ran,
`{"ok":false,"error":"..."}` when it did not compile. `value` is what the console would print (empty for a
statement) and `type` the class of an expression's value. A line that opens a block is answered
`{"ok":true,"value":"","type":"","continues":true}`, and the block's last line is answered with what the whole block
did. A multi-line answer uses `\n` inside its one JSON string, never a real newline on the wire. The wire format is
JSON, but it is not a promise: it is free to become whatever an AI client reads best.

In a build with `--hot-reload`, a line first swaps in every saved file the watcher has seen settle, so a tool that
saves a file and then sends a line runs it against the new code:

```text
$ spite --connect=4000 --command="monsters.count()"
{"ok":true,"value":"2","type":"Integer"}

$ spite --connect=4000 --command="player_name = \"Aria\""
{"ok":true,"value":"","type":""}

$ spite --connect=4000 --command="monstrs"
{"ok":false,"error":"monstrs: error: 'monstrs' is not a local, an attribute or a function of 'Spite.Session'"}
```

A line that does not compile answers the compiler's error, and the program and the session stay as they were. So
does a line whose reload is refused because a saved file does not compile or changes what a reload cannot take: the
answer is `{"ok":false,"error":"..."}` with the compiler's words, and a file the compiler fixes on the way (a Windows
line end) is fixed by the compile the server runs, never by a second server. A line the compile server does not answer
at all (it is not listening after ten minutes) answers `{"ok":false,"error":"the compile server did not answer, so the
line was not compiled: send it again once the server listens"}`; a line is never left without an answer. For
an AI driving this: send one line per `spite --connect=4000 --command="..."` call, read the JSON back, and branch on
`"ok"`. Ask reflection first (`Monster.attributes.count()`) to see what is there.

## Live reload: `--hot-reload`

`--hot-reload` builds a program that can take new code while it runs. Save a file of the program, and the program
is compiled again; the functions whose machine code changed are copied into the running program and swapped in
the next time it waits or ends a pass of a loop, the same moments a REPL line runs at. Objects, singletons
and everything a line changed stay as they were: functions change, objects whose class gained or lost attributes
move to the new ones, a changed literal default reaches the objects still holding the old one, and `Environment`
reads its settings again when a save gives one a new default. Every function sits in a slot so it can
be swapped, which makes the build slower; measure performance only with a production build
([Measure only a production build](compiler.md#measure-only-a-production-build)).

```
spite --hot-reload --repl-port=4000
```

It works with or without a REPL. Each swap, or each save it refuses, is one line on the program's error output
(`spite: rebuilt Monster`). With `--repl-port` as well, a line sent over the socket first swaps in every save the
watcher has seen, so a tool that saves a file and sends a line never polls. `--repl` and `--repl-port` carry the
same machinery without the watcher, so a file changes there only when a line `load`s it
([Loading what you changed](#loading-what-you-changed)). A development build does not include any of this unless
you ask: the slots cost every call a jump.

**A `--hot-reload` build is made to start fast, not to run fast.** It accepts every program a plain build accepts:
it builds the functions the program reaches, as a plain build does, and proves what a plain build proves. The program
starts first: the proofs that only judge it run right after, in the compile server, and what they refuse is printed on
the program's console (`spite: the proofs after the start refuse the program now running (a save that fixes it clears
this):` and the listing), as the checks after a swap are. A program started alone is proven once its server starts. A fix
it writes restarts the compile as a plain build's does, so the fixes and refusals it tells before the start are a
plain build's, the ones a first fix exposes included. A new
version of a class that calls a function nothing called before compiles it with the reload and adds it. It runs no
optimisation pass over the machine code at all, keeps every value in a frame slot of its own instead of
allocating registers, inlines no call, and every call goes through a slot a reload can
re-point, so it runs slower than a production build: speed is measured on production builds. A save compiles the
program again but writes only the functions whose code changed; a REPL line that only calls a function of the
program with literals compiles nothing and answers in the time the call takes. For the Theseus UI mockup, a program
whose tags write very large constructors, the program answers its port about two minutes after it starts, a call
such as `tour()` answers in a quarter of a second, and a save reaches the next picture in one and a half to two and
a half minutes on a busy machine. A reload compiles with exactly the flags the program was built with. Live reload runs on Windows.

```gdscript title=hot_counter/monster.spite
var name: String

func Monster(starting_name: String) {
    name = starting_name
}

func roar(): String {
    return "{name} roars"
}
```
```gdscript title=hot_counter/hot_counter.spite entry
var console = Console()

var monster = Monster("Goblin")
var visits: Integer

func HotCounter() {
    visits = 1
    var welcome = greeting()
    console.print(welcome)
}

func greeting(): String {
    return "hello, visit {visits}"
}

func monster_roar(): String {
    return monster.roar()
}
```
```output
hello, visit 1
```

This session runs against a copy of the program above, started with `spite --repl --hot-reload`:

```text
spite> visits = 42

# hot_counter.spite: greeting() now returns "welcome back, visit {visits}", and the watcher swaps the save in
spite: rebuilt HotCounter
spite> greeting()
welcome back, visit 42

# monster.spite: roar() now returns "{name} roars louder"
spite: rebuilt Monster
spite> monster.roar()
Goblin roars louder
```

`visits` kept the 42 set before the first reload, and the second reload rebuilt `Monster` alone. Without
`--hot-reload` the same two changes go live with `load "hot_counter.spite"` and `load "monster.spite"`.

### What a reload can change

| You change | What happens |
|---|---|
| a function's body | the next call runs the new body; a call already running finishes the old one |
| a new function on an existing class | the new code calls it, and so can a REPL line; it is compiled the first time code the program runs, or a line, calls it |
| a function you deleted | whatever still holds it (a function value, the REPL) keeps its last code; the answer says `removed Greeter.old` |
| an attribute's default value | instances made after the reload get the new default; for a number, a `Boolean`, an enum value or a text written as a literal, every object already made that still holds the old default gets the new one too (a text is compared by content), and a value the program wrote stays |
| a setting's default in `spite/environment.spite` | every setting is read again the way it is when the program starts: from the command line it was started with, the environment, a `.env` it loaded, or the new default |
| an enum: a value added after the others | taken; the objects that hold the enum keep their values |
| an enum: a value inserted before the others, removed or reordered | refused: `the reload changes the values of Gauge.Mood other than adding new ones last ... start the program again, or add the new values after the others` |
| an enum: a value's number (`'red' = 1` saved as `'red' = 5`) | refused: `the reload changes Palette.Shade's 'red' from 1 to 5 ... start the program again, or give 'red' its number 1 back` |
| the tags of a constructor: added, removed, moved or wrapped | every running component of the class is assembled again: each tag takes back the object it made, with its state, a new tag makes one, a removed tag's object leaves the tree ([markup.md](markup.md#a-reload-that-changes-the-tags)) |
| a class's attributes: added, removed, renamed or retyped | every object of the class moves in place: kept attributes keep their values, new ones take their defaults; refused only when the class outgrows the room its objects have ([Changing a class's attributes](#changing-a-classs-attributes)) |
| what reflection answers about the source: a construction added, moved or removed (`.call_declarations`), a function's or attribute's line | the next question gets the new answer: every reflection object the program already asked for (`Psd.call_declarations`, `Hero.functions`) is filled again in place, so one the program holds answers the new source too |
| a file that does not compile | refused with the compiler's error, and the program keeps all of its code |
| a function of a class the program reopens, a class of the standard library or a number (`func doubled(): Integer` in `spite/integer.spite`) | the whole program is compiled again and every function whose code changed is swapped in, the standard library's and the compiler's helpers included |
| nothing the program runs | `unchanged`, or, when a file changed but no code the program runs did, `no code the program runs changed, so nothing was rebuilt`; the saved file still counts as loaded, so later lines compile against it |

A refused reload leaves the program exactly as it was, so a save that caught a file half-written is harmless: the
next save reloads.

### A reload that breaks what the running code rests on

A `--hot-reload` build proves what a plain build proves, over the code the program runs: a number nothing writes, a
value that is never null, a list no call can shrink under a read. A save can break such a proof in a file it did not
touch, and then that file no longer compiles as it is. The reload is refused, the program keeps all of its code, and
the answer gives the errors and names the file that rests on the change:

```text
spite> load "limits.spite"
gauge.spite:4: error: this value is an Integer, which may not fit in an UnsignedInteger: ...
error: the reload was refused, and the program keeps all of its code: the change to limits.spite breaks what the running code of gauge.spite was proven with, and gauge.spite did not change, so it no longer compiles as it is (the errors above): change gauge.spite to compile with it, or start the program again
```

A REPL line is held to the same proofs: a line that would break one is refused the same way, naming "this line". A
proof about what an attribute holds (never null, a number nothing writes) also rests on the values the running
objects already hold, so a reload keeps such a proof only when the running program had it too
([PROOFS.md](https://github.com/Spite-Language/spite_compiler/blob/master/PROOFS.md#a-reload-keeps-only-what-the-running-program-proved)).

### A reload whose new code crashes

A save whose new code crashes right after it is swapped in (a changed body the next pass of a loop calls, or a
piece of the interface a reload runs again) is reported, and the program goes back to the code it ran before the
save and goes on from the check point where the save was swapped in:

```text
spite: rebuilt Greeter
spite: the program stopped at greeter.spite:4 in Greeter.greeting, site 5d0c3f41 (word is null)
spite: the new code crashed right after the reload, so the program goes on with the code it ran before: save again to reload
```

"Right after" is until the loop that swapped the code comes round to that check point again, or the function
holding that loop returns. A later save swaps in as usual. What the crashed code wrote before the crash stays
written. A save is swapped in where a pass of a loop of the program's own code ends, so it can be taken back
there; while the program waits elsewhere (in a `Program.sleep`, say), the save waits for the next such place, at
most about half a second, and a program with no loop of its own swaps it in without that guard. A crash anywhere
else ends the program as in a plain build.

### Changing a class's attributes

A save that adds, removes, renames or retypes an attribute of one of the program's classes moves every object of that
class the program holds, in place: an attribute that kept its name and type keeps its value, a new or retyped one
takes its default, and a removed one is gone. In a build that swaps code every object is made with room to spare for
this, so a reference anything holds stays good. A save that changes the tags of a constructor (adds, removes, moves or
wraps a tag) assembles each running component of the class again ([markup.md](markup.md#a-reload-that-changes-the-tags));
only a constructor that does more than place tags after its first tag keeps the refusal, since what the old tags made
would be made a second time: start the program again.

```text
spite> load "counter.spite"
spite> counter.total
0
```

A class that gains more attributes than its objects have room for is refused as a whole, and the program keeps all of
its code:

```text
spite> load "counter.spite"
error: the reload was refused, and the program keeps all of its code: the reload changes the attributes of Counter (a is new, b is new, ...), and its objects have no room left for them: start the program again to take the new attributes
```

An attribute's *default value* is not a layout change: instances made after the reload get the new default, and when
the default is a literal number, `Boolean`, enum value or text, every object already made that still holds the old default takes the new
one when the reload swaps in (`var _text_size = 12` saved as `30` makes every widget still at `12` read `30`, and
`var _title = "SIGN IN"` saved as `"LOG IN"` retitles every widget whose title still equals `"SIGN IN"`); an object
whose attribute the program set to something else keeps it. An enum: a value added after the others is taken, and
any other change to an enum's values is refused, a changed number included (the answer names both numbers), since
every value the program holds keeps the number it was made with.

### Knowing what a reload rebuilt

A program that makes things from its own code (an engine that cooks assets with recipes written in Spite) needs
to know when that code changed, so it can make them again with the new code. Watching the files cannot tell it:
the watcher sees the save before the new code is swapped in. The standard library's `Reload` singleton answers from the swaps themselves: `generation()` is how many reloads the program has swapped in, and
`rebuilt_since(generation)` the qualified names of the classes rebuilt after that one, as `$type.name` gives them.

```gdscript title=recooking/recooking.spite entry
var console = Console()
var reload = Reload()

var cooked = 0

func Recooking() {
    cook_again_if_changed()
    console.print("cooked with generation {cooked}")
}

func cook_again_if_changed() {
    var rebuilt = reload.rebuilt_since(cooked)
    if rebuilt.contains("Recooking") {
        console.print("the recipe changed: cooking again")
    }
    cooked = reload.generation()
}
```
```output
cooked with generation 0
```

A loop that asks every pass costs a comparison of two numbers until a reload happens. In a build without
`--hot-reload` nothing is ever swapped in: `generation()` is `0` and `rebuilt_since` answers an empty list, both
worked out while compiling, so the check folds away with the branch it guards.

### How it works

- **One slot per function.** In a `--hot-reload` build every function starts with a jump through its slot, eight
  bytes of the executable that hold the address of the function's body: the program's own functions, the standard
  library's, and the helpers the compiler writes. Every call, function value and thread entry names the function's
  start, so all of them follow a swap. A normal build is untouched: direct calls, and tree shaking. The cost is one
  indirect jump per call, only in a `--hot-reload` build.
- **What the build records.** Beside the executable, `game.reload_host` lists what the running program holds: every
  function with its start, its slot and a digest of its machine code, the state its code reaches by name, the system
  functions it imports, every class's layout, every enum's values with their numbers and a digest of each of the program's files.
- **A reload compiles the whole program.** The compiler that built the program compiles it again, in the program's
  folder, with the same flags and `--reload-at`. It compares the program's files with the manifest first, so a save that
  changed nothing answers `unchanged`. Otherwise it compiles the program and compares every function's digest with
  the manifest's: the functions whose code changed, and the ones the running program lacks, are written into
  `game.reload_<n>` beside the executable, laid out at the address the program keeps for new code, and every
  other function keeps the code the program runs. It answers `rebuilt Monster` (the classes of the rebuilt
  functions), `removed Greeter.old` for a function that is gone, or `no code the program runs changed, so nothing
  was rebuilt`. The next manifest is written as `game.reload_pending`, and takes the place of `game.reload_host`
  once the code is swapped in, so the manifest always describes the code the program runs.
- **A changed body is translated alone.** A `--hot-reload` or REPL run that starts the program also starts a
  compile server in the background, which builds the program once and keeps what it built. The running program asks
  it itself, over the server's port on `127.0.0.1`, with no compiler started per save, so a save or a line keeps
  reloading after the window the program was started from is closed. A reload asks it first:
  when the saved files changed function bodies, defaults or added private attributes or private functions (the same
  signatures, enums and other attributes), the server parses only the changed files, builds just their functions again and answers in
  seconds, with the same lines a reload prints, and a line that only calls a function of the entry with literals
  (`shot("intro", 2)`) then runs as usual. A save of the same bytes answers `unchanged` at once. A changed function may call, read, write and make other things as long as
  the program's whole-program answers stay: the same functions wait, the same singletons are locked or shared, and no
  rebuilt function may write an attribute it could not write before. A changed default reaches the objects already
  made as in a full reload. A typed line is answered by the server the same way (its `run_line` is a changed body),
  unless it keeps a `var` for later lines, adds a typed function or loads a file; a typed line with a mistake (a
  name or member nothing declares, a number too large) is refused by the server with the full compile's words, in
  milliseconds and without a compile. Only the functions whose built code
  changed are lowered again. Anything else (a removed or retyped attribute, a changed signature or enum, such a typed
  line, a file that does not compile) is compiled in full by the server itself, which starts the compiler for it
  in its own console and sends its answer back, and the server then builds again what the program runs. The
  program never starts a compiler: while no server listens yet (the first seconds after a start, or while the
  server builds again after a full answer), a save waits and the program says so once, `spite: the compile server
  is not listening yet, so the save reloads once it listens`, and a typed line waits for it at its check point. A build without `--hot-reload` or a REPL starts no server. The files beside the executable are
  `game.compile_server` (its port), `game.compile_server.cmd` (what starts it), `game.compile_server_watch.ps1`
  (what tells it the program ended, however it ends) and `game.compile_server_stop_<id>`.
- **The checks run after the swap.** The server swaps code in without waiting for the proofs: right after its
  answer it proves the program with the new code, and a refusal (a check the proofs need, a local nothing reads, a
  conversion that may not fit) is printed on the program's console at its next check point, `spite: the checks
  after the swap refuse the code now running`, with the compiler's listing. The code stays swapped in until a save fixes it; the
  next answer checks again and prints `spite: the checks after the swap pass again`. A newer save or line does not
  wait for them: the server stops the checks, answers it, and checks the newer code after.
- **A run starts from the kept build.** Starting `spite --hot-reload` (or a REPL) again with no file changed, the
  same compiler and the same flags runs the executable the last build left, at once, instead of building again.
  Every run writes `.spite/build/<program>.build_kept`: `started the kept build`, or `built again:` and why (there
  is no kept build, the compiler changed, the flags differ, or the first file that changed).
- **A function is compiled at its first call.** On Windows a `--hot-reload` or REPL run (not `--build`) has its
  compile server build the program, prove it as any build does, and write an executable in which only what runs
  before the program can ask (the compiler's own helpers, what the start runs first, and the functions the last run
  called in its first ten seconds, kept in `.spite/start_profile`) has machine code; every other function's slot
  points at a stub. Its first call asks the server, which writes it and what it calls as a reload and swaps it in;
  other threads calling a function being written wait for it. What the program does is the same as a full build's:
  only when the machine code is made changes. A program that does not compile, or whose files the compiler fixes,
  is built by the run itself as before, so the same errors and fixes are told. The executable needs its server: run
  alone, its first call stops at once and says so. A process the program starts from its own executable, as the
  test runner does for each test, first takes the code the first process took, then asks for its own. A save
  leaves a function that has not run yet waiting for its first call, so `rebuilt` names only the classes whose
  running code changed.
- **The first build says how far it is.** While it builds, a hot-reload or REPL run prints a line on the error stream
  as it enters each phase, with the seconds so far: `spite --hot-reload: reading the program (0 s)`, `resolving
  names`, `building`, `proving`, `cleaning the built code`, `lowering`, `noting what a reload compares`, `writing the
  executable`. While it builds, a line at most every 10 seconds says how many functions are built, how many wait
  and the last one built (`spite --hot-reload: building, 5120 functions built, 312 waiting, last Game.Hero.update
  (95 s)`), so a stuck build can be told from a slow one. A reload and `--check` print none. Redirected to a file or a pipe, only the phases entered after the
  first 5 seconds print, so a small build stays quiet.
- **A run started again keeps its compile server.** When the program ends, its compile server rests instead of
  ending, as long as it still holds the build (no save changed a file since it started): the next run of the same
  build takes it, so its first typed line or save is answered at once instead of waiting for a new server to build
  the whole program. A run of another build stops it and starts a new one, and a server no run takes ends by itself
  after five quiet minutes, so it never holds memory for long. The server's log says `resting`, `taken` or `ended`.
- **What else a reload refuses.** Besides a file that does not compile, a class's attributes and an enum's values
  (above), a reload is refused, and the program keeps all of its code, when the routines every function shares
  (allocating, freeing, stopping) are compiled differently, when it reaches state the compiler did not name, when
  the room kept for new code is full, and when a function writes more or fewer object literals of one set of
  attributes than the running one. Each answer ends with what to do, most often `start the program again`.
- **New code may call a system function the program never called.** A line or a save that needs a lock, say, which
  the running program never imported, gets it when it swaps in: the program looks the function up in its system
  library then (`LoadLibraryA` and `GetProcAddress` on Windows), and a program that never reloads pays nothing for
  it.
- **What new code brings in is ended at exit too.** A save or a line that first prints an object with `to_debug`
  brings in the table that guards it against cycles, and the program frees it when it ends like one it had from the
  start, so a `--debug-memory` run still balances. The end of a `--hot-reload` or REPL build calls one function
  that ends every such piece, and a reload swaps that function like any other; other builds end them in place.
- **The swap happens where the program waits**, or at the end of a pass of one of its loops. A call that waits, such
  as `console.read_line()`, a `File` read or write, or a socket's receive, is a place to swap just before and just
  after it, and `Program.sleep` swaps while it sleeps, so a program with no loop picks up a save before its next
  statement. There the program copies the new code in and re-points the slots. Nothing runs halfway through a
  step, a call already running finishes on the old code, and new code is never unloaded, since values it made may
  still be held. The program waits there for the compile server's answer while it reloads.
- **The watcher is the standard library's [`FileSystemWatcher`](standard_library.md#watch-files-and-folders)**, the
  one any program can use, with no polling. The program's own folder is watched with every folder below it, and so
  is every folder it `load`s. Only a saved `.spite` file reloads, and never one under a `.spite/` folder: the
  compiler writes its own output there, and a repository's checkout under `.spite/git/` is a pinned commit
  ([packages.md](packages.md#loading-a-repository-pinned-to-a-commit)) that never changes. A file still being
  written is waited out until it is quiet, so a save that writes a file in pieces reloads once.
- **A crash inside reloaded code** names its file, line, class and function like any other, and its offset in the
  reload ([failure.md](failure.md#what-a-native-fault-reports)).
- The compiler, its flags, the program's folder and the executable are recorded in the build, and a reload
  compiles in that folder, so the program can run from any folder.

---

Next: [Testing](testing.md), a test is a package that crashes.
