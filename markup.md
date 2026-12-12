# Markup: JSX

A tree of objects, the kind a user interface is built from, can be written as tags. The compiler turns the tags into
the statements you would write by hand, before it resolves a single name, so nothing after that knows tags existed:
no new type and no rule that holds only for tags. A function written with tags builds what the same function written
by hand builds, with one addition: while a brace or a live block runs, each tag takes back the object it made on the
last run ([below](#a-tag-made-while-a-piece-runs-is-taken-back)). A component is built from its constructor
([below](#a-constructor-assembles-its-tags)); a function named `render` means nothing of its own, and a tag it
returns is a value like any other.

```gdscript
func wardrobe(): Theme.Window {
    return <Theme.Window title="Wardrobe" on_close={close_sidebar}>
        <View justify_content='center' padding={24} wrap>
            <Text content="Face" />
            <health_bar filled={health} missing={missing} />
            {badge()}
        </View>
    </Theme.Window>
}
```

is built exactly as

```gdscript
func wardrobe(): Theme.Window {
    var window_2 = Theme.Window()
    window_2.title = "Wardrobe"
    window_2.on_close = close_sidebar
    var view_3 = View()
    view_3.justify_content = 'center'
    view_3.padding = 24
    view_3.wrap = true
    var text_4 = Text()
    text_4.content = "Face"
    var health_bar_5 = health_bar(health, missing)
    var badge_6 = badge()
    view_3.children = [text_4, health_bar_5, badge_6]
    window_2.children = [view_3]
    return window_2
}
```

when no brace or live block is running. While one runs, `Theme.Window()`, `View()` and `Text()` are each first looked
for among the objects the same tag made on that piece's last run
([below](#a-tag-made-while-a-piece-runs-is-taken-back)).

Markup by ordinary calls still works: a library may keep constructors with arguments and chained modifiers
(`Framework.View(heading, cells).row().gap(4)`), and a program may mix both.

## What a tag becomes

- A tag naming a class, `<View>` or a dotted `<Theme.Window>`, makes an object with no arguments:
  `var view_3 = View()`. A class whose constructor takes parameters is the ordinary error of a call missing its
  arguments, at the tag's line. A tag names its class the way code does: inside `sidebar/`, a class of that folder
  is `<ClassPicker />`, and `<Sidebar.ClassPicker />` is rewritten to it with a `fixed:` line
  ([packages.md](packages.md#a-class-of-its-own-folder-is-named-plainly)); a class of another folder keeps
  its path, `<Theme.Panel>`.
- An attribute is an assignment, so it goes through `set_<name>` when the class declares one, exactly as
  `view.padding = 24` does. `name="text"` assigns the text (with every conversion a text literal has, such as a
  `Color` from `"#ff8000"`), `name='value'` an enum value, `name={expression}` any expression, and a bare `name`
  assigns `true`. An attribute the class has no attribute or setter for is the ordinary assignment error.
- Attributes are assigned in the order written, then the children are built in order and set, all at once, as one
  more assignment ([below](#the-children-a-tag-is-passed)).

## Where a tag stands

A tag stands where a value stands on its own line: `return <View />` and `var view = <View />` (with or without a
declared type), or, in a constructor that takes no arguments, on its own line as a statement
([below](#a-constructor-assembles-its-tags)). Its statements are inserted before that line; `var view = <View />` makes the object in `view` itself.
A tag anywhere else, such as a call's argument (`show(<View />)`), is an error: no constructor is ever an argument.

## A constructor assembles its tags

In a constructor that takes no arguments, a tag can stand on its own line, as a statement. It is
built as above, and a tag at the top level is attached to the component whose constructor it is, `this`, its own
tree: the component becomes the child's `parent`, and the child is appended to the component's own `children`, in the
order written. A tag inside an `if`, `while` or `switch` of the constructor attaches to the component, never to the
block, so a component holds as many top-level children as it writes and needs no fragment. A `switch` case holding
one tag, `'box': <Cube />` or `'box': return <Cube size={2} />`, is the one statement a case holds, however many
statements the tag is built as.

The tags written inside another tag are the children the component passes to it, and they are handed to it as any
other attribute is: built, each given that tag as its `parent`, then assigned to its `children` once, as one list,
through `set_children` when its class declares one ([below](#the-children-a-tag-is-passed)).

```gdscript
var title = "Inventory"
var children = List<Component>()
var parent: Component? = null

func Inventory() {
    <Panel title={title}>
        <Note content="first" />
    </Panel>
    <Note content="below" />
}
```

is built exactly as

```gdscript
func Inventory() {
    var panel_6 = Panel()
    panel_6.title = title
    var note_7 = Note()
    note_7.content = "first"
    note_7.parent = panel_6
    panel_6.children = [note_7]
    panel_6.parent = this
    this.children.append(panel_6)
    var note_9 = Note()
    note_9.content = "below"
    note_9.parent = this
    this.children.append(note_9)
}
```

A tag is made before its children, and each child is attached once it is whole, so a tree is made from the top down
and linked from its leaves up. `parent` and
`children` are what the classes declare, so a class with no `parent` is the ordinary assignment error at the tag's
line, and so is a component with no `children`. Inside such a tag, a `{list}` child the compiler can see is a list
(the same reading as [below](#an-expression-as-a-child)) is handed entry by entry, in order. A tag on its own line
anywhere else, in a function or in a constructor that takes arguments, is refused.

### A brace at the top of a constructor

A brace on its own line at the top level of a constructor that assembles tags, `{extra}`, is a child of the component,
as it is inside a tag: a list's entries are attached one by one, in order, each given `this` as its `parent`, between
the tags written before and after it, and one object is attached as it is. It is live the same way as a brace among a
tag's children ([below](#a-brace-among-the-children)). The formatter keeps it as written, on one line:

```gdscript
var _passed = List<Component>()

func Wrapper() {
    _passed.append(Note())
    {_passed}
    <Note content="own" />
}
```

`Wrapper()` holds two children, the note from `_passed` first. Anywhere else, `{value}` on its own line is a block
holding one statement, as before.

### The children a tag is passed

A tag is a construction and then one assignment per attribute through the setters, and the children it holds are one
more of those: `wrapper.children = [...]`, once, after each child's `parent` is set. So a component that places what
it is passed somewhere in its own tree says so in its setter, and its own tags stay where its constructor put them:

```gdscript
var _children = List<Component>()

func Wrapper() {
    <Frame>
        <Note content="own" />
    </Frame>
}

func get_children(): List<Component> {
    return _children
}

func set_children(value: List<Component>) {
    var frame = _children.first()
    fallback frame.class == Frame
    frame.children = value
}
```

`<Wrapper><Note content="passed" /></Wrapper>` then puts the passed note in the frame, and `set_children` runs once.
A class whose `children` is a plain attribute takes the list in place of what it held, as any assignment does. When
every child is a tag, the list is a literal, `panel_6.children = [note_7, note_8]`, typed by the attribute it is
assigned to. When a child is a statement or a brace, the children are gathered first in a local list typed by the
tag's own `children` (`var panel_6_passed = panel_6.children.copy()`, emptied, then `panel_6_passed.append(...)` for
each child in its place) and that list is assigned once at the end. The parent a child is given is the tag it is
written inside; a setter that puts it elsewhere sets its `parent` there, after.

A live block or a live brace among the children ([below](#a-live-block-among-the-children)) hands the whole list
again each time it runs, through the same setter: the component keeps the list it passed (`_live_passed_<tag>`, typed
by that tag's own `children`, so a nested tag whose children are another class keeps its type), a run changes its own run of entries in that list, and the tag is assigned a copy of it, so
nothing edits the list behind the setter.

## A brace runs again when what it reads is written

In a constructor that assembles its tags, an attribute a tag sets from what the component's own attributes hold runs
again whenever one of them is written. A parent passes props after
the constructor has run (a tag makes its object with no arguments, then assigns), so this is what makes a brace show
the prop and not its default:

```gdscript
var label = "none"
var count = 0
var children = List<Panel>()

func Slot() {
    var shown = "{label} x{count}"
    <Panel title={shown} />
}
```

`slot.label = "cup"` sets the panel's title to `"cup x0"`. The compiler keeps the panel in a private
`_live_panel_7`, writes the assignment again as a function of its own, `_live_0()`, and calls it from the end of the
setter of every attribute it reads, `set_label` and `set_count`, writing those setters where the class has none
(`attributes["label"].value = value`, then the call). A local the brace reads joins it: `_live_0` makes `shown` again
before it assigns, so a local is never a stale copy. Nothing else in the constructor runs again. In a build that
swaps code (`--hot-reload`, the REPL) the compiler writes the setter of every public attribute it can follow, read or
not, and each setter runs the pieces through one `_live_written(name)`, so an edit that stops or starts reading a public
attribute keeps the class's functions and reloads as a body edit.

Only what can be followed is live: an attribute of the class, the locals the brace reads, what another object it
reaches holds, the changes of a list or dictionary it reads, and what a function of the class it calls reads. An
attribute with no written type gets the same setter as one with a type, and its setter takes the type the attribute
has, read from its default ([classes_and_files.md](classes_and_files.md#an-attribute-takes-the-type-of-its-default)):
`var order = ["red", "green"]` is a `List<String>`, `var size = Vector3(1.0, 1.0, 1.0)` a `Vector3<Float>`
and `var full = Thing.Full()` what `Full` answers, so writing it runs the pieces that read it. An `if`, `while` or `switch` that writes tags is a live block of its own
([below](#a-live-block-among-the-children)).

### A local given again

A local the brace reads joins it with every line that gives it a value before the tag: its `var`, a later
assignment at the constructor's top level, and an `if`, `while` or `switch` at the top level that assigns it. The
piece runs those lines again, in the order written, before it assigns:

```gdscript
func Slot() {
    var shown = "none"
    if count > 0 {
        shown = "{label} x{count}"
    }
    <Panel title={shown} />
}
```

`_live_0()` makes `shown`, runs the `if`, then sets the title, so `slot.count = 2` shows `"cup x2"`. An `if` that gives
several locals brings each of them along, so a brace reading one of them also makes the others the `if` gives. A line after the
tag is not part of it, as it was not when the constructor ran. A local given a value inside a block among the
children, or inside a top-level statement that also writes tags, cannot be run again on its own: it is a read the
compiler cannot follow ([below](#a-read-the-compiler-cannot-follow)).

### Another object's attribute

A brace that reads an attribute of another object, `label={item.name}` with `var item = Item()`, runs again when
that object's attribute is written, and when `item` itself is given another object. The compiler decides it over the
whole program while compiling: only the classes some live piece reads get a hidden list of the pieces
watching each object, a private `_jsx_writes` (an `Observer<String>`, which `jsx_watch_writes`, `jsx_unwatch_writes`
and `_jsx_tell` only subscribe to, unsubscribe from and notify), and the setter of each attribute read tells it the attribute's name; a class no piece reads keeps its plain setters.
The setter is the one the class writes, with the telling appended, or one the compiler writes.

The piece fills and empties that list itself: after it runs, `_live_watching_0()` reads `item` again and, when it
holds another object than last time, leaves the old one's list and joins the new one's, so a piece hears only the
object it shows. A chain is followed link by link (`item.owner.name` watches `item` for `owner` and the owner for
`name`), and so is a list entry (`items[0].name`). A function called on the object (`item.describe()`) counts as
reading every attribute of its class.
This holds wherever the component's file is read: when it is read late (a class only a test class makes) and the
object's class was already resolved, the compiler resolves that class again with its new members.

### A list a brace reads

A `List` or `Dictionary` the brace reads (`items.count()`, `items[0]`, `prices["tea"]`) is followed through its own
`subscribe`: every change of the list runs the piece again, and assigning another list moves the subscription to it,
the same way as another object above.
This holds wherever the component's file is read, a class only a test class makes (`Test(Tests)`) included.

A piece is told by the list it subscribed to and no other. The compiler follows that list over the whole program:
the attribute that holds it, the locals, parameters and answers it passes through (a public `names` read or written
from another class, `shelf.names = ["pot", "pan"]` or `shelf.names.append("cup")`, included), and any other attribute
it is stored in. Only a change made on one of those runs the piece, so an `append` on another `List<String>`
elsewhere in the program reaches no piece, and a proof across that `append` is kept. A list handed somewhere the
compiler cannot follow (stored as an item of another list or dictionary, read through a `type`, converted to
`Anything`, returned by a function used as a value) may be changed by anyone holding it, so a change of any list of
its type may run the piece, and a proof across it is undone as for any call that may write
([failure.md](failure.md#nothing-fails-silently)).

### A call reads what its function reads

A brace calling a function of the class, `title={describe()}`, reads what that function's own lines read, and what
the functions they call read, the same way as the brace's own lines. Reading an attribute the class computes, a
name with a getter and no attribute of its own (`var shown = shown_color` with `func get_shown_color(): Color`), is a
call of that getter, so the piece runs again when what the getter reads is written.

### A local is followed by what it holds

A local whose value is not a chain of attributes, and a parameter or local of a function the piece calls, is followed
by the object it holds each time the piece runs: when its line gives it a value, the piece starts listening to that
object's attributes it reads, and when the piece runs again it stops listening to all of them and listens to what its
locals hold this time. A local holding a list or dictionary is followed through what gave it its value, as the
piece reads that line too: `var drawn = panel_layers()` runs the piece again when what `panel_layers` reads is
written. The same holds for a list given among the children a tag is passed, since the block is made again with
its line, and for a block after that line reading it (`while index < drawn.count()`). So the piece runs again when one of those
objects is written, and for no other write:

```gdscript
var items = List<Item>()
var chosen = 0
var children = List<Panel>()

func Board() {
    <Panel title={name_at(chosen)} />
}

func name_at(index: Integer): String {
    var found = items[index]
    fallback found
    return found.name
}
```

`board.chosen = 1` runs the piece, and so does `board.items[1].name = "lid"` while `chosen` is 1, since `found` held
that item when the piece last ran; a write of another item's `name`, or of any other attribute, runs nothing. A local
whose value is `var held = hero.belonging_at(slot)` follows the object `belonging_at` answered. A member of what a call answers when that answer is a
number, a text or a `Boolean` (`points_left().to_string()`, `maximum_grade().maximum(1)`) reads nothing more than
the call. A local the function makes itself (`var parts = List<String>()`, `var shown = Item()`) is its own, as the
piece's other locals are. A chain through a followed local is followed link by link (`actor.position.x` listens to
`actor` for `position`, and to the object `position` holds). A link whose class the compiler cannot read is
reported as for any other object ([below](#a-read-the-compiler-cannot-follow)), and the piece then also runs again
whenever an attribute of the component is written, as it did before it was followed. The type of what a local holds is the
one written on it, or the one the compiler reads from its value: an attribute, an entry of a list, what a function of
the class or of the object's class answers, or the class it makes.

### A live piece only reads

A live piece runs again whenever what it reads is written, so it must not write itself: a brace, a block or a call
that assigns an attribute of the component (`count = count + 1`), writes through one (`item.name = "cup"`), or
changes a list or dictionary it holds (`items.append(item)`), in its own lines or in a function of the class it
calls, is refused:

```
shelf.spite:9: error: 'if shown' is live, so it runs again whenever what it reads is written, and a live piece only reads: it writes in 'count = count + 1'. Write it in a function a handler calls, and let the piece read what it wrote
```

Locals are its own, so a loop's counter and the tags it builds are not writes. A write inside a function of another
class it calls is not found yet.

### A write has run its pieces by the next line

The pieces a write reaches run inside the write, before the line after it: `slot.count = 2` followed by
`console.print(panel.title)` prints the new title, in a game, a test or a plain program alike, and so does every read
of what the pieces wrote. There is no frame to wait for and nothing to flush, and a setter's own lines and the
pieces run in the order the writes are made. Writing one attribute ten times in a row runs its pieces ten times,
except in a loop where the compiler proves no one could tell: there the pieces run once, after the loop
([optimizations.md](optimizations.md#a-setters-calls-run-once-after-a-loop-of-writes)).

### A read the compiler cannot follow

A read the compiler cannot follow while compiling makes the piece run again whenever any attribute of the component
is written, and the compiler reports where, as a note that does not stop the build:

```
slot.spite:6: note: '{pick().name}' reads 'pick().name', which the compiler cannot follow while compiling, so it runs again whenever an attribute of 'Slot' is written
```

These are: a member of what a call answers when the answer is an object (`pick().name`), a call through a function
value kept in an attribute or local, and a local given a value where it cannot be run again
([above](#a-local-given-again)). A local or parameter is followed by what it holds instead
([above](#a-local-is-followed-by-what-it-holds)). An object whose class the compiler cannot read (a `type`, a union, or a class of the
standard library other than a list or dictionary) is reported the same way, and its writes are not heard. A class of
a folder the program loads (`load "shop"`) is read like the program's own, and its writes are heard.

### An error in a live piece names its line

A live piece is the brace's or block's own lines run again, so it is read at the lines they were written on: an error
inside a `{expression}`, inside an `if`, `while` or `switch` among the children, or in a local it makes again names the
line written in the file, never a line of the generated function, and is placed in the constructor it was written in
(`(in Shelf.Shelf)`), never in the generated function's name.

### A live block among the children

An `if`, `while` or `switch` that writes tags, at the constructor's top level or among the children of a tag there,
is a live block: it is written again as a function of its own, `_live_<n>()`, which the
constructor calls in its place and which runs again whenever something it reads is written, its condition and every
line and brace inside it alike. Its tags take the place they were written in among their parent's children: each run
removes the tags the last run attached there (their `parent` becomes `null`) and puts the new run's tags in, in
order, between the children before and after the block, so the tags written after it stay where they are. At the top
level that place is in the component's own `children`; among a tag's children it is in the list the component passed
to that tag, which each run hands to it again, whole, through its `children` setter
([above](#the-children-a-tag-is-passed)).

Repeated children stay a `while` that writes tags: the fixer that turns a walk into `each`, `map` or a range
([control_flow.md](control_flow.md#while-is-the-only-loop)) leaves any loop with tags alone. A range a component reads includes both its ends: `0..count - 1` is `count`
numbers, and with a `count` of 0 it is `0..-1`, which is empty ([a range of numbers](collections.md#a-range-of-numbers)).

### A tag in a live block is matched

A tag in a live block is not made again on every run. Each tag written in the block keeps the objects its last run
made, and a run takes one back before it makes a new one:

- a tag with a `key` takes the kept object whose `key` equals its own: `===` when the class declares `key` as one
  of the program's classes, `==` for a number, a text or another value;
- a tag without one takes the kept objects in order, the first run's first object for the first tag made.

A kept object taken back keeps its own state and its own live pieces, and gets every attribute the tag writes
again; one no run takes back is dropped with the block's other leftovers. The children a tag in the block writes
are handed to it again on each run, as one list through its `children` setter, like any other attribute: a setter
that places them keeps the object's own tree, and a plain `children` attribute takes the new list. In a tree
([below](#a-tree-the-language-keeps)) a tag's children are placed under it one by one, so when the block runs again
every object the last run made first loses the children that run placed under it, each one still under it taken out
with `child.node.remove()`, before the block's own code runs, and this run's children are placed after the ones its
own constructor placed, which stay. Nothing the block writes between an `if` and a tag inside it runs a call that
changes the tree, so `if icon { <Box><Image texture={icon} /></Box> }` keeps the narrowing of `icon`.
`key` is an ordinary attribute, so a class with tags in a live block that are keyed declares it.
When two kept objects have the same `key`, the one the last run made first is taken first.

### What a run costs

A tag takes its kept object from the end of the kept list, which the run reverses when it starts, so taking one back
moves nothing; a keyed tag looks from the object the last run made first and stops at the first one whose `key`
equals its own, so rows that keep their order are matched one by one. The last run's tags leave the parent's
children as before, from the first one on, each unlinked (`parent` set to `null`) right before it is taken out, so a
component subscribed to its own `children` hears the same changes in the same order.

### A brace among the children

A brace among a tag's children, `{rows()}` or `{chosen}`, is live the same way when it reads something that can be
written: it runs again as a whole, and what it answers replaces what it attached last time, in its place, the tags it
made taken back from its last run ([below](#a-tag-made-while-a-piece-runs-is-taken-back)). A call returning tags,
`{rows()}`, is live for what its function reads
directly; the tags it returns keep their own live braces, so a write one of them reads runs that tag's piece, not
the call. A `List` it answers is attached entry by entry.

### A tag made while a piece runs is taken back

While a brace or a live block runs, every tag it makes takes back an object it made on its last run, wherever the tag
is written: in the block itself, in a function the brace calls, or in a function that one calls, at any depth. So
`{rows()}` does not make its rows again each time it runs; each row keeps its state, and the work it did when it was
made, its constructor and everything below it, is not done again:

```gdscript
var names = ["a", "b"]
var children = List<Panel>()

func Board() {
    <Panel>
        {rows()}
    </Panel>
}

func rows(): List<Row> {
    return names.map(row_of)
}

func row_of(name: String): Row {
    return <Row key={name} title={name} />
}
```

`board.names = ["c", "a", "b"]` runs the brace again: the rows `a` and `b` are the objects they were, with what was
clicked on them, now after a new `c`. A tag takes back an object of its own class that the same tag made on the same
piece's last run:

- a tag with a `key` takes the one whose `key` equals its own, compared as in a live block
  ([above](#a-tag-in-a-live-block-is-matched));
- a tag without one takes them by position and depth: the first object the tag made on the last run under the same
  parent for the first one it makes now, and so on. The parent is the object whose tag is being filled around it (a
  tag made while another tag's children are built), or none at the top of the run, so a row taken back by its `key`
  takes back its own children, wherever the row moved.

A new object is made only when none matches, and an object no tag takes back is dropped with the rest of the last
run. A taken-back object gets every attribute its tag writes again, its children included, as on any run; nothing
else of it is made again. In a tree ([below](#a-tree-the-language-keeps)) the children its tag placed under it on the
last run are taken out first, and those of this run are placed after the ones its constructor placed. The same
function called where no piece is running makes new objects, as written: only a piece that runs again has a last run
to take from. Two tags are never one object, even of one class, as in a live
block. Each component keeps what each of its pieces made, so two components, or two braces calling the same function,
never take each other's objects.

The compiler writes it as plain code: a tag in a function first asks `Spite.Taking`, the one object that knows which
piece is running, then looks through the objects its tag made on that piece's last run, kept in a private
`_taken_<tag>` of the object whose function holds the tag (a `Spite.Taken<Row>`, made the first time a piece runs it).
A brace or live block tells `Spite.Taking` when it starts and when it ends. Both are classes of the standard library
(`common/spite/taking.spite` and `taken.spite`), read the first time a program needs them like any library class; the
compiler writes only the members that vary with the component, `var _taking = Taking()` among the variables holding
singletons and one `_taken_<tag>` per tag, where and as the formatter would write them.

### A reload runs the pieces again

In a `--hot-reload` or `--repl` build, every attribute a tag sets in an assembly, every brace among its children and
every `if`, `while` or `switch` among them that writes tags is a live piece, even one that reads nothing that can be
written, and each component that holds pieces runs all of them once more after every reload that swaps code in. So saving `width={60}` over `width={30}` resizes the running objects in place: no restart, no
other state lost, and a tag in a live block is matched by `key` or position as on any run. The component hears the
reload through `Reload().rebuilt`'s `subscribe`, which never keeps it alive, so a component that is let go leaves
nothing behind. A reload never lands inside a piece: the pieces hold no check point, so a piece that is running
finishes before the next reload swaps code in and runs the pieces again. Function bodies reload as before. Such a build names a tag's local by its path, not its line: a tag at
the top of the constructor by its count among the tags of its name there (`panel_tag_1`, `panel_tag_2`), a tag inside
another by the name of the one it sits in and its count among the tags of its name there
(`panel_tag_2_caption_1`), so moving a tag to another line changes nothing the objects hold, and adding a tag changes
the names of no tag but the later ones of the same name beside it. Other builds make none of this.

### A reload that changes the tags

In a `--hot-reload` or `--repl` build, a reload may add, remove, move or wrap the tags of a constructor that
assembles: one whose statements, from its first tag on, are tags, braces, blocks that write tags, `var`s, and
assignments to those `var`s, and which declares no `var` before its first tag but in the statements right before
it (`var facing = ...` and then the tags: those `var`s run again with the tags). What else comes before the first
tag (a `load`, a call that fills attributes) runs once, when the object is made. Each running component of the class is
assembled again, once, right after the reload: its own children are taken out, and the constructor's statements from
its first tag on run again in order, each tag taking back the object the same tag (by its
[path](#a-reload-runs-the-pieces-again)) made last time, with its own state, and writing every attribute again; a tag
no earlier run wrote makes a new object, and an object no tag takes back any more stays out of the tree. A tag in a
live block is matched by `key` or position as on any run. So wrapping a chat in a container, adding a caption or
removing a field shows at once and keeps what the other tags hold:

```gdscript
func Login() {
    <Theme.Caption text="ACCOUNT" />
    <Ui.Container>
        <Theme.Field value={_account} />
    </Ui.Container>
}
```

saved as

```gdscript
func Login() {
    <Theme.Caption text="WELCOME" />
    <Theme.Caption text="ACCOUNT" />
    <Ui.Container>
        <Theme.Field value={_account} />
    </Ui.Container>
}
```

keeps the running field, with what was typed into it, and shows the new caption first. The first caption takes back
the object the first caption made, so it now reads `WELCOME`, and the second one is made. Children a parent handed
the component (through its `children`) are handed again only when the parent is assembled again. The children a
constructor writes inside a wrapper's tag are not taken back by its assembly: the wrapper's brace makes them
([below](#children-made-where-the-brace-is)), each time it runs, so a reload builds and checks them as any other
build does, and the brace takes back the objects it made there last time
([below](#a-reload-keeps-the-passed-children)). A constructor that
does anything else after its first tag (calls a function, writes an attribute) keeps the refusal: a reload that changes its tags changes
the component's hidden `_live_` attributes and is refused as a change of attributes it cannot make
([repl.md](repl.md#what-a-reload-can-change)).

## Statements among the children

Inside a tag a constructor assembles, a line among the children that starts with `if`, `while`, `switch` or `var` is
a statement, written as anywhere else, and the tags it writes are children passed to the tag around it, never to the
block, gathered in their place in the one list that tag is handed. So a
child shown only sometimes is an `if`, and a child per entry is a `while`:

```gdscript
func Inventory() {
    <Panel title="Inventory">
        var used = items.count()
        <Note content="{used} of {capacity}" />
        if has_choice {
            <Note content="chosen" />
        }
        var index = 0
        while index < items.count() {
            var item = items[index]
            <Note content={item.name} />
            index = index + 1
        }
    </Panel>
}
```

The statement runs where it is written, between the children before and after it, so `used` is counted before the
note that shows it is built. A text that starts its own line with one of those four words followed by a space is read
as that statement; put such a text in an attribute, `content="if ..."`. A tag that a constructor does not assemble
(one after `return` or `var name =`) builds its `children` as one list, so a statement there is refused: build the
list in a local and hand it as `children={list}`.

## A choice inside a choice

Wherever tags are placed, an `if`/`else` may sit directly inside a branch of another `if`/`else` when its branches
place tags, so a themed button that may also be disabled is written as the two choices it is. Everywhere else that
nesting is an error ([control_flow.md](control_flow.md#if)). The inner `if`/`else` places tags when a tag stands on
its own line, is given to a `var` or is returned anywhere inside one of its branches, at any depth; that holds at a
constructor's top level, among a tag's children, among the children a wrapper is passed, and in a function returning
a tag. An inner `if`/`else` that only chooses a value, even right before a tag, is the error as before: name the
choice in a function.

```gdscript title=choice_inside_a_choice/choice_inside_a_choice.spite entry
var console = Console()

func ChoiceInsideAChoice() {
    var button = ThemedButton()
    show(button)
    button.disabled = true
    show(button)
    button.themed = false
    show(button)
}

func show(button: ThemedButton) {
    var labels = button.node.find(Label)
    var label = labels[0]
    crash label
    console.print(label.text)
}
```
```gdscript title=choice_inside_a_choice/themed_button.spite
var node = Node(this)
var themed = true
var disabled = false

func ThemedButton() {
    if themed {
        if disabled {
            <Label text="themed, greyed" />
        } else {
            <Label text="themed" />
        }
    } else {
        <Label text="plain" />
    }
}
```
```gdscript title=choice_inside_a_choice/label.spite
var node = Node(this)
var text = ""
```
```output
themed
themed, greyed
plain
```

In a constructor that assembles, the outer `if` and everything inside it are one live block
([above](#a-live-block-among-the-children)): writing what any of its conditions reads runs it again, and it shows the
branches that hold now. Each tag is its own object ([above](#a-tag-in-a-live-block-is-matched)): a run that stays in
a branch takes back the objects its tags made last time, with their state, and a run that leaves it drops them;
coming back makes new ones. Two tags in two branches are never one object, even of one class.

## Children

A tag's children are set, not added, wherever the tag stands. The tag is made first and its attributes set, then
each child is built the same way, in the order written (a child's own children before the next child), and once all
of them are built they are assigned to `children` as one list literal in the order written, `view_3.children = [text_4, health_bar_5, badge_6]`, always a list, even for one child.
It is an ordinary assignment, so it goes through `set_children` when the class declares one, and the list
takes its element type from the attribute it is assigned to: with `var children = List<Component>()`, `Component` a
`type`, every child is checked against `Component` when the program is built, and a child that does not fit is the
ordinary error. A class that takes no children declares no `children`, so a tag of it holding children is the
ordinary error at the tag's line: `a Label has no attribute or function 'children'`. Spite declares `children` on no
class; the library a tag's class comes from does.

## An expression as a child

`{expression}` between tags is one child, one entry of the list, in its place among the nested tags. A name
goes in as it is; any other expression is held in a local first, named for the function it calls
(`badge_6` for `badge()`), since a call is never an argument. A child shown only sometimes is built into a
list with an `if` and handed as the attribute, below.

A whole list is not a child: hand it as the `children` attribute, `<View children={buttons} />`, which is the same
assignment. A tag that sets `children` and holds children too is refused, and so is a child the compiler can see is a
`List` or a `Boolean` (there is no `condition && <Tag />`). It reads that from what the file declares, since it builds
the statements before any name is resolved: a literal, a comparison, a parameter, a local or attribute with a
declared type or a value it can read, and a call of a function of the same class. A list it cannot see is never
silent when the element type is a class or a `type`, since a list does not fit it: `'List<...>' does not fit
type 'Component': it has no function 'describe'`.

## A number given to a prop

A number written as a prop's whole value, `<Sword attack_speed={1.2} />`, needs no named attribute: the prop's name
says what the number means ([values_and_types.md](values_and_types.md#named-numbers)). A `key={146}` is a prop
too, and a `--hot-reload` build judges every prop as the plain build does. Inside an expression,
`width={146 * scale}`, the number still needs its name.

## Text between tags

A body of text and no tag, `<Text>Face</Text>`, is one `String` child: the text is one text literal with its
`{holes}` in it, and the tag's children are that one text, `text_4.children = ["Face"]`. Its spaces and line breaks
are each one space and it is trimmed at both ends, so `<Label>{count} items</Label>` assigns `["{count} items"]`, and
each hole follows the rules of any hole: it shows through its `to_string`, and a value with none is refused at its
line. A body of `{expressions}` alone, with no text beside them, is one `String` child too when every hole is
text, a number or a `Boolean` (`<Ui.Text>{name}</Ui.Text>`, `<Ui.Text>{first}{last}</Ui.Text>`), live and under hot
reload alike; a hole holding a piece of the tree, or a value the compiler cannot tell is text there, keeps the rule
above: each is one child. The tag's `children` must take a `String`; one that does not is refused at the tag:

```diagnostic
'<View>' holds only text, which is one String child, and its 'children' holds 'Component', which a String does not fit: give 'View' children that take a String, or put the text in an attribute, as in 'content="..."'
```

Text beside nested tags is the `content` attribute, as before: the run of text between two tags is assigned to
`content`. A `{` or `<` cannot be written in text; put such text in an attribute, `content="a < b"`.

## A lowercase tag calls a function

`<health_bar filled={health} missing={missing} />` calls `health_bar` of the same class, written in the same
file. The attributes are matched to its parameters by name and passed in the order it declares them:
`health_bar(health, missing)`. So a function's parameters are its tag's props: `func weapon(grade: Integer)`
is used as `<weapon grade={1} />`, and each value goes into its parameter with every conversion a value has there, as it
would in the hand-written call (`grade="3"` gives an `Integer`, `tint="#ff8000"` a `Color`, `rarity='rare'` an enum value,
a bare `shiny` a `true`). Its answer is held in a local and is one child like any other.

A lowercase tag takes no children: nested tags or `{expression}` children inside it are refused, so a component
written as a function stays simple and builds what it holds itself. A parameter named `children` is an ordinary one,
given as `children={parts}`.

## Generated names

A generated local is named for its tag in snake case and the line it starts on: `window_2`, `view_3`, `health_bar_5`.
A second one with the same name in the function adds a count, `view_3_2`. The list a tag is handed when a child is a statement
or a brace is named for the tag, `panel_6_passed`, and the list a component keeps for a live piece among a tag's
children `_live_passed_panel_6`, handed by `_live_hand_<n>()`. So a crash report reads like the code.

## A tree the language keeps

A class joins a tree by declaring `var node = Node(this)`: the node is handed the object that holds it. `Node` is
generic in the type every object of its tree is, and a program writes none: the compiler gives every `Node(this)`
written without one the same type, `Spite.Tree.Placed` (`type Placed { node: Spite.Node<Placed> }`, a type of the standard library's
`common/spite/tree.spite` which every class declaring such a node fits), so any of them can be placed under any other. A library that builds its own tree names
its type, `Node<Slop.Component>(this)`, and its classes are a tree of that type. The language only asks that a class
whose tags are placed in a tree has a `node`. Nothing else has a `node`: a class that does not declare it
keeps `parent` and `children` as above, and a `Node` of the program's own is not this one. In a class that declares
it, every tag is placed through `node`, so the classes its tags name declare `node` too (one that does not is the
ordinary error, `... has no attribute or function 'node'`, at the tag's line):

- a top-level tag of the constructor is placed under the component, `node.append(child)`, in the order written, and
  a tag inside another tag under that tag's object, `holder.node.append(child)`, once the child is whole; nothing is
  passed through `children`;
- a live block's tags are put in with `holder.node.insert(child, at)`, and each run takes the last run's tags out with
  `holder.node.remove_children(at, count)`; every object the last run made loses the children that run placed under it the same way
  when the run starts, before the block's own code, and keeps the ones its constructor placed.

`Node` is a class of the standard library written in plain Spite, and these are ordinary calls: the same tree
can be built by hand, for a test or a layout box, with `append`, `insert`, `remove` and `remove_children`. Every lookup answers the objects
themselves, never their nodes, so `===` compares one identity. A lookup takes a class or a `type` (its parameter is the
union `Node.Wanted` of `Class` and `Type`), is compiled for the one written at the call, and answers it
([A class or a type in one parameter](reflection.md#a-class-or-a-type-in-one-parameter),
[A list of the class compared](reflection.md#a-list-of-the-class-compared)):

| Member | Answers |
|---|---|
| `parent` | the object above, `null` at the root |
| `children` | the objects directly below, in order |
| `root` | the topmost object |
| `closest(Kind)` | the nearest object above that is a `Kind`, starting at the parent, or `null` |
| `parents(Kind)` | every object above that is a `Kind`, nearest first |
| `children_of(Kind)` | the direct children that are a `Kind` |
| `find(Kind)` | every object below that is a `Kind`, in tree order (depth first, children in order) |
| `find_first(Kind)` | the first of those, or `null` |
| `find_key(key)` | the first object below whose `key` is that text, or `null` |
| `index` | its place among its parent's children, `null` at the root |
| `siblings` | its parent's other children |
| `next`, `previous` | the sibling after or before it, or `null` |
| `contains(other)` | whether `other` is below it |
| `inside_tree` | whether it has a parent or children |
| `append(child)`, `insert(child, index)`, `remove()` | write the tree by hand, as tags do; a child placed elsewhere is moved |
| `remove_children(start, count)` | takes out up to `count` children from `start` on (a `start` below 0 is the first child), each with its `remove()` |

Placing an object under itself or under one below it halts. What a member answers when no class or type was asked
for is the tree's type, `Spite.Tree.Placed` for a program's tree, narrowed like any value typed by a `type`.

```gdscript title=tree_by_node/tree_by_node.spite entry
var node = Node(this)

func TreeByNode() {
    <Camera>
        <Gun />
    </Camera>
    var guns = node.find(Gun)
    var gun = guns[0]
    crash gun
    gun.aim()
}
```
```gdscript title=tree_by_node/camera.spite
var node = Node(this)
var zoom = 2
```
```gdscript title=tree_by_node/gun.spite
var console = Console()

var node = Node(this)

func aim() {
    var camera = node.closest(Camera)
    console.print("zoom", camera.zoom)
}
```
```output
zoom 2
```

`TreeByNode()` is built exactly as

```gdscript
func TreeByNode() {
    var camera_8 = Camera()
    var gun_9 = Gun()
    camera_8.node.append(gun_9)
    node.append(camera_8)
    ...
}
```

### Children made where the brace is

A component places what is written inside its tag where it writes `{children}`, and in a tree those children are made
there, not where they are written: each is made, joins the tree and gets its own children at the brace, so its
`parent` is the object of the tag holding the brace. `children` is not declared anywhere; the compiler writes what
receives them.

```gdscript title=passed_where_placed/passed_where_placed.spite entry
var node = Node(this)
var glow = 1

func PassedWherePlaced() {
    <Orbit>
        <Bloom intensity={glow} />
    </Orbit>
    report()
    glow = 3
    report()
}

func report() {
    var blooms = node.find(Bloom)
    var bloom = blooms[0]
    crash bloom
    bloom.show()
}
```
```gdscript title=passed_where_placed/orbit.spite
var node = Node(this)

func Orbit() {
    <Camera>
        {children}
    </Camera>
}
```
```gdscript title=passed_where_placed/camera.spite
var node = Node(this)
var zoom = 2
```
```gdscript title=passed_where_placed/bloom.spite
var console = Console()

var node = Node(this)
var intensity = 0

func show() {
    var camera = node.closest(Camera)
    console.print("intensity", intensity, "zoom", camera.zoom)
}
```
```output
intensity 1 zoom 2
intensity 3 zoom 2
```

- **What the compiler writes.** In a class that keeps a node and writes `{children}` (and declares nothing named
  `children`), the brace reads `_children_passed`, a `Function<Orbit, Spite.Tree.Placed, Spite.Tree.Placed?, List<Spite.Tree.Placed>>?` the compiler adds with the
  setter `set_children` that writes it. The tag `<Orbit>` is built as `orbit_9.children = _children_of_orbit_9`,
  where `_children_of_orbit_9(given_to: Orbit, placed_under, placed_before)` is a function of the component that
  writes the tag: it makes the
  children as they are written, gathers the top-level ones in a list of the tree's type and answers it, and the brace calls it
  with its own object, the object it places them under and the one they follow. Props keep the writer's scope: `intensity={glow}` reads the writer's `glow`, and runs again
  when `glow` is written, on every object made from that tag, by every brace, until its brace drops it. A local of
  the constructor the children read is given again inside the function, as a live piece gives it.
- **What the brace does.** A brace whose value is a function value (an attribute, parameter or local declared
  `Function<...>`) calls it and places each object it answers in its place, under the brace's tag, entry by entry.
  When it is declared `?`, it does so only while it holds one.
- **The brace decides how many.** A brace never reached makes nothing; one in a live `if` or `while` makes them each
  time the block places its tags and drops them with it; two braces make two sets, as two tags written there would.
  The children are handed over after the wrapper's constructor ran, so the brace runs again then, as any brace
  reading an attribute does.
- **A block among them.** An `if`, `while` or `switch` written among the passed children at their top level is
  run by the function, and when what it reads is written it runs again in its place in every set made so far: its
  tags are matched to the objects that set's last run made, by `key` or position, as in a live block
  ([below](#a-tag-in-a-block-among-passed-children-is-matched)), the objects no tag takes back leave the tree, and the
  run's objects go where the block's stood, between the children written before and after it, while the other
  children of the set keep their objects and their state. A `var` written among the passed children before it is
  a local the block reads ([below](#a-local-among-the-passed-children)). The compiler keeps, for each
  set, the wrapper it was made for, the object it is placed under and the objects it holds; a set whose brace
  dropped it is forgotten on the next run. A live brace among them, `{rows()}`, is run the same way: when what it
  reads is written, the objects it answered last leave each set and the new ones take their place, and the rest of
  the set keeps its objects. A set in which the block made nothing is found from the object its brace placed it
  after; when that object leaves the tree (another live block in the wrapper dropped it), the set is forgotten and
  the block's next objects are not placed.
- **A live block inside a passed tag** (`<Shelf>` with an `if` among its children, inside `<Orbit>`) runs again for
  every `Shelf` made from that tag, by every brace, each with its own place among its own children.
- **A class that writes no `{children}`** takes the children written inside its tag directly under itself, as above.
- **Placement is proven through the brace.** `{children}` inside `<Camera>` places every child passed to an `Orbit`
  under a `Camera`, so `node.closest(Camera)` in `Bloom` is a `Camera` ([below](#placement-is-proven-while-compiling)),
  and an `Orbit` whose brace has no `Camera` above it is the usual error at the tag that places it. A brace inside
  another wrapper's tag passes them on, and the proof follows them there. It stays a `Camera?` when the brace is
  inside a live block, or when the children are made again because the tag stands in a live block or a block among
  them reads what is written.

### A local given inside a block is kept for the children

A passed child may read a local given inside a block, a loop's counter or a local declared in an `if` or `while`:
its value is kept when the tag runs, for the object that tag made, and the function that makes the children reads it
back when a brace of that object calls it. So each `Orbit` below gets the `index` it was written with, however late
or however often its brace makes its children:

```gdscript title=kept_for_the_children/kept_for_the_children.spite entry
var console = Console()

var node = Node(this)

func KeptForTheChildren() {
    var index = 0
    while index < 2 {
        <Orbit>
            <Note number={index} />
        </Orbit>
        index = index + 1
    }
    var notes = node.find(Note)
    var first = notes[0]
    var last = notes[1]
    crash first and last
    console.print(first.number, last.number)
}
```
```gdscript title=kept_for_the_children/orbit.spite
var node = Node(this)

func Orbit() {
    <Camera>
        {children}
    </Camera>
}
```
```gdscript title=kept_for_the_children/camera.spite
var node = Node(this)
```
```gdscript title=kept_for_the_children/note.spite
var node = Node(this)
var number = 0
```
```output
0 1
```

The values are kept in lists of the writer, one per local (`_given_orbit_11_index`), beside the objects they were
kept for (`_given_orbit_11`); an entry whose object has left the tree goes the next time the tag runs. The local's
type is read from its declaration, so one whose value says nothing of its type (`var item = items[index]`) needs it
written (`var item: Item = items[index]`), or it is refused at the tag: `the children of '<Orbit>' are made where its
brace places them, and they read 'item', a local given inside a block, which is kept for them only when its
declaration says its type: write it, as 'var item: Item = ...', or keep it in an attribute of 'Game'`.

### A tag in a block among passed children is matched

A tag in an `if`, `while` or `switch` among a wrapper's passed children is matched like a tag in a live block
([above](#a-tag-in-a-live-block-is-matched)): when the block runs again, each of its tags takes back the object it
made in that set's last run, the one with the same `key`, or the next one in order, so a kept object keeps its own
state and gets every attribute the tag writes again. Each set keeps its own objects: two braces, or two wrappers made
from one tag, never take each other's. An object no tag takes back leaves the tree.

```gdscript title=matched_among_passed/matched_among_passed.spite entry
var console = Console()

var node = Node(this)
var shown = true
var size = 2

func MatchedAmongPassed() {
    <Orbit>
        if shown {
            <Bloom />
        }
        var index = 0
        while index < size {
            <Bloom key="row {index}" />
            index = index + 1
        }
    </Orbit>
    var before = node.find(Bloom)
    var lit = before[0]
    var second = before[2]
    crash lit and second
    lit.intensity = 5
    size = 3
    var after = node.find(Bloom)
    var kept = after[0]
    var still = after[2]
    crash kept and still
    var total = after.count()
    console.print(kept === lit, kept.intensity, still === second, total)
    shown = false
    size = 1
    var fewer = node.find(Bloom)
    var first = fewer[0]
    crash first
    var left = fewer.count()
    console.print(first.key, left)
}
```
```gdscript title=matched_among_passed/orbit.spite
var node = Node(this)

func Orbit() {
    <Camera>
        {children}
    </Camera>
}
```
```gdscript title=matched_among_passed/camera.spite
var node = Node(this)
```
```gdscript title=matched_among_passed/bloom.spite
var node = Node(this)
var key = ""
var intensity = 0
```
```output
true 5 true 4
row 0 1
```

The objects are kept per tag and per set in lists of the writer (`_set_helds_bloom_9` for the `<Bloom />` on line
9), beside the set's wrapper, and a set whose brace dropped it forgets them on the next run.

### A reload keeps the passed children

In a `--hot-reload` or `--repl` build, a reload makes the wrapper's brace run again (the writer's reload hands its
children again, the wrapper's runs its brace again, an assembly runs both), and each tag among the passed children
takes back the object it made last time in the same set instead of making a new one: a tag at the top of the
children takes back the object it made for the same place (the object the brace put under it, taken out by the
brace's new run), a tag inside another takes back the one it made inside the object its holder took back. So a
stateful child keeps its state across reloads of the writer and of the wrapper, as a tag the constructor writes
directly does, and gets every attribute the tag writes again; a tag no earlier run made makes a new object. Before
an assembly runs a wrapper again, the children each of its braces placed are taken out of the tags that are taken
back, so a wrapper assembled again holds its children once. Tags in a block among the passed children are matched
as [above](#a-tag-in-a-block-among-passed-children-is-matched). Other builds make each passed tag once per run of
the brace, as before.

### A local among the passed children

A `var` written among a wrapper's passed children, at their top level, is a local of the children written after it:
a block among them reads it, on its first run and on every run again, as a block among a plain tag's children does.
Each run gives it again from what is written, its `var` and the assignments to it among the children before the
block, so a counter starts again from `0` each time the block runs.

```gdscript title=local_among_passed/local_among_passed.spite entry
var console = Console()

var node = Node(this)
var size = 2

func LocalAmongPassed() {
    <Orbit>
        var line = 0
        while line < size {
            <Bloom intensity={line} />
            line = line + 1
        }
    </Orbit>
    size = 3
    var blooms = node.find(Bloom)
    var last = blooms[2]
    crash last
    var count = blooms.count()
    console.print(count, last.intensity)
}
```
```gdscript title=local_among_passed/orbit.spite
var node = Node(this)

func Orbit() {
    <Camera>
        {children}
    </Camera>
}
```
```gdscript title=local_among_passed/camera.spite
var node = Node(this)
```
```gdscript title=local_among_passed/bloom.spite
var node = Node(this)
var intensity = 0
```
```output
3 2
```

### A lookup read by a live piece runs again

A live piece that reads a lookup, `node.find(Lamp)`, `node.children` or `node.closest(Camera)` alike, runs again
whenever the tree changes where the lookup can see it: when an object is placed or taken out anywhere below the node,
and when the node itself, or one above it, is moved. The piece listens to the node it reads, as it listens to a
list it reads ([A list a brace reads](#a-list-a-brace-reads)), from the end of the constructor on, so no
`on_enter_tree` bookkeeping is written for it.
A node no piece listens to tells no one, and what it would tell with is left out of the program
([optimizations.md](optimizations.md#an-observer-nothing-subscribes-to-is-never-told)).

```gdscript title=live_lookup/live_lookup.spite entry
func LiveLookup() {
    var shelf = Shelf()
    shelf.report()
    var added = Lamp()
    shelf.node.append(added)
    shelf.report()
}
```
```gdscript title=live_lookup/shelf.spite
var console = Console()

var node = Node(this)

func Shelf() {
    <Lamp />
    var lamps = node.find(Lamp)
    var shown = lamps.count()
    <Label count={shown} />
}

func report() {
    var label = node.find_first(Label)
    crash label
    console.print("lamps", label.count)
}
```
```gdscript title=live_lookup/lamp.spite
var node = Node(this)
```
```gdscript title=live_lookup/label.spite
var node = Node(this)
var count = 0
```
```output
lamps 1
lamps 2
```

### Placement is proven while compiling

Tags are written down, so the compiler knows where each object they make is placed. Where every tag that places a
class has the class asked for above it, at every step up to the top, `node.closest(Kind)` read by that class (on
its own `node`, or on the `node` of another object of that class) is a `Kind` proven present: it is read as a `Kind`,
with no check, and a `crash`, `fallback` or `if` on it is the usual "already proven" error. Above, `Gun` is only ever
placed inside a `Camera`, so `camera.zoom` needs no check.

The steps follow the tags as written, not every tag of a class. From the tag that places the class, the next step
is the tag that places the object holding that tag when both sit in the same function, and only then the tags that
place the class holding the tag: `<Transform><Body /></Transform>` in `Arena` goes up through that `Transform` to
the tags placing `Arena`, so a `Transform` that `Lamp` places outside any `World` says nothing about `Body`.

A tag that places the class where the class asked for can never be above it is a compile error at that tag: the
object holding the tag is placed by no tag, or made by code, so it is a root with nothing above it:

```
'Gun' is placed here with no Camera above it, and Gun.aim reads node.closest(Camera)
```

The answer stays a `Kind?`, narrowed like any other, where a placement is known only while the program runs:

- the class, or one above it, is also made by code, placed by hand (`append` or `insert` written in the program,
  or handed a value typed by a `type` or a union), taken out by hand (`remove()`), or placed by a live block, which
  takes its tags out again;
- the lookup is read while the object, or one it is placed under on the way to the class asked for, is made: in its
  constructor, its defaults, or any function they can reach, another object's function, a function value or a
  member of a `type` included (`Gun()` calling `sight.aim(this)`, which reads `gun.node.closest(Camera)`), before
  its tag places it. The same function called once the tag has placed the object, from the program's constructor
  after the tags, is proven.

A proven lookup is still tested where it is read (a folded one at each parent step), so a proof that turned out
wrong is never a read through `null`: the program stops naming the lookup,

```
spite: 'node.closest(Camera)' was proven present by where its class is placed, but it found nothing there: the object was read before its tag placed it, at <file>:<line> in <function>
```

A proven `closest(Kind)` whose `Kind` is the same number of parents up from every place the class is put, through a
wrapper's brace too, reads that many parents instead of walking: above, `Gun` reads its parent for its
`Camera` ([optimizations.md](optimizations.md#a-lookup-at-one-distance-reads-its-parents)).

## Positions

Every generated statement carries the line of the tag, attribute or child it came from, so an error, a crash report and
`spite.frame` point at that line: an attribute on a line of its own is
reported at its own line, whether it is set through a setter or passed to a lowercase tag's function, and only what is
about the tag as a whole (an unknown tag, a parameter left out) is reported at the tag's line. A call written by hand
over several lines does the same: an error about one argument names that argument's line. A live piece keeps those
lines too ([above](#an-error-in-a-live-piece-names-its-line)).

## How it is written

The formatter writes tags in one style, as it writes everything else: a tag and its attributes on one line when they
fit in 120 columns, otherwise one attribute per line with the closing `>` or `/>` on its own line; each child on its
own line one level deeper; text with its holes on one line, and a tag holding only text on the tag's line when it
fits (`<Label>{count} items</Label>`); a tag with no children self-closing, with one space before `/>` on its line
(`<Ui.Image />`) and none before an opening tag's `>` (`<Ui.Text>`), whichever way it was written; `name="text"` and
`name='value'` without braces. A file that holds tags is rewritten by the fixes found while reading it, and by those
found after building in every function that reads the same as written: the file is read again from its text, that
function takes the fix and the tags elsewhere stay tags. A function that holds tags is built from them, so a fix
found after building inside it is told as an error instead, except the ones below.

### A loop a member template replaces is rewritten in a file that holds tags

A `while` that only walks a list for what a member template does in one line
([collections](collections.md#member-templates-loops-you-do-not-write)) is rewritten in a file that holds tags too,
and so is a file whose attributes a live piece watches ([above](#another-objects-attribute)). The compiler writes the
rewrite into the file as it is written, tags and all, not into the code it builds the tags into. When the list that
loop filled is then only returned, that local goes as well, so `var shown = ready.map_with_index(shortcut_of)` followed
by `return shown` becomes `return ready.map_with_index(shortcut_of)`, as it does in any other file.

An attribute nothing reads, which making does nothing, is removed from a file that holds tags the same way, from the
file as it is written (`fixed: the attribute 'spare' was never read, and making it does nothing; removed it`). One that
code still writes stays the error, since those writes sit in the code the tags were built into.

## What the compiler refuses

```
'<health_bar>' calls 'health_bar', and this class declares no 'health_bar': declare it, or name a class to make an object
'<health_bar>' sets 'colour', and 'health_bar' has no parameter 'colour': it takes filled, missing
'<health_bar>' leaves out 'missing', a parameter of 'health_bar': set it on the tag, as in 'missing={value}'
'<health_bar>' holds children, and a lowercase tag calls 'health_bar', which takes none: build them inside 'health_bar', or name a class whose 'children' takes them
'<View>' sets 'children' and holds children: give them one way, as nested tags or as 'children={list}'
'{buttons}' is a list, and a child is one entry of the children list: hand the whole list as 'children={buttons}' on '<View>', with no nested children
'{is_open}' is a Boolean, and a child is one entry of the children list: there is no 'condition && <Tag/>', so build the list with an 'if' and hand it as 'children={list}'
a tag stands only after 'return' or 'var name =', which it is built before: build it into a local there and pass the local
'<Note>' stands on its own line in 'show', and only a constructor that takes no arguments attaches a tag written there: write it in 'Inventory()', or after 'return' or 'var name ='
the children of '<Orbit>' are made where its brace places them, and they read 'item', a local given inside a block, which is kept for them only when its declaration says its type: write it, as 'var item: Item = ...', or keep it in an attribute of 'Game'
'<View>' holds the statement 'if shown \{' among its children, and only a tag a constructor that takes no arguments assembles holds statements: build its children in a local list and hand it as 'children=\{list}'
```
