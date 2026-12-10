# Foreign libraries and operating systems

A native library is a class, not a keyword. `DynamicLibrary()` makes an ordinary object, `load_file(path)` opens a
`.dll`, `.so` or `.dylib`, and the program writes into its `declarations` a declaration of each function it calls,
the way reflection describes a Spite function. A call is built from a declaration and run, as a
[`Call`](reflection.md#a-call-built-before-it-runs) is. There is no `extern` keyword, no header, no binding file and
no generated shim. The standard library reaches the operating system the same way, through the public
[`Windows` and `Linux` namespaces](#the-windows-and-linux-namespaces): `File`, `Directory`, `Process`, `Console` and
the rest are Spite over the operating system's own libraries, so what a program can do with it, the library already
does.

## Calling a function

```gdscript title=foreign_call/foreign_call.spite entry system=windows
var console = Console()
var c_runtime = DynamicLibrary()

func ForeignCall() {
    var opened = c_runtime.load_file("ucrtbase.dll")
    crash opened
    c_runtime.declarations["length_of"] = DynamicLibrary.FunctionDeclaration(
        "strlen",
        [DynamicLibrary.Argument("text", DynamicLibrary.CString)],
        DynamicLibrary.CSize,
    )
    var text_length = length_of("spite")
    console.print(text_length)
}

func length_of(text: String): Long {
    var call = DynamicLibrary.Call(c_runtime.declarations["length_of"])
    call.arguments["text"] = text
    return call.call()
}
```
```output
5
```

`ucrtbase.dll` is part of Windows. A wrapper is usually a class of its own: its constructor loads the file and
declares every function, and each of its functions builds one call, so the rest of the program sees Spite names and
Spite types only. This is how the standard library declares `MoveFileExW` in `Windows.Kernel32`:

```gdscript
singleton

var _library = DynamicLibrary()

func Kernel32() {
    var opened = _library.load_file("kernel32.dll")
    crash opened
    _library.declarations["move_file"] = DynamicLibrary.FunctionDeclaration(
        "MoveFileExW",
        [
            DynamicLibrary.Argument("from", DynamicLibrary.CWideString),
            DynamicLibrary.Argument("to", DynamicLibrary.CWideString),
            DynamicLibrary.Argument("flags", DynamicLibrary.CInt),
        ],
        DynamicLibrary.CBool,
    )
}

func move_file(from: String, to: String, flags: Integer): Boolean {
    var call = DynamicLibrary.Call(_library.declarations["move_file"])
    call.arguments["from"] = from
    call.arguments["to"] = to
    call.arguments["flags"] = flags
    return call.call()
}
```

## Opening a library

`DynamicLibrary` is a plain class: make as many as you like, keep them where you keep any object.

| Member | What it is |
|---|---|
| `load_file(path)` | opens the file, as `LoadLibrary` or `dlopen` does, and answers whether it opened; the path is written as it is on disk, extension included |
| `exports` | a `List<DynamicLibrary.Export>`, the functions the file exports ([below](#what-a-library-exports)) |
| `declarations` | a `Dictionary<String, DynamicLibrary.FunctionDeclaration>` the program fills ([below](#declaring-a-foreign-function)) |
| `file_name`, `handle` | the path last loaded and the library's handle, a `Long` (`0` while nothing is open) |
| `drop()` | closes the library when the object goes |

A library that does not open is not an error by itself: `load` answers `false` and the program decides. A call
through a library that did not open stops the program the first time it runs, naming the function and the file:

```text
spite: the foreign function 'click' is not in its library, 'tests/foreign_missing_library/absent.dll' in ...
```

**A function is looked up at its first call.** Each call site finds its function's address the first time it runs
and keeps it for every later call, so the whole run-time cost is opening the library, one lookup per call site, and
per call one call through the address it keeps. A function no reachable code calls is never looked up. A symbol the
library does not export stops the program at its first call with the same words.

### What a library exports

`load_file()` makes the library's export table readable as `exports`, a `List<DynamicLibrary.Export>`; each `Export` has a
`name` and an `address`. Asking whether a function is there is a search of that list, `exports.find_by_name(...)`
([collections.md](collections.md#member-templates-loops-you-do-not-write)), and there is no `has`. The table is read the first time `exports` is read, so a program
that never reads it pays nothing. A Linux build is a static executable whose C functions are compiled as system calls
([compiler.md](compiler.md#linux-builds)), so it has no export table to read and `exports` is empty there.

## Declaring a foreign function

Each function the program calls is a `DynamicLibrary.FunctionDeclaration(name, arguments, answer)` written into
the library's `declarations` under the Spite name the program calls it by:

| Class | What it is | Mirrors |
|---|---|---|
| `DynamicLibrary.FunctionDeclaration(name, arguments, returns)` | one function: its C name, or an `Export` ([below](#a-function-at-an-address)), its arguments and its answer | `FunctionDeclaration` |
| `DynamicLibrary.Argument(name, class)` | one argument: a Spite name and the class that crosses | `Argument` |
| `DynamicLibrary.Call(declaration)` | a call built from an entry of `declarations`, its `arguments` filled by name, run by `call()` | `Call` |

- **The key is the Spite name** the program uses (`"length_of"`); the C name (`"strlen"`) is written once, in its
  declaration, and nowhere else.
- **The arguments are C's**, in C's order, each a name and a [C class](#c-classes) or one of the Spite types that
  [cross](#what-crosses). One C function called with two kinds of argument (a buffer in one place, a null
  pointer in another) is declared twice, under two names.
- **The answer is C's**: a C class, a Spite number, `String` for a `const char*` copied into a `String`, an enum the
  program declares, or `Nothing` for a `void` function or one whose answer the program never reads: an answer
  [must be used](failure.md#an-answer-is-used).
- **An entry is not a function.** A declaration says what a C function is; only `DynamicLibrary.Call` calls one, and
  `library.declarations["length_of"](...)` is not a call.

**The compiler follows the declarations.** A declaration whose name, arguments and answer are written out where
it is put into `declarations` is read while compiling: `call.arguments[...]` is typed by it, each value is cast to its
argument's class when it is filled, and `call()` is one direct call through the address looked up at the first call,
with no lookup in the dictionary at run time. One name written with two different declarations is refused, since a
call could not know which it makes:

```text
error: 'c_runtime.declarations["length_of"]' is written with two different declarations, 'DynamicLibrary.FunctionDeclaration("strlen", ...)' and 'DynamicLibrary.FunctionDeclaration("wcslen", ...)', so a call through it cannot know which one it makes: keep one declaration under 'length_of' and write the other under a name of its own
```

A foreign function called by its C name is refused too, with the declaration to write:

```text
error: 'c_runtime.strlen' calls a foreign function by its C name, and a foreign function is called only through its declaration: write 'c_runtime.declarations["strlen"] = DynamicLibrary.FunctionDeclaration("strlen", [DynamicLibrary.Argument("text", String)], Integer)' where 'c_runtime' is loaded, ...
```

### An entry filled on some paths

An entry the constructor of the class holding the library writes on every path (a statement of the constructor's
own body, before any `return` or `fallback`), or a local library's function writes the same way, is always there,
and `DynamicLibrary.Call(library.declarations["name"])` takes it as it is. An entry written only on some paths (inside
an `if`, a `while`, or a function other than the constructor) may be missing when the call is made, so it is read
like any `T?`: into a variable, guarded, then called. Calling it directly is refused with the words to write:

```text
error: 'c_runtime.declarations["length_of"]' is written only on some paths, so it may be null here: read it into a variable and guard it, 'var declared = c_runtime.declarations["length_of"]', 'fallback declared', then 'var call = DynamicLibrary.Call(declared)'
```

### A function at an address

A declaration may name an `Export` instead of a C name: one found in `exports`, or one the program makes from an
address C hands out while it runs, `DynamicLibrary.Export(name, address)` (`GetProcAddress`,
`vkGetInstanceProcAddr`, a function pointer a library answers). The call goes through that address, read from the
entry when the call is built; the arguments and the answer are the declaration's, as for a name.

```gdscript title=function_at_an_address/function_at_an_address.spite entry system=windows
var console = Console()
var kernel = DynamicLibrary()

func FunctionAtAnAddress() {
    var opened = kernel.load_file("kernel32.dll")
    crash opened
    var found = kernel.exports.find_by_name("lstrlenA")
    if found {
        kernel.declarations["length_of"] = DynamicLibrary.FunctionDeclaration(
            found,
            [DynamicLibrary.Argument("text", DynamicLibrary.CString)],
            DynamicLibrary.CInt,
        )
    }
    var length = length_of("spite")
    console.print(length)
}

func length_of(text: String): Integer? {
    var declared = kernel.declarations["length_of"]
    fallback declared
    var call = DynamicLibrary.Call(declared)
    call.arguments["text"] = text
    return call.call()
}
```
```output
5
```

## C classes

C's types have widths Spite's numbers do not say, and text C reads is laid out its own way. The `DynamicLibrary`
namespace has a class per C type a declaration names, each made from a Spite value by a cast constructor, which
answers its class's `?` as every cast does but has no `null` path, so filling an argument needs no narrowing, and
each cast back into the Spite value it stands for the same way:

| Class | C type | Made from | Cast back into |
|---|---|---|---|
| `DynamicLibrary.CString` | `const char*`, UTF-8 ending in a zero | `String` | `String` |
| `DynamicLibrary.CWideString` | `const wchar_t*`, UTF-16 ending in a zero (Windows) | `String` | `String` |
| `DynamicLibrary.CBool` | `BOOL`, 4 bytes, not zero for true | `Boolean` | `Boolean` |
| `DynamicLibrary.CInt` | `int`, 32 bits | `Integer` | `Integer` |
| `DynamicLibrary.CLong` | `long`: 32 bits on Windows, 64 on Linux | `Integer` (Windows), `Long` (Linux) | `Long` |
| `DynamicLibrary.CSize` | `size_t`, 64 bits | `Long` | `Long` |
| `DynamicLibrary.CPointer` | any pointer or handle | `Long` | `Long` |
| `DynamicLibrary.CMemory` | memory C hands out: `void**` as an argument, made with its size | `Integer` size, or a `CPointer` | `Buffer?`, over C's memory ([below](#memory-c-hands-out)) |
| `DynamicLibrary.CValue<T>` | a struct passed or answered by value, `T` a number-only `type` | `T` | an answer is a new `T` ([below](#a-struct-by-value-or-by-address)) |

Each system's folder of the standard library writes its own where the widths differ (`CLong`, and
`CWideString` only on Windows). A plain Spite number, a `String`, a `Buffer`, a list of numbers or a number-only
`type` still crosses as it does ([what crosses](#what-crosses)), so a declaration may name those too; a C class says
the C type exactly. A C class answer is made from what C answered and cast where it goes: `return call.call()` in a
function answering `Boolean` reads a `CBool` through `Boolean(from: DynamicLibrary.CBool)`. Text C answers as
`wchar_t*` is not a `CWideString` (that is memory the program hands over): answer a `CPointer` and read it as
[memory C hands out](#memory-c-hands-out).

```gdscript title=c_classes/c_classes.spite entry system=windows
var console = Console()
var kernel = DynamicLibrary()

func CClasses() {
    var opened = kernel.load_file("kernel32.dll")
    crash opened
    kernel.declarations["wide_length"] = DynamicLibrary.FunctionDeclaration(
        "lstrlenW",
        [DynamicLibrary.Argument("text", DynamicLibrary.CWideString)],
        DynamicLibrary.CInt,
    )
    var length = wide_length("héllo")
    console.print(length)
}

func wide_length(text: String): Integer {
    var call = DynamicLibrary.Call(kernel.declarations["wide_length"])
    call.arguments["text"] = text
    return call.call()
}
```
```output
5
```

### A struct by value or by address

A `type` whose attributes are all numbers is a C struct, laid out in the order its attributes are declared. Declared
as itself, `DynamicLibrary.Argument("rectangle", Rectangle)`, it crosses **by address**, as C's `Rectangle *rectangle`:
C's writes come back into the value, and the argument takes a `Rectangle?` too, passing `NULL` for `null`. Declared as
`DynamicLibrary.CValue<Point>`, it crosses **by value**, as C's `Point point`, filled from a `Point` by its cast; a
declaration answering `DynamicLibrary.CValue<Point>` answers a new `Point` holding what C answered. The compiler
passes a struct by value as Windows x64 does: one of 1, 2, 4 or 8 bytes in a register, any other as the address of a
copy C may change (nothing comes back), and an answer the same way, through a hidden first address when it is not
one of those sizes.

```gdscript
type Point {
    x: Integer
    y: Integer
}

type Rectangle {
    left: Integer
    top: Integer
    right: Integer
    bottom: Integer
}

var user32 = DynamicLibrary()

func Pointer() {
    var opened = user32.load_file("user32.dll")
    crash opened
    user32.declarations["point_in_rectangle"] = DynamicLibrary.FunctionDeclaration(
        "PtInRect",
        [DynamicLibrary.Argument("rectangle", Rectangle), DynamicLibrary.Argument("point", DynamicLibrary.CValue<Point>)],
        DynamicLibrary.CBool,
    )
}
```

`PtInRect(const RECT *rectangle, POINT point)` takes the rectangle by address and the point by value.

## Rooms

C often writes into memory it is handed: a path, a file's bytes, text converted from one encoding to another. That
memory is a **room**, made with the size C is told:

| Class | C writes | Read back |
|---|---|---|
| `DynamicLibrary.CBuffer(size)` | `size` bytes | set `count` to what C wrote (it starts at `size`), then cast into `Buffer` (the first `count` bytes) or `String` (the UTF-8 text before the first zero) |
| `DynamicLibrary.CWideBuffer(size)` | `size` UTF-16 characters (Windows) | cast into `String`, the text before the first zero |

A room crosses as the address of its memory. How big it must be is C's to say, so the retry is plain Spite: the
wrapper calls, reads what C answered, and calls again with a bigger room when C says it was short. `Buffer(size)` is
still the standard library's own (how much room a `Buffer` keeps is the compiler's), so a room a program hands C is
always one of these classes.

```gdscript title=a_room/a_room.spite entry system=windows
var console = Console()
var kernel = DynamicLibrary()

func ARoom() {
    var opened = kernel.load_file("kernel32.dll")
    crash opened
    kernel.declarations["current_directory"] = DynamicLibrary.FunctionDeclaration(
        "GetCurrentDirectoryW",
        [DynamicLibrary.Argument("size", DynamicLibrary.CInt), DynamicLibrary.Argument("room", DynamicLibrary.CWideBuffer)],
        DynamicLibrary.CInt,
    )
    var directory = working_directory()
    var is_read = directory.length() > 0
    console.print(is_read)
}

func working_directory(): String {
    var size = 1
    var room = DynamicLibrary.CWideBuffer(size)
    var answered = current_directory(size, room)
    while answered >= size {
        size = answered
        room = DynamicLibrary.CWideBuffer(size)
        answered = current_directory(size, room)
    }
    return room
}

func current_directory(size: Integer, room: DynamicLibrary.CWideBuffer): Integer {
    var call = DynamicLibrary.Call(kernel.declarations["current_directory"])
    call.arguments["size"] = size
    call.arguments["room"] = room
    return call.call()
}
```
```output
true
```

`GetCurrentDirectoryW` answers the size it needs, with its zero, when the room is short, and how much it wrote
otherwise; a function that fills the whole room when it is short is called again with the room doubled, and one
that answers the size first is asked with an empty room. Each is the same few lines of Spite.

## The Windows and Linux namespaces

The standard library declares the system functions it uses in one singleton per library, in each system's own
folder: `Windows.Kernel32`, `Windows.Ucrt` (the C runtime), `Windows.Ws2` (sockets), `Windows.Bcrypt` and
`Windows.Icu` in `windows/`, and `Linux.Kernel`, the kernel's system calls, in `linux/`. Each function has a Spite name and Spite types, and every
class of the standard library (`File`, `Clock`, `Console`, `Process`, `Fault`, `String`, ...) reaches the system only
through them. They grow with what the library needs; they are not a copy of the whole system interface.

```gdscript title=windows_namespace/windows_namespace.spite entry system=windows
var console = Console()
var kernel = Windows.Kernel32()

func WindowsNamespace() {
    var moved = kernel.move_file("no such file.txt", "nowhere.txt", 0)
    console.print(moved)
}
```
```output
false
```

Only the folder for the system being built is read ([below](#each-operating-system-reopens-what-it-changes)), so a
program that names `Windows.` builds only for Windows, and one that names `Linux.` only for Linux:

```text
error: 'Windows' is the standard library's namespace for Windows, and this program is built for linux, whose library has no 'Windows': code that names 'Windows.' builds only for Windows, with '--target-operating-system=windows'; for every system, reach it through a class of the standard library
```

A program for several systems keeps such calls in a class each system's folder reopens, as the standard library
does.

## Calling a declared function

`DynamicLibrary.Call(library.declarations["name"])` names a declaration the compiler can follow, and each
`call.arguments["argument"] = value` fills one argument, cast to its declared class; `call.call()` runs it and
answers what the declaration answers. Every argument is filled once before the call runs and is taken when it is
filled, exactly as for a `Call`; a fill nothing changes before `call()` is handed over as it is, with no copy.
What crosses is checked at the call: an argument that cannot [cross](#what-crosses) is a compile error. A
[fault report](failure.md#what-a-native-fault-reports) names the line of `call.call()`. A foreign call goes through
the attribute or variable holding the library, so the compiler knows which declarations were written into it.

## What crosses

| Spite | C | Cost |
|---|---|---|
| every number type, `Boolean` | the same C type: a number already is one, and see the widths below | none |
| `String`, as an argument | `const char*` | none: every `String` buffer already ends in a zero |
| `String`, as a declared answer | `const char*` | one copy; Spite never frees a buffer C owns |
| an enum value | its integer | none |
| `List<T>` of numbers | its element array, by address; C's writes come back into the list | none |
| `Buffer` | its bytes, by address; C's writes come back into the buffer | none |
| a `type` whose attributes are all numbers | a C struct in declaration order, by address; C's writes come back; a `T?` passes `NULL` for `null`; by value as a `CValue<T>` ([above](#a-struct-by-value-or-by-address)) | none |
| a [C class](#c-classes) | the C type it names; a room is the address of its memory | the class's own value |
| a function value, as an argument | a C function pointer for that call ([callbacks](#calling-back-into-spite)) | a thread-local store |
| a class instance | never: its layout is the compiler's business | |

What a call answers is what its [declaration](#declaring-a-foreign-function) answers: `: Long` for a 64-bit integer
or a pointer, `: Double` for a `double`, `: String` for a `const char*` copied into a `String`, and any narrower type
for C's `int`, which the ordinary right-to-left cast takes from there. An address is a
`Long`: a number of 64 bits that C gives and takes back; Spite has no pointer type, and the memory an
address names is read and written only as a `Buffer` over it ([memory C hands out](#memory-c-hands-out)). What C should fill in is handed over as a `List` of numbers, a `Buffer`, a `String` or a
number-only `type`, whose own memory C writes and whose values come back; an address C returns is kept as a
`Long` and handed back to C.

A C constant is a Spite enum the program declares, each value given its C number, or a number the program writes;
a C struct is a Spite `type` with the struct's fields, passed by address, or by value as a
[`DynamicLibrary.CValue<T>`](#a-struct-by-value-or-by-address). A function
that wants a struct's size, as `SendInput` does, is given `PointPair.size`: the bytes of the struct the call passes, a
`Long` the compiler knows while it compiles. Only a `type` whose attributes are all numbers is a C struct, so `.size`
on any other `type` is a compile error, and so is passing a `type` with a `String`, a list, a dictionary or an object
in it to a foreign call: the error names the type (`a Labelled cannot cross into C`), not the field. C's field names
are not matched to yours: the fields of a `type` are laid out in the order you declare them, at their natural
alignment, so the order and the widths are yours to get right. `DynamicLibrary` is an ordinary class, so a
`List<DynamicLibrary>` can `find_by_file_name` and `sort_by_file_name`; on a library object `declarations` is its
dictionary of declarations, and `functions` stays reflection's list of its class's functions (an attribute may not take that name, so the dictionary is `declarations`).

### Argument widths

A C class crosses at its own width. A plain Spite value passes what the platform's calling convention passes anyway:

| Spite argument | Passed as |
|---|---|
| `Tiny`, `Short`, `Integer`, `Long`, `Boolean`, an enum value | `int64_t`, sign-extended |
| `Byte`, `UnsignedShort`, `UnsignedInteger`, `UnsignedLong` | `uint64_t`, zero-extended |
| `Float` | `float` |
| `Double` | `double` |
| `String`, `List<T>` of numbers, `Buffer`, a number-only `type` | an address |

On x64 (Windows and System V) and on 64-bit ARM, every integer argument travels in a 64-bit register or an 8-byte
stack slot, and a C function reads the low bits of the width it declared, so a literal `0` reaches a `uint64_t`
parameter as a clean zero and a `-1` reaches an `int64_t` one as -1. A `Double` where C wants a `float` is the
program's to fix (write a `Float`), and so are integer arguments after the eighth on macOS for ARM, which Apple passes
on the stack at their own width.

## Memory C hands out

Some C functions hand out memory of their own: a Vulkan buffer mapped with `vkMapMemory`, a block a library
allocated, a table it fills. That memory is a `DynamicLibrary.CMemory`, which carries its size, and the cast
`Buffer(from: DynamicLibrary.CMemory): Buffer?` makes a `Buffer` over C's memory: read and written in place, with a
`Buffer`'s reads and writes, never freed by Spite and never grown. A write past its size halts, as any `Buffer`
write past its room does, and the cast answers `null` when C handed out a null pointer.

- **C writes the address into a slot** (`void **data`, as `vkMapMemory` does): make the room for the slot with the
  size you ask C for, `DynamicLibrary.CMemory(size)`, and pass it as a `DynamicLibrary.CMemory` argument; it crosses
  as the address of its slot.
- **C answers the address** (`malloc`, a library's own allocator): declare the answer `DynamicLibrary.CPointer`, cast
  it into a `DynamicLibrary.CMemory` and set its `size` before casting it into a `Buffer`.

```gdscript
func fill(device: Long, memory: Long, vertices: List<Float>) {
    var size = vertices.count() * 4
    var mapped = DynamicLibrary.CMemory(size)
    var result = map_memory(device, memory, 0, size, 0, mapped)
    crash result == 0
    var bytes: Buffer? = mapped
    crash bytes
    var index = 0
    while index < vertices.count() {
        var vertex = vertices[index]
        crash vertex
        bytes.write_float_little_endian_at(index * 4, vertex)
        index = index + 1
    }
}
```

Nothing is copied: each write is one store into C's memory, which C sees at once. The memory is C's to give back
through the library's own function. The size is the program's promise: a `Buffer` over memory C has freed, or wider
than what C handed out, reads and writes what is there, as C would.

## Calling back into Spite

Some C functions take a function: `qsort` compares with one, Windows sends a window its messages through one,
XAudio2 tells a voice its buffer ended through a table of them, and Vulkan reports what its validation found
through one. A Spite function reaches C in one of two ways, and in both the compiler writes the small function C
actually calls (a trampoline), which turns C's arguments into Spite's and calls the function on its owner. No
program writes a trampoline, and there is no new syntax.

### For the length of one call

A function value given as an argument of a foreign call is a C function pointer for that call:

```gdscript
var numbers = DynamicLibrary()
var scale = 3

func MappedByC() {
    var opened = numbers.load_file("numbers.dll")
    crash opened
    numbers.declarations["sum_mapped"] = DynamicLibrary.FunctionDeclaration(
        "sum_mapped",
        [
            DynamicLibrary.Argument("count", DynamicLibrary.CInt),
            DynamicLibrary.Argument("mapping", Function<Integer, Integer>),
        ],
        DynamicLibrary.CInt,
    )
    var call = DynamicLibrary.Call(numbers.declarations["sum_mapped"])
    call.arguments["count"] = 4
    call.arguments["mapping"] = scaled
    var total = call.call()
    console.print(total)
}

func scaled(value: Integer): Integer {
    return value * scale
}
```

`numbers.dll` exports `sum_mapped(count, function)`, which calls the function with each of `0` to `count - 1` and
adds the answers.

`sum_mapped` calls `scaled` while it runs, and that is the whole contract of the first form: C may call the function
while the foreign call runs, on the thread that made the call, as often as it likes. Any function value works, bound
to any object or held in a variable, and the call keeps it, and so its owner, alive until it returns. A C
library that keeps the pointer and calls it later, or calls it from a thread of its own, stops the program with a
message naming the function and the line that handed it over; that is what the second form is for.

### For as long as the program keeps it: `ForeignCallback`

`ForeignCallback(function, where_context)` hands C a function it keeps: `.address` is the C function pointer, and
it stays valid for as long as the program keeps the `ForeignCallback`. The compiler writes the trampoline beside each
`ForeignCallback(...)` and fills `.address` and `.context` there. The function is named directly
(`order.compare`, or `compare` inside the class), and the second argument, an enum value written as a literal the
compiler reads, says how C gets the owner back to the trampoline:

| `where_context` | C calls | The owner is found | For |
|---|---|---|---|
| `'context_first'` | `function(context, ...)` | from `.context`, which the program gives C as its user data | a thread's start |
| `'context_last'` | `function(..., context)` | the same | `EnumWindows`, Vulkan's debug messenger |
| `'no_context'` | `function(...)` | because the function belongs to a singleton | a window procedure, a table of functions |

The Spite function never takes the context itself: the trampoline turns the context it is handed back into the
object the function belongs to.

**With no context, the function belongs to a singleton.** A window procedure gets the window's handle and the
message, and nothing that says which Spite object wanted it, so the compiler only accepts a function of a
singleton there, which has one owner by construction, and the singleton tells its windows apart by the handle C
passes, the way Win32 programs use `GWLP_USERDATA`:

```gdscript
singleton

var user32 = DynamicLibrary()
var windows = Dictionary<Long, Window>()
var procedure: ForeignCallback? = null

func WindowProcedures() {
    var user32_opened = user32.load_file("user32.dll")
    crash user32_opened
    user32.declarations["default_window_procedure"] = DynamicLibrary.FunctionDeclaration(
        "DefWindowProcW",
        [
            DynamicLibrary.Argument("window", Long),
            DynamicLibrary.Argument("message", UnsignedInteger),
            DynamicLibrary.Argument("word", UnsignedLong),
            DynamicLibrary.Argument("long_word", Long),
        ],
        Long,
    )
}

func register(): Long {
    var handling = ForeignCallback(handle_message, 'no_context')
    procedure = handling
    return handling.address
}

func handle_message(window: Long, message: UnsignedInteger, word: UnsignedLong, long_word: Long): Long {
    var found = windows[window]
    if found {
        return found.handle_message(message, word, long_word)
    }
    var call = DynamicLibrary.Call(user32.declarations["default_window_procedure"])
    call.arguments["window"] = window
    call.arguments["message"] = message
    call.arguments["word"] = word
    call.arguments["long_word"] = long_word
    return call.call()
}
```

`register()`'s address goes into the `procedure` attribute of the `type` passed to `RegisterClassExW`, and every
message of every window (resize, fullscreen, IME composition, the messages Windows sends rather than posts)
arrives at `handle_message`. There is one `ForeignCallback` per such function at a time: making a second while the
first is alive stops the program, since both would be the same C function.

**A table of functions is filled by C.** A COM-style interface such as XAudio2's `IXAudio2VoiceCallback` is an
object whose first word points at a table of functions. The table is built on the C side: the library exports a function that takes the `.address` of each `ForeignCallback` in the
interface's order (a declared `set_voice_started`, called with `started.address`) and keeps them in
its own table. The functions are
`'no_context'` functions of one singleton, which tells the voices apart by the object C passes back as a `Long`.

**Threads.** XAudio2 calls from its own thread, so a function handed over with `ForeignCallback` may run on a
thread C made: a function
of an ordinary object may reach only the attributes of its own that hold values, its locals and singletons, and a
singleton it reaches (the owner of a `'no_context'` function included) is made safe for threads by the compiler, a
lock or atomics as its state needs. A program that makes a `ForeignCallback` counts references
atomically. A callback never runs the scheduler: a wait on a thread that is not the program's own makes the plain
blocking call. A function value passed for one call is not checked, since it runs on the calling thread.

**Lifetime.** A `ForeignCallback` keeps its function and the function's owner alive, and C may call it for exactly
as long as the program keeps it. Keep it in the object that owns what C was given (the window class, the voice,
the debug messenger) and tell C to stop in that object's `drop()`: attributes are released after `drop()` runs,
so C has let go before the `ForeignCallback` goes. When that object is also the one whose function is handed over,
the object holding the callback and the callback holding the object would keep each other alive; the compiler
reads the callback as the back reference it is, as it does for a [cycle](memory.md#cycles-are-freed), so the
object is freed when its last other holder goes:

```gdscript
var vulkan = DynamicLibrary()
var _messenger: ForeignCallback? = null

func Device() {
    var vulkan_opened = vulkan.load_file("vulkan-1.dll")
    crash vulkan_opened
    vulkan.declarations["listen"] = DynamicLibrary.FunctionDeclaration(
        "listen",
        [DynamicLibrary.Argument("reporter", Long), DynamicLibrary.Argument("context", Long)],
        Nothing,
    )
    vulkan.declarations["stop_listening"] = DynamicLibrary.FunctionDeclaration("stop_listening", [], Nothing)
    var reporting = ForeignCallback(report, 'context_last')
    _messenger = reporting
    listen(reporting.address, reporting.context)
}

func report(_severity: Integer, _data: Long): Boolean {
    return false
}

func drop() {
    stop_listening()
}

func listen(reporter: Long, context: Long) {
    var call = DynamicLibrary.Call(vulkan.declarations["listen"])
    call.arguments["reporter"] = reporter
    call.arguments["context"] = context
    call.call()
}

func stop_listening() {
    var call = DynamicLibrary.Call(vulkan.declarations["stop_listening"])
    call.call()
}
```

This holds when the callback is made from a function of the object itself (`report` or `this.report`) and kept
only in its attributes, directly or through the local it was made in, and nothing reads it but `.address` and
`.context`. A `ForeignCallback` the program also hands anywhere else (a list, another object, a return) keeps its
owner alive with a count as before, and the two are a cycle like any other, freed once nothing else holds them
([memory.md](memory.md#every-other-cycle-is-freed-by-a-count-that-knows-it)). An attribute holding a
`ForeignCallback` counts as read, since
keeping it is what it is for. After one is dropped (its `drop()` calls `_let_go`, which empties the trampoline's
place), a late call from C stops the program with a message naming the
function and the line that made the `ForeignCallback`, so the owner's `drop()` must still tell C to stop first: the
check only makes forgetting loud.

**An owner is never copied.** C holds one registration, made by one object, so a `copy()` or `deep_copy()` of an
object that holds a `ForeignCallback` is a compile error at the call: a copy would share the registration, and a
deep copy would make a second callback C was never given. `copy()` is refused when the class's own attributes
hold one (`ForeignCallback`, `ForeignCallback?`, or as a type argument, `List<ForeignCallback>`); `deep_copy()`
also when any class it would reach through attributes, lists, unions or a `type` holds one, stopping at a class
that declares its own `deep_copy()`. The words name the class and the attribute; make another object, which
registers its own callback, instead:

```text
error: a copy of Listener would share the C registration in '_ticking': C calls back the one object that registered it, so make another Listener instead of copying this one
error: a deep copy of Desktop would copy the C registration in 'Listener._ticking', which it reaches through 'listeners': C was given only the one it holds, so make another Desktop instead of copying this one
```

A `copy()` of an object that holds such an owner in another attribute is allowed: both copies share the one owner.

**C types.** A trampoline's C signature is the Spite function's, one parameter at a time, each at its width
([what crosses](#what-crosses)): numbers as their C types, an address as a `Long`, and a
`Boolean` as a 32-bit integer (`BOOL`, `VkBool32`, `int`; C's one-byte `bool` is taken as a `Byte`). A callback
takes only these and returns one of them or nothing. A callback cannot take text yet: text or a struct C passes arrives as its
address, a `Long`, which the callback can keep or hand back to C, and a `String` parameter is a compile error that says so. Nothing checks the trampoline
against C's declaration, so the widths are the program's to get right, the
same bargain a struct's layout is. On every 64-bit target C has one calling convention, so `CALLBACK`, `WINAPI`,
`VKAPI_PTR` and `STDMETHODCALLTYPE` need nothing.

**Cost.** A trampoline for one call is a thread-local load and an indirect call; one with a context, an indirect
call; one with no context, an atomic load and a direct call. Making a `ForeignCallback` is one allocation beside the
function value. A program that passes no function to C and makes no `ForeignCallback` carries none of it: no
trampoline, no class, no atomic counts.

## Each operating system reopens what it changes

There is no platform layer. The standard library's `common` folder holds what every system shares, and its `windows`,
`linux` and `mac` folders hold only what differs: each reopens the classes it changes, and each has its own namespace
of system libraries ([above](#the-windows-and-linux-namespaces)). The Windows side of `Program` adds what only Windows
answers, such as the working directory, through `Windows.Kernel32`, with the retry a [room](#rooms) needs written in
Spite:

```gdscript
var kernel = Windows.Kernel32()

func working_directory(): String? {
    var size = 260
    var room = DynamicLibrary.CWideBuffer(size)
    var answered = kernel.current_directory(size, room)
    while answered >= size {
        size = answered
        room = DynamicLibrary.CWideBuffer(size)
        answered = kernel.current_directory(size, room)
    }
    fallback answered != 0
    return room
}
```

The standard library's own functions that call C start with `_`, so they add nothing to what a program can call.

`common` names no system's library: what each system calls its own way (`Program.exit`, the console's write) is in
`windows` and `linux`. A Linux build is a static executable that uses no C library (D4189) and opens no foreign
library yet: `Linux.Kernel` declares the kernel's system calls on a library loaded as `"kernel"`, which opens no file,
and each declaration names a system call and compiles as it ([compiler.md](compiler.md#linux-builds)). The compiler reads exactly one of these folders, the one for the
system a program is compiled for, and it loads `common` itself ([programs.md](programs.md#the-standard-library-needs-no-load)), so their functions replace
or add members by the ordinary reopening rule ([packages.md](packages.md#monkey-patching-mods)).
`--final-classes` prints each class as it came out, its system's functions included.

## Libraries written in other languages

`DynamicLibrary` does not care what a library was written in. It calls functions through the C calling convention
(the C ABI), and every systems language can export functions that way, so a mature library in C, C++, Rust, Zig or
Go is one binding away. You do not need a big ecosystem on day one: you need the library's dynamic library file
and a small Spite class around it.

| The library is written in | It exports a function to Spite with | It is built as |
|---|---|---|
| C | nothing: every function the library exports is already callable | a `.dll`, `.so` or `.dylib` |
| C++ | `extern "C"` on each function, a free function taking the object's address for each method | a shared library |
| Rust | `#[no_mangle] pub extern "C" fn` | `crate-type = ["cdylib"]` |
| Zig | `export fn` | a dynamic library (`zig build-lib -dynamic`) |
| Go | `//export` above the function, with `import "C"` | `go build -buildmode=c-shared` |

What a library hands across is what [crosses](#what-crosses): numbers, `Boolean`, text as a zero-terminated
`const char*`, arrays of numbers and number-only structs by address, and a handle as a `Long`. A Rust function
that sums an array, exported from a library built as `libmeasure.so`:

```rust
#[no_mangle]
pub extern "C" fn sum_of(values: *const i32, count: i64) -> i64 {
    let values = unsafe { std::slice::from_raw_parts(values, count as usize) };
    values.iter().map(|value| *value as i64).sum()
}
```

is declared and called from Spite exactly as a C function is, its name already snake_case:

```gdscript
var measure = DynamicLibrary()

func Measure() {
    var measure_opened = measure.load_file("libmeasure.so")
    crash measure_opened
    measure.declarations["sum_of"] = DynamicLibrary.FunctionDeclaration(
        "sum_of",
        [DynamicLibrary.Argument("values", List<Integer>), DynamicLibrary.Argument("count", Long)],
        Long,
    )
}

func total(values: List<Integer>): Long {
    var values_count: Long = values.count()
    var call = DynamicLibrary.Call(measure.declarations["sum_of"])
    call.arguments["values"] = values
    call.arguments["count"] = values_count
    return call.call()
}
```

A C++ class, a Rust struct or a Go value never crosses as itself. The library hands out an opaque handle (a
pointer, which Spite holds as a `Long`) and a function per operation that takes it, `extern "C"` in C++,
`extern "C" fn` taking `*mut Thing` in Rust, and a `cgo.Handle` in Go. That is the shape every C library already has,
and it is the shape the binding below turns back into an object.

## A binding speaks Spite

You should not have to think about C, or any other language, to use a library. So a binding wraps the library in a
class of its own, and nothing but that class touches the `DynamicLibrary`: only Spite shapes come out of it.

The reason is that whatever can be written in Spite is written in Spite, and a foreign library is the exception that
should cost the rest of the program nothing. A C enum becomes a Spite enum with Spite names, and no C type, name or
convention is allowed to pass the binding. It also keeps the program free of any one outside language: if the
library is later written in Spite, the binding is the only thing that changes.

- **Spite names.** The functions the rest of the program calls are full words in snake_case (`open_database`, not
  `db_open_v2`), whatever the library calls them; the C name appears only in the
  [declaration](#declaring-a-foreign-function), which a binding keeps private with a leading `_`.
- **A status is a Spite enum.** A C function that answers a C enum (or a status code) answers, through the binding,
  an enum the binding writes in Spite, with Spite names. A declaration may answer the
  enum itself, each value given its C number with `=` (`'busy' = 5`,
  [values_and_types.md](values_and_types.md#numbering-an-enums-values)); a function declared in a library's `declarations`
  dictionary answers the number, and the binding maps it with an `if` per number ending in a bare `crash`, as below. A number the enum does
  not list crashes at the boundary, so a library that grows a new value is caught where it enters, never carried
  along as a wrong answer.
- **Absence is a `T?`.** A null handle or a "not found" code becomes `null` through a `fallback` in the binding, never
  a `0` the caller has to know to compare with.
- **A handle is an object.** The binding's class holds the handle, and its `drop()` gives it back to the library, so
  the library's memory is released when the last reference goes, like every other object's.
- **Text is a `String`**, declared as the answer, never an address the caller has to read.

A binding for a library that compresses blocks, whose C side answers `0` for success, `1` when the output is too
small and `2` when the input is corrupt:

```gdscript
enum Packing {
    'packed'
    'output_too_small'
    'input_corrupt'
}

var library = DynamicLibrary()
var handle: Long = 0

func Packer(level: Integer) {
    var library_opened = library.load_file("libpack.so")
    crash library_opened
    library.declarations["create"] = DynamicLibrary.FunctionDeclaration("pack_create", [DynamicLibrary.Argument("level", Integer)], Long)
    library.declarations["pack_block"] = DynamicLibrary.FunctionDeclaration(
        "pack_block",
        [
            DynamicLibrary.Argument("packer", Long),
            DynamicLibrary.Argument("input", Buffer),
            DynamicLibrary.Argument("input_count", Integer),
            DynamicLibrary.Argument("output", Buffer),
            DynamicLibrary.Argument("output_count", Integer),
        ],
        Integer,
    )
    library.declarations["destroy"] = DynamicLibrary.FunctionDeclaration("pack_destroy", [DynamicLibrary.Argument("packer", Long)], Nothing)
    handle = _create(level)
    crash handle != 0
}

func pack(input: Buffer, output: Buffer): Packing {
    var input_count = input.count()
    var output_count = output.count()
    var code = _pack_block(handle, input, input_count, output, output_count)
    return packing_of(code)
}

func packing_of(code: Integer): Packing {
    if code == 0 {
        return 'packed'
    }
    if code == 1 {
        return 'output_too_small'
    }
    if code == 2 {
        return 'input_corrupt'
    }
    crash
}

func drop() {
    _destroy(handle)
}

func _create(level: Integer): Long {
    var call = DynamicLibrary.Call(library.declarations["create"])
    call.arguments["level"] = level
    return call.call()
}

func _pack_block(packer: Long, input: Buffer, input_count: Integer, output: Buffer, output_count: Integer): Integer {
    var call = DynamicLibrary.Call(library.declarations["pack_block"])
    call.arguments["packer"] = packer
    call.arguments["input"] = input
    call.arguments["input_count"] = input_count
    call.arguments["output"] = output
    call.arguments["output_count"] = output_count
    return call.call()
}

func _destroy(packer: Long) {
    var call = DynamicLibrary.Call(library.declarations["destroy"])
    call.arguments["packer"] = packer
    call.call()
}
```

The program sees a `Packer` with a `pack` that answers a `Packing`, which a `switch` reads with every value
written; `pack_create`, the numbers `0` to `2` and the handle never leave the file. Write a binding when a mature
library already does the job (compression, a database, a codec, a physics engine, a graphics API) and rewriting
it would take months; write it in Spite when it is small, or when the work is what your program is about.

## What other languages cannot hand over

Some things have no shape in the C ABI, so no binding can carry them as they are:

- **Exceptions.** A C++ exception or a Rust panic that unwinds out of an exported function is undefined behaviour
  in C, and Spite has no exceptions to receive it. The library must catch it on its side and answer a status. One
  that unwinds through a [callback](#calling-back-into-spite) toward a `catch` further out ends the program with
  a report naming the exception's code and the foreign call it came out of
  ([failure.md](failure.md#a-c-exception-through-a-spite-frame)).
- **Generics and templates.** Only a concrete function has an address: export one instantiation per type.
- **A C union past its first member**, variadic functions (`printf`) and macros that look like functions. Wrap them
  in a small exported function on the library's side.
- **Classes, traits, interfaces and closures as themselves.** They cross as a handle and functions, as above, and a
  function the library calls back is a [`ForeignCallback`](#calling-back-into-spite).
- **Another runtime's memory.** Spite never frees what the library allocated: memory the library hands out goes
  back through the library's own function, which is what a binding's `drop()` is for. A Go library brings Go's
  runtime and collector into the process with it, and a C# or Java library needs its runtime hosted, which no
  binding does for you.
- **Static libraries.** A library is loaded from its `.dll`, `.so` or `.dylib` while the program runs; a `.a` or
  `.lib` is not linked into the executable.

## When a foreign call faults

C can do what Spite cannot: read through a null pointer, write past an array, run out of stack. When it does, the
program still says so: it prints a `spite.fault` line naming the library the fault is in
(`at=fixture.dll+0x1029`), the foreign function the faulting thread is in and the line of Spite that called it
(`foreign=read_integer_at	library=...	from=native_fault_foreign.spite:13`), and then the Spite functions on the
stack. Each foreign call names itself in a slot of its own thread before it goes in, so a call another thread is
waiting in is never named, and puts back the one it found when it returns, so a foreign call made from a callback
leaves the call that called back named; how to read the whole report is in
[failure.md](failure.md#what-a-native-fault-reports).

A library that catches its own faults keeps doing so: a C `__try`/`__except` around its own code, or a handler it
registers itself, as graphics drivers do, gets the fault first, and the call returns as the library decided. Only a
fault the library leaves alone is reported ([failure.md](failure.md#a-fault-a-foreign-library-catches-itself)).

## What the compiler supplies

The members whose bodies the compiler supplies, such as opening a library and finding a symbol, are declared in
Spite as a `func` with a signature and no body, which the compiler merges into the class as its own reopening
([compiler.md](compiler.md#inspect-merged-classes)). Everything else of `DynamicLibrary` is ordinary Spite:
`load_file`, `file_name` and `handle` (the library's handle, a `Long`), `declarations`, `exports` (read from the image by
Spite in `windows/`) and `drop()`, and so are the C classes and the rooms.

---

Next: [Compiler command line](compiler.md), the `spite` command, its flags and what it builds.
