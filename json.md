# JSON and binary

Four classes turn any value into something to send or store, and back: `JsonWriter` and `JsonReader` for JSON
text, `BinaryWriter` and `BinaryReader` for compact bytes. None of them is a serialiser written per type. Each is
one generic class in `common/`, written with Spite's own metaprogramming, and the compiler makes the functions a
type needs only when a program uses one with it. A program that never names them carries none of it.

A JSON serializer is made once, with no arguments, and used as often as needed: `JsonWriter<Order>()`, then
`write(order)` for each order to write, and `JsonReader<Order>()`, then `read(text)` for each text to read, which
answers `Order?`, `null` when the input is not an `Order`.

Which one to use: **binary between Spite programs, JSON for everything else.** JSON is a web convention that pays in
size and speed so that a person can read it, and nobody reads the messages two programs send each other. Its cost is
that every message describes itself, and that is only needed when the reader is unknown. Here it is not. Two Spite programs compile from
the same source, so both ends already know every type and nothing has to describe itself; the bytes are about a
quarter the size of the JSON, more than ten times faster to write and twenty-five times faster to read
([measured below](#how-fast-and-how-small)). JSON is for talking to systems that are not Spite
([The wire format](targets.md#the-wire-format)).

## Write and read a class

```gdscript title=json_basics/order.spite
enum Status {
    'open'
    'shipped'
}

var id = 0
var customer = ""
var total = 0.0
var status: Status = 'open'
var items = List<Item>()
var note: String? = null
```
```gdscript title=json_basics/item.spite
var name = ""
var count = 1
```
```gdscript title=json_basics/json_basics.spite entry
var console = Console()

func JsonBasics() {
    var order = Order()
    order.id = 7
    order.customer = "Ada \"the\" first"
    order.total = 12.5
    order.status = 'shipped'
    var tea = Item()
    tea.name = "tea"
    tea.count = 2
    order.items.append(tea)
    var writer = JsonWriter<Order>()
    var text = writer.write(order)
    console.print(text)
    var reader = JsonReader<Order>()
    var read = reader.read(text)
    crash read
    var first_item = read.items.first()
    crash first_item
    console.print(read.customer, read.status, first_item.name, first_item.count)
}
```
```output
{"id":7,"customer":"Ada \"the\" first","total":12.5,"status":"shipped","items":[{"name":"tea","count":2}],"note":null}
Ada "the" first shipped tea 2
```

- `JsonWriter<T>()` names the type it writes and takes nothing; `write(value: T?): String` answers the text of one
  value, and writes `null` for an empty `T?`. One writer writes any number of values, one call each: every
  attribute has a type the compiler knows. Attributes are written in
  the order the class declares them. The one thing it cannot write is a `Float` or `Double` that is infinity or
  not-a-number, which JSON cannot hold, and there it crashes showing the value
  ([below](#infinity-and-not-a-number)).
- `JsonReader<T>()` names the type it makes and takes nothing, and `read(text: String): T?` answers `null` when the
  text is not JSON, or not this class's JSON; one reader reads any number of texts. Narrow it like any other `T?`: `crash` when bad input is a bug, `fallback` when the program should carry on,
  `if` when absence is a case.
- Text is escaped as JSON needs: `"`, `\`, line feed, carriage return and tab become `\"`, `\\`, `\n`, `\r` and
  `\t`, and every other control character `\u00XX`. Reading turns any `\uXXXX` back into UTF-8, surrogate pairs
  included. A `Dictionary`'s entries are written in the order they were set.
- An attribute your program only ever hands to a writer counts as read, since the writer reads every attribute,
  so the unused-attribute error does not fire for it.
- The class `Json` makes nothing and reads nothing: it holds `Json.Value`, what JSON holds
  ([below](#a-class-converts-from-a-json-value)). Writing and reading are the pair `JsonWriter<T>()` and
  `JsonReader<T>()`.

### What a reader makes

A reader makes each object it reads one of two ways, and the class says which (a class whose first conversion takes a
`Json.Value` converts from it instead, [below](#a-class-converts-from-a-json-value)). **A class made without arguments**
(no constructor, or one without parameters) is made that way and its attributes are filled from the text, as
`Order` and `Item` are above. **A class whose constructor takes arguments** is read through its conversion
([classes_and_files.md](classes_and_files.md#constructors-conversions-and-presets)): the reader reads the value the
conversion takes, then converts it, and a conversion that answers `null` makes the read `null`. The value can be any
type the reader reads itself, not only a `String`: a class with `func Level(from: Integer): Level?` is read from a JSON
number, and one with `func Weight(from: Float): Weight?` from a decimal one. A class with several conversions is read
through the first one it declares, so a JSON text where that one expects a number is `null` even when a later
conversion takes text. A class with
neither is a compile error at the line that makes the reader, naming both forms. `BinaryReader` never converts:
bytes hold its attributes, never what a conversion takes, so it makes a class without arguments, or one whose
constructor only stores its parameters ([below](#a-class-made-with-arguments-is-read-through-its-constructor)). A `Buffer` is the one class it reads without
making it empty first: its bytes are written by value (below).

```gdscript title=json_converted/version.spite
var major: Integer
var minor: Integer

func Version(starting_major: Integer, starting_minor: Integer) {
    major = starting_major
    minor = starting_minor
}

func Version(from: String): Version? {
    var parts = from.split(".")
    fallback parts.count() == 2
    var major_text = parts[0]
    var minor_text = parts[1]
    var read_major: Integer? = major_text
    var read_minor: Integer? = minor_text
    fallback read_major and read_minor
    return Version(read_major, read_minor)
}
```
```gdscript title=json_converted/release.spite
var name = ""
var version = Version(0, 1)
```
```gdscript title=json_converted/json_converted.spite entry
var console = Console()

func JsonConverted() {
    var reader = JsonReader<Release>()
    var release = reader.read("\{\"name\": \"spite\", \"version\": \"2.7\"}")
    crash release
    console.print(release.name, release.version.major, release.version.minor)
    var unread = reader.read("\{\"name\": \"spite\", \"version\": \"two\"}")
    if not unread {
        console.print("two is not a version")
    }
}
```
```output
spite 2 7
two is not a version
```

### A class converts from a JSON value

What JSON holds is one `Json.Value`, a union of the library's `Json` class: `Json.Number` (its `text`, the
number as written), `Json.Text` (its `text`), `Json.Flag` (`is_true`), `Json.Array` (`items`, a
`List<Json.Value?>`) and `Json.Object` (`members`, a `Dictionary<String, Json.Value?>`), and a JSON `null` is a
`Json.Value?` that is `null`. The reader hands each value to the class it fills, and **a class whose first
conversion takes a `Json.Value` builds itself from it**: the reader reads the whole value, whatever its shape, and
converts it, and a conversion that answers `null` makes the read `null`. That is how every number class,
`String` and `Boolean` are read: each declares `func Integer(from: Json.Value): Integer?` (and so on) first, which
takes a `Json.Number`'s text, a `Json.Text`'s text or a `Json.Flag`, and the reader asks no question of its own
about numbers. A class of yours does the same, and is read that way even when it is made without arguments.
`JsonReader<Json.Value>()` reads any JSON at all, to walk with a `switch`.

```gdscript title=json_value/temperature.spite
var celsius = 0.0

func Temperature(from: Json.Value): Temperature? {
    var made = Temperature()
    if from.class == Json.Number {
        var degrees: Float? = from.text
        fallback degrees
        made.celsius = degrees
        return made
    }
    fallback from.class == Json.Text
    fallback from.text == "boiling"
    made.celsius = 100.0
    return made
}
```
```gdscript title=json_value/reading.spite
var place = ""
var temperature = Temperature()
```
```gdscript title=json_value/json_value.spite entry
var console = Console()

func JsonValue() {
    var reader = JsonReader<Reading>()
    var measured = reader.read("\{\"place\": \"Lisbon\", \"temperature\": 21.5}")
    crash measured
    console.print(measured.place, measured.temperature.celsius)
    var boiled = reader.read("\{\"place\": \"kettle\", \"temperature\": \"boiling\"}")
    crash boiled
    console.print(boiled.place, boiled.temperature.celsius)
    var any_reader = JsonReader<Json.Value>()
    var document = any_reader.read("[1, \"two\"]")
    crash document
    if document.class == Json.Array {
        var count = document.items.count()
        console.print("an array of", count)
    }
}
```
```output
Lisbon 21.5
kettle 100
an array of 2
```

A number is read into a number attribute through that number class's conversion from a `Json.Value`, which
converts the number's text as any text becomes a number
([values_and_types.md](values_and_types.md#numeric-types-and-the-casting-rule)), so `3.7` read into an
`Integer` makes the read `null`: `Integer(from: String)` answers `null` for it, and the reader has no rule of its own.

## Write and read bytes

`BinaryWriter` and `BinaryReader` are the JSON pair for bytes: a serializer that knows its type, turning a whole
value into bytes and back. Each names its type, is made once and is reused, and each call carries its own input.
The bytes are a `Buffer`, the bytes themselves in one block
([standard_library.md](standard_library.md#bytes-are-a-buffer)). Reading or writing a single number at a position is
not a serializer's job but the buffer's own (`buffer.read_integer_little_endian_at(position)`, `buffer.append_long_little_endian(value)`, and the `_big_endian` twins); the pair is for
values of your classes:

```gdscript title=binary_basics/order.spite
enum Status {
    'open'
    'shipped'
}

var id = 0
var customer = ""
var total = 0.0
var status: Status = 'open'
var items = List<Item>()
var note: String? = null
```
```gdscript title=binary_basics/item.spite
var name = ""
var count = 1
```
```gdscript title=binary_basics/binary_basics.spite entry
var console = Console()

func BinaryBasics() {
    var order = Order()
    order.id = 7
    order.customer = "Ada"
    order.total = 12.5
    order.status = 'shipped'
    var tea = Item()
    tea.name = "tea"
    tea.count = 2
    order.items.append(tea)
    var writer = BinaryWriter<Order>()
    var bytes = writer.write(order)
    var size = bytes.count()
    console.print("bytes:", size)
    var reader = BinaryReader<Order>()
    var read = reader.read(bytes)
    crash read
    var first_item = read.items.first()
    crash first_item
    console.print(read.customer, read.status, first_item.name, first_item.count)
}
```
```output
bytes: 23
Ada shipped tea 2
```

The same `Order` is 23 bytes here and 104 as JSON: `id` and `total` (a `Float`) are four bytes each, `status` one,
`"Ada"` a length byte and three, the empty `note` one, and there are no keys, quotes or commas at all. [The binary format](#the-binary-format)
says exactly what each type becomes.

- `write(value): Buffer` answers a new buffer holding the value. It takes a `T`, not a `T?`: a value that may be empty
  is narrowed first, and writing a `T?` is a compile error that says to.
- `read(bytes): T?` reads one value that fills the bytes exactly. It answers `null` when the bytes run out in the
  middle of the value, when they are not a `T` (a `Boolean` byte that is neither 0 nor 1, an enum index the enum
  does not have, a count larger than the bytes left), and when bytes are left over after it, as JSON's `read`
  does with text after the value.
Bytes from a `Tcp.Connection` or a `File` are already a `Buffer`, so they are read the same way:

```gdscript
var received = connection.read_as_buffer()
crash received
var reader = BinaryReader<Move>()
var move = reader.read(received)
```

Infinity and not-a-number are ordinary bytes: only JSON cannot hold them, so `BinaryWriter` never crashes, and a
`Float` or `Double` that was infinity or not-a-number is read back as it was.

### Infinity and not-a-number

JSON (RFC 8259) holds neither, and a float becomes one through a division by zero or an overflow the program did not
guard. `JsonWriter` does not write `null` in its place or a made-up number: it crashes, showing the value and where
it is held, the attribute and the `[ ]` that lead to it, and the frames below it lead to the `write` that met it:

```text
spite: the program stopped at spite_standard_library://common/spite/json_writer.spite:46 in JsonWriter_of_Double.written_decimal, site fce94c28 (shown=inf, path=Order.prices["cup"])
spite.frame	json_infinity_in_a_dictionary/order.spite:1	JsonInfinityInADictionary.Order	to_json
spite.frame	json_infinity_in_a_dictionary/json_infinity_in_a_dictionary.spite:9	JsonInfinityInADictionary	JsonInfinityInADictionary
```

The `to_json()` the compiler writes for a class is named in the frames by its class's file and line 1. A direct
`price.to_json()` on such a number crashes in the number's own `to_json()` instead (`written=inf`).

Negative infinity is `-inf` and not-a-number `nan`, in a `Float` as in a `Double`. A program that wants `null` there
checks the number first.

### Several values in one buffer

Many values are one value: a list of them, or a class that holds them, which a writer writes in one call and a
reader reads back in one. A network frame's worth of messages is a `List<Message>`, and a header with what follows
it is a class with both, so nothing counts bytes by hand:

```gdscript title=binary_stream/turn.spite
var names = List<String>()
var turn = 0
```
```gdscript title=binary_stream/binary_stream.spite entry
var console = Console()

func BinaryStream() {
    var played = Turn()
    played.names = ["ada", "bo", "cy"]
    played.turn = 12
    var writer = BinaryWriter<Turn>()
    var bytes = writer.write(played)
    var size = bytes.count()
    console.print("bytes:", size)
    var reader = BinaryReader<Turn>()
    var read = reader.read(bytes)
    crash read
    var joined = read.names.join(" ")
    console.print(joined, read.turn)
}
```
```output
bytes: 15
ada bo cy 12
```

A part of a buffer someone else laid out is taken first with `read_buffer_at(position, count)` and read from that: a
buffer that holds a point and then a name is read with one `read_buffer_at` for each, and reading the whole buffer as a
point fails, since bytes are left over.

## Values that cross between programs

A message or a save holds more than numbers and text: which way a character faces, which buff it wears, what it is
seen through. Each of these goes through `BinaryWriter` and `BinaryReader` like any other value, so a program writes
the plain class it means and the pair carries it. What to send, when, to whom and how reliably is the program's (a
game's network framework, say); the pair only turns values into bytes and back.

### An enum crosses as its number

An enum value is written as its number: the one its enum gives it with `=`
([values_and_types.md](values_and_types.md#numbering-an-enums-values)), or its place counting from 0 in an enum
that numbers none. Numbering an enum is how it keeps its meaning on the wire and in saved files: values added
between the others, or written in another order, leave every number as it was. An enum without numbers changes its
bytes when its values are reordered, as its schema does.

The number takes 1 byte when every number of the enum is between 0 and 255, 2 bytes when every one is between 0 and
65 535, and otherwise 4, as a signed `Integer`. Reading a number no value of the enum has fails the read.

```gdscript title=enum_crosses_as_its_number/enum_crosses_as_its_number.spite entry
enum Course {
    'north' = 10
    'south' = 20
    'far_west' = 300
}

var console = Console()

func EnumCrossesAsItsNumber() {
    var course: Course = 'far_west'
    var writer = BinaryWriter<Course>()
    var bytes = writer.write(course)
    var size = bytes.count()
    var low = bytes[0]
    var high = bytes[1]
    console.print("bytes:", size, low, high)
    var reader = BinaryReader<Course>()
    var read = reader.read(bytes)
    crash read
    console.print(read)
}
```
```output
bytes: 2 44 1
far_west
```

### A class value crosses as its fingerprint

A `Class` (an attribute `buff: Class`, a `List<Class>` of the parts a character wears) is written as its
`.fingerprint`, 8 bytes, which stays the same in every build while the class's name does
([reflection.md](reflection.md#a-fingerprint-names-a-declaration-for-good)). It is read back as the class of the
reading program with that fingerprint, found among `Class.instances`, so a server and a client built from different
parts of one source, or a later release reading an older save, get the same class back. A fingerprint that no class of
the reading program has fails the read; that includes the standard library's classes, which `Class.instances` does not
list, so a `Class` that crosses is one of the program's own.

```gdscript title=class_crosses_as_its_fingerprint/look/hair.spite
var color = "red"
```
```gdscript title=class_crosses_as_its_fingerprint/look/boots.spite
var size = 41
```
```gdscript title=class_crosses_as_its_fingerprint/class_crosses_as_its_fingerprint.spite entry
var console = Console()

func ClassCrossesAsItsFingerprint() {
    var worn: List<Class> = [Look.Hair, Look.Boots]
    var writer = BinaryWriter<List<Class>>()
    var bytes = writer.write(worn)
    var size = bytes.count()
    console.print("bytes:", size)
    var reader = BinaryReader<List<Class>>()
    var read = reader.read(bytes)
    crash read
    read.each(wear)
}

func wear(part: Class) {
    var made = part()
    var shown = made.to_debug()
    console.print(shown)
}
```
```output
bytes: 17
Hair { color: "red" }
Boots { size: 41 }
```

### A type crosses as its attributes

A value held through a `type` of attributes ([values_and_types.md](values_and_types.md#inline-types-and-duck-typing))
is written as the attributes the `type` asks for, in the order it writes them, whatever class the value really is.
It is read back as the `type`'s own object, its default object, with those attributes filled, so
`.class` answers the `type`. A `type` that asks for a function is refused at the line that makes the writer or
reader, since a function value has no binary form. JSON still refuses a `type`.

```gdscript title=type_crosses_as_its_attributes/player.spite
var name = "ada"
var weapon = "sword"
var power = 8
```
```gdscript title=type_crosses_as_its_attributes/type_crosses_as_its_attributes.spite entry
type Loadout {
    weapon: String
    power: Integer
}

var console = Console()

func TypeCrossesAsItsAttributes() {
    var hero = Player()
    var loadout: Loadout = hero
    var writer = BinaryWriter<Loadout>()
    var bytes = writer.write(loadout)
    var size = bytes.count()
    console.print("bytes:", size)
    var reader = BinaryReader<Loadout>()
    var read = reader.read(bytes)
    crash read
    console.print(read.class, read.weapon, read.power)
}
```
```output
bytes: 10
Loadout sword 8
```

### A class made with arguments is read through its constructor

`Vector3<Float>`, `Color` and many small classes of a program are made with arguments: `Vector3(1.0, 2.0, 3.0)`.
`BinaryReader` reads such a class, alone or in a list, when its constructor does nothing but store each parameter in a
public attribute of its own, one line each, in the order of the parameters (`x = starting_x`), with numbers, text or
enum values as the parameters and no setter of the class's own on those attributes. The compiler proves that from the
constructor, and the object is then made through its constructor with the values the bytes hold, so it is exactly the
object `Vector3(1.0, 2.0, 3.0)` makes. The bytes do not change: they are its attributes in order, as for any class. A
constructor that does more (works something out, checks, calls) cannot be filled from bytes, and the reader is refused
at the line that makes it: `... 'Order.items' is Item, whose constructor takes arguments, so the reader cannot make one
to fill: give Item a constructor without parameters, or one that only stores each parameter in a public attribute`.

```gdscript title=vectors_in_a_list/vectors_in_a_list.spite entry
var console = Console()

func VectorsInAList() {
    var path = List<Vector3<Float>>()
    var start = Vector3(1.0, 2.0, 3.0)
    path.append(start)
    var end = Vector3(4.0, 5.0, 6.0)
    path.append(end)
    var writer = BinaryWriter<List<Vector3<Float>>>()
    var bytes = writer.write(path)
    var size = bytes.count()
    console.print("bytes:", size)
    var reader = BinaryReader<List<Vector3<Float>>>()
    var read = reader.read(bytes)
    crash read
    var last = read.last()
    crash last
    console.print(last.x, last.y, last.z)
}
```
```output
bytes: 25
4 5 6
```

### An object another object holds crosses as a copy

An attribute holding another object is written as that object's own attributes, and read back as a new object: the
bytes carry what it holds, never which object it was. Two attributes that held one object read back as two objects.
Which object a number names belongs to the world that holds the objects, so naming an object the other end already
has (a piece of a game world by its number in that world, say) is the program's or its framework's: it gives the
object a number of its own and writes the number.

## What each type becomes

| Spite | JSON | Binary |
|---|---|---|
| `String` | text, with `"`, `\`, and control characters escaped | its length in bytes as a count, then its UTF-8 bytes |
| `Tiny`, `Byte` | a number | 1 byte |
| `Short`, `UnsignedShort` | a number | 2 bytes, little-endian |
| `Integer`, `UnsignedInteger`, `Float` | a number | 4 bytes, little-endian (`Float` as its IEEE 754 bits) |
| `Long`, `UnsignedLong`, `Double` | a number | 8 bytes, little-endian (`Double` as its IEEE 754 bits) |
| `Boolean` | `true` or `false` | 1 byte, `1` or `0` |
| an enum | its value's name, as text | its number ([above](#an-enum-crosses-as-its-number)): 1 byte when every number of the enum is 0 to 255, 2 when 0 to 65 535, else 4 |
| `Class` | | its `.fingerprint`, 8 bytes ([above](#a-class-value-crosses-as-its-fingerprint)) |
| a class | an object, one key per attribute, or what its own `to_json()` answers | its attributes, one after another in declaration order, with nothing around them |
| `List<T>` | an array | its count as a count, then each element |
| `Dictionary<Key, Value>` | an object, one key per entry; a number key as the number in quotes, an enum key as its name | its count as a count, then each key as its type is written (a `String`, or the whole number) and its value |
| `T?` | `null`, or what `T` becomes | 1 byte, `0` for empty or `1` followed by what `T` becomes |
| a union | what the member it holds becomes | refused |
| a `type` of attributes | refused | the attributes the `type` asks for, in its order ([above](#a-type-crosses-as-its-attributes)) |
| `Buffer` | | its byte count as a count, then its bytes |

A **count** is an unsigned LEB128 varint: seven bits per byte, low bits first, the top bit set on every byte but
the last, so a count below 128 is one byte.

Anything else a class holds (another class, a list of lists, a dictionary of classes) is one of these again,
so each writer and reader goes as deep as the class does. A function value anywhere in what they see has no form in
either, a `type` has none in JSON and in binary only when it asks for a function, and neither has a `union` for the readers and `BinaryWriter`, which could not say which member
a value is; making one is a compile error at your line, naming the attribute: `JsonReader cannot read 'Owner':
'Owner.pet' is the union Pet, and JSON does not say which member a value is`, or `BinaryReader cannot read 'Owner':
'Owner.pet' is the union Pet, and the bytes do not say which member a value is`. `JsonWriter` writes a union whose
members all answer `to_json()` ([below](#every-type-answers-to_json)) and names the member that does not. A function value, or a `type` where it has no form, is refused the same way, with a reason that ends
`has no JSON form` or `has no binary form`. The compiler looks everywhere the walk goes (through a `T?`, a list's
elements, a dictionary's values and every attribute of every class it reaches) and names the attribute that holds the
trouble, `Owner.pet`, so a union inside a list is found where the list is. Keep what they see to the types in this
table.

**Private attributes are left out** by both formats: an attribute whose name starts with `_` is the class's own
business ([style.md](style.md)), as `to_debug()` leaves it out, so it is neither written nor read and keeps its
default. It is how a class chooses which of its fields travel; a component that sends only some of its state keeps
the rest in `_` attributes, or the program sends a smaller class that holds only what travels.

**So are attributes holding a singleton** (`var console = Console()`): a singleton is state the whole program
shares, so writing it out would publish it and reading it would let whoever wrote the input replace it. Such an
attribute is neither written nor read, and it is not part of the [schema hash](#the-schema-hash) either.

## Every type answers `to_json()`

`JsonWriter` writes a value by asking it for its JSON: `write(value)` answers `null` for an empty `T?` and
`value.to_json()` for anything else, and every type answers `func to_json(): String`. That one call is the whole
writer, for every type but four: a `List`, a `Dictionary`, a `Float` and a `Double` are walked by the writer itself,
writing the same text their `to_json()` answers, so that it knows where a number JSON cannot hold is
([above](#infinity-and-not-a-number)):

- `String` answers itself quoted, escaped as [above](#write-and-read-a-class); every number class answers its
  `to_string()`, and `Float` and `Double` stop the program on infinity or not-a-number, which JSON cannot hold
  ([above](#infinity-and-not-a-number)); `Boolean` answers `true` or `false`, and `Null` answers `null`.
- An enum value answers its name, quoted; `List<T>` answers its elements' JSON in `[ ]` and `Dictionary<Key, Value>`
  its entries' in `{ }`, a missing element or value written `null`.
- A class answers its own `to_json()` when it declares one, and JsonWriter uses it wherever the class is met: written
  alone, as an attribute, in a list or in a union. A class that declares none answers the object of its attributes
  (public ones that hold no singleton, in declaration order): the compiler writes that `to_json()` for it, and
  only for the classes a program writes, as it writes `to_debug()`. It is declared exactly `func to_json(): String`,
  since JsonWriter calls it by name ([functions_and_operators.md](functions_and_operators.md#functions-the-compiler-calls-by-name)).
- **A union is written by `union.to_json()`**, the call every member of a union answers
  ([values_and_types.md](values_and_types.md#unions)), with nothing special about it. `Json.Value` is one: a
  `Json.Number` answers its text as it was written, a `Json.Text` its text quoted, a `Json.Flag` `true` or
  `false`, a `Json.Array` and a `Json.Object` their items and members, so `JsonWriter<Json.Value>()` writes back what
  `JsonReader<Json.Value>()` read. A union of your own is written the same way, each value as the member it holds.

```gdscript title=json_to_json/circle.spite
var radius = 1.5

func to_json(): String {
    return "\{\"circle\":{radius}}"
}
```
```gdscript title=json_to_json/square.spite
var side = 2
```
```gdscript title=json_to_json/json_to_json.spite entry
union Shape {
    Circle
    Square
}

var console = Console()

func JsonToJson() {
    var shapes = List<Shape>()
    var circle = Circle()
    shapes.append(circle)
    var square = Square()
    shapes.append(square)
    var writer = JsonWriter<List<Shape>>()
    var written = writer.write(shapes)
    console.print(written)
    var reader = JsonReader<Json.Value>()
    var document = reader.read("\{\"id\":7,\"tags\":[\"a\",true,null]}")
    var any_writer = JsonWriter<Json.Value>()
    var again = any_writer.write(document)
    console.print(again)
}
```
```output
[{"circle":1.5},{"side":2}]
{"id":7,"tags":["a",true,null]}
```

A union with a member that answers no `to_json()` is refused at the line that makes the writer, naming the member
and why: a member that declares none and holds a function value or a `type` has no object of attributes to answer,
`JsonWriter cannot write 'Holder': 'Holder.pets' is the union Pet, and its member Dog answers no to_json(): 'Dog.on_fetch' is a Spite.Function<Nothing>, which has no JSON form`.
Calling `pet.to_json()` on such a union yourself is refused at the call, naming the member: `an Shelter.Dog has no
attribute or function 'to_json'`. Reading is another matter:
JSON does not say which member a value is, so `JsonReader` and both binary classes still refuse a union, `Json.Value`
alone excepted for `JsonReader`.

A writer given [`keys`](#a-key-that-is-not-an-attributes-name) writes the class's attributes itself, under the
keys it was given, so a class's own `to_json()` is not used by that writer.

## The binary format

The table above is the whole format, and it is stable: it depends only on the class's attributes, their order and
their types, never on the machine, the compiler's version or the build, so bytes written today read back
tomorrow, on another machine, from a program built another way. What changes it is changing the class (adding,
removing, reordering or retyping an attribute, reordering an enum's values that have no numbers, or renumbering one), and then both ends must be built
from the new source, since nothing in the bytes says which class they are or what it held.

- **No header, no keys, no padding.** The bytes are the value and nothing else, so values can follow each other in
  one buffer and a program frames them however its transport needs.
- **Little-endian everywhere.** It is the order of every machine Spite compiles for (x86-64, ARM64 and
  WebAssembly), so a number is one store and one load with no swapping. The format is little-endian whatever
  orders the rest of the buffer holds (a `Buffer` has no reading position for it to move); a big-endian target
  would swap each number's bytes, and the format would not change.
- **Reading never trusts a count.** A text length or an element count larger than the bytes left fails the read
  before anything is allocated, so a corrupt or hostile buffer cannot make a reader allocate gigabytes.

### The schema hash

A handshake carries one, so an old client meeting a new server fails with a clear report instead of
misreading bytes. It belongs to the handshake or the file header, not to every value: a value's bytes stay bare so
that thousands of them can share one buffer. `writer.schema(): Long` and `reader.schema(): Long` answer a hash of
the attribute walk the bytes follow: the class's name as its root names it (`Point` for the program's `Game.Point`,
so renaming the program keeps its hashes), then each
attribute's name and type in order, nested classes the same way, and each enum's values in order. The compiler
works it out and the program holds the constant, so asking costs nothing; a program writes it once at the start of a
file or a connection and compares it before reading.

```gdscript title=schema_header/point.spite
var across = 0
var down = 0
```
```gdscript title=schema_header/place.spite
var across = 0
var down = 0
```
```gdscript title=schema_header/schema_header.spite entry
var console = Console()

func SchemaHeader() {
    var writer = BinaryWriter<Point>()
    var reader = BinaryReader<Point>()
    var other_writer = BinaryWriter<Place>()
    var written = writer.schema()
    var expected = reader.schema()
    var other = other_writer.schema()
    console.print("{written == expected} {written == other}")
    var point = Point()
    var bytes = writer.write(point)
    var read = reader.read(bytes)
    crash read
    var place = Place()
    var corner = place.across + place.down + read.across + read.down
    console.print(corner)
}
```
```output
true false
0
```

`Place` has exactly `Point`'s bytes, but it is another class, so its hash differs. The hash is the 64-bit FNV-1a
of a text the compiler writes, and which a program never sees: `Point{across:Integer;down:Integer}`, lists as
`List<...>`, dictionaries as `Dictionary<String, Integer>` (the key's type, then the value's),
`T?` with a `?`, an enum as its qualified name and its values in brackets (`Holder.Mood(calm,angry)`; an enum that
numbers its values with each number, `Holder.Role(admin=99,user=100)`), a `Class` as `Class`, a `type` like a class,
its name and the attributes it asks for in braces, and a class or `type` already being written, a recursive one, by
its name alone. Private attributes and attributes holding a singleton are
not in the text. The same classes give the same hash in
every build and on every machine; renaming, adding, removing, reordering or retyping an attribute changes it.

## Reading input you did not write

Text from another system rarely matches a class exactly. `JsonReader` is strict about what it cannot use and
lenient about what it does not need:

- **A key the class does not have is skipped**, whatever its value.
- **An attribute the text does not mention keeps its default**, the value the class declares for it.
- **A key in camelCase or PascalCase** (`buyPrice`, `BuyPrice`) reads into the attribute it spells, `buy_price`
  ([below](#a-camelcase-or-pascalcase-key)).
- **A key that cannot be an attribute's name** (`min_lod`, `instances`) is paired with its attribute in a map
  the serializer is given ([below](#a-key-that-is-not-an-attributes-name)).
- **A value of the wrong kind makes the whole read `null`**: text where a number belongs, `null` for an
  attribute that is not a `T?`, an enum name the enum does not have.
- **Text that is not one whole value makes the read `null`**: a missing brace, or anything after the value
  (`{} x`). A wrong object that looks right would be a surprise.

```gdscript title=json_input/reading.spite
var name = "unnamed"
var level = 1
var tags = List<String>()
```
```gdscript title=json_input/json_input.spite entry
var console = Console()

func JsonInput() {
    var partial_reader = JsonReader<Reading>()
    var partial = partial_reader.read("\{ \"name\": \"probe\", \"vendor\": \{ \"id\": [1, 2] } }")
    crash partial
    var tag_count = partial.tags.count()
    console.print(partial.name, partial.level, tag_count)
    var mistyped_reader = JsonReader<Reading>()
    var mistyped = mistyped_reader.read("\{\"level\": \"high\"}")
    if mistyped {
        console.print("unexpected")
    } else {
        console.print("level must be a number")
    }
    var broken_reader = JsonReader<Reading>()
    var broken = broken_reader.read("\{\"name\": \"probe\"")
    if broken {
        console.print("unexpected")
    } else {
        console.print("unclosed object")
    }
}
```
```output
probe 1 0
level must be a number
unclosed object
```

### A camelCase or PascalCase key

Other systems write `buyPrice` or `BuyPrice`
where Spite writes `buy_price`, so a key that names no attribute as written is matched against each attribute's
name spelled in camelCase and in PascalCase, `attribute.name.camel_case()` and `attribute.name.pascal_case()`
([standard_library.md](standard_library.md#snake-camel-and-pascal-case)). The name is known in each copy of the walk,
so the spellings are constants the compiler works out, and snake_case input
reads exactly as fast as before and a camelCase key costs only the second, shorter look; `JsonWriter` still writes
`buy_price`:

```gdscript title=json_camel_case/price.spite
var name = ""
var buy_price = 0
var sell_price_each = 0.0
```
```gdscript title=json_camel_case/json_camel_case.spite entry
var console = Console()

func JsonCamelCase() {
    var reader = JsonReader<Price>()
    var price = reader.read("\{\"name\": \"potion\", \"buyPrice\": 30, \"SellPriceEach\": 7.5}")
    crash price
    console.print(price.name, price.buy_price, price.sell_price_each)
    var writer = JsonWriter<Price>()
    var text = writer.write(price)
    console.print(text)
}
```
```output
potion 30 7.5
{"name":"potion","buy_price":30,"sell_price_each":7.5}
```

### A key that is not an attribute's name

Some keys cannot be attribute names: `min_lod` is an abbreviation the naming rules refuse, and `instances` is a
name reflection gives every object ([reflection.md](reflection.md)). The class does not name them: the program
sets the serializer's `keys`, a map from each attribute to its key, keyed by the attribute itself, before its
first use, and `JsonWriter` then writes the attribute under that key and `JsonReader` reads that key into it, so the
text round-trips:

```gdscript
var writer = JsonWriter<MeshRecord>()
writer.keys = {MeshRecord.attributes["minimum_level_of_detail"]: "min_lod", MeshRecord.attributes["instance_count"]: "instances"}
```

The key is the one way to write that attribute: `minimum_level_of_detail` and `minimumLevelOfDetail` are then
unknown keys, skipped like any other, and so are the camelCase and PascalCase spellings of that attribute: only the
key reads into it. An attribute with no key in the map keeps all its spellings. Every serializer takes the same kind of map. A map written as a literal
costs nothing: its keys are literal text in the code the serializer is compiled to, and reading matches them as it
matches an attribute's own name. A map made while the program runs (filled in a loop, or answered by a
function) is copied when the `keys` is set, and the compiler turns the copy into a table of one key per attribute
then, so each value costs what the literal case costs; the copy belongs to that serializer, and changing the map
it came from afterwards changes nothing:

```gdscript
var keys = Dictionary<AttributeDeclaration, String>()
var declarations = MeshRecord.attributes.values()
var index = 0
while index < declarations.count() {
    var described = declarations[index]
    keys[described] = "{described.name}_key"
    index = index + 1
}
var writer = JsonWriter<MeshRecord>()
writer.keys = keys
```

A serializer whose `keys` is never set has no map, and writes and reads every attribute under its own name. A
written-out map naming an attribute the class does not have, a private one or one holding a singleton is a compile
error ("'MeshRecord' has no attribute '_cache' to give a key: name one of its public attributes that holds a value"),
and a map made while the program runs that names an attribute of another class halts where it is set. `remove_at`
and `clear` on the map change it as an index assignment does, and a removed attribute goes back to its own name. Mixing the two is fine: where
one serializer of a class gets a literal and another a map made while the program runs, or two get different
literals, or a key is changed later (`writer.keys[detail] = "lod"`), or the map is held in a local or handed to a
function, the compiler stops folding that class's map and each serializer reads its own map as it runs, so every
change is seen.

A class that still declares a function `json_key_<attribute>()`, the old way to name a key, is an error at that
function naming the map, so a key it gave is never silently dropped:

```gdscript title=json_key_function/mesh_record.spite
var name = ""
var minimum_level_of_detail = 0

func json_key_minimum_level_of_detail(): String {
    return "min_lod"
}
```
```gdscript title=json_key_function/json_key_function.spite entry error
var console = Console()

func JsonKeyFunction() {
    var reader = JsonReader<MeshRecord>()
    var mesh = reader.read("\{\"name\": \"rock\"}")
    crash mesh
    console.print(mesh.name, mesh.minimum_level_of_detail)
}
```
```diagnostic
'MeshRecord.json_key_minimum_level_of_detail' would name the JSON key of 'minimum_level_of_detail', and JsonReader and JsonWriter do not read a function for it
```

Bytes have no keys to skip, so `BinaryReader` is strict throughout: the bytes are exactly the class, or the read
is `null`.

## Values that are not classes

All four take any type, not only classes: `JsonWriter<Dictionary<String, Integer>>()` for a dictionary,
`JsonReader<List<Double>>()` to read a list, `BinaryWriter<Integer>()`.

```gdscript title=json_values/json_values.spite entry
var console = Console()

func JsonValues() {
    var scores = Dictionary<String, Integer>()
    scores["ada"] = 3
    scores["bo"] = 5
    var writer = JsonWriter<Dictionary<String, Integer>>()
    var text = writer.write(scores)
    console.print(text)
    var numbers = JsonReader<List<Double>>()
    var read = numbers.read("[1.5, -2, 3e2]")
    crash read
    var joined = read.join(" ")
    console.print(joined)
}
```
```output
{"ada":3,"bo":5}
1.5 -2 300
```

## How fast and how small

A small object (an `Integer` id, a short name, two `Float`s, a `Short`, a `Boolean` and an enum) is about 94 bytes
of JSON and 24 bytes of binary. What testing a binary schema costs against C is in
[its case](https://github.com/Spite-Language/spite_benchmarks/tree/master/a_binary_schema_is_a_constant).

JSON's cost is making and parsing text: every number is formatted and parsed, every key written and matched, and
every member is a `String` of its own. The binary writer stores each number with one instruction and reads it
with one; what it allocates is the buffer, a small writer for each nested value, and each value read back.

## How it is written

All four are ordinary Spite, and reading them is the best way to learn the two metaprogramming forms they rest on
([metaprogramming.md](metaprogramming.md)):

- `JsonWriter<T>` asks the value: `write` writes a `Boolean` itself, narrows an empty `T?` to `null`, and hands the
  rest to `_written`, which asks `$value_type` at compile time, so only the branch that fits is compiled. A `Float` or
  `Double` is written by `written_decimal`, which halts on infinity or not-a-number
  ([above](#infinity-and-not-a-number)); a `List` by `written_list` and a `Dictionary` by `written_dictionary`,
  each element or entry by a `JsonWriter` of its own whose `path` names where it sits (`Order.items[2]`), so a value
  that cannot be written is named by its place; anything else by its own `to_json()`
  ([above](#every-type-answers-to_json)), or by `written_object` when `keys` renames some of its attributes.
- A class that declares no `to_json()` is written by a walk over the value's attributes, the `to_json()` the
  compiler writes for it calling `JsonWriter`'s `written_object(this)`: `write_attributes(shown)` calls `write_attribute` once
  for each attribute of the value's class ([reflection.md](reflection.md#a-class-and-an-instance-of-it)). The walk
  is unrolled while compiling into one call per attribute, and each call is compiled for its attribute, so
  `shown.attributes[attribute].value` has the attribute's own type and the questions on the attribute fold away. It
  takes the declaration, since it writes every attribute whatever it holds:

```gdscript
func write_attribute(attribute: AttributeDeclaration, shown: $value_type) {
    var name = attribute.name
    fallback not name.starts_with("_")
    fallback not attribute.class.is_singleton
    var attribute_json = JsonWriter<attribute.class>()
    var class_name = $value_type.name
    attribute_json.path = "{class_name}.{name}"
    var attribute_text = attribute_json.write(shown.attributes[attribute].value)
    var given = keys[attribute]
    var key = "\"{name}\""
    if given and not keys.is_empty() {
        key = given.to_json()
    }
    var member = "{key}:{attribute_text}"
    crash _members
    _members.append(member)
}
```

A walk hands each call only the attribute and the value, so what else it needs lives in the writer:
`written_object` puts a fresh list in `_members`, calls `write_attributes(shown)` and joins the list, and a name
`keys` gives an attribute is written as its key instead of the attribute's own. `JsonReader` fills the object it made
the same way, `read_attributes(created)`, with the key it just read in `_key`: the attribute whose name (or the name
`keys` gives it) matches parses the value into `created.attributes[attribute].value`, and only a key no name matched
walks again, `read_camel_attributes(created)`, comparing the camelCase and PascalCase spellings of the attributes
`keys` does not rename; a key neither walk matches is skipped. `--final-classes` prints the generic class once, as the
template, and each copy as a `type` listing the signatures it made under `instantiated/` (`json_writer_order.spite`);
the copies are ordinary typed functions in the program the compiler builds.

The binary pair walks the value inside `BinaryWriter<T>` and `BinaryReader<T>` themselves, with no helper class: a nested class, list element or dictionary entry is walked by a `BinaryWriter<attribute.class>()` (or `BinaryReader<attribute.class>()`) of its own that continues in the same buffer at the same position, and `write_attribute` is the one above with that in place of the `JsonWriter`. An enum is walked the same way, over its values, to find its index. Its numbers are written and read with the buffer's own appends and reads of numbers. `JsonReader<T>` reads the text the same way, a nested value by a `JsonReader` of its own that continues at the same place, and it remembers the first thing that went wrong.

---

Next: [Time](time.md), dates, durations, clocks and time zones.
