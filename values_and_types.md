# Values and types

## Numeric types and the casting rule

There is no cast syntax. **The right side always casts toward the left side**: in a binary operation,
assignment, a function argument (toward the parameter type), and `return` (toward the return type).

| Type | C type |
|---|---|
| `Tiny` | `int8_t` |
| `Short` | `int16_t` |
| `Integer` (default integer) | `int32_t` |
| `Long` | `int64_t` |
| `Byte` | `uint8_t` |
| `UnsignedShort` | `uint16_t` |
| `UnsignedInteger` | `uint32_t` |
| `UnsignedLong` | `uint64_t` |
| `Float` (default decimal) | `float` (32-bit) |
| `Double` | `double` (64-bit) |

The names are written in full, as every name is: `Int` or `UnsignedInt` is rewritten to its full spelling
(`fixed: 'Int' is spelled 'Integer'; renamed it`), unless the program declares a class of that name. `count()`, `length()` and `index_of()` always answer an `Integer`, whatever they
count.

A number is written in plain digits, and `_` may separate them for reading: `1_000_000` is a million and
`0.000_01` a hundred-thousandth, a `_` standing only between two digits: the compiler takes a misplaced one out,
so `1__000` becomes `1_000`, `1000_` becomes `1000` and `12._5` becomes `12.5`, each with a `fixed:` line.
A decimal has digits on both sides of its point (`.5` is not a number). There is no exponent: a number written with
one is written out in full, so `2.5e3` becomes `2_500.0` (a decimal stays a decimal) and `1e-5` becomes `0.00001`
([style.md](style.md#the-compiler-fixes-what-has-one-fix)).

An integer literal is an `Integer` and a decimal literal a `Float`. A whole number too big for an `Integer` is a
compile error that asks for a wider type: declare the name `Long` (`var _total: Long = 3000000000`). **A number
never silently wraps.** Arithmetic whose answer does not fit its type halts, unsigned exactly as signed
([below](#arithmetic-that-does-not-fit-halts)), and a wider value put into a narrower `T?` is `null` when it does
not fit, so it is narrowed, while into a plain narrower name it is a compile error unless the compiler proves it
fits ([below](#a-number-that-may-not-fit-is-narrowed)). Where wrapping is the point,
as in a hash or a noise function, the code says so with a function named for it: `wrapping_sum`,
`wrapping_subtract` and `wrapping_multiply` on every whole number keep the low bits of the answer:

```gdscript title=numeric_overflow/numeric_overflow.spite entry
var console = Console()

var _value_that_fits_a_byte = 200
var _large_hash: UnsignedInteger = 4000000000

func NumericOverflow() {
    var wide = _value_that_fits_a_byte
    var cut: Byte = wide
    console.print("fits", cut)
    var hash: UnsignedInteger = _large_hash
    hash = hash.wrapping_multiply(3)
    console.print("wraps to", hash)
}
```
```output
fits 200
wraps to 3410065408
```

### Arithmetic that does not fit halts

`+`, `-` and `*` on a whole number (`Tiny`, `Short`, `Integer`, `Long`, `Byte`, `UnsignedShort`,
`UnsignedInteger`, `UnsignedLong`) whose answer does not fit its type is a developer's mistake, like dividing by
zero. Every build checks each one, the one you ship included, and halts at the first that does not fit, naming
the operation, the type, the operands and the line:

```gdscript
func scaled(amount: Integer, factor: Integer): Integer {
    return amount * factor
}
```

Called as `scaled(_two_billion, 2)`, it halts:

```
spite: 'amount * factor' does not fit in an Integer (2000000000 * 2), at game/game.spite:17 in Game.scaled
```

A whole-number `/` or `%` by zero halts too (`'total / parts' divided by zero, at ...`), and a divisor the compiler
sees is zero (`total / 0`) is a compile error. Float division stays IEEE: `x / 0.0` is infinity or not-a-number.
`%` on a `Float` or a `Double` is the remainder of the division cut toward zero, so it keeps the sign of the left
side as a whole number's does: `-7.5 % 2.0` is `-1.5`, `730.5 % 360.0` is `10.5`, and `x % 0.0` is not-a-number.
A decimal prints with the fewest digits that read back as the same value, so a `Float` `0.1` prints `0.1`, never
`0.100000001`; a value that would need an exponent prints with one (`1e+21`, `1.0000000000000001e-05`), and
infinity and not-a-number print `inf` and `nan` on every system.
The same holds for `-` in front of a value (`-lowest` with the smallest `Integer`, or any unsigned value but `0`),
and for the smallest signed value divided by `-1`. A number written into a name it does not fit (`var small: Byte =
300`) is a compile error. The compiler leaves a check out wherever it can
prove the answer fits ([proofs.md](proofs.md#arithmetic-that-does-not-fit-halts)): from the ranges your locals can
hold, a counter under its loop's bound, a remainder, a clamp, and a total that adds one term a pass over a list
([proofs.md](proofs.md#a-range-proves-arithmetic-fits)), so what remains costs little.

Which checks stay is not a guess: build with `--optimization-report=.spite/reports/name.md` and the report lists every
operation that `keeps its overflow check` with the range it saw for each side. What the compiler knows about a
number: an attribute, a list item or a call's answer can be anything its type holds; `count()` and `length()` run
from 0 to the type's top; dividing by a constant divides the range, and dividing by a name gives a result no larger in
size than the dividend; `minimum` and `maximum` with a written number bound the answer; `shifted_right` by a written count bounds an unsigned
number, or one never negative, by the bits it keeps (`wide.shifted_right(32)` of an `UnsignedLong` fits an
`UnsignedInteger`; a signed number that may be negative keeps its sign, so it is not bounded); a cast to a wider type keeps
the range. A condition narrows a number in its block with `<`, `<=`, `>`, `>=` and `==` (either way round), after a
`fallback` or `crash` that states it, on the right of an `and`, and after an `if` that leaves. An `or`, a `!=` and an
`else` narrow nothing, and neither does an `if` that leaves under an `or` (write two `if`s). A `Long` or an `UnsignedLong` is
narrowed like the smaller numbers, one side at a time: after `if total > 1000 { return }` and `if total < 0 { return }`,
`total` runs from 0 to 1000. A local assigned in the
branches of an `if` or a `switch` holds everything it could have been, and past an `if` with no `else` that is what
its block left or what the opposite of its condition leaves (after `if size > limit { size = limit }`, `size` is at
most `limit`); one assigned in a loop holds what it entered
with and every value the loop gives it. A `Long` total of `Integer` terms added over a list cannot overflow, and
arithmetic on constants is worked out while compiling and never reported. Reading the report from a `--repl`,
`--repl-port` or `--hot-reload` build shows the same checks. A divisor proved non-zero stops being proved when an
attribute is assigned, when the local its path starts from is assigned, when anything is made, or when a loop starts
its next pass; the division then checks again.
The fix is a wider type written first (`Long` for a total of `Integer`s), or, when wrapping is what you meant, the
function that says so:

```gdscript title=wrapping_by_name/wrapping_by_name.spite entry
var console = Console()

var _hash_offset_basis: UnsignedLong = 1469598103934665603
var _hash_prime: UnsignedLong = 1099511628211

func WrappingByName() {
    var hash: UnsignedLong = _hash_offset_basis
    var text = "spite"
    var index = 0
    while index < text.length() {
        var code: UnsignedLong? = text.byte_at(index)
        crash code
        var mixed = hash.bits_exclusive_or(code)
        hash = mixed.wrapping_multiply(_hash_prime)
        index = index + 1
    }
    console.print(hash)
}
```
```output
16868922117198771000
```

### A number that may not fit is narrowed

A number put into a narrower one goes through that class's cast, which is `null` when the value does not fit.
Into a `T?` that `null` is the answer: `var small: Tiny? = count` is `null` when `count` is 300, and so is
`var positive: Byte? = -1`. Into a plain number the compiler must see that it fits, from the ranges it proves
([proofs.md](proofs.md#a-range-proves-arithmetic-fits)): a written number, an attribute nothing writes, a local
bounded by a condition (`if count >= smallest and count <= largest { var small: Tiny = count }`), a `T?` local
included where it is narrowed (`fallback held and held <= largest`, then `return held`). Otherwise it is a compile
error, in an assignment, an argument or a `return` alike, so nothing halts at run time and nothing narrows silently:

```
this value is an Integer, which may not fit in a Tiny: write 'var converted: Tiny? = value' on its own line, which is null when it does not fit, and narrow that, or bound the value first with a condition ('if value >= smallest and value <= largest { }')
```

The condition the error names is the one that proves this narrowing: both sides for an `Integer` into a `Tiny`, only
`value <= largest` for an `UnsignedInteger` into an `Integer`, only `value >= smallest` for an `Integer` into an
`UnsignedInteger`.

A whole number into a decimal just works everywhere, even if a very large value rounds: `real * count`, an
`Integer` passed for a `Float`, `return count` from a function answering a `Float`. What loses information is written
on its own line, a declaration or an assignment: a decimal into a whole number, which drops the
fraction toward zero (`3.75` is `3`), and a `Double` into a `Float`, which rounds. Each is `null` when the value does
not fit (`nan`, infinity, a `Double` beyond the largest `Float`), so it is declared `T?` and narrowed:

```gdscript title=narrowing_a_cast/narrowing_a_cast.spite entry
var console = Console()

var _reading = 3.75
var _count = 300

func NarrowingACast() {
    var reading = _reading
    var whole: Integer? = reading
    var count = _count
    var small: Tiny? = count
    console.print(whole, small)
}
```
```output
3 null
```

A decimal bounded on both sides by a condition that holds needs no `T?`: inside `if scaled <= 1000.0 and scaled >=
-1000.0 { }`, `var whole: Integer = scaled` compiles, and so does `var single: Float = wide` for a bounded `Double`
([proofs.md](proofs.md#a-range-proves-a-decimal-fits)). The bound has to come from a comparison that holds: every
comparison with `nan` is false, so past `if scaled > 1000.0 or scaled < -1000.0 { return 0 }` a `nan` still arrives,
and that form, which bounds a whole number, leaves a decimal unproven.

`take(real)` with an `Integer` parameter and `return real` from a function answering an `Integer` are refused,
telling you to write `var converted: Integer? = value` on the line above; in arithmetic the wider operand goes first
([below](#wider-arithmetic-goes-wider-operand-first)).

### The casts between numbers

Each of the ten number classes declares a cast from each of the other nine, in `common/` of the standard library:
`func Tiny(from: Integer): Tiny?`, `func Integer(from: Tiny): Integer?`, `func Float(from: Double): Float?` and the
rest. A number meeting another number class goes through that class's cast, as any value meeting any class does
([below](#numbers-are-classes)), so a class that declared none would refuse it with the words every class uses. The
compiler makes each cast the one machine conversion it stands for, never a call, so the casts have no body. What
each answers:

| Cast | Answer |
|---|---|
| a whole number into one that holds every value it can be (`Tiny` into `Integer`, `Byte` into `UnsignedShort`) | the same number; it has no `null` path, so it is one line |
| a whole number into one that may not hold it (`Integer` into `Tiny`, `Tiny` into `Byte`) | the same number, or `null` outside the narrower range: `300` and `-129` into a `Tiny`, `-1` into a `Byte` |
| a whole number into a `Float` or a `Double` | the nearest the decimal holds: exact up to 2^24 for a `Float` and 2^53 for a `Double` |
| a `Float` into a `Double` | the same number |
| a decimal into a whole number | the fraction lost toward zero (`3.75` is `3`, `-3.75` is `-3`, `-128.5` into a `Tiny` is `-128`), or `null` for `nan`, an infinity, and a whole part outside the range |
| a `Double` into a `Float` | the nearest `Float`; `nan` and the infinities stay what they are, and a finite `Double` beyond the largest `Float` is `null` |

### Wider arithmetic goes wider operand first

Arithmetic is done in the left side's type, and the right side is cast to it: `count * total` with an `Integer`
`count` and a `Long` `total` is an `Integer` multiply. So a right side wider than the left (more bits, or a
`Float`/`Double` under a whole number) is a compile error naming the fix: write the wider one first
(`total * count`), or, for `-`, `/` and `%`, store the left side in the wider type first. Wider means more bits:
`Tiny` and `Byte` have 8, `Short` and `UnsignedShort` 16, `Integer`, `UnsignedInteger` and `Float` 32, `Long`,
`UnsignedLong` and `Double` 64, so a `Short` under a `Byte`, a `Double` under a `Float` and an `Integer` variable
under a `Byte` are errors, while signedness alone is not wider. A literal on the right that fits the left type is
fine (`small + 1` stays a `Byte` addition); one that does not fit (`small + 300`) is the error "300 does not fit in
a Byte". A constant that overflows the `Integer` its
arithmetic is done in is an error too, instead of wrapping:

```gdscript title=wider_first/wider_first.spite entry error
var console = Console()

func WiderFirst() {
    var width = 65536
    var area: Long = 4294967296
    var scaled = width * area
    console.print(scaled)
}
```
```diagnostic
'width * area' is a multiplication in Integer, since arithmetic takes the left side's type, and the right side is a Long, which would be cut to fit: write the Long first ('area * width')
```

```gdscript title=constant_overflow/constant_overflow.spite entry error
var console = Console()

func ConstantOverflow() {
    var pixels: Long = (65536 - 120) * 65536
    console.print(pixels)
}
```
```diagnostic
'(65536 - 120) * 65536' is 4287102976, which does not fit in an Integer, the type its arithmetic is done in, so it would wrap: write the number itself, 4287102976, which is a Long
```

### A comparison takes its right side like an argument

A comparison is a call on its left side ([A comparison is a call on its left side](functions_and_operators.md#a-comparison-is-a-call-on-its-left-side)),
so its right side goes into the left side's type exactly as an argument or an assignment would, and nothing is
widened for the comparison alone. Write the wider number on the left: `total > count` with a `Long` `total` and an
`Integer` `count` compares `Long`s, and `color_type == written` with an `Integer` `color_type` and a `Byte?` read
from a `Buffer` compares `Integer`s, a missing byte equal to no number. Written the other way round (`count < total`,
`progress > -0.5` with an `Integer` `progress`), the compiler swaps the sides itself with a `fixed:` line, since the
swapped form fits. Where neither order fits (an `UnsignedInteger` or an `UnsignedLong` beside a signed number), it is
the assignment's error: narrow one side by hand on its own line (`var converted: UnsignedLong? = value`).

```gdscript title=wider_comparison/wider_comparison.spite entry
var console = Console()

var _past_a_byte = 262

func WiderComparison() {
    var encoded = Buffer()
    encoded.append(6)
    var written = encoded[0]
    var color_type = _past_a_byte
    console.print("same byte", color_type == written)
    var progress = 0
    console.print("mathematically true", -0.5 < progress)
}
```
```output
same byte false
mathematically true true
```

Arithmetic still works in the left side's type and asks for the wider operand first, since its answer has a type:

```gdscript title=casting_fixed/casting_fixed.spite entry
var console = Console()

func CastingFixed() {
    var progress = 0
    console.print("mathematically true", -0.5 < progress)
    var price = 3.0
    var quantity = 2
    console.print("total", price * quantity)
}
```
```output
mathematically true true
total 6
```

`String` converts both ways. Text is read as a number by that number class's conversion, which runs where text
meets a `T?` of the number: `var age: Integer? = "42"`. It answers `null` when the text is not a number that fits
the type, since a `0` there would read as a real zero. Text that is not a literal, put into a plain `Integer`, is an error that
names the `?` to write; a literal is read while compiling (`var age: Integer = "42"`), and one that is no number is a
compile error, and there is no `to_integer()` to call. A number becomes text with its own
`to_string()` ([below](#numbers-are-classes)), and wherever text is wanted the number is made text by itself.
The same goes for anything with a `to_string()`: a `Boolean`, an enum value (its name), a class read as a value (its
name) and an object of any class that declares `func to_string(): String`. Where a `String` is wanted (an
assignment, a `var name: String = value`, an argument, a `return`, the key of a `Dictionary<String, Value>`), such a
value is made text through it: `label.text = clicks` stores `"42"`, and `show(badge)` with `func show(text: String)`
passes `badge.to_string()`. A class with no `to_string()` is an error there: `a Pet cannot be used where a String is
needed`.

### Numbers are classes

`Integer`, `Long`, `Float`, `Double`, `Boolean` and the rest are classes in `common/` (`common/spite/integer.spite`,
`common/spite/double.spite`, ...), the way `String` is. Their functions are called on a value like any class's,
and inside one of them `this` is the number itself. Turning a number into text is `to_string()`, written in Spite in
`common/spite/long.spite` and `common/spite/double.spite`, and it is what a text hole (`"count {count}"`) calls. A program reopens a number
class the way it reopens any class of the library ([packages.md](packages.md#monkey-patching-mods)), with a file named after it in the `spite/` folder beside it.
How wide a number is comes from its class too: each one reaches its own value through `set_this` and `get_this`, as
any class reaches an attribute through `set_x` and `get_x`, and `set_this` checks the range it holds
(`crash value >= _smallest_value and value <= _largest_value`, with `-128` and `127` named in `Tiny`), and the
compiler reads the width and the sign from that range. Reading and writing `this` are the compiler's own, so
`count.get_this()` is rewritten to `count`, and `count.set_this(4)` on a line of its own to `count = 4`, each with a
`fixed:` line; a `set_this` whose receiver is not a name or a member path stays an error. `Number`, the
operators a number answers, is only asked about (`kind.satisfies_type(Number)`,
[reflection.md](reflection.md#whether-a-class-satisfies-a-type)): no value is typed `Number`, and a class written
over numbers is generic ([below](#a-number-library-declares-the-type-it-needs)).
A reopening file:

```gdscript title=spite/integer.spite
func doubled(): Integer {
    return this * 2
}
```
```gdscript title=number_methods/number_methods.spite entry
var console = Console()

func NumberMethods() {
    load "../spite"
    var count = 21
    var doubled = count.doubled()
    var count_text = count.to_string()
    console.print(doubled, count_text)
    var third: Double = 1.0 / 3.0
    var bits = third.bits()
    console.print(third, bits)
}
```
```output
42 21
0.3333333333333333 4599676419421066581
```

None of this costs anything at run time: a number is still a plain value (an `Integer` is an `int32_t`), the
class gives it functions, not a header, and a function the program never calls is not emitted. With no header to
read, a class test on a number answers from its type while compiling: `count.class == Integer` is `true` and
`count.class == Float` is `false`, and a `count: Integer?` is an `Integer` when it is not null. In an `if` such a test
is a condition decided while compiling, which the compiler removes, keeping the code it runs. A cast from one
number type to another is written by assignment, `var half: Float = count`, or by passing the value where the
other type is expected; it goes through the wanted class's cast ([above](#the-casts-between-numbers)), compiles to
the one machine conversion, and there is no call form.

The same rule casts between any two classes. Where a value meets a place that wants another class (an argument, a
`return`, an assignment, a `var` with a written type), the compiler calls the wanted class's conversion from it, a
function named after the class with one parameter `from`
([classes_and_files.md](classes_and_files.md#constructors-conversions-and-presets)): `var paint: Color? = "#ff8000"`
reads the text through `func Color(from: String): Color?`, and a `Meters` passed where a `Feet` is wanted goes
through `func Feet(from: Meters): Feet?` when `Feet` declares it. The cast answers what the conversion answers, so
text read as an `IpAddress` is an `IpAddress?`, narrowed like any other `T?` before it goes where a plain `IpAddress`
is wanted. A literal is read while compiling: `var host: IpAddress = "127.0.0.1"` needs no narrowing, and
`var host: IpAddress = "not a host!"` is a compile error naming the literal and the conversion. A conversion that needs
a run to answer (one that asks the system, as `"localhost"` does, or prints) stays a `T?`, and so does one of yours
past the compile's step budget for the program's literals. That budget is spent only by the literals you wrote, so the
answer is the same wherever the program's folder sits; a literal in the standard library is worked out on its own,
and one the compiler writes (a reflected class's `source_files` path) always to the end, so a program is never refused
for a literal it did not write. A class with no such conversion is an error naming the conversion it would need:
`a Point cannot be used where an IpAddress is needed: ... IpAddress declares no 'IpAddress(from: Point)'`.

`this` works in every class, not only numbers, to hand the object itself to something:
`registry.append(this)`. Reading your own members through it is an error, because a class already reads them by
name: write `name`, not `this.name`.

A decimal is worked out for speed, and its last bits are never a promise. A decimal literal is a `Float`, so
`tenth * 3.0` with a `Float` `tenth` multiplies in `Float` precision, and `tenth == 0.1` is `true` after `var tenth =
0.1`. Inside a loop the compiler may fuse a multiply and an add into one step and add up a sum in another
order, which is what lets a loop over decimals run several at a time; `Float.NotANumber()` and the infinities still
behave as they always do. A loop that compares decimals with `==` or `!=` keeps every step in the order written,
so what an exact comparison sees is exact.

### Bitwise functions

There are no bitwise operator symbols: `value << 3` and `value >> 3` name `value.shifted_left(count)` and
`value.shifted_right(count)`, and a lone `&`, `|`, `^` or `~` names `bits_and`, `bits_or`, `bits_exclusive_or` and
`bits_inverted`. Between two plain operands that make the whole value of a `var`, an assignment or a `return`, the
compiler writes the function for you (`var shifted = flags << 3` becomes `var shifted = flags.shifted_left(3)`, with a
`fixed:` line); anywhere else the symbol is an error naming the function
([style.md](style.md#the-compiler-fixes-what-has-one-fix)). Every whole-number class (`Tiny` to `UnsignedLong`, not `Float`, `Double`
or `Boolean`) answers them as functions, each compiled to the one C operation and inlined in an optimised build:

| Function | Answers |
|---|---|
| `shifted_left(count)` | the bits moved `count` places up, zeros coming in |
| `shifted_right(count)` | moved down: a signed type copies its sign bit in (arithmetic), an unsigned type zeros (logical) |
| `bits_and(other)`, `bits_or(other)`, `bits_exclusive_or(other)` | the bits set in both, in either, in exactly one |
| `bits_inverted()` | every bit flipped |
| `set_bit_count()`, `leading_zero_count()`, `trailing_zero_count()` | how many bits are set, and how many zeros stand above the highest set bit and below the lowest, as an `Integer` (the width, for 0) |

Each answers the receiver's type, and `other` may not be wider than it, as in arithmetic: `flags.bits_and(mask)`
with a `Byte` `flags` and a `Long` `mask` is a compile error naming the fix (store `flags` in a `Long` first), in a
program and in the standard library alike, while a literal that fits the receiver is not wider. No shift is undefined: a count of the width or more moves every bit out, and a negative count halts the
program. Calling one on a `Float` or a `Double` is an error, since they are not whole numbers; cast to a
whole number first. `bits_as_unsigned()` on a signed whole number and `bits_as_signed()` on an unsigned one keep
the bits and read them with the other sign, so a signed `-1` is `4294967295` as an `UnsignedInteger`, where storing
an `Integer` in an `UnsignedInteger` is a compile error unless the compiler proves it fits (a change of sign is a
narrowing like any other: `var converted: UnsignedInteger? = value` is `null` for `-1`; only an unsigned value stored
in a wider signed type needs nothing, since it always fits). A decimal's bits are read the same way:
`Float.bits()` answers an `UnsignedInteger` and `Double.bits()` a `Long`, and `UnsignedInteger.bits_as_float()`,
`Long.bits_as_double()` and `UnsignedLong.bits_as_double()` turn them back, with nothing converted. These are what
hashes and binary formats use; each is written in place, touches no memory and allocates nothing.

```gdscript title=bitwise_basics/bitwise_basics.spite entry
var console = Console()

var _upper_four_bits_set: Byte = 240

func BitwiseBasics() {
    var flags = 12
    var mask = 10
    console.print("{flags.bits_and(mask)} {flags.bits_or(mask)} {flags.bits_exclusive_or(mask)}")
    var packed = flags.shifted_left(4).bits_or(3)
    console.print("{packed} {packed.shifted_right(4)} {packed.bits_and(15)}")
    var negative = -16
    var small: Byte = _upper_four_bits_set
    console.print("{negative.shifted_right(2)} {small.shifted_right(2)} {small.bits_inverted()}")
    console.print("{flags.shifted_left(32)} {negative.shifted_right(40)} {small.set_bit_count()}")
}
```
```output
8 14 6
195 12 3
-4 60 15
0 -1 4
```

### Maths functions

The maths a game or a renderer needs are functions of the number classes too, spelled out in full: on a `Float`
or a `Double`, `square_root()`, `sine()`, `cosine()`, `tangent()`, `arc_sine()`, `arc_cosine()`,
`arc_tangent()`, `rise.arc_tangent_over(run)` (the angle of the point `(run, rise)`, in the right quadrant),
`power(exponent)`, `exponential()`, `logarithm()` (natural), `logarithm_base_2()`, `logarithm_base_10()`,
`floor()`, `ceiling()`, `round()` (half away from zero), `truncate()`, `absolute()`, `minimum(other)`,
`maximum(other)`, `clamp(low, high)`, `is_finite()`, `is_infinite()` and `is_not_a_number()`. The whole numbers
have `absolute()`, `minimum(other)`, `maximum(other)` and `clamp(low, high)`. Each answers the receiver's type
(the three questions a `Boolean`), with the other operands cast to it like any argument, and each is the C
library's function written where it is called (`sqrtf` on a `Float`, `sqrt` on a `Double`), with no call of
Spite's own around it.

A number class also answers its special values as presets on the class itself, `Float.Pi()`, since they belong to
no one value ([classes_and_files.md](classes_and_files.md#constructors-conversions-and-presets)): `Pi()`, `Tau()`,
`EulerNumber()`, `Infinity()`, `NotANumber()`, `Largest()` and `Smallest()` on `Float` and `Double`, and
`Largest()` and `Smallest()` on every whole number. `Integer.Largest()` is 2147483647 and `Float.Smallest()` the
most negative `Float` there is. A preset builds its value on each call, and the compiler folds it. It is always
called on the class, with its PascalCase name: `angle.pi` and `Float.pi()` are each rewritten to `Float.Pi()`
(`fixed: a special value of a class is a preset, named in PascalCase and called on the class, so 'angle.pi' is
'Float.Pi()'; wrote it`), while a function of a value called on the class, `Float.square_root()`, is an error.
Another language's short name called on a number is renamed to the Spite one: `angle.sqrt()` becomes
`angle.square_root()` (`fixed: Float has no function 'sqrt': Spite spells it 'square_root', since no name is
abbreviated; renamed it`).

```gdscript title=maths_basics/maths_basics.spite entry
var console = Console()

func MathsBasics() {
    var side: Double = 2.0
    var diagonal = side.square_root()
    console.print("{diagonal} {Float.Pi()} {Double.Pi()}")
    var speed = 7.5
    var capped = speed.clamp(0.0, 5.0)
    var ahead = speed.round()
    var behind = -2.5
    console.print("{capped} {ahead} {behind.round()} {behind.floor()} {behind.absolute()}")
    var negative = -1.0
    var root = negative.square_root()
    console.print("{root} {root.is_not_a_number()} {Integer.Largest()}")
}
```
```output
1.4142135623730951 3.1415927 3.141592653589793
5 8 -3 -3 2.5
nan true 2147483647
```

As with `/` on a float, nothing here halts: the square root of `-1` is not-a-number and the logarithm of
`0` is minus infinity, the IEEE answers. What each function answers at its edges is
[standard_library.md](standard_library.md)'s.

### Named numbers

A number that means something is given a name: a private attribute whose default is the number
(`var _days_in_400_years = 146097`), read by name where it is used. Written bare inside a function, a whole number
of three or more digits that is neither a power of ten nor a power of two is an error asking for that attribute,
and so is a decimal that is a library preset (`3.14159` names `Float.Pi()`), which the compiler rewrites to the preset
when it is that preset digit for digit in the class it is built as (`3.1415927` as a `Float` becomes `Float.Pi()`); an attribute's default, the body of a
preset, a number compared inside a `crash` in a test (`crash total == 1001` in `test_...`), a number written as a
tag attribute's whole value (`attack_speed={1.2}`, `width={146}`: the prop's name is the number's name; a preset's exact
decimal still becomes the preset), numbers of one or two digits, text, and the numbers in code the compiler writes itself (the piece numbers of a `--hot-reload` build's `_live_written` and `_live_run`, past 100 for a class with many braces) are left alone. The same number inside an
expression in the brace (`width={146 * scale}`) still needs its name. A private attribute that only named a number
for one prop (`var _attack_speed = 1.2`, nothing writes it and its one read is `attack_speed={_attack_speed}`) is
removed and its number written in the brace, with a `fixed:` line. The rule and its exact message are in
[style.md](style.md#a-number-gets-a-name). A named number costs nothing: an attribute nothing writes is read as
its default where it is read, so it compiles to the number itself, and it bounds a range as the number does
(`floor.minimum(_hundred) * 1000` keeps no overflow check). A preset may be the default
(`var _full_turn = Float.Tau()`), and the attribute then has the preset's class.

### A number library declares the type it needs

No value or constraint is typed `Number`. A class written over numbers is generic, and declares, as a `type` of its own,
the functions its codegen value must have, listing only the operators and functions it uses
([shapes](#inline-types-and-duck-typing)). The operators `+`, `-`, `*`, `/` and `%` are the functions `sum`,
`subtract`, `multiply`, `divide` and `remainder`, and `<` and `>` (with `<=` and `>=`) are `less_than` and
`greater_than`; the type's own name in them means any class that fits it, so an `Integer` adding an `Integer` and
answering one fits. Every number class, `Tiny` to `Double`, has these functions, so it fits such a type the way any class
fits a type, by having its members ([what fits a type](#what-fits-a-type)), and so does a program's own number
class that has them, and `Boolean` fits none of them. The class is compiled once per number class it
is given, so the values stay plain machine numbers and nothing is boxed. `$value_type.satisfies_type(Number)` asks,
while compiling, whether a type answers a number's operators, which is how a walk over types tells numbers apart
([metaprogramming.md](metaprogramming.md#asking-what-a-generic-was-given)):

```gdscript title=number_type_doc/statistics.spite
generic $number_type: Measure

type Measure {
    greater_than: Function<Measure, Boolean>
}

func largest(values: List<$number_type>): $number_type {
    crash values[0]
    var best = values[0]
    var index = 1
    while index < values.count() {
        if values[index] > best {
            best = values[index]
        }
        index = index + 1
    }
    return best
}

func mean(values: List<$number_type>): Double {
    var total: Double = 0.0
    var index = 0
    while index < values.count() {
        total = total + values[index]
        index = index + 1
    }
    return total / values.count()
}
```
```gdscript title=number_type_doc/describe.spite
generic $value_type

func kind(): String {
    if $value_type.satisfies_type(Number) {
        return "a number"
    }
    return "not a number"
}
```
```gdscript title=number_type_doc/number_type_doc.spite entry
var console = Console()

func NumberTypeDoc() {
    var scores: List<Integer> = [4, 9, 2]
    var score_statistics = Statistics<Integer>()
    var best_score = score_statistics.largest(scores)
    var mean_score = score_statistics.mean(scores)
    console.print(best_score, mean_score)
    var weights: List<Float> = [0.5, 2.5]
    var weight_statistics = Statistics<Float>()
    var heaviest = weight_statistics.largest(weights)
    console.print(heaviest)
    var byte_kind = Describe<Byte>()
    var flag_kind = Describe<Boolean>()
    var byte_text = byte_kind.kind()
    var flag_text = flag_kind.kind()
    console.print(byte_text, flag_text)
}
```
```output
9 5
2.5
a number not a number
```

`Statistics<Boolean>` is refused while compiling, since `Boolean` has no `greater_than`. An operator on a value read
as a `type` of your own that requires the operator's function, `left + right` on two values read as
`type Addable { sum: Function<Addable, Addable> }`, calls the `sum` of the left side's class, and a right side of another
class halts with `which is not one`. Through a `type` that does not require the operator's function, the operator
is an error (`'+' on a value read as 'Labeled' needs the class that fits the type, which is not known while
compiling`): take the value through a codegen value the type constrains, `generic $value_type: Addable`. `==` and
`!=` are the exception, since every class has `equals`: on values read as any `type` they compare through the class
each holds, and two of different classes are not equal ([Every class has equals](functions_and_operators.md#every-class-has-equals)).
`===` and `!==` ask whether two values hold the very same object, on a value read as any `type` and on a union
whose members are all classes, with nothing to narrow first ([The same instance](functions_and_operators.md#the-same-instance)).

### A literal says its own type

`0.0` is a `Float` and `0` an `Integer`, so a type written beside such a literal says it twice, and the compiler
removes it with a `fixed:` line, wherever the `var` is (an attribute or a local): `var grow: Float = 0.0` becomes
`var grow = 0.0`, `var count: Integer = 0` becomes `var count = 0`, and a `Float` written over a whole number writes
the decimal literal instead, `var scale: Float = 1` becoming `var scale = 1.0`. A written type that says more stays:
`var size: Long = 0`, `var ratio: Double = 1.0`, `var maybe: Float? = 0.0`, a `type` or a union.

The same holds for the `<...>` of a construction whose literal arguments already decide every codegen value:
`Vector3<Float>(1.2, 1.3, 1.8)` becomes `Vector3(1.2, 1.3, 1.8)`, an argument, a `return` or a default alike, while
`List<Integer>()` and `Dictionary<String, Long>()` keep theirs, since nothing in their arguments says them, and so
does a construction with an argument that is not a literal
([metaprogramming.md](metaprogramming.md#generics-and-codegen-values-)). Neither fix is written where it cannot be:
inside a generic class, in a walk's copy, in a file holding markup, or in the standard library seen from a program.

## `String`

Immutable, length-prefixed (not a bare `char*`), reference counted. A value is placed inside written text rather
than joined to it with `+`: `"hello {name}"`, where `{ }` holds one value of any type (every numeric type,
`Boolean`, and enum format themselves) and `\{` is a brace meant literally. Two values still join with `+`, and
joining written text with `+` is an error naming the form above. `==`/`!=`/`<`/`>` compare by content.

One character of it is a `Rune`, not a shorter text: `text[index]` answers the `Rune?` that starts at byte `index`,
`rune.unicode` is its Unicode number (`"é"` is 233), `Rune(233)` makes one, and `rune.to_string()` is the character as
text, which is also how a rune prints and how it is placed in text
([standard_library.md](standard_library.md#rune)).

### Text escapes

A backslash writes a character a text cannot hold as itself: `\n` (line break), `\t` (tab), `\r` (carriage
return), `\\` (backslash), `\"` (double quote) and `\{` (brace). Escapes follow each other freely, so `"\\\{"` is a
backslash and a brace, and a text written inside a hole keeps its own escapes and holes. Any other character
after a backslash is that character (the formatter writes `\'` as `'`). A `{` that is not escaped opens a hole,
which ends at its matching `}`. A `{` that never closes by the end of the file (`this '{' inside text never
closes`), and a text that never closes by the end of its line (`this text never closes`), are errors.

### Values in text

A text that is one hole and nothing else, `"{clicks}"`, is the value itself, so the compiler writes the value
directly, and where text is wanted it becomes text on its own:

```gdscript
func LoneHole() {
    var clicks = 3
    label = "{clicks}"
    console.print(label)
}
```

becomes `label = clicks`, with `fixed: '"{clicks}"' was a text of one value and nothing else; assigned the value
directly, 'label = clicks'`.

What it writes depends on where the text stands: the value itself where the place converts it (assigned,
declared, returned, passed, a dictionary key, joined to text beside a `+`; a written type stays, `var shown: String =
clicks`), and `clicks.to_string()` anywhere else. A call in the hole stays the error where it would become an
argument, since a call is never inside another, and the error says to compute it first into a named `var`:

```gdscript title=lone_hole_error/lone_hole_error.spite entry error
var console = Console()

func LoneHoleError() {
    var words = List<String>()
    words.append("{count_words()}")
    var shown = words.join(", ")
    console.print(shown)
}

func count_words(): Integer {
    return 3
}
```
```diagnostic
'"{count_words()}"' is a text of one value and nothing else: compute 'count_words()' first into a named 'var' and pass the name directly, since a call is never inside an argument
```

A text with a written character beside the hole, or with two holes, is ordinary text.

```gdscript title=direct_text/direct_text.spite entry
var console = Console()

var label = ""

func DirectText() {
    var clicks = 3
    label = clicks
    var line = "clicks: {clicks}"
    console.print(label, line)
}
```
```output
3 clicks: 3
```

Building text a piece at a time costs what the pieces cost, not the text so far: `text = "{text}{piece}"` (or
`text = text + piece`) on a local variable appends in place when nothing else holds that text, and copies it
once when something does, so the other holder still sees the text it had.

```gdscript title=text_building/text_building.spite entry
var console = Console()

func TextBuilding() {
    var line = "count:"
    var index = 0
    while index < 3 {
        line = "{line} {index}"
        index = index + 1
    }
    var before = line
    line = "{line} done"
    console.print(before)
    console.print(line)
}
```
```output
count: 0 1 2
count: 0 1 2 done
```

```gdscript title=string_basics/string_basics.spite entry
var console = Console()

func StringBasics() {
    var subject = "Spite"
    var greeting = "Hello, {subject}"
    console.print(greeting)
    var greeting_length = greeting.length()
    console.print("length", greeting_length)
    var upper_case_greeting = greeting.upper_case()
    console.print("upper", upper_case_greeting)
    var mentions_spite = greeting.contains("Spite")
    console.print("contains", mentions_spite)
    var parts = greeting.split(", ")
    var parts_count = parts.count()
    console.print("parts count", parts_count)
    var joined_parts = parts.join(" - ")
    console.print("joined", joined_parts)
    var age: Integer = "42"
    console.print("parsed", age)
    var typed = "not a number"
    var not_a_number: Integer? = typed
    if not_a_number {
        console.print("parsed", not_a_number)
    } else {
        console.print("not a number")
    }
}
```
```output
Hello, Spite
length 12
upper HELLO, SPITE
contains true
parts count 2
joined Hello - Spite
parsed 42
not a number
```

Reading a number that is not there, like `"not a number"` above, answers `null`, never a `0` that would read as a
real zero. Reading with `[]` is the exception: an index or a key that may not be there answers a `T?`
([failure.md](failure.md#reading-with--answers-t)). See [standard_library.md](standard_library.md) for the full
method table.

#### A hole shows a value through its own `to_string`

A hole asks the value's own `to_string()`. A value whose class is known only as the program runs, a `T?` of a `type`
or a value reflection reads (`"{attribute.value}"`), goes through the compiler's `type Printable { to_string:
Function<String> }`: every class that reaches the hole must have its own `to_string()`, and a null shows `null`.
A class without one is refused where it reaches the hole: `'Crate' does not fit type 'Printable': it has no function
'to_string'`. Match the value against a class or a `type` that has one first.

#### A hole on a nullable value shows null

A hole needs no narrowing: any `T?` in a hole, a `String?`, a number, an enum, a class, a `union` or a `type`, shows
`null` when it holds none and its value otherwise. Every one goes the same way, through `Printable`, where the null
takes the stand-in whose `to_string()` answers `null`. `name.to_string()` written out works the same way, since
`Null` has `to_string()` too ([below](#a-function-every-member-has-is-called-on-the-union)).

```gdscript title=nullable_holes/nullable_holes.spite entry
var console = Console()

func NullableHoles() {
    var name: String? = null
    var count: Integer? = null
    console.print("[{name}] [{count}]")
    name = "Ada"
    count = 3
    console.print("[{name}] [{count}]")
}
```
```output
[null] [null]
[Ada] [3]
```

A `type` or a `union` says what a value must have and makes no object: `Tag("favourite")` is an error, `'Tag' is a type, so it makes no object: it says what a value must have; make an object of a class that fits it`.

## `T?`: values that may be null

A number that may be null never counts as 0 by accident: narrow it before `+ - * / %`, `< > <= >=`, a unary `-`, an argument or a `return`, whatever its width. A `Short?` added to an `Integer` is `this value may be null (it is a Short?), but an Integer is needed: narrow it first with ..., or write 'var zeroed: Integer = value' on the line above, which is 0 when it is null`. A `Short?` widens into an `Integer?` and keeps its null.

### A number that may be null is zeroed on its own line

Each number class has a cast from `Null` that answers 0, and like every cast that loses something it is
written on its own line: a declaration or an assignment of a plain number. `var zeroed: Integer = pair`, with
`pair` a `Short?`, is `pair` when it is there and 0 when it is null, with no narrowing; `var kept: Integer? = pair`
keeps the null. Anywhere else (`total + pair`, `-pair`, a comparison, `take(pair)`, `return pair`) the value is
still refused until narrowed, and the words point to that line.

```gdscript title=zeroed_on_its_own_line/zeroed_on_its_own_line.spite entry
var console = Console()

func ZeroedOnItsOwnLine() {
    var bytes = Buffer()
    var pair = bytes.read_short_little_endian_at(100)
    var zeroed: Integer = pair
    var total = 5
    total = total + zeroed
    console.print(total)
}
```
```output
5
```

`Monster?` is a `Monster` or `null`, and `null` exists for nothing else. A `T?` is narrowed before it is used
(`if value { } else { }`, `fallback value`, `crash value`, `while value`, or a `switch` with a `Null:` case), and
reading with `[]` answers one. A `Boolean?` is the one `T?` that is no condition, since its `false` would read as
missing; `fallback flag` alone takes one, and asks that it is there and `true`. All of it is in
[failure.md](failure.md), with the three outcomes a failure can have. Since `null` belongs to `T?` alone, `var target: Monster = null` is an error that asks for `Monster?` (none
yet) or `Monster()` (a default), as is `null` assigned, passed, appended or answered where a `Monster` is wanted, and a generic class makes the default of what it is bound to with `$name()`. For a
plain value the default is its literal: `0`, `0.0`, `false` or `""`, which the error writes for you.

### `null` is the one `Null`

`null` is the literal for the one instance of `Null`, a library singleton (`spite_standard_library/common/spite/null.spite`)
whose `to_string()`, `to_debug()` and `to_json()` answer `null`, what a printed null shows. A `T?` is a `T` or that `Null`, and
nothing of it is in memory: a null is still a null pointer or a presence flag, and no object is made. `Null` is the
case of a `switch` that a `T?` needs (`Null: return "none"`) and what `$value_type == Null` asks of a generic.

`value == null` is a type error, the way `text == count` is, and `var nothing = null` is refused, since a name needs
a type. `value.class == Null` compiles and answers whether the value is null, but the narrowing form says it better
and narrows: as the condition of an `if` or a `while` it is rewritten, with a `fixed:` line, to `if not value` (and
`value.class != Null` to `if value`).

### A function every member has is called on the union

A `T?` is the union of `T` and `Null`, and a union whose every member has a function is called through it directly
([unions](#unions)). `Null` has `to_string()`, `to_debug()` and `to_json()`, so on a `T?` whose class has them too
they need no narrowing: `text[0].to_string()` is the character, or `null` past the end, and `name.to_debug()` on a
`String?` is `"Ada"` or `null`. The same holds where `T` is a `type` or an enum, whose values answer them
through their own: `shown.to_debug()` on a `Shown?` (`type Shown { to_debug: Function<String> }`) calls the held
object's `to_debug()` or answers `null`, and `mood.to_json()` on a `Mood?` is `"happy"` or `null`. Any other function or attribute of `T` is not one `Null` has, so it still waits for the value to
be narrowed: `text[0].unicode` is refused, `'text[0]' may be missing, since every '[ ]' answers a 'T?' (this one is a
Rune?), so 'unicode' cannot be read from it yet`.

```gdscript title=nullable_to_string/nullable_to_string.spite entry
var console = Console()

func NullableToString() {
    var text = "spite"
    var first = text[0].to_string()
    var beyond = text[9].to_string()
    console.print("{first} {beyond}")
}
```
```output
s null
```

### Every place names what it holds

An attribute, a parameter, an answer, a local and a generic's value each say what they hold: a class, a union of
classes, a `type` of the functions and attributes the value is used through, or a generic class's `$name`. There is
no type of every class: `Anything` is not part of Spite, and a program that writes it is refused at the line,
naming the place:

```gdscript title=anything_named/anything_named.spite entry error
var console = Console()

var held: Anything? = null

func AnythingNamed() {
    console.print("held")
}
```
```diagnostic
'Anything' is not a type: say what the attribute 'held' holds, with its class, a union of its classes, a 'type' of the functions and attributes it is used through (like a 'Component'), or a generic class's '$name'
```

So a value is always used through what its place says, and the compiler optimises from that: a function taking a
`type` is copied for each class that reaches it ([functions_and_operators.md](functions_and_operators.md#a-function-taking-a-union-or-a-type-is-copied-per-argument-type)),
and a list of a `type` keeps each item's class beside it. Where a value is only shown or walked, the `type` names
that: `type Shown { to_debug: Function<String> }` takes any object, since every class answers `to_debug()`,
and says so. `Class.instances` lists the classes of the program.

The language's own classes name what they hold the same way: nothing is filled by the compiler with types
no program could write. A `Attribute<Integer>` holds an `Integer` attribute's value, and a function taking
attributes names the value it takes, a class, a union or a `type` ([reflection.md](reflection.md#a-class-and-an-instance-of-it)); an
instance's attributes listed as a value are refused, since their values would have no one type, an object made from a
class known only while running is a `Console.Debuggable`, and a `Call` of a declaration known only while running
fills no arguments ([reflection.md](reflection.md#known-only-at-run-time)).

A `type` or a `union` with no members says nothing of what it holds, so it is refused too:

```diagnostic
'type Held' lists no members, so it says nothing of what its values are: list the functions and attributes they are used through, or name their class, or a union of their classes
'union Hollow' lists no members, so no value of it can exist: list the classes it holds; only the language's own 'Nothing' is declared empty
```

### `Nothing`

`Nothing` is the language's own union that stays empty, declared in the library's root class `Spite`
(`spite_standard_library/common/spite/spite.spite`), which every class falls back to, and named plainly everywhere, so no value is ever of it. A
function with no answer answers `Nothing` (`Function<String, Nothing>`, and its declaration's `.returns` is the
`Nothing` union), and a value declared `Nothing` is refused:

```diagnostic
'held' is declared 'Nothing', the union no value is ever of, so it could never hold anything: remove it, or give it
the type of what it holds
```

`Nothing.members` is empty ([reflection.md](reflection.md#spiteunion-and-spitetype)).

A `var` may be written again in the same scope, and the new one may hold another type:

```gdscript
var content = file.read_as_string()        # a String?
fallback content
var content = content.trim()               # a String
```

The new value is worked out first, so `content.trim()` reads the old `content`; then the old value is let go
(running its `drop()` if nothing else holds it); only then does the name mean the new value. A `var` in an inner block may
shadow a local, a parameter or an attribute of the same name for the length of that block; it may never shadow
a function it can see. A shadowed name that was never read is removed by the compiler and reported as `fixed:`.

## Enums

```gdscript title=enum_basics/player.spite
enum Job {
    'knight'
    'mage'
    'archer'
}

var job: Job

func Player(starting_job: Job) {
    job = starting_job
}

func is_knight(): Boolean {
    return job == 'knight'
}
```
```gdscript title=enum_basics/enum_basics.spite entry
var console = Console()

func EnumBasics() {
    var hero = Player('mage')
    console.print("job", hero.job)
    var hero_is_knight = hero.is_knight()
    console.print("is knight", hero_is_knight)
}
```
```output
job mage
is knight false
```

An enum declaration takes no `=` and lists one value per line, with no commas (a value may be given a number,
[below](#numbering-an-enums-values)). A value is written in single
quotes (single quotes mean an enum value and nothing else), and `'mage'` alone resolves without writing
`Player.Job`, because the parameter, the annotation, the assignment or the comparison it is used in says which
enum it belongs to. The enum itself belongs to `Player`: inside it and inside every class nested in it, plain `Job`;
in any other class, `Player.Job`, never plain `Job`. The path always goes through the class that declares it: an enum
of a folder's class, `Game` for `game/game.spite` in a folder `game/` inside the program, is `Game.Job`, and plain
`Job` in every class inside `game/`
([classes_and_files.md](classes_and_files.md#a-folder-is-a-class)). When `game/game.spite` does not declare `Job`
but `game/player.spite` does, `Game.Job` is an error naming the class that holds it: `'Game.Job' looks for 'Job' in
the class 'Game', which does not declare it: 'Job' is declared by the class 'Game.Player', so name it through that
class, 'Game.Player.Job'`. Enums, unions, types and number classes take no `<>`: `Phase<Integer>` is an error that says to write
`Phase` alone.

An enum is a closed list of values, and `'knight'` is an **enum value literal**: a value the enum does not list
is a compile error naming the ones it does, and `'orange'` where no enum is expected (`var choice = 'orange'`, with
nothing to check it against) is an error too, even when exactly one enum has that value: write it where the enum
is expected. `value.to_string()` is its name, `var number: Integer = value` its number, and `Part.values` lists the
values; `var part: Bird.Part? = "tail"` and `var part: Bird.Part? = 7` read one from a name or a number through the
enum's conversions, below. A reload
(`--hot-reload`) of a file that declares an enum replaces the enum whole, so a value added last to the list is there for the
program that keeps running (any other change to its values is refused: start the program again). At run time an enum value is a small
integer.

Every enum is its own class, and the compiler gives it two **conversions** written the way any class writes one
([classes_and_files.md](classes_and_files.md#constructors-conversions-and-presets)), as if `EnumFromText` declared
`func Course(from: String): Course?` and `func Course(from: Integer): Course?`. Like every conversion, it is applied
where a value meets the class, never called: assigning text to a `Course?` reads the value spelled that way, and a
whole number the value with that number, each `null` when the enum has none, since any value of the enum there
would read as a real one. Writing the call, `Course(name)`, is refused as a conversion called by name, and assigning
text to a plain `Course` is an error naming the `?` to write. The class that declares the enum may give it more
conversions, written in that class and named by the enum alone (`func Course(from: Float): Course?` in
`EnumFromText`); one from text or a whole number replaces the compiler's own:

```gdscript title=enum_from_text/enum_from_text.spite entry
enum Course {
    'starter'
    'soup'
    'dessert'
}

var console = Console()

func EnumFromText() {
    var names = ["dessert", "brunch"]
    var index = 0
    while index < names.count() {
        var name = names[index]
        var course: Course? = name
        if course {
            console.print(name, "is a course:", course)
        } else {
            console.print(name, "is no course")
        }
        index = index + 1
    }
}
```
```output
dessert is a course: dessert
brunch is no course
```

### Walking an enum's values

An enum is a class, so `Course` read as a value is its `Enum` ([reflection.md](reflection.md#spiteenum)),
and `Course.values` lists its values, as `Course`s, in the order the enum declares them. It is an ordinary list, walked with `each` like any other
([metaprogramming.md](metaprogramming.md#walking-a-programs-structure)).

```gdscript title=enum_walk/enum_walk.spite entry
enum Course {
    'starter'
    'soup'
    'dessert'
}

var console = Console()

var served: Course = 'soup'

func EnumWalk() {
    Course.values.each(list_course)
}

func list_course(course: Course) {
    var is_served = course == served
    console.print(course, is_served)
}
```
```output
starter false
soup true
dessert false
```

It is all decided while compiling: the walk becomes three calls, and no list of an enum's values exists at run
time. An enum is also open to the program that loads it: reopening its
class declares the enum again with the whole new list of values
([packages.md](packages.md#reopening-an-enum-replaces-it)), and a walk then walks that list.

### Numbering an enum's values

Inside a program an enum's values are only names. When something outside it already has a number for each
value (a C library, a binary file, a database, the network), give every value its number with `=` on its own line:

```gdscript title=numbered_roles/numbered_roles.spite entry
enum Role {
    'admin' = 99
    'user' = 100
    'guest' = 7
}

var console = Console()

func NumberedRoles() {
    var role: Role = 'user'
    var number: Integer = role
    console.print(role, role == 'user', number)
}
```
```output
user true 100
```

The number is a whole number that fits an `Integer`, and it belongs to the declaration alone: written after a value
anywhere else it is an error. `=` because giving a value is assignment, as everywhere else. An enum numbers all of its
values or none: one that numbers some and not others is a compile error naming the values left without one, since a
number counted on from another would be a guess about the world outside. An enum without numbers counts from 0, in
order. A number that does not fit an `Integer` is an error. Inside the program the numbers change nothing: names,
comparisons, `switch`, `Course.values` and reading from text work as for any enum, and `var number: Integer = role`
gives the number (`99` for `'admin'`); a value crosses into C as its number
([foreign_libraries.md](foreign_libraries.md#declaring-a-foreign-function)), and `BinaryWriter` writes it as its
number, so saved and sent bytes keep their meaning when values are added or reordered
([json.md](json.md#an-enum-crosses-as-its-number)). A hot reload cannot change the
number of a value the running program already has: that is an error naming the value and both numbers, and a restart
renumbers it.

```gdscript title=role_numbered_in_part/role_numbered_in_part.spite entry error
enum Role {
    'admin' = 7
    'user'
    'guest' = 8
}

var console = Console()

func RoleNumberedInPart() {
    var role: Role = 'guest'
    console.print(role)
}
```
```diagnostic
enum 'Role' numbers some of its values and not 'user': number every value of an enum with '=', or none
```

Two values with one number are a compile error, since the number is the value's identity outside the program:

```gdscript title=role_number_twice/role_number_twice.spite entry error
enum Role {
    'admin' = 7
    'user' = 8
    'guest' = 8
}

var console = Console()

func RoleNumberTwice() {
    var role: Role = 'guest'
    console.print(role)
}
```
```diagnostic
'user' and 'guest' both have the number 8 in enum 'Role': a value's number is its identity, so give one of them another
```

## Unions

A tagged union. A `switch` must cover every member, and narrows the value inside each case; when every member
shares a function/attribute of the same shape, it can be called directly on the union value without a
`switch` at all (duck-typed, the same way a `type` is; see below).

A union is declared in the class that consumes it, and another class names it through that class (`Shelter.Pet`,
[classes and files](classes_and_files.md#naming-another-classs-union-or-type)); it does not declare a copy of its own.
Two classes of a program that declare one name with one content
have it moved to the class of the folder holding both, its file named like the folder (`bunda/bunda.spite`): every
class inside the folder names it `Pet`, and a class outside writes `Bunda.Pet` (see
[classes and files](classes_and_files.md#a-union-or-type-two-classes-declare)). Two with other names or members stay apart: a
`Shelter.Pet` passes where a `Groomer.Pet` is wanted when every member of it is a member of `Groomer.Pet`, at no cost.
A caller that only hands a value on passes the member itself (`groomer.groom(cat)`) and declares nothing. Copies
with the same members are one type inside generics too: a `List<Shelter.Pet>` goes where a `List<Groomer.Pet>` is
wanted, and a function taking one copy where a function taking the other is. Inside a generic the union given may not have fewer
members than the one wanted: a `List<Shelter.Pet>` with fewer members than `Groomer.Pet` is refused where a
`List<Groomer.Pet>` is wanted, since the receiver could put into it a member the smaller union lacks (`... has fewer
members than Groomer.Pet, and the receiver could put in it a member Shelter.Pet lacks`). The class that declares a
union may give it conversions, named by the union alone (`func Job(from: String): Job?` beside `union Job`), and a
value of that type meeting the union goes through it.

```gdscript title=union_basics/player.spite
var health: Integer

func Player(starting_health: Integer) {
    health = starting_health
}

func is_alive(): Boolean {
    return health > 0
}
```
```gdscript title=union_basics/monster.spite
var health: Integer

func Monster(starting_health: Integer) {
    health = starting_health
}

func is_alive(): Boolean {
    return health > 0
}
```
```gdscript title=union_basics/union_basics.spite entry
union Enemy {
    Player
    Monster
}

var console = Console()

func UnionBasics() {
    var enemy: Enemy = Monster(6)
    switch enemy {
        Player: console.print("a player", enemy.health)
        Monster: console.print("a monster", enemy.health)
    }
    var enemy_is_alive = enemy.is_alive()
    console.print("alive", enemy_is_alive)
}
```
```output
a monster 6
alive true
```

Like `enum` and `type`, a `union` takes no `=` and lists one member per line. A `switch` names every
member, with no `_:` for the rest, so a member added later is an error at every switch, and two members may share
a one-line case. `enemy.class == Monster` asks which member a value is
([control_flow.md](control_flow.md#switch-over-a-union)), and `enemy.class.satisfies_type(Named)`, with `Named` a
`type`, whether it is a member that fits `Named`, narrowing it to that type inside the `if`
([control_flow.md](control_flow.md#a-value-narrowed-by-a-type-it-may-fit)); a class is never compared with a type:
`enemy.class == Named` (`!=` too) is rewritten to that question with a `fixed:` line, in generic code, walks, a
codegen value bound to a type and code no copy builds alike, or refused where no rewrite fits
([control_flow.md](control_flow.md#a-comparison-no-copy-builds)). `Monster?` is exactly this kind of union: `Monster` and
`Null`, the class whose only value is `null`. So a `Monster?` fits an `Enemy?` with nothing to narrow, in a
`return`, an assignment and an argument alike: `Monster` fits `Enemy`, and `null` fits the `?`. It fits a plain
`Enemy` only once narrowed.

A union holds objects whose class a `switch` can test, so `String`, a number class and `Boolean` are refused as
members: make a class of your own that keeps the value in an attribute. A class written with its codegen values
(`Bunda<Cu>`, `List<Integer>`) is no generic left open but a class of its own, made with those values, so it is a member
like any other: a `switch` names it with its values, tells two copies of one generic apart, narrows the value to
that copy, and wants a case for each.

```gdscript title=union_copies/bunda.spite
generic $filling

var filling = $filling()
```
```gdscript title=union_copies/cu.spite
var size = 1
```
```gdscript title=union_copies/glow.spite
var shine = 7
```
```gdscript title=union_copies/union_copies.spite entry
union Butt {
    Bunda<Cu>
    Bunda<Glow>
    List<Integer>
}

var console = Console()

func UnionCopies() {
    var held = List<Butt>()
    var plain = Bunda<Cu>()
    held.append(plain)
    var bright = Bunda<Glow>()
    held.append(bright)
    var numbers = List<Integer>()
    numbers.append(4)
    held.append(numbers)
    held.each(show)
}

func show(value: Butt) {
    switch value {
        Bunda<Cu>: console.print("a cu of size", value.filling.size)
        Bunda<Glow>: console.print("a glow of shine", value.filling.shine)
        List<Integer>: show_numbers(value)
    }
}

func show_numbers(numbers: List<Integer>) {
    var count = numbers.count()
    console.print("numbers", count)
}
```
```output
a cu of size 1
a glow of shine 7
numbers 1
```

Every mistake in a member, a name that is no class included, is reported at the member's own line, and every union
is checked where it is written, inside a generic class that nothing makes too, once something names that class (a
build does not read a file nothing names, `--check` reads them all, [compiler.md](compiler.md#every-function-is-checked)). A member is named once: listing `Box`
twice in `union Placed` is `'Placed' lists 'Box' twice: a union names each member once`, at the second line.

A union lists classes directly, never a `type` and never another union. A `type` is a shape many
classes fit, and a function taking one is already copied for each class it is given, so a `type` member is refused at
its own line:

```diagnostic
'Named' cannot be a member of union 'Placed': a union lists classes, and 'Named' is a type, a shape a class fits; list
the classes themselves, or type the parameter 'Named' where any class that fits will do, and a function taking one is
copied for each class
```

List the classes that fit instead, or take the `type` itself where any class that fits will do. A union may still
hold a class whose attributes are typed by a `type`.

A union named as a member, written bare or through its class (`Shelf.Stored`), is refused at its line too:

```diagnostic
'Inner' cannot be a member of union 'Outer': a union lists classes directly, and 'Inner' is a union; list the classes
of 'Inner' in 'Outer' themselves
```

Write the classes of the inner union into the outer one. A value of the inner union still fits the outer one when
every member of it is a member there.

A union costs nothing to hold: the value is the object itself, and a `switch` or a call on it compares the class
its header already names against the members.

A function taking a union is compiled once per class a call hands it, so inside the copy for a `Monster` the value is
a `Monster` and nothing is compared while running; a value whose class is known only while running reaches the
function as written ([functions_and_operators.md](functions_and_operators.md#a-function-taking-a-union-or-a-type-is-copied-per-argument-type)).

## Inline types and duck typing

A `type` is a class matched by shape: any value with the same attribute names and types is accepted,
including a plain object literal:

```gdscript title=duck_typing/player.spite
var weapon = "sword"
var power: Integer

func Player(starting_power: Integer) {
    power = starting_power
}
```
```gdscript title=duck_typing/duck_typing.spite entry
type Loadout {
    weapon: String
    power: Integer
}

var console = Console()

func DuckTyping() {
    var hero = Player(8)
    console.print("class of hero", hero.class)
    var hero_loadout: Loadout = hero
    console.print("from class", hero_loadout.weapon, hero_loadout.power)
    var literal_loadout: Loadout = {weapon: "bow", power: 4}
    console.print("from literal", literal_loadout.weapon, literal_loadout.power)
}
```
```output
class of hero Player
from class sword 8
from literal bow 4
```

`.class` read through the `type`-shaped variable answers the same thing: the class the value really is, read
from the object's own tag rather than from the declared type. An object literal is made for the `type` it is
given to, so it reports that type: `literal_loadout.class` is `Loadout`. A literal with nothing to give it a type
(`var point = {x: 1, y: 2}`) is named by its members, `{ x: Integer, y: Integer }`, and so is one missing a member
of its `type`, whose error then reads `'{ name: String }' does not fit type 'Named': it has no attribute 'size'`.

This is what makes fast, JSON-shaped code possible: accept a `type`, and both a real class instance and a
plain `{ key: value }` literal work. A `type` names what its values are used through, and one with no members is
refused ([Every place names what it holds](#every-place-names-what-it-holds)).
A `type`, like an `enum` and a `union`, takes no `=` and no commas.

An attribute of a `type` may itself be a union, met by that union or one of its classes; one whose type is another
`type` is met by that `type`, or by a class or a union whose classes each have its members; one whose type is a
function value is met by a function value with the same parameter types and answer. Anything else does not
fit and the error names the attribute.

### An object literal takes the class its place wants

Where the place an object literal goes wants a class, the literal is an object of that class: `var point: Point =
{ x: 1, y: 2 }` makes a `Point` with its constructor, which takes no arguments, then sets each field as
`point.x = 1` would, through its setter when the class has one. The same holds for an argument and an answer. A
field the class does not have is the ordinary error, `... Point has no attribute or function 'z'`, and so is a class
whose constructor takes arguments.

```gdscript title=object_literal_takes_the_class/point.spite
var x = 0
var y = 0
```
```gdscript title=object_literal_takes_the_class/object_literal_takes_the_class.spite entry
var console = Console()

func ObjectLiteralTakesTheClass() {
    var point: Point = {x: 1, y: 2}
    var moved = shifted({x: 5, y: 6})
    console.print(point.x, point.y, moved.x, moved.y)
}

func shifted(point: Point): Point {
    point.x = point.x + 1
    return point
}
```
```output
1 2 6 6
```

### What fits a type

One rule decides whether a class fits a `type`, wherever the compiler asks: a value given where the `type` is
wanted, a class's attribute or function checked against a member's type, a generic's constraint
(`generic $item_type: Named`), `$item_type.satisfies_type(Named)` and `kind.satisfies_type(Named)`
([reflection.md](reflection.md#whether-a-class-satisfies-a-type)), `Pet.satisfies_type(Named)` for a union, true when each of its classes fits
([reflection.md](reflection.md#whether-a-union-satisfies-a-type)), and `value.class.satisfies_type(Named)`
([control_flow.md](control_flow.md#a-value-narrowed-by-a-type-it-may-fit)). As long as the contract matches, it fits: a class
fits when it has each member the `type` writes, in its form and typed as the `type` says. An attribute member needs
an attribute; a function member needs a function with as many parameters, each of exactly the type asked, answering the
type asked, or an attribute holding such a function that cannot be `null`, or a function one of the class's member
templates makes. An attribute member is also met by a getter with no parameters answering the member's type
(`func get_part(): Part` beside a private `_part` meets `part: Part`), the way a read of `part` on the class calls
that getter, as long as nothing in the program writes the member through the `type`: a write through it is refused,
naming the setter the class lacks. A function held in an attribute member, `on_ring: Function<Integer, Nothing>?`, is
called through the `type` as through the class, `listener.on_ring(3)` after `fallback listener.on_ring`. A parameter is matched exactly because a caller through the `type` may hand it anything the member
takes: a `greet(friend: Cat)` does not meet `greet: Function<Named, String>` though `Cat` fits `Named`, since
a `Dog` may be handed to it, and a `scaled(factor: Integer?)` does not meet `Function<Integer, Integer>`
either. A parameter typed by the `type`'s own name is met by that `type` or by the class itself: `Integer`'s
`sum(other: Integer)` meets `Number`'s `sum`. Elsewhere the `type`'s own name in a member means the `type`, any value
that fits it, never only the class being checked: in `type Component { render: Function<Component?> }`, a `Card` whose `render(): Component?`
answers a `Leaf` fits, and so does a `render(): Card?` or a `render(): Leaf?`, since `Card` and `Leaf` fit
`Component`. A `type` naming itself is settled: a class already being checked against it counts as fitting.

Number classes fit by the same rule as any class: `Integer` has `to_string`, so it fits a `type` asking only for
`to_string: Function<String>`, and `var shown: Textual = 5`, a class whose `amount: Integer` meets a member
`amount: Textual`, and `Integer.satisfies_type(Textual)` all agree. An enum value answers `to_string`, `to_debug` and
`to_json` (its name, its name in `'` and its name in `"`), so it fits a `type` that asks for those and nothing else. A union fits when each of its classes does. A `T?` fits only a `type`
`null` answers too, `to_string()` and `to_debug()`, unless what is wanted is itself a `?`: a `Component?` takes
a `Label?` or a `Piece?` whose classes fit `Component`, wherever the value goes, and keeps its `null`. When only some classes
should fit, the `type` was meant to be a union ([unions](#unions)); to keep a class out, ask for more in the `type`.

A function taking a `type` is compiled once per class a call hands it and checked as if written for that class, so a
write through the `type` that the class cannot hold is a compile error in that copy; writing a member through a
value known only while running needs every class that fits to hold the member's own type
([functions_and_operators.md](functions_and_operators.md#a-function-taking-a-union-or-a-type-is-copied-per-argument-type)).

A `type` of attributes only has a default like a class does: the object literal with each attribute at its own
default, whose `.class` answers the `type`, made when it is asked for with `$target_type()`. So `var target =
$target_type()` in a generic class bound to such a `type` holds a real object, and what is written through it stays
written. A default is never made from `null`: `null` given to a `type`, like to any type without `?`, is a compile
error ([functions_and_operators.md](functions_and_operators.md#null-only-goes-where-a-t-is-wanted)).

A `type` may require functions as well as attributes, and a member has one form: `render: Function<Integer, String>`
takes an `Integer` and answers a `String`, and `finish: Function<Nothing>` answers nothing. It names the types
it takes and returns, never the names of its parameters, because the name a class gives its own parameter does not
matter to the shape. The compiler rewrites the old `render(Integer): String` to this form with a `fixed:` line.

Any class with a function of that signature fits, which is how a list holds "any class that can render" without a
union naming every class in advance:

```gdscript title=shape_functions_doc/badge.spite
var label: String

func Badge(new_label: String) {
    label = new_label
}

func render(width: Integer): String {
    return "[{label}] ({width})"
}
```
```gdscript title=shape_functions_doc/banner.spite
func render(columns: Integer): String {
    return "== banner {columns} =="
}
```
```gdscript title=shape_functions_doc/shape_functions_doc.spite entry
type Renderable {
    render: Function<Integer, String>
}

var console = Console()

func ShapeFunctionsDoc() {
    var badge = Badge("new")
    show(badge)
    var banner = Banner()
    show(banner)
}

func show(item: Renderable) {
    var rendered = item.render(12)
    console.print(rendered)
}
```
```output
[new] (12)
== banner 12 ==
```

`show` above is compiled twice, once for `Badge` and once for `Banner`: a function that takes a `type` gets a
copy for each class that reaches it, and in that copy `item` is that class, so `item.render(12)` is a direct call.
A number, `Boolean` or enum value passed to it arrives as the plain value. When the class is known only as the
program runs (a value read from a `List<Renderable>`, say), the call tests the value's class against every class the
program ever gives that `type` and runs the matching copy. A class that never reaches the function gets no copy,
so nothing is compiled for it.

A class with an attribute holding such a function fits as well, and `item.render(12)` is written the same whichever
one met it: a `type` does not care. Only an attribute can be assigned, so a program that assigns `item.render = other`
through the `type` needs every class that fits to hold one, and a class with the function is refused (`this program
assigns 'render' through the type, and only an attribute holding a function can be assigned`). An attribute that may
hold nothing, `Function<Integer, String>?`, meets a member written with the `?`.

A `type` can also be the element of a variadic parameter, `...items: List<Renderable>`, so a call takes any number
of values of any classes that fit ([functions_and_operators.md](functions_and_operators.md#variadic-arguments)).

A `type` has no functions of its own. A required function says only what a class must have, so a call through a
`type` is always the function of the class the value really is, compiled in that class's copy: `jobs[0].finish()`
below is `Job`'s own `finish`. A `List` of a `type` answers the member templates too, over the attributes and the
argument-free functions the type names: `map_names()`, `filter_done()`, `count_done()`:

```gdscript title=shape_values_doc/job.spite
var done = false
var name: String

func Job(new_name: String) {
    name = new_name
}

func finish() {
    done = true
}
```
```gdscript title=shape_values_doc/shape_values_doc.spite entry
type Work {
    name: String
    done: Boolean
    finish: Function<Nothing>
}

var console = Console()

func ShapeValuesDoc() {
    var jobs = List<Work>()
    var wash = Job("wash")
    jobs.append(wash)
    var dry = Job("dry")
    jobs.append(dry)
    finish_first(jobs)
    var names = jobs.map_names()
    var joined = names.join(", ")
    var finished = jobs.count_done()
    console.print(joined, finished)
}

func finish_first(jobs: List<Work>) {
    fallback jobs[0]
    jobs[0].finish()
}
```
```output
wash, dry 1
```

---

Next: [Nullable values and failure](failure.md), how a missing value and a failed operation are handled.
