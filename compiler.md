# Compiler command line

The compiler compiles one program. A program is a folder, and its entry file is the one named after the folder:
compiling `game` compiles `game/game.spite`, whose class `Game` is constructed to start the program. The compiler
builds the folder it is run from: `cd game`, then `spite`. The compiler
is written in Spite, builds itself, runs on Windows x64, and writes machine code directly, for Windows x64 and, with
[`--target-operating-system=linux`](#linux-builds), for Linux x64: there is no C compiler, linker
or other toolchain behind it, and nothing to install beside the compiler, which carries the standard library every program has without a `load` line inside it ([where the standard library comes from](#where-the-standard-library-comes-from)). The command
below is written `spite`, for the compiler's executable, `spite.exe`.

The compiler first reads the program (what it names of the standard library, the program's folder, its `spite/build.spite`
and every folder it `load`s; [a build does not read a file nothing names](#every-function-is-checked), `--check` reads them all) and only then decides
what to produce, from the program's
[`Build`](programs.md#compile-time-settings-build). Every option is a field of `Build`, given as `--name=value`
(a `Boolean` option may be given bare, `--check`). A flag is written in kebab-case and sets the `snake_case` field
of the same name: `--executable-path=build/game.exe` sets `Build.executable_path`, and a field a program declares in
its own `spite/build.spite`, `worker_stack_size`, is given as `--worker-stack-size=256`. Nothing is written beside the
program's source unless a path says so ([where the outputs go](#where-the-outputs-go)).

```
spite                               in game: build its executable, and run it
spite --check                       format it and check that it compiles, building nothing
spite --build                       build it without running it
spite --executable-path=out/game.exe    build it there
spite --serve=true                  set a field the program's spite/build.spite declares
spite --final-classes=.spite/final  also write the merged classes as Spite into .spite/final
spite --final-classes=.spite/final --desugar    the same, with every operator written as the call it makes
spite --high-ir                     also write the high representation, .spite/build/<name>.high_ir.txt
spite --low-ir                      the same for the low representation, .spite/build/<name>.low_ir.txt
```

Each instruction in the low representation ends with ` | ` and every field it holds as `name=value` (a list as
`[a,b]`, a vector loop's lists as a count), so a field an optimisation forgets to carry shows in the file. Each
statement in the high representation, and each `function` line, ends the same way: a value it holds is its own fields
in braces, `{name=x ...}`, a list of values `[{...}, {...}]`, a block `{statements=3 statements line=12 ...}`, a type
its name, a function its key, and a missing one `null`.

Where a program goes parallel shows in the low representation by name (D4432): a thread starts as
`r5 = a thread running _pool_worker(r3)`, and the pool and the scheduler take a lock (`lock r4`, `unlock r4`), wait
(`wait on the condition r6, giving back the lock r4 while it waits`), wake (`wake one thread waiting on the condition
r6`), let a thread go, read the clock and pause with instructions of their own. No system's function (`CreateThread`,
a futex) is named there: each system writes its own form of them
([the list](https://github.com/Spite-Language/spite_compiler/blob/master/OPTIMIZATIONS.md#the-thread-primitives-are-instructions-of-their-own)).

Every drop, free and retain also ends with ` | site: ` and where it comes from: the name it lets go (a local, a
parameter, an attribute, or `a made Badge` for a value nothing names), the line, and why it happens there, for example
`` site: `badge` at line 26: the end of its scope ``. The reasons are the end of a scope, the function returning, an
overwrite, a name hidden by a new declaration, the last use of a value nothing keeps, a holder that is freed (its
attributes, at the line that declares them), or the proof that frees it: a back reference that holds no count (D755),
a pair whose closing slot is cleared first (D2595), a function value holding its object back (D2690), and a value
handed to the cycle collector as a suspect or a drop point where it looks at them. A drop a proof removed is listed
after the function's blocks as `proven, no drop written: ...`: an object that lives in registers or the frame, a
value handed uncounted to the place that keeps it, and a store into an unreached holder, which closes no cycle.

An arithmetic operation in the high representation shows what the compiled code does with it. One the compiler
worked out while compiling is its number with the source after it, `(6 folded from cut subtract 1)`: the program
holds `6`, not a subtraction. One proven never to overflow says so, `(index add 1, proven to fit)`, and a division
whose divisor is proven never zero (nor `-1` under the smallest number) says `(total divide count, divisor
proven)`: neither has a check that crashes. Any other whole-number arithmetic is checked as it runs.

Every flag is a `Build` field, listed under [Build options](#build-options). Flags mix
freely, and the outputs combine: one compile can build the executable and write its final classes. `--optimized`
marks a release build: `Build.optimized` is true, which the program's own code can read. A production build is
optimised the same way with it or without it, so `--optimized` does not make the program faster. `--optimized=false` stays allowed and switches it off even where
the program's `spite/build.spite` says `true`. `--target-operating-system=linux` (or `windows`, or `mac`) sets
`Build.target_operating_system`, which a program reads to choose its own code, and with `linux` the executable is a
static ELF64 Linux one ([Linux builds](#linux-builds)). `mac` is not a target yet: the compiler writes no
Mac executable and the library's `mac` folder holds only `Program`, so a `mac` compile is refused before it reads the
program, with one error saying so. There is no `--mode`,
no `--output` and no `--format`: each is an unknown flag.

How the compiler is built from source, and how it is put together, is in
[spite_compiler](https://github.com/Spite-Language/spite_compiler)'s
[README.md](https://github.com/Spite-Language/spite_compiler/blob/master/README.md) and
[ARCHITECTURE.md](https://github.com/Spite-Language/spite_compiler/blob/master/ARCHITECTURE.md); the programs that
define what it must accept and refuse are in
[spite_spec](https://github.com/Spite-Language/spite_spec). [Getting started](getting_started.md) installs it and
runs a first program.

## Name the program

```bash
cd game
spite
```

`spite` builds the folder it is run from, which is how a program is named: `cd game` and then `spite`.
Nothing on the command line is given by position: every value is a named setting.

The folder supplies the program's other classes, and the entry class's constructor takes no arguments: the
program reads its command line through `Environment()` and what its build decided through `Build()`. A folder
with no entry file named after it is an error naming the file it looked for
(`error: 'game' holds no program: a program is a folder holding an entry file named after it, 'game/game.spite'`). The
compiler compiles itself the same way, `cd spite_compiler/compiler` then `spite`, whose entry is
`spite_compiler/compiler/compiler.spite`, loading its settings from `spite_compiler/spite/` beside it.

## How a program is loaded

The compiler reads the standard library for the system the program is compiled for, then follows the `load` lines
of the program's entry file in order, then of each file it reaches.
[programs.md](programs.md#how-a-program-is-loaded) walks through it.

## Where the standard library comes from

Every program has the standard library with no `load` line. The compiler reads the folder of the system the
program is compiled for (`windows`, or the one `--target-operating-system` names), which reopens `common`, from one
place:

- `--standard-library-path=<folder>` names the folder that holds the library's `common` and system folders,
  relative to the program's folder or absolute. It is how a branch, a fork or a copy of the library is compiled
  with, and a program reads it as `Build.standard_library_path`, a `Path`.
- With no flag, the library inside the compiler's own executable: the compiler preloads `spite_standard_library`
  when it is itself built ([programs.md](programs.md#preloaded-files)), so `spite.exe` alone is a whole
  installation, and the library's files are `spite_standard_library://windows/...`.
  `Build.standard_library_path` is then `spite_standard_library://`.

```
spite --standard-library-path=../my_library     compile with the library in ../my_library
```

A flag that names no folder, one that is not a library, and a bare flag are errors, each naming the fix:

```
'--standard-library-path=nowhere' names no folder: give the folder that holds the standard library, with its 'common' and 'windows' folders, or leave the flag out to use the library built into the compiler
'--standard-library-path=assets' names a folder that is not a standard library: a standard library holds a 'common' folder and one for each system, and it has no 'common' folder
```

A `load` of the library in use is removed from the program's file with a `fixed:` line, and a `load` of another
library is an error that names the flag to give instead ([programs.md](programs.md#the-standard-library-needs-no-load)).

### A library file is named the same on every machine

An error, a crash report and the `.crashes` map name a file of the standard library by its place in the library,
`spite_standard_library://common/spite/list.spite`, never by where the library sits on the disk, so the same program prints
the same words on every machine and with either source:

```
spite: the program stopped at spite_standard_library://common/spite/buffer.spite:431 in Buffer.append_buffer, site 50ee37c2 (start=1, wanted=-1, item_count=0)
```

The library's own frames and fallbacks are left out of a crash's call chain, as before
([failure.md](failure.md#what-a-crash-reports)).

## Where it runs

`spite` runs the program attached to the terminal: its output appears as it is printed, its standard input
is yours, and the compiler exits with the program's exit code, so a script can run `spite` where it would
run the executable. The program is given no flag at all: it reads its settings from the environment and from the
`.env` file of the folder, like any program run by hand ([programs.md](programs.md#run-time-settings-environment)).

The program the compiler builds runs in the folder you ran it from, its own: a relative path the program opens
(`File("save.txt")`, `Directory("levels")`, a cache folder) is relative to that folder, not to the compiler's
repository, and so is a library it loads by a relative path (`library.load_file("fixture.dll")`).

## Choose the outputs

The compiler reads the program first, and decides what to produce only after, from `Build`, so a program's own
`spite/build.spite` can choose its outputs like any other option ([programs.md](programs.md#compile-time-settings-build)).
`spite` builds the executable and runs it, with its settings. Two flags say to stop sooner:
`--check` (`Build.check`) only checks that the program compiles, and `--build` (`Build.build`) builds the
executable without running it. `final_classes` writes the program back out as Spite into a folder, beside whatever
else the build does ([below](#inspect-merged-classes)), and `optimization_report` writes what the compiler could not
optimise into a file ([below](#read-what-was-not-optimised)); the defaults are in [Build options](#build-options).

`--check` still reads and compiles the program and reports [its errors](#how-many-errors-are-listed), and writes nothing but the
formatting, which is not an output: every compile does it first ([below](#formatting)). It writes no executable
and never touches one an earlier build left, so checking while the program runs is safe:

```bash
cd game
spite            # build .spite/build/game.exe and run it
spite --build    # build it, run nothing
spite --check    # only check that it compiles
```

A build never leaves an old executable behind. `spite` and `spite --build` first remove the executable
an earlier build left at their path, so when the build fails, nothing is left there that still runs the old code:
the executable at that path is always the one the last build made, or none. That holds when the program cannot be
read too: a program with a text that never closes removes the old executable, and builds nothing. A `--hot-reload` or
REPL run whose program, compiler and flags are unchanged since that build starts it instead of building again
([repl.md](repl.md)); any other such run removes it first like a build.

Whole-program steps (tree shaking, the constants `Build` folds, which templates are made) run on the complete
program before any output is written, so every output describes the program that was built.

## Where the outputs go

**Nothing is written beside the program's source unless a path says so**. Each output has its own path
option, and without one it goes into `.spite/`, a folder inside the program's own folder. `.spite/` holds only what
the compiler writes, and can be deleted whenever you like; no `.spite/` folder is ever read as part of a program.

| Output | Path option | Default |
|---|---|---|
| the executable | `executable_path` | `<program>/.spite/build/<name>.exe` on Windows, `<program>/.spite/build/<name>` on Linux |
| the high representation | none: `high_ir` is on or off | not written; `--high-ir` writes `<program>/.spite/build/<name>.high_ir.txt` |
| the low representation | none: `low_ir` is on or off | not written; `--low-ir` writes `<program>/.spite/build/<name>.low_ir.txt` |

The executable's exit code is `0` once the entry constructor returns, or the code a `Program().exit(code)` gives. A path moves the executable:

```bash
spite --build --executable-path=build/game.exe
```

`.spite/git/` holds the checkouts of the repositories a program's `load`s pin to a commit
([packages.md](packages.md#loading-a-repository-pinned-to-a-commit)), and `.spite/file_digests` the digest of each
file the last compile read, so an unchanged file is not hashed again ([below](#the-cache-every-build-shares)).

### The cache every build shares

What a compile learns about a file is kept once for the whole machine, so the next compile of any program that reads
the same file takes it instead of working it out again: the standard library, an engine such as Slop and every
package are read once per compiler, whichever program loads them and from whatever folder. Every build uses it, a
`--check`, a `--build`, a `--hot-reload` start and a reload alike, and a build with it makes the same executable,
byte for byte, as one without it. It never changes an answer: an entry is named by the digest of everything it was
made from, so an edited file, a new compiler or another setting finds no entry and works the file out again.

| System | Where |
|---|---|
| Windows | `%LOCALAPPDATA%\Spite\cache\<compiler digest>\` |
| Linux | `$XDG_CACHE_HOME/spite/<compiler digest>/`, else `~/.cache/spite/<compiler digest>/` |

The environment variable `SPITE_CACHE` names another folder in their place, as a test that wants a cache of its own
does. Each compiler keeps a folder of its own, named by the digest of its executable; a folder no compiler has used
for 30 days is removed, and so are a folder's oldest entries once it passes 8 GB. The whole cache can be deleted
whenever you like: the next compile only takes longer. It can be sent, too: copied to another folder or machine and
named there by `SPITE_CACHE`, it is used as it is, since nothing in it names a folder of the machine that made it.
A Windows and a Linux compiler keep separate folders for now.

Today it keeps each file's tokens and tree, as read before any question about another class; what a file gets from the
classes it names, and the code built from it, come next (spite_compiler#860). Many compiles may share it at once,
in one program or in many: an entry is written once and never changed, a writer writes it beside the others and gives
it its name in one step, and an entry that is cut short or changed is not used, so the file is read again and the
entry written again. A file that does not read cleanly is never kept: its mistakes are told on every compile.

A folder the path names is created for a final-classes folder and a report, but not for the executable: the folder of
`--executable-path` has to exist. `--executable-path` given with `--check`, which builds no executable, is an
error (`'--executable-path' says where the executable goes, and '--check' builds none: leave out --check to build it`),
so a path never passes silently. Every `Build`
field is a constant in the built program, the paths included.

Beside every executable the compiler writes `<name>.functions`: one line per function of the code, with its start
and end as offsets from the start of the code section and its key. Nothing of it is in the executable. When a native
fault halts the program, the crash report reads that file to name the function that faulted and the functions that
called it ([failure.md](failure.md)); without the file it prints only the fault line. Beside it goes
`<name>.crashes` too, one line per `crash` and `fallback` site, which a crash report's identity is looked up in
([failure.md](failure.md#what-a-crash-reports)).

## Linux builds

`--target-operating-system=linux` builds a static ELF64 executable for x86-64 Linux: no C library, no loader and no
shared library, so it runs on any x86-64 Linux kernel as it is. It follows Linux's conventions: the file is named
`<name>` with no ending (unless `--executable-path` names another), and the compiler sets its `File.is_executable`
after writing it, which adds execute permission where the umask gave read permission (usually 0755), so `./<name>` runs
it without a `chmod`; a hot-reload library is made runnable the same way. `<name>.functions` and `<name>.crashes` stay
data files (usually 0644). Its code uses the System V calling convention, and it asks the kernel for everything with system
calls: memory with `mmap` and `munmap`, the console with `write` and `read`, the end of the program with `exit_group`.
The program and the standard library are compiled from the library's `linux` folder, which reopens `common` as
`windows` does ([below](#where-the-standard-library-comes-from)).

What a Linux build runs is the language and its standard library: arithmetic, classes, lists, dictionaries, text,
the console, the command line and the environment (the `Environment` settings), `Program.exit`, `sleep`, the `Clock`,
files, folders and locks (`open`, `read`, `write`, `statx`, `getdents64`, `flock`), file watching (`inotify`, a watch
on each folder of a watched tree), child processes (`fork`, then `execve` of `/bin/sh -c` with the command line, its
output read through pipes and `poll`), time zones (the TZif files of `/usr/share/zoneinfo`, and `/etc/localtime` or
`TZ` for the machine's own), secure random bytes (`getrandom`), reading a decimal number from text (Spite's own exact
reading, rounded as `strtod` rounds), and sockets (TCP, UDP, WebSocket, HTTP; a host name is looked up in `/etc/hosts`,
then asked of the name servers `/etc/resolv.conf` lists). Every one of them is a system call `Linux.Kernel` declares,
and no C library is used (D4189). A crash prints its words on the error stream and ends with its exit code (the low 8
bits of the code, as Linux keeps). It runs on threads as a Windows build does: the work the compiler spreads over the
processors runs on a pool of Linux threads (`clone`, each with its own stack and thread block), and the pool's locks,
condition variables and joins wait on futexes. What is not built yet is refused while compiling, naming what is
missing, never left to fail while running:

- a foreign library (`DynamicLibrary`, `ForeignCallback`) is refused, since a static executable has no loader to open
  one yet (Spite-Language/spite_standard_library#57): only the kernel's system calls `Linux.Kernel` declares are
  compiled, as those system calls;
- hot reload and the REPL inside a Linux program are refused by the library's `linux` folder with
  `'crash build._hot_reload_is_built_for_linux' always halts ...` (or `_the_repl_`);
- `--hot-reload`, `--repl` and a run (no `--build` or `--check`) with `--target-operating-system=linux` are refused
  on the command line: a compiler built for Windows does not run, reload or talk to a Linux program.

A compiler is a program too, so it builds for Linux and runs there: with no `--target-operating-system` a compiler
builds for the system it was built for, so a compiler built for Linux builds Linux programs, itself included, and runs
what it builds (`--build` and a run; its own restarts after a fix name its path the Linux way). The compiler's
`scripts/selfbuild_on_linux.sh` builds it on Linux round after round to its fixed point, starting from a compiler a
Windows compiler built with `--target-operating-system=linux`, and `spite_spec`'s `runner/suite_on_linux.sh` builds and
runs the Linux suite there, so a proof can be split between a Windows and a Linux machine.

The spec suite runs on a Linux machine with one command from Windows
([spite_spec's README](https://github.com/Spite-Language/spite_spec#the-suite-on-linux)): every test whose Linux
build is not refused is built, copied over ssh and run there. A crash names its frames as on Windows (walked through
the frame pointers, through resumable functions too), and the command line reaches the program with Windows' quoting,
so the settings read the same. A native fault (a null read, a stack overflow, a division by zero, an illegal
instruction) is reported as on Windows ([failure.md](failure.md#what-a-native-fault-reports)): the program listens
for `SIGSEGV`, `SIGBUS`, `SIGFPE` and `SIGILL` on an alternate stack each thread has, and writes the same
`spite.fault` line and function lines.

A foreign library a program opens without calling it
(`DynamicLibrary("kernel32.dll")`) is not refused yet: it fails to open when the program runs.

## Build options

Every option is a `Build` field with a literal default, declared by the standard library's `Build`:

| Option | Default | What it does |
|---|---|---|
| `check` | `false` | only checks that the program compiles: no executable, nothing run ([above](#choose-the-outputs)) |
| `build` | `false` | builds the executable without running it |
| `executable_path` | `""` | where the executable goes; `""` is `<program>/.spite/build/<name>.exe`, or `<name>` with no ending on Linux ([above](#where-the-outputs-go)) |
| `final_classes` | `""` | writes the merged classes to this folder |
| `desugar` | `false` | writes those classes with every operator as the call it makes ([below](#see-the-classes-desugared)) |
| `optimization_report` | `""` | writes what could not be optimised, and why, to this file ([below](#read-what-was-not-optimised)) |
| `high_ir` | `false` | writes the program's high representation to `<program>/.spite/build/<name>.high_ir.txt` |
| `low_ir` | `false` | writes the program's low representation to `<program>/.spite/build/<name>.low_ir.txt` |
| `optimized` | `false` | marks a release build the program's own code can read; a production build is optimised the same way without it |
| `development` | `false` | an [inspectable build](#development-builds-and-tree-shaking): nothing tree-shaken, internals as ordinary objects |
| `repl` | `false` | runs the program, then opens a REPL on it at the terminal ([repl.md](repl.md)) |
| `repl_port` | `0` (off) | serves the remote REPL on `127.0.0.1` at this port while the program runs ([repl.md](repl.md)) |
| `hot_reload` | `false` | swaps changed classes into the running program; implies `development` ([repl.md](repl.md#live-reload---hot-reload)) |
| `debug_memory` | `false` | counts allocations and frees and prints them when the program ends ([below](#counting-memory---debug-memory)) |
| `trace_fallbacks` | `false` | writes each `fallback` taken of the program to the error stream as it fails, not only in a crash's report ([failure.md](failure.md#what-a-crash-reports)) |
| `target_operating_system` | `windows` | the system the program reads it is built for, `windows`, `linux` or `mac`, and whose library folder is read; `windows` writes a Windows x64 executable and `linux` a static ELF64 Linux one ([Linux builds](#linux-builds)), and `mac` is refused up front with one error, since the compiler writes no Mac executable yet and its library folder holds only `Program`; read from the flag alone, never from `spite/build.spite` ([above](#where-the-standard-library-comes-from)) |
| `operating_system` | `windows` | cannot be given, nor declared in `spite/build.spite`: the compiler supplies the system it runs on |
| `standard_library_path` | `spite_standard_library://` | the folder holding the standard library; the default is the copy inside the compiler ([above](#where-the-standard-library-comes-from)) |
| `program` | the folder named | cannot be given: it is the folder on the command line |

```bash
spite --debug-memory
spite --build --executable-path=build/game.exe --debug-memory
```

A program may give an option a different default by reopening `Build` in its own `spite/build.spite`
(`var debug_memory = true` to always count its memory), and add options of its own the same
way. No option is read before the program is, so every one of them, the outputs included, can be given a default
there, written as a literal (`true`, a number, or a text without `{}` in it), since the compiler reads it before
anything runs. Every `Build` field is
a constant in the built program, so with `var build = Build()` beside the attributes, `if build.debug_memory { }`
keeps one branch.

None of this is in the program that is built: choosing, building and writing outputs is the compiler's own
work, and `Build` is a folded singleton that holds nothing at run time. Only four options add code to the program,
and only to a build that asks for them: `--debug-memory` its allocation table, `--repl` and `--repl-port` the REPL
and a slot per function, `--hot-reload` a slot per function and a file watcher, and `--trace-fallbacks` a write
in each `fallback` taken. Each one's cost is on its
page.

### Measure only a production build

REPL and live-reload builds are slower on purpose. They exist to tell you more while the program runs: every
function sits in a slot so it can be swapped, and a REPL line can be compiled into the running program. None of that is free, and none of it is meant to be fast.

So any benchmark or performance comparison of Spite uses a build with no `--repl`, no `--repl-port`, no
`--hot-reload` and no `--debug-memory` (which counts every allocation). A number measured on any other build
describes the tooling, not the program.

## Pass settings to the program

The compiler is an executable like any other: each of its flags is a setting its own `spite/environment.spite`
declares, read and checked the way a program's are ([programs.md](programs.md#run-time-settings-environment)).
Running it is the compile of the program it builds, so the same command line also sets the fields that
program's `spite/build.spite` declares, kebab-case like the compiler's own:

```bash
spite --debug-memory --player-count=2
```

`--debug-memory` is the compiler's and `--player-count=2` sets `Build.player_count`, written into the build as a
constant. A field of the program's own `spite/build.spite` that no flag sets is read from its variable,
`PLAYER_COUNT=2`, then from a `PLAYER_COUNT=2` line of a `.env` file in the folder built, the variable winning, and
else keeps its default ([programs.md](programs.md#compile-time-settings-build)). A value read there that does not
fit the field's type is an error naming where it was read: `'VOLUME=many' in .env sets 'Build.volume', which is an
Integer: a whole number, like VOLUME=3`. The compiler's own settings are read from the environment too:
`OPTIMIZED=true` is `--optimized`. Any other flag is an error,
a setting of the program's `Environment` too: that one is given to the executable,
`.spite/build/game.exe --volume=7`, or read from the environment by the program `spite` runs, which is given no
flags. Nothing is given by position: a word that is not a flag (`spite ada`) is an error naming the setting form.
There is no `--` separator: a bare `--` is an error showing the form above.

Compiler flags and program settings share one set of names, so an `Environment` field named like a `Build` field
is a compile error naming both. A flag naming no field of either is an error listing the fields `Build` has, a
setting given the snake_case spelling is an error naming the kebab one, and a value that is not of the setting's
type is an error naming the forms it takes, so typos never pass silently.

## Formatting

**The compiler is the formatter, and every compile formats first**. Once the whole program has been read,
each of the program's own files whose formatted text differs from what is on disk is rewritten, printing
`formatted <path>`, and the program is read again, so what is compiled, and every line an error names, is the
formatted file. Nothing turns this off, and a file the formatter refuses stops the compile: a program is never
compiled from text that is not in the one style. A refused file is
`<path>: error: the formatter refuses it, and a program compiles only once formatted: <reason>`, and the compiler
exits with status 1. A file that does not lex or parse is reported by reading the program, before the formatter
sees it. The files formatted are the ones read from the program's folder and every folder below it (and the `spite/` beside it), never a loaded package's or the standard library's, which their own compile formats ([packages.md](packages.md#a-package-is-fixed-by-its-own-compile)); a build does not read a file nothing names, so it leaves it as it is, while `--check` reads and formats every one ([below](#every-function-is-checked)). Reading a program, or a folder it loads, skips every folder named `.spite`, `.spite-cache` or `.git`, so what a build or a version control tool keeps there is never read as part of the program.

**A file edited during the compile is never overwritten.** Just before writing a formatted or fixed file, the compiler
reads it again; if it no longer holds the text the compile read (another editor or agent changed it meanwhile), it is
left as it is now,
`<path>: note: it changed while it was being compiled, so it is left as it is and the program is read again` is
printed, and the program is read again from disk. This holds in every mode that writes fixes (a build, `--check`,
`--hot-reload` and its compile server), and a file the compile never read is never written either, unless it does
not exist yet: the file of a class a folder names, which a fix gives a declaration, is made. The compile server
never starts itself again for such a file: it says `... left as it is and the next reload compiles it`, and the save
reloads as any other. A file whose formatting does not change is never written, so its modification time never moves.

There is no command that only formats. A linter or a language server runs `spite --check` in the program's folder, which formats the
program and checks it without building, and there is no mode that checks the formatting without writing it: the
fix is always the compiler's own. What the formatter rewrites, and what it refuses to, is [style.md](style.md).

## A file moved during the compile was never there

A compile reads the program's folder as it is when it reads each file: a file another editor or agent moves, renames or
deletes after the compile listed the folder and before it read the file is left out, as if it had never been listed,
instead of stopping the compile with `this file could not be read`. What named its class then meets the folder as it
now is (`unknown type`, or the class from the file's new place, which the compile reads when something names it). In a
`--hot-reload` run the move is a save like any other, and the next reload compiles the folder as it now is. The
program's entry file is the one file a compile cannot do without: when it was listed but cannot be read, the compile
stops with `the entry file '<path>' was listed in its folder but could not be read`, naming the path.

## Development builds and tree shaking

A normal build keeps only what the program uses: a condition on a codegen value or a `Build` field keeps one
branch, a template exists only for the names called, and reflection only where it is read
([metaprogramming.md](metaprogramming.md#tree-shaking)).

An **inspectable build** (`--development`, `--hot-reload`, `--repl` or `--repl-port`) keeps every attribute in its
declared place and the singletons that hold nothing, such as `Build`, as ordinary objects. Every inspectable
build, `--development` alone included, builds the functions a plain build builds and proves what a plain build
proves, so it accepts every program a plain build accepts (a build that swaps code starts the program first, and its
compile server runs the proofs that only judge right after, printing their refusals on the program's console); a build that swaps code (`--hot-reload`, `--repl`,
`--repl-port`) compiles a function the running program lacks when a reload or a REPL line first calls it, and adds it
([repl.md](repl.md#live-reload---hot-reload)); run on Windows without `--build`, it writes every function's machine
code at its first call, except what runs before the program can ask ([repl.md](repl.md#how-it-works)). A `false` form (`--development=false`) does not
make a build inspectable, and `--optimized` together with a REPL flag is still an inspectable build. Every other
build is a production build, where unused things are tree-shaken, down to the classes nothing reachable uses. Conditions on
codegen values and `Build` fields fold in both: they are facts of the build, not values the running program could
change. Which optimisation applies in which build is in [optimizations.md](optimizations.md).

### Every function is checked

Every build, `--check` and `--build` alike, compiles every function of your classes outside a generic class, called
or not, so a mistake in one nobody calls is reported like any other. For `--build` and running, your classes are the
ones the program names, from the entry on: a file nothing names, in the program's folder, a folder it loads or a
package ([packages.md](packages.md#a-loaded-package-is-read-as-far-as-it-is-used)), is only looked through for the
`load`s it writes, which apply as if it were read, so skipping it never changes what builds. It is not checked or
formatted, so such a build passes with a mistake in it. `--check` checks everything: it reads and checks
every file of the program's folder and of every package it loads, named or not, so it reports that mistake, and
formats the program's own.
A reflection walk names only the classes it keeps
([reflection.md](reflection.md#a-walk-reads-only-what-its-filter-keeps)). A build with a session (`--repl`) reads
every file, since a line typed later may name any of its classes
([repl.md](repl.md#typing-spite-into-a-running-program)), and a name no class holds reads them all to say which
classes declare it.

```gdscript
func never_called(): Integer {
    return missing_function(2)
}
```

```
game.spite:9: error: this class has no function 'missing_function' (in Game.never_called)
```

A production build compiles them after the functions the program reaches and then sets aside everything they made, so
the executable is exactly the one the reached functions make: a class only they make, a copy function, a shape they
fill or the order objects are numbered in never reaches it. The rules a function is built against refuse in every
function; the proofs that need the whole program (that a value is present, that an attribute is read) prove the
reached functions. Every inspectable build does the same, and in a build that swaps code a reload or REPL line that
reaches one builds it then. A function that takes
a reflection object a walk or a constant argument hands it (a `Class`, a folder's included, or a declaration) is
checked in the copies made for what it is handed, never on its own.

## Counting memory: `--debug-memory`

`--debug-memory` builds the program with a table of live allocations and prints `allocations: N frees: N` when it ends.
The two numbers differ only when something leaked, and then the report names the classes whose instances are
still alive, which is how a cycle a program with threads keeps shows up ([memory.md](memory.md#cycles-are-freed)). The table costs a
lookup on every allocation and free, and exists only in a `--debug-memory` build: any other build
keeps no table.

The same build fills every byte of fresh memory the program has not written with `0xA5`, a buffer's room
and its grown tail included, so code that reads bytes nobody wrote reads the same wrong
value on every run instead of passing by luck: a `Long` read from such room is `-6510615555426900571`. Any
other build hands out memory as before.

Beside the executable, a `--debug-memory` build also writes `<name>.classes`: one line per class the program makes,
its number and its name (`12`, a tab, `Game.Player`). The same number sits in the 32 bytes the build keeps in front of every
object, so a tool that reads a running program's memory can count what is alive by class (no other build writes
the file).

## Inspect merged classes

`--final-classes=folder` writes the discovered, merged classes as readable `.spite` files, one per class, in the
project's own folder structure: a class of the program is written where its file sits in the program's folder
(`game/game.spite` at `game.spite`, `game/ui/button.spite` at `ui/button.spite`, a loaded `game/libs/kit/` at
`libs/kit/`), a class loaded from outside the program's folder under its root's folder (`load "../kit"` at
`kit/tools/hammer.spite`). A class of the standard library is printed whole under `library/` (`library/string.spite`,
`library/spite/class.spite`), as the program ends up with it, for reading: that folder holds its own `.final-classes`
file, so it is never part of the printed program, which reads the library itself. What the program supplied to a
library class (a reopening, a monkey patch) is printed again at the top (`string.spite`), where the printed program
reopens the class with exactly those members. A class merged from several files is written once, where its first file of the
program sits. It is useful after a `load` or a reopening: the file holds the declarations that won, so reopening
stops being invisible. What it writes is a program, not a report: running the printed
entry file runs the same program. `Build` is printed with the defaults it
was declared with (the program's own `spite/build.spite` included), not the values this build folded, so running the
printed program takes its flags again. A repository loaded at two commits is one library, so each of its classes
is printed once, as the commits merged it ([packages.md](packages.md#two-versions-of-one-repository)).

Each function is marked with one comment line above it linking the `.spite` file that supplied it, and the files
that supplied the attributes are linked once each at the top of the file, where a comment about the class belongs:
the program's own file, a file it loads, or the reopening that replaced it, as a path relative to the printed file.
The files are printed by the one printer the formatter uses, so compiling the printed folder rewrites nothing. The
folder holds a `.final-classes` file, which is what lets a comment there link a `.spite` file
([style.md](style.md#comments-are-links)), so the printed program compiles with its links checked like any other.
A folder holding that file is never part of the program around it: printed into the program's own folder
(`--final-classes=final`), the classes are not read as the program's source the next time it compiles.

The classes are printed **desugared**: nothing the program runs is hidden behind the sugar it was written with. A
tag is printed as the calls it becomes (`var twin_6 = Twin()`, `node.append(twin_6)`, a `_children_of_twin_6`
function for its children), a live block as the `_live_*` attributes and functions that keep it current, an
attribute a live block watches with the setter the compiler adds (`set_shown`, which writes the storage and runs
`_live_0()`), and a reopening merged into its class, each member under the link to the file that supplied it, so a
monkey patch shows which file replaced what. `--desugar` goes one step further, to the calls every operator makes
([below](#see-the-classes-desugared)).
The members generated for tags and live blocks are printed as code that compiles: `Node<Spite.Tree.Placed>` written
in a file names the library's tree type, a variable holding a singleton the compiler adds (`var _taking = Taking()`)
is printed among the variables holding singletons, as the formatter writes it, a parameter a generated function never reads is printed
with its `_` (`_given_to`), a class is named as short as the file it is printed in can name it (`Row`, not
`Shop.Row`, and `Function`, not `Spite.Function`), a member of the class itself is read by its name (`children`, not
`this.children`), and the setter of an attribute written without a type (`var shown = false`) takes the type
the attribute was given (`func set_shown(value: Boolean)`), so a printed folder of a program with tags and live blocks builds and runs as the same
program too.

What is written is what the program **ends up with**, not what was written down: the classes come from the
generator after it has run, so a class the generator never made is not there, and a generic template the program
instantiates is printed from its merged file, so the printed program can instantiate it again. Tree shaking of a production build runs after that, so a library class
the program never uses (`FileSystemWatcher`, `Tcp.Server`) may still be printed although it was dropped from the executable.
The classes the compiler writes for itself (the copy table, the REPL's prompt, the fault report, the types that guard a
comparison of function values or of two objects against a cycle) are not printed: compiling the printed program writes
them again, and a `spite` folder inside the printed program would be refused.

Every class the program names comes from a file of the program or of the standard library, including `DynamicLibrary`,
`String` and the numbers (`Integer`, `Long`, `Double`, ...), so every one of them is printed like a
class of your own. A function whose body the compiler supplies (such as a `Buffer`'s reads and writes) is added to its
class as the compiler's own reopening, and is printed as a declaration without a body:

```gdscript
func _read_integer_at(at: Integer): Integer
func _write_integer_at(at: Integer, value: Integer)
```

A declaration without a body is what the compiler reads back, so the printed program still compiles: the
printed file reopens the class with the same members, and the compiler supplies the same bodies
again. Anywhere else, a `func` with no body is an error, because only the compiler can supply one.

`instantiated/` holds one file per generic instantiation besides, named for the values it was given
(`weapon_integer_true.spite`, class `WeaponIntegerTrue`), written as a `type` with the members that instantiation has,
for reading what each instantiation ended up with.

The folder has no default: anything inside the program's own folder would be read back as part of the program,
so the folder is always named. It combines with every build; with `--check` it is the only thing written:

```bash
spite --final-classes=.spite/final --check
```

### See the classes desugared

`--desugar`, given beside `--final-classes`, writes the same files in the same folders, with nothing left written
as sugar: what [Every operator is a function](functions_and_operators.md#every-operator-is-a-function) says each
operator calls is written as that call, and every accessor the compiler writes for an attribute is printed as a
function of its class.

- `a + b`, `a - b`, `a * b`, `a / b` and `a % b` are `a.sum(b)`, `a.subtract(b)`, `a.multiply(b)`, `a.divide(b)` and
  `a.remainder(b)`, numbers included, so `count + 1` is `count.sum(1)`;
- `a == b` is `a.equals(b)` and `a != b` is `not a.equals(b)`; `a < b` and `a > b` are `a.less_than(b)` and
  `a.greater_than(b)`, and `a <= b` and `a >= b` are `not a.greater_than(b)` and `not a.less_than(b)`;
- `-a` is `a.negate()` (a written number such as `-1` stays a number);
- `a[x]` is `a.get_at(x)`, and `a[x] = v` is the statement `a.set_at(x, v)`;
- an attribute whose class writes no setter or getter for it, and no `set_attribute` or `get_attribute` template,
  gets the two the compiler writes, `func set_age(value: Integer)` and `func get_age(): Integer`, after the class's own
  functions and linked to the file of the attribute
  ([Every attribute has a setter and a getter](functions_and_operators.md#every-attribute-has-a-setter-and-a-getter)).

What reads no function stays as written: `and`, `or`, `not`, `===` and `!==`, a comparison with `null`, a class test
(`shape.class == Circle`), and the storage `attributes["age"].value`, which the accessors themselves read and write.
Tags and live blocks are printed as the code they build either way ([above](#inspect-merged-classes)).

```gdscript
func shrink_the_first(sizes: List<Integer>, step: Integer): Integer {
    var first = sizes[0]
    crash first
    if first >= step {
        sizes[0] = first - step
    }
    return -first * step
}
```

is printed

```gdscript
func shrink_the_first(sizes: List<Integer>, step: Integer): Integer {
    var first = sizes.get_at(0)
    crash first
    if not first.less_than(step) {
        sizes.set_at(0, first.subtract(step))
    }
    return first.negate().multiply(step)
}
```

The desugared folder is for reading, not for building: compiled again, a call by an operator's name is rewritten back
to the operator where it can be, and refused where it cannot
([Use the operator, not its function](functions_and_operators.md#use-the-operator-not-its-function)).
`desugar` is a `Build` field like `final_classes`: `--desugar`, the `DESUGAR` variable or `var desugar = true` in
`spite/build.spite` (beside `var final_classes = ".spite/final"`) sets it, and without a `final_classes` folder it is an error: `'--desugar' says how '--final-classes' writes the classes, and no
'--final-classes' is given: give the folder too, spite --final-classes=.spite/final --desugar`.

## Read what was not optimised

The compiler optimises on its own and says nothing about what worked ([optimizations.md](optimizations.md)). What it
could **not** do is what costs you, so `--optimization-report=file` writes exactly that: one Markdown file listing
every place an optimisation fell back, each line a link to the source line and the reason, so every line is
something you can act on. Nothing is written without the flag, and the program built is the same either way.
A link opens from the report's folder: it is relative to that folder when the report and the source sit on the
same drive (a relative report path is read from the folder `spite` runs in), and the source's absolute path when
they do not.

```bash
spite --optimization-report=.spite/optimization.md --check
```

The report has one section per optimisation, with how many places it lists:

- **Lists that hold references**: each `List<T>` whose items are kept as references, at the line that first made
  it, and why `T` cannot be laid inline (an attribute that is text, a list or another object, a `drop()`, a function
  using `this` as a value), or that it would fit inline but the list is given objects that were not made for it or
  its items are used for more than reading.
- **Lists not in the frame**: a local list that could have lived in the function's frame
  ([optimizations.md](optimizations.md#a-local-list-of-known-size-lives-in-the-frame)) and did not: appended to in
  a loop, more items than the frame holds, or the line that does more than read it.
- **Objects not in the frame**: a local made by a constructor that stays on the heap
  ([optimizations.md](optimizations.md#objects-that-never-leave-their-function-live-in-registers-or-the-frame)), with the line
  that lets it go (`kept.append(badge)`), or what about its class keeps every object on the heap.
- **Copies not elided**: a `var twin = original.copy()` that allocates, with the line that lets the copy go, or
  why its class cannot be copied into the frame.
- **Overflow checks kept**: each `+`, `-`, `*` or `-` in front of a whole number that keeps its check
  ([optimizations.md](optimizations.md#arithmetic-a-range-proves-is-not-checked)), with the operand whose range
  nothing proves or the ranges that let the answer pass its type
  (`` `product * 3` keeps its overflow check: 'product' runs from -2147483648 to 2147483647, so the answer may not
  fit in an Integer ``). Hold a total in a wider type, or bound a value where it is made, and the line goes.
- **Waits that hold the frame**: each call a frame loop would have started
  ([concurrency.md](concurrency.md#a-wait-in-a-frame-does-not-hold-the-frame)) that waits in place instead,
  because the call or the frame writes something back from a value it read before a wait
  (`` `tally.add_late()` waits in place: Tally.add_late writes `count` from a value it read before a wait, and the
  frame could write it while the call waits ``). Read the value again after the wait, and the line goes.
- **Text literals made on each evaluation**: each text literal that still allocates every time it runs
  ([optimizations.md](optimizations.md#a-text-literal-is-made-once-in-the-programs-data)), with why: it starts a
  local the function writes into (`` `""` is made on each evaluation: it starts `made`, which is written in place,
  so each evaluation makes a text of its own ``), or a function answers it and its caller writes that answer. When
  the program writes a text something else may hold, or the build is inspectable, every literal is made each time,
  and the section has one line instead, at the place that does it (`` every text literal is made on each
  evaluation: `loud` is written in place, but it starts from a text something else may hold ``). Write into a
  copy of its own (`var loud = name.copy()`), and the line goes.
- **Loops run in order**: each `while index < list.count()` loop over a list's positions, heavy enough for bands,
  that runs in order ([concurrency.md](concurrency.md#a-loop-over-a-lists-positions-runs-in-bands)), with the first thing its passes do that
  the compiler cannot prove keeps each pass to its own item, and the function where they do it
  (`` a loop over the positions of a `List<Shape>` runs in order: it writes `Driver.tally` of something it does not
  own (in `Worker.tallied`) ``). Only a build fills this section; `--check` chooses no bands.
- **Singletons other threads reach**: each singleton that bands or overlapped work reach, with the
  form the compiler chose for it and why (`` `Journal` takes no lock: nothing another thread runs touches what
  changes in it; a band writes down its calls that only change it and makes them in order after the join ``): no
  lock when it never changes, atomic updates for a counter or flag, a lock (shared by a counted loop of reads), or
  its own lock. Only a build fills this section.
- **Lookups that walk their parents**: each `node.closest(Kind)` that walks up the tree instead of reading a fixed
  number of parents ([optimizations.md](optimizations.md#a-lookup-at-one-distance-reads-its-parents)), with why:
  the `Kind` is at more than one distance (`` `closest(Camera)` walks the parents of a `Gun`: where it is placed, the
  `Camera` is 1 or 2 parents up, not one distance ``), a placement is known only while running, it is read while the
  object is made, or the build swaps code. Write the class in one place, and the line goes.
- **Setter calls in loops of writes**: each loop whose body writes an attribute through a setter that stores and then
  calls functions of its object (a live piece's setter), with whether those calls run once after the loop
  ([optimizations.md](optimizations.md#a-setters-calls-run-once-after-a-loop-of-writes)) or on every write, and why
  (`` the calls of `set_amount` run on every write: the loop reads what the setter's calls write ``). An inspectable
  build fills nothing here.
- **Drop places**: every place the built program lets a value go, in the program's own files, as a table: the place
  (a link to the line), what goes (`` `badge` ``, `` the attribute `tags` ``, `` a made `Badge` ``) and why, with the
  same reasons as `--low-ir`'s ` | site: ` above, and the places a proof frees with no drop written (`` no drop is
  written: ... lives in the frame, uncounted, and goes with it ``). Only a build fills this section; `--check` lowers
  nothing and says so.

A line looks like this, its link relative to the report's folder so it opens from wherever the file is read:

```markdown
- [game/game.spite:23](game/game.spite#L23): `badge` (`Badge`) is made on the heap: line 24 lets it go: `badges.append(badge)`
```

Like `--final-classes`, the report describes what the program ends up with: a function that tree shaking removes
reports nothing, and the library's lines are listed with the program's, sorted by file and line, since they cost
the program the same. An inspectable build (`--development`, `--repl`, `--repl-port`, `--hot-reload`) places
nothing in the frame by design; its report says so and lists only the lists that hold references and the overflow
checks kept.

## Errors and usage

A word given by position (`spite game`, `spite format`), a folder with no entry file, an entry constructor that takes
arguments, an entry class with a `generic` line, `--check` given with `--build` or `--executable-path`, a flag
the compiler no longer has (`--run`, `--executable`, `--tune-for-this-machine`, `--translation-units`), a flag given
twice, a flag with an underscore, a `--name=value` that names no field of `Build` or `Environment`, and a bare `--`
are errors, each naming the fix. The underscore one reads `'--player_name' is written '--player-name': flags and
settings are kebab-case on the command line, and the field they set is 'player_name'`, and it is checked before
anything is read. `--target-operating-system` is read from the flag alone: a `var target_operating_system` in
`spite/build.spite` is an error naming the flag, and it takes only `windows`, `linux` or `mac`. A `var operating_system` or
`var program` in `spite/build.spite` is an error too: the compiler supplies both.

A few more, each with the words it prints:

- `--operating-system` and `--program` cannot be given: the compiler supplies both. `'--program' cannot be given:
  the program is the folder the compiler runs in, 'cd folder' then 'spite', and Build.program is set from it`.
- A value of the wrong type: `the setting Environment.optimized was given 'maybe', which is not a Boolean, 'true'
  or 'false': write --optimized=true on the command line, or OPTIMIZED=true in the environment or a .env file` for
  one of the compiler's own settings, and `'--volume=many' was given to the compiler, but 'Build.volume' is an
  Integer: a whole number, like --volume=3` for a field of the program's `Build`. A text setting given bare
  (`--optimization-report` with no `=file`) is refused the same way.
- `--repl-port` takes a port from 1 to 65535: `--repl-port takes a port number from 1 to 65535: spite
  --repl-port=4000`.
- An unknown flag lists every field the program's `Build` declares and shows both places a setting can belong:
  `'--nothing' is not a compiler option, and this program's Build declares no 'nothing' (it declares check, build,
  ...). To decide it when compiling, reopen Build in the program's spite/build.spite with 'var nothing = ...'; to read it
  when the program runs, declare it in spite/environment.spite with 'var nothing = ...' and give it to the program's
  executable`.

An error is `<path>:<line>: error: <message> (in <Class>.<function>)`, with the function's name even when the error
is in its signature, and `(in <Class>.)` for one among a class's attributes and types.

## How many errors are listed

A compile lists its errors together, so one compile tells you what to fix. A failure stops its own check, and the
checks go on to the rest:

- A file that does not lex or parse lists every reading mistake in it and stops there; the other files are still read
  and checked. Its spelling mistakes (a mark, a text or a number Spite does not read, a word from another language)
  come first, since a file spelt wrong is not what was meant. Once it spells right, every syntax mistake is listed:
  after one, the compiler reads on from the next statement of the same block or the next declaration, past the braces
  the broken one opened, so an unclosed brace is one error, not one for every line after it. If it is the entry file,
  the compile stops there.
- Each rule on a read file reports what it finds and goes on, so two unread locals are two errors. A line is told once:
  a second mistake on it waits for the next compile.
- A function that does not type-check stops that function, and every other reached function is still built. Functions
  reached only through it are not, so errors there wait for the next compile.
- A statement shape the compiler refuses but has no fix it can write for (a walk that only collects, in a markup
  file) is told and the check goes on, so every such place comes in the same compile, not one more pass each.
- A stage whose input is broken does not run: errors in reading leave out the types, and a type error leaves out the
  proofs that need the whole build (unread names, values that may be null, the rest of the build's facts), which come
  once it builds. An error from an earlier stage never echoes as a false one in a later stage.

The errors in the program's own files come first, in the order found, at most 25, followed by `and N more in the
program` when there were more. Then come the errors in loaded packages, at most 25 together, followed by one
`and N more in <package>` per package that had more. Finding a type error takes one more pass over the program, so
past 25 of those the compile stops looking and the list ends `and possibly more in the program`.

Fixes the compiler made on the way are printed before the errors, and the exit code is 1.

### A check shows its rounds on a terminal

Each function that fails to type-check costs one more pass, so a `--check` with many such errors can take a while
before it lists them. When the error stream is a terminal (`Console.is_a_terminal('error')`), the check keeps one line
on it that it rewrites at each pass, `spite --check: round 3, 2 failing places found so far`, and clears it before the
list. Redirected to a file or a pipe, nothing of it is written, so the errors read the same either way.

---

Next: [REPL and live reload](repl.md), running a program with a REPL and swapping changed classes into it.
