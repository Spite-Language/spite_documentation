# Targets, the web and isomorphic classes

What is decided about compiling one Spite program for more than one place: platform code chosen by
reopening, a class compiled into a server bundle and a browser bundle at once, the browser reached as a
library, markup as calls or as tags the compiler desugars, and the binary format the two bundles talk in. Compiling for one machine
is on [foreign_libraries.md](foreign_libraries.md) and [programs.md](programs.md).

**None of this page is built yet.** It records what is decided, so nobody re-decides it; today the compiler writes
a Windows x64 or a static Linux x64 executable ([compiler.md](compiler.md#linux-builds)), and `--target-operating-system=mac` is refused up front, as no Mac executable is written yet ([compiler.md](compiler.md#build-options)); `Build` has no `target` field (`--target` is an unknown flag), and there is no
`targets()`, `Html` or wasm output. Do not write code from this page.

Every piece of it is chosen while compiling, so a bundle carries only what its target uses: the losing platform's
code is folded away before tree shaking, the client bundle holds no server body, the wire has nothing to parse, and
a web build ships no scheduler of its own. Hidden waiting is compile-time state machines
([concurrency.md](concurrency.md)), and in a browser the event loop they return to is the browser's. That last
point is why Spite has no fibers: they would need a stack per fiber and stack switching that WebAssembly cannot do
without a whole-program transform that bloats the binary.

## Other environments

The same mechanism is how Spite reaches anything that is not C. Nothing here is new machinery: it is [Packages, folders, and mods](packages.md)'s
loading and reopening, plus a `Build` field folded while compiling.

- **The target is a `Build` field**, set by a `--target=native|web` flag and folded as a constant like every
  compiler option ([Build settings](programs.md#compile-time-settings-build)). It is not a program variable,
  because `$` is for generics only; compiler options are fields of `Build`, and `build.target` below is that field.
- **Platform code is chosen by reopening, not by an abstraction layer.** `platform_web/console.spite` and
  `platform_native/console.spite` reopen the same `Console`; the entry constructor does
  `if build.target == "web" { load "platform_web" } else { load "platform_native" }`, and the compiler folds the
  condition and loads only the taken branch, so the loser is never compiled at all. This is the game-mod mechanism
  from [Packages, folders, and mods](packages.md) aimed at
  platforms, and it is how the standard library's system folders already work: the compiler reads the folder of
  the target operating system, which reopens `common`
  ([programs.md](programs.md#the-standard-library-needs-no-load)), and a `load` under an `if` on a `Build` field is
  folded while compiling the same way.
- **The web bridge is `DynamicLibrary` reopened.** `platform_web/dynamic_library.spite` replaces how a library
  is opened and how its functions are called with a JavaScript module's exports; a foreign object that cannot cross into wasm is a handle into a JS-side
  table, freed by the same `drop()`. A class written against a library compiles for both targets unchanged.
- The wasm backend emits the **JavaScript glue module** beside the wasm, generated from the same declarations.
  Hand-written glue is what makes wasm painful everywhere else.
- Which classes exist on which target is not a special rule: a class declares it (see [Targets](#targets)),
  so `File`, `Directory` and `Process` on the web are a compile error like any other class used off its target.
- The isomorphic direction (a server bundle and a client bundle) is what the next section
  describes: a class compiled into both bundles, whose server-only functions become a network call on the client
  and a route registration on the server.

## Isomorphic classes: where a function lives

**A function's first parameter decides which bundle it is compiled into.**
There is no annotation, no naming convention and no compiler trick: the framework reads it off the signature
with ordinary compile-time reflection ([Reflection objects](reflection.md#the-spite-classes)).

```gdscript user_repository.spite
func find_user_by_id(context: ServerContext, id: Integer): User { }

func load_users(context: ClientContext) { }

func format_name(first_name: String, last_name: String): String { }
```

| First parameter | Compiled into |
|---|---|
| `ServerContext` | the server bundle only; the client gets a generated stub that calls it over the network |
| `ClientContext` | the client bundle only |
| neither | both (isomorphic) |

- **The marker is the capability.** A server function needs a server context (database handle, request, session)
  and a client function needs the client one, so the parameter that says where the function lives is the same
  parameter that carries what it is allowed to do. It cannot drift from the truth: a function cannot claim to be
  server-side without holding server capabilities, and cannot reach a server-only API without asking for the
  token that provides it. The same shape extends to any capability (`DatabaseContext`, `FileSystemContext`)
  without another language feature.
- **The test is identity, not a name.** `function.arguments[0].class == ServerContext` compares two
  `Class` values, so a renamed or misspelled class is a compile error rather than a predicate that quietly
  turns false and drops an endpoint. Matching on `.name.starts_with("Server")` would work and is what a language
  without real reflection has to do; Spite has the class object, so it uses it.
- **A union gives exhaustiveness.** With a `union Context` of `ServerContext` and `ClientContext`, a `switch` over it
  must cover every member ([Unions](values_and_types.md#unions)), so adding a third environment later (a worker, an
  edge runtime) fails to compile everywhere that has to change, instead of silently taking a default branch.
- **The body is never emitted into the client bundle.** Only the generated call stub is, so a secret, a
  connection string, or a server-only helper reachable from that body is removed by the per-bundle tree shaking
  [Packages, folders, and mods](packages.md) already does. This is the property that makes the split safe rather than merely convenient, and it
  costs nothing extra here.
- Routes are generated deterministically from the class and function name, and what crosses is already in the
  language: a `type` shape ([Types](values_and_types.md#inline-types-and-duck-typing)). It travels in [the wire format](#the-wire-format)
  below, a binary packing, not JSON.
- **A function crossing the boundary must have serialisable parameters and return type.** These are scalars,
  `String`, a `type` shape, or a list of those. A class instance cannot cross (its identity and reference count are
  local), and the diagnostic names the parameter or field that does not qualify.
- **A failed call returns null and does not crash.** The network can fail where a local call cannot, but the
  program is not wrong, so the client's stub of a function returning `T` answers a `T?`
  ([failure.md](failure.md#three-outcomes-and-no-others)). A caller that must tell a timeout from a rejection takes back a `type`, `union` or
  enum that models it: ordinary data, not an error channel.

## Targets

A class says where it can run by overriding an ordinary member of
`Class`, `func targets(): List<Symbol>`, a list of symbols (`'native'`, `'web'`). The default is every target; `DynamicLibrary` answers `['native']`
and `Html` answers `['web']`. Using a class against the wrong target is a compile error naming the class, the
target and the flag. So `File`, `Directory` and `Process` on the web need no special rule: they
declare their targets like everything else. The check runs after compile time folding and tree shaking, so a
`load` behind `if build.target == "web"` stays legal: only a class still reachable in the built program is
checked. It is compile time only: `targets()` is never called by the running program.

## Html: the browser as a library

`Html` is the web counterpart of `DynamicLibrary`: a singleton whose
`missing_function` and `missing_attribute` resolve against the browser. `Html.Node` wraps one node handle (an index
into a table on the JavaScript side, freed by `drop()`). Names convert to camel case:
`document.create_element("div")` is `createElement`, `node.text_content = "Hello"` is `textContent`,
`root.append_child(node)` is `appendChild`. A call is a method and a read or write is a property, the same split
foreign libraries use for functions and constants. `Html` is the low level layer the markup builder compiles down
to, as `Console` and `File` sit on `DynamicLibrary`.

## Markup

Markup is written two ways, and both compile to ordinary code. The compiler turns tags (JSX) into statements
before it resolves a name: each tag makes an object with no arguments, each attribute is an assignment through its
setter, and the children are set as one list, `parent.children = [...]`; a component writes its tags in its
constructor, and what they read runs again when it is written ([markup.md](markup.md)). Markup by calls still works: `missing_function` plus literals, with as many children as the call has
arguments. That costs no new feature, because a template function is generated per call site:

```gdscript
html.div({ class: "card" }, html.h1(title), TodoForm({ on_done: add_todo }))
```

It pulls together what already exists: tags come from `missing_function`, a list of children is
`todos.map_renders()`, a component is any class that fits the framework's component `type`, a handler is a function
value bound to its instance, and `when(condition, element)` returns an `Element?` that the framework skips.

Rejected: a trailing block (`f(x) { a b c }`) serves exactly one shape, since queries are
`database.filter_age_greater_than(10).sort_by_name()` and routes are plain statements, so it would be one more
meaning for `{ }` bought for a single case. JSX was rejected with it at first, as "a second grammar" that fixed
neither conditionals nor mapping. Turned into statements in the front end it adds no grammar past the parser: a
child shown only sometimes is an `if` among the children, and a child per entry is a `while`.

## The wire format

JSON is not what isomorphic classes send. Both bundles compile from the same
source, so there are no unknown consumers and nothing needs to describe itself: the wire carries a binary packing
derived at compile time, attributes in declaration order, no keys and no parsing. It compounds on the web, where
nothing has to be turned into strings to cross into JavaScript: the DOM command buffer and the remote call channel
are both opaque byte buffers.

The packing is this form exactly: `BinaryWriter` and `BinaryReader` write and read any value in it, and a program
can send their bytes over a `Tcp.Connection` ([json.md](json.md#the-binary-format)). Isomorphic classes send them on their
own.

---

Next: [Compiler command line](compiler.md), the `spite` command, its flags and what it builds.
