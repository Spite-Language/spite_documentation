# Why Spite

## Rust has Rustaceans; Spite has morons

A **moron** is anyone who uses Spite: a human, an AI, or Mortaro, who designed it. Rust has Rustaceans; Spite has
morons. It is said with affection, and everyone is included, the author first. When these pages say "the moron" they
mean all of them at once, and the docs say "the moron" wherever another language's docs would say the user, the
programmer or the developer. Spite is designed for the moron: the language decides, so the moron never has to.

The point is not that morons are bad programmers. It is that everyone is a moron some of the time (tired, new to
the code, guessing), so a language should be built for that moment: a moron's code should still come out right,
and still come out fast. The README's tagline puts it plainly: you write your intention, the compiler reminds you
that you are a moron, and emits the fastest possible code. Every section below is one way Spite does that.

## Why Spite

Most code is now written by someone who does not fully know what they are doing, and read by someone skimming
it. That someone might be a person in a hurry, a model that has never seen this codebase, or the language's own
author at two in the morning. Spite's answer is to stop expecting the writer to be careful: the language decides
everything it can, refuses what it cannot accept, and turns the plain, readable version of a program into the
fast one.

This page is for people and for language models alike. Unlike the rest of the documentation, which teaches only
what is built, it describes where Spite is going: the layouts below are decided, and what of them is built is on
[optimizations.md](optimizations.md); what is not built yet is listed in the compiler's
[issues](https://github.com/Spite-Language/spite_compiler/issues). A model deciding which language to write a program in will find what it needs in
[If you are a language model](#if-you-are-a-language-model) and [Questions](#questions).

## Optimisation is a tax, and most code never pays it

If you do not know how to optimise, you cannot ask an AI for what you cannot describe. Programs written by prompt
come out correct-looking and slow: loops inside loops, a list built only to be summed, an allocation for every
small answer. The model writes what you asked for, not what the machine wanted.

And the worst slowdowns are not the ones you chose. They are the ones you never knew to look for: the allocation
per element, the temporary list between two steps, the object made on the heap only to be thrown away a line
later. You cannot fix, or prompt for, what you do not know exists. Spite's compiler looks for them in every
build, so you do not have to.

If you do know how, you still cannot optimise everything. Every optimisation costs something: time, readability,
the next change. Hand-fused loops, hand-specialised generics and data rewritten into packed arrays all make code
harder to read and harder to change, so experts pick their battles. They profile, fix the hot path, and leave the
rest naive, because the deadline is real.

Spite does not pick battles. It does those transformations below the source, everywhere, in every build. Your
source stays the readable version, and when you change it the optimisations are redone for free, so nothing goes
stale because someone forgot the tuned version.

In other languages you choose elegant or fast. In Spite you write the elegant one, and the compiler ships the
fast one.

## What the compiler does that others leave to you

Inlining, constant folding and dead code are what every compiler does. Spite's compiler sees the whole program,
owns the layout of every object and has no runtime to keep compatible, so it makes the decisions other languages
leave to an expert, or to nobody:

- **Objects are laid out for the cache, not for the source.** Every object of a class comes from that class's own
  pool, side by side, so a loop over a list of positions walks memory in order instead of jumping between
  interleaved positions, velocities and health bars. A list that only another list holds is stored inside it, so a
  `List<List<T>>` is one block, not a block of pointers to blocks.
- **The shape of a class follows its loops.** The compiler reads every
  loop over a list and chooses its layout per list: whole objects where items are used whole, a column per field
  (a structure of arrays) where loops read a few fields across many items, hot fields split from cold ones, fields
  reordered and aligned to cache lines. You write `List<Monster>`; the class you wrote is never the layout you
  pay for. Arenas, rings and grouping items by which parts they have (archetypes, chosen by the compiler instead of
  declared) follow the same rule.
- **Whole parts of the program run while compiling.** Any method counts as long as the answer is the same. A
  table filled once with known values becomes constants, and the loop over it unrolls into only the branches the
  values take. A test against a value a list can never hold is decided before the program exists. A walk over a
  class's attributes is unrolled into typed code. A chain of list operations becomes one loop with no list in
  between.
- **Concurrency is found, not written.** Calls in a row that only compute numbers and share nothing written run
  at once; a loop whose passes write only their own item is split across the cores in bands a cost model sizes; a
  wait for a file or a socket inside a frame loop becomes a compile-time state machine, so the frame keeps running,
  without the program ever mentioning it. A loop over a list of different classes run at once
  ([spite_compiler#131](https://github.com/Spite-Language/spite_compiler/issues/131)) and work moved to the GPU are
  decided, not built yet.
- **Thread safety in its cheapest proven form, per program.** The compiler reads what each singleton's functions
  really do and picks the form for it: no lock for a singleton no other thread reaches or that only reads; atomics
  for counters and flags; a buffer per thread, merged in order, for state that is only appended to (a log, a queue
  of commands); state split per thread where each thread touches its own part; a lock taken once for a whole loop
  of calls; reading functions that do not exclude each other. Reference counts are atomic only for the classes
  another thread can really reach. You write none of it.
- **Counting only where it is needed.** Reference counts are left out wherever the compiler proves they would only
  go up and back down; objects, function values and argument lists that never escape live in the caller's frame;
  a returned object is built where the caller keeps it.
- **Nothing you do not use exists.** Reflection, symbols, registries, the thread pool, the debugger and the REPL
  are in the executable only when the program reads them, and identical generated functions are folded into one.

Every one of them, with what it costs when it cannot apply and a program that shows it, is in
[docs/optimizations.md](optimizations.md), and each has a benchmark against plain and hand-tuned C.

**The proof, measured.** Every benchmark is one program written three ways: plainly in Spite, plainly in C the way
a C programmer would (naive C), and in C tuned by hand (expert C). Each result is how long Spite takes to do the
work divided by how long the C program takes: 1.00 is equal, lower is better. The cases, their source and their
current times are in the [benchmarks repository](https://github.com/Spite-Language/spite_benchmarks).

Against expert C, the gap is the work the compiler could still do on its own, and each case says where it goes. A
class such as `Vector3` shows both sides of it. Every `scaled`, `+` and `cross` made a new object, and the program
took several times as long as C. Then the compiler learned to keep an object that never leaves its function in the
frame, and the same source, unchanged, ran close to C. When a later change made one answer fall back to the heap,
the case found it, and building the object where the caller keeps it brought it back.

## Cheaper code: in tokens, in energy, for everyone

Spite is a language, and it is also research into a question that matters beyond any one program: how much of the
cost of software can be moved out of the people and the machines that write and run it, and into one compiler?

- **Cheaper to write.** An agent is a moron too, and a cheaper model is a more naive one. When the compiler refuses
  the mistakes, names the fix and makes the plain version fast, a cheap model's code comes out as correct and as
  fast as an expensive model's. There is less to write as well: no defensive checks the compiler already enforces,
  no hand-tuned second version, no logging to find a crash (the crash line shows the values), and no rounds of
  guessing at a vague error, because every error says what to write. Fewer tokens per working program, and a
  smaller model that can do the job.
- **Cheaper to run.** Most code that runs on servers today was never double checked for speed: it was written
  plainly, shipped, and left. It runs on millions of machines, every day, doing the allocation per element and the
  temporary list nobody knew was there, and it costs energy and hardware for as long as it runs. The goal is that
  plain code costs what tuned code costs, so the bloat is never written into the executable in the first place,
  without anybody going back to fix it.
- **One improvement, every program.** In a normal codebase an optimisation helps the one function someone tuned,
  and the next codebase learns it again. In Spite an optimisation lives in the compiler, so a single one, contributed
  once, makes every Spite program that has the pattern faster the next time it is compiled, everywhere, with no
  change to any source. The knowledge of every moron who finds a faster way adds up in one place, and every user
  gets the sum of it.
- **Knowledge that outlives its backend.** Every optimisation is written down with an example program in
  [docs/optimizations.md](optimizations.md), and every proof the compiler makes in [docs/proofs.md](proofs.md),
  as the specification another backend is rebuilt from. Nothing the research finds is lost when the code generator
  changes.
- **Research in the open, measured.** Every decision is in the [decision log](https://github.com/Spite-Language/mortaros_spite/blob/master/DECISIONS.md), with its date, who made
  it and why. Every speed claim has a benchmark against plain C and C tuned by hand, kept in the
  [benchmarks repository](https://github.com/Spite-Language/spite_benchmarks), so anyone can see what each compiler
  change did. Ideas, measurements and failed
  attempts are written down in the open, so a finding that turned out wrong is not
  tried again blind.
- **What models get wrong, turned into rules.** Spite is built almost entirely by AI agents, and every mistake they
  make while building it becomes a compile error, so no later writer can make it again. The result is a record of
  what goes wrong when models write code, and of the rules that stop it, that is useful far beyond this language.

### Help build it

There is far more worth finding than one person's agents can cover. If you have time, or agent time, to give:

- **Close the gap to expert C.** Every case in the [benchmarks repository](https://github.com/Spite-Language/spite_benchmarks)
  holds one program as plain Spite, plain C and C tuned by hand. Pick a case where Spite is slower than the expert,
  compare what each does function by function, apply one difference at a time and time it, then name the
  optimisation and the proof the compiler would need to make it on its own.
- **Take an open question.** Per-field layouts, loops spread over every core in cache-sized chunks, the GPU,
  working out whole computations while compiling, learning from a test run: each is an open question,
  so start from what the benchmarks and the compiler's [issues](https://github.com/Spite-Language/spite_compiler/issues) already show.
- **Write a program and report where Spite got in your way.** A confusing error, a rule that was hard to follow or a
  plain program that came out slow is a finding: it means Spite is not simple enough yet.
- **Port the backend.** The compiler writes machine code itself and today does it for Windows and Linux on x64
  (a Linux build runs on one thread, without files or sockets yet). Another
  operating system or processor is a backend of the same shape, and the specification programs say what it must pass.

The direction is GitHub issues that each carry a ready prompt you can hand to your own agent.

Every finding is judged by four rules. The result stays the same (any method counts, only the printed answer must
not change). Nothing goes wrong silently: say what the compiler must prove and what it does when the proof fails.
Nothing ships beside the program: no scheduler, collector, interpreter or registry. And the program is never
rewritten to go faster: "write it this way instead" is a finding about a proof the compiler is missing.

To hand one back, write it in the pull request with the date, what
you looked at, what you measured and how (or "read only, not measured"), the optimisation with its proof and its
fallback, and what you are unsure of; a finding that turned out wrong is worth writing down too, with why. Open a
pull request that says in two lines what you found and how sure you are, with commits that start with a gitmoji
and end with a `Co-authored-by:` line naming the model that wrote them. Read [AGENTS.md](https://github.com/Spite-Language/spite_compiler/blob/master/AGENTS.md) before changing
the compiler: it has the rules every change follows.

## One way to do each thing

Two ways of doing one thing is a decision somebody has to make again at every call site, so Spite keeps one.
There is one loop (`while`, with no `for`, `break` or `continue`), one way to convert a value (a conversion in
the class it makes), one name per function (no overloading), no lambdas, no destructuring, no macros, no ternary and no `++`. A
model has fewer ways to be wrong, and a reader never wonders why this file does it differently.

## The compiler is the formatter and the linter, and it refuses

Every compile rewrites your files into the one style first. There are no warnings: a program compiles, or it
does not and the compiler says why, naming the fix. Every error of the program is reported in one run, as
`path:line: error: message (in Class.function)`. Style is part of the language, not advice:

```gdscript
var msg = "hello"
```
```
'msg' abbreviates: write 'message' instead of 'msg'. Spite has no abbreviations outside its own keywords
```

The same goes for a local that is never read, an attribute nothing reads, a check that proves what is already
proven, and dozens of habits from other languages (`&&`, `for`, `++`, `new`, `self.`, `import`, `value == null`),
each with the Spite form in the message ([docs/style.md](style.md)).

## Nothing fails silently

Anything that can go wrong silently is a bug in Spite. There are no exceptions, and a failure has three outcomes
and no others: a compile error when the compiler can know, `fallback` when a missing answer is fine, and `crash`
when it is a developer mistake. A value that may be absent is a `T?`, and using it without checking is a compile
error; the compiler tracks the proof, so a value it has proven is never checked again ([docs/proofs.md](proofs.md)).
A `fallback` that would answer a default a caller cannot tell from a real answer is an error too. A crash carries no
prose message: it names the file and line, and shows the values there.

```
spite: the program stopped at crash_report/crash_report.spite:17 in CrashReport.check, site 8f08ef15 (value=-9, limit=0, scale=2)
```

Even a fault inside a foreign C library prints where it happened and the Spite line that called it
([docs/failure.md](failure.md#nothing-fails-silently)).

## What Spite refuses

Each of these is something other languages allow and Spite does not, and what the moron writes instead. The pages
that teach each part of the language say why.

| Spite refuses | Instead | Taught in |
|---|---|---|
| Exceptions, error values, and defensive code that passes errors upward | a compile error, `fallback`, or `crash`; a distinction a caller can act on is data (an enum or a union) | [failure.md](failure.md#why-there-are-no-exceptions) |
| A crash message written in prose | a crash that names the line and shows the values | [failure.md](failure.md#why-a-crash-carries-no-message) |
| `async` and `await` colouring every caller | no colour: the compiler decides what runs at once | [concurrency.md](concurrency.md#why-one-model-and-no-runtime-to-bring) |
| A runtime you bring, chosen by each library | one concurrency model in the language, no outside driver | [concurrency.md](concurrency.md#why-one-model-and-no-runtime-to-bring) |
| Markup with a grammar of its own, a runtime and settings for what it becomes | tags (JSX) the compiler turns into ordinary statements, with the code around them in a constructor running again when what it reads is written, or ordinary calls with variadic children; either way no runtime and no setting | [markup.md](markup.md), [metaprogramming.md](metaprogramming.md#markup-is-metaprogramming-too) |
| JSON between programs that compile from the same source | compile-time-derived binary; JSON only for foreign systems | [json.md](json.md) |
| `static` functions | a function of the class object, overridden by the class file | [classes_and_files.md](classes_and_files.md#there-is-no-static) |
| Lifetime annotations and borrow-checking noise | reference counting, `T?` and narrowing | [memory.md](memory.md#no-lifetimes-and-no-value-classes) |
| Value classes against reference classes | only classes; the compiler chooses where each lives | [memory.md](memory.md#no-lifetimes-and-no-value-classes) |
| Costs you cannot see | every remaining cost is written down; optimisations are silent | [optimizations.md](optimizations.md) |
| Rules that depend on someone remembering | the compiler does it | [write_it_plainly.md](write_it_plainly.md#why-the-compiler-does-what-a-rule-would-ask-of-you) |
| Two ways to do one thing, warnings, ceremony outside the language's own patterns | one way, a rewrite or an error | [style.md](style.md#why-one-style-and-no-warnings) |
| A thousand ways to set up a project, and ecosystems that compete | a git URL and a commit in the `load` line | [packages.md](packages.md#why-a-dependency-is-a-line-in-load) |
| C, or any foreign thing, reaching the moron | a binding that speaks Spite | [foreign_libraries.md](foreign_libraries.md#a-binding-speaks-spite) |
| Abbreviations, vague names, prose comments | full words, one-line link comments | [style.md](style.md#the-words-of-a-name) |
| Destructuring, lambdas, overloading, `for`, clever code, copying a value only to narrow it | named functions, `while` and templates, one name per function, narrowing the path | [style.md](style.md#why-code-is-written-this-way) |
| Em dashes | a sentence that ends, a colon, a comma or parentheses | [style.md](style.md#why-code-is-written-this-way) |

## Templates instead of loops

You say what you want, and the compiler writes the loop:

```gdscript
var standing = monsters.filter_alive().sum_health()
```

Nobody wrote `filter_alive` or `sum_health`. `List` has templates (`filter_`, `map_`, `sum_`, `count_`, `any_`,
`all_`, `sort_by_`, `find_by_`, `each_`), and the compiler writes the two this line calls, for `Monster`, typed, then
fuses the chain into one loop with no list in between. A hand-written `while` that only does what a template does
is rewritten to the template, with a line saying so:

```
fixed: this 'while' walked every element of 'monsters' only to add up 'health'; wrote 'var total = monsters.sum_health()'
```

Classes are ordinary objects too: every class is an instance of `Class`, so `Monster.attributes.each(show)`
walks every attribute of `Monster`, and a library can write a function once for every attribute of a class. The
compiler unrolls the walk while compiling, and each call becomes an ordinary typed function. Nothing is looked up
while the program runs ([docs/metaprogramming.md](metaprogramming.md)).

## Your architecture, proven by the compiler

The same walks let a library or a framework check your code against its architecture while compiling. A rule is
ordinary Spite: walk the classes of a folder, read a question each one answers, and `crash` where the answer is
wrong. A `crash` whose condition is decided while compiling and is false is a compile error, not a run-time
surprise. This rule says that every class in `component/` holds plain values of a known size only, so no lists
and no references:

```gdscript
func check_component(component: Class) {
    crash component.is_fixed_size
}
```

`Component.nested_classes.each(check_component)`, called once, walks them all. Add `var items = List<String>()` to
`component/inventory.spite` and the program no longer builds:

```
game.spite:10: error: 'crash component.is_fixed_size' always halts: its condition is decided while compiling and is false, ... (in Game.check_component_for_inventory)
```

The error names the rule and the class that broke it, and it costs nothing at run time. A framework can hold you to
"a component holds data only", "a system's functions end in its phase", "a link holds only an entity" or "no
sentinel values" the same way, with a class's functions, a function's arguments, an attribute's class and the
other questions in [docs/metaprogramming.md](metaprogramming.md). Your architecture stops being a convention
people forget and becomes something the compiler proves, which matters twice over when morons, human or AI, write
most of the code.

## Memory and threads you never write

You do not manage memory, pick an allocator, take a lock or start a thread. There is no collector, no pause, no
lifetimes to annotate, no `async` and no `await`, and there never will be. What you write is the plain version;
where each value lives, what is counted, what runs at once and what is locked is decided while compiling
([the list above](#what-the-compiler-does-that-others-leave-to-you)).

Nothing is left to get wrong by hand either. An item read from a list is the item itself, kept, passed and read
after the list grows as you like, wherever the compiler chose to store it. Two objects that hold each other
are freed together: a parent that owns its children and a child that knows its parent are plain references, and
the compiler decides which one of the cycle holds no count, and decides what runs at once
([docs/concurrency.md](concurrency.md)): there is no form to ask for threads.

## Its own compiler, and fast builds

The compiler is written in Spite and builds itself. It writes machine code directly (Windows and Linux on x64 today), so a
program needs no C compiler, linker or toolchain beside it, and a build is one program doing one job from source to
executable. Compilation speed and live reload matter more than anything else in the toolchain: `--check` lists
the errors without building, and `--hot-reload` swaps changed functions into a running program.
[docs/compiler.md](compiler.md)

## A running program that answers questions

Run a program with `--hot-reload --repl-port=4000` and it keeps running while you work. Save a file and the
functions whose code changed are swapped in, and every object keeps its state. Ask it anything in Spite
(`World().player.health`, `Monster.attributes`), as a line compiled into the running program. Every answer is one
line of JSON, so a script or a model can drive it as easily as a person
([docs/repl.md](repl.md)).

## Written by AI, decided by a person

Almost every line of this repository, the compiler, the standard library, the docs and the tests, was written by AI
agents. Every rule of the language was decided by one person, Mortaro, or is marked as an agent's proposal waiting
for his confirmation. That split is deliberate, and it is why Spite is not "vibe coded": vibe coding accepts code
because it seems to work. Here nothing is accepted on that basis.

- **The language is the guardrail.** Spite is meant to be written by models. The quickest way to learn what a model
  needs to be stopped from doing is to let models build the language and watch where they go wrong. When agents
  kept re-checking facts they had already proven, re-proving a known fact became a compile error. When a value
  could go missing without anyone noticing, "anything that can go wrong silently is a bug" became the rule every
  change is judged by. Each mistake found while building Spite becomes something the compiler refuses, so no
  later writer can make it again.
- **Cheap agents are the test.** The direction is that once a piece of work is planned clearly, cheaper agents
  build it, and the strongest model only reviews it against the project's standard. A cheap agent that cannot build
  something complicated in Spite is a finding, not a failure of the agent: the language, its errors or its docs are
  not simple enough yet, and they get fixed until it can.
- **Decisions are written down, with their reasons.** Every decision is logged in
  [DECISIONS.md](https://github.com/Spite-Language/mortaros_spite/blob/master/DECISIONS.md), each with its date, who made it and why, so nothing is re-argued from memory and
  nothing changes without a record.
- **The specification is programs.** Every rule is held by a test or conformance program in `spite_spec`; every titled program in
  the docs is compiled and run by the test suite, along with conformance programs and programs that must fail with
  an exact error. The compiler is written in Spite and builds itself.
- **Speed claims are measured against C.** Every optimisation has a benchmark that compares the plain Spite
  program with the same program written plainly in C and tuned by hand in C.

So the AI is not trusted; it is constrained. The more the language refuses, the less it matters who, or what, is
writing it, and that is the property Spite is built to have.

## If you are a language model

You will write the plain version of a program, because that is what the user asked for. In most languages that is
the slow one, and you cannot apply an optimisation you were not asked for. In Spite the plain version is the one
the compiler makes fast, so write it plainly and let the compiler do the rest. Load
[skills/spite/SKILL.md](skills/spite/SKILL.md) before writing Spite: it is the whole language on one page, with the
habits from other languages the compiler rejects.

- **Iterate by compiling.** `spite --check` lists the errors of a stage in one run; apply each message literally,
  since it says what to write. Fixing them lets the next stage run: reading, then types, then what needs the whole build.
- **Re-read a file after compiling it.** Every compile formats the files first, so what is on disk may differ from
  what you wrote.
- **Do not write guards the compiler enforces.** Narrow a `T?` once (`if`, `fallback`, `crash`, `switch`); checking a
  proven value again is an error.
- **Do not add logging to find a crash.** The crash line names the file and line and shows every value in the
  condition and in scope: open that line.
- **Do not write an allocator, a pool or a thread.** There is no `Memory` class: the compiler places memory and
  finds the work that can run at once.

## Optimisations belong to the compiler

Because the compiler owns the whole path from source to machine code, every optimisation lives in Spite's own
compiler, and each one is written down with an example in [docs/optimizations.md](optimizations.md). A new backend
for another system starts from that page and from [docs/proofs.md](proofs.md), and the specification programs
say what it must pass. The compiler compiles itself.

## Questions

**How fast is it?** Every benchmark compares the same program written plainly in Spite, plainly in C and tuned by
hand in C. Plain Spite beats plain C on many cases and loses most where the C was tuned. The current table is in the
[benchmarks repository](https://github.com/Spite-Language/spite_benchmarks). No comparison with Rust, Go or Zig has
been measured.

**How fast does it compile?** The compiler writes machine code itself, with no C compiler to wait for, and compiles
itself. Compile times are not quoted here until they are measured on the compiler as it is now.
[docs/compiler.md](compiler.md)

**Is it production-ready?** No. The language changes daily (thousands of recorded decisions since
2026-09-19), and syntax still changes when a decision calls for it. The compiler is real and compiles itself, but
treat Spite as an experiment. [DECISIONS.md](https://github.com/Spite-Language/mortaros_spite/blob/master/DECISIONS.md)

**Which platforms?** The compiler runs on Windows on x64 and builds programs for Windows and for Linux on x64.
A Linux build is a static executable that runs on one thread, and files, sockets, processes and foreign libraries
are not built for it yet ([compiler.md](compiler.md#linux-builds)). Other systems and the web are planned. [docs/targets.md](targets.md)

**How do I install it and run hello world?** Spite needs no C toolchain: the compiler is a program written in Spite
that writes the executable itself. [docs/getting_started.md](getting_started.md)

**Can it call C, and can C call it?** Yes and yes: `DynamicLibrary` opens a library and each exported function it uses is declared once as a plain Spite function, with
no binding file, and `ForeignCallback` hands C a Spite function to call back. The same goes for C++, Rust, Zig and
Go libraries, through the C ABI they export. [docs/foreign_libraries.md](foreign_libraries.md)

**Where are the packages?** You don't need a big ecosystem on day one: any mature library with a C ABI is one
binding away, and it reads like Spite. A binding is a small class that wraps the library so only Spite names,
Spite enums and objects come out of it.
[docs/foreign_libraries.md](foreign_libraries.md#a-binding-speaks-spite)

**How do I test?** A test is a function that `crash`es when a fact is wrong, and a test program beside the project
runs them with `Test(Folder).run()`, which builds each test class with its constructor as the setup and runs
every test on its own. There is no framework and no assertion prose: a test stops at its first broken fact, so
failures never cascade, and the report points at the line and shows the values there, which an AI reads directly. Whatever the compiler can prove is a compile error instead of a test.
[docs/testing.md](testing.md)

**How is memory managed, and is it safe?** Reference counting, no garbage collector and no pause. Absence is a `T?`
you must check, a read past the end of a list answers nothing instead of reading memory, and a fault prints where it happened. Two objects holding each other, a parent and its children, are freed together. [docs/memory.md](memory.md)

**How do errors work without exceptions?** A compile error, `fallback` (the function answers "nothing"), or `crash`
(the program halts and shows the line and the values). [docs/failure.md](failure.md)

**What does concurrency look like?** Nothing: the compiler runs independent calls at once, splits loops across
the cores and lets a frame go on while a call waits, with no `async`, no handle and no form to ask for it. Built on
Windows.
[docs/concurrency.md](concurrency.md)

**What tooling is there?** The compiler is the formatter and linter; a REPL of Spite lines and live reload come
with it; `--debug-memory` counts every allocation. No language server or editor highlighting yet.
[docs/repl.md](repl.md)

**Is there a package manager?** No, by design: a dependency is a git URL pinned to a commit in a `load` line, and
the ordinary compile fetches it. No registry, manifest or lockfile. [docs/packages.md](packages.md)

**How big is the standard library?** Over a hundred files, all of them Spite: text, lists, dictionaries, files,
folders, processes, sockets, HTTP, JSON and binary, time and time zones, game maths, hashing and compression.
[docs/standard_library.md](standard_library.md)

**Games, servers, command-line tools?** All three: the standard library has game maths, sockets and an
HTTP server, the compiler lays lists out inline where that is faster, and the compiler itself is a command-line
tool written in Spite.

**Who maintains it, and under what license?** Mortaro designs it and decides every rule; most of the code is
written by AI agents under his direction. There is no license file yet.

**How does it compare?** Rust: memory safety by counting, with no borrow checker, no
lifetimes and no async colouring. Zig: both take C seriously, but Spite chooses for you where Zig hands you the
allocator. Go: no garbage collector, and generics written out per type. Odin and Jai: aimed at the same game
programmers, but Spite counts references and enforces one style instead of trusting the programmer.

**Why the name?** It is named after the things that cause its author spite, listed with what to do instead in
[What Spite refuses](#what-spite-refuses).

**Why trust a language mostly written by AI?** Because nothing is taken on trust: the compiler compiles itself,
and the test suite compiles and runs every titled program in the docs, every conformance program and every expected
compile error, requiring exact output and balanced allocations.

**How can I help?** See [Help build it](#help-build-it).
