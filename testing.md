# Testing

A test is a function that crashes. Its name is `test` or starts with `test_`, it takes nothing, and `crash` is the
assertion: when a test is wrong, it halts with the file and line and the value of every part of its condition
(`pieces.count()=3`, [failure.md](failure.md#what-a-crash-reports)), which is everything needed to fix it. There is no `expect`, no
matcher and nothing to register.

```gdscript
func test_append_and_prepend_keep_order() {
    var numbers = [2, 3]
    numbers.append(4)
    numbers.prepend(1)
    crash numbers.count() == 4
    crash numbers[0] == 1
    crash numbers.last() == 4
}
```

## A number a test expects

A number a test compares in its `crash` is the answer it expects, so it stands as written: `crash boxes.count() ==
1001` inside a `test` or `test_...` function needs no named attribute
([style.md](style.md#a-number-gets-a-name)). Only there: the same number elsewhere in the test (`var wanted =
1001`), or the same `crash` in a function that is not a test, still asks for a name.

```gdscript
func test_a_thousand_and_one_is_counted() {
    var thousand = 1000
    var counted = thousand + 1
    crash counted == 1001
    crash counted > 999
}
```

## A test program runs `Test`

A project keeps one entry point, and its tests are a program of their own beside it that `load`s the project. The
tests sit in classes of a folder, and the entry runs them with the library's `Test` class:
`Test(folder)` takes the folder's class, a `Class`, and `run()` runs every test in it. A folder's class is named
alone (`Test(Checks)`) or by its dotted path (`Test(Shop.Tools)`, which runs only what is in `Shop.Tools` and below). When
the tests load a project, the project's own entry class is never constructed, so loading a program to test it does
not run it.

```gdscript title=test_package/checks/text_tests.spite
func test_trim_removes_the_spaces_around_text() {
    var trimmed = "  spite  ".trim()
    crash trimmed == "spite"
}

func test_split_keeps_empty_pieces() {
    var pieces = "a,,b".split(",")
    crash pieces.count() == 3
}
```
```gdscript title=test_package/test_package.spite entry
func TestPackage() {
    var tester = Test(Checks)
    tester.run()
}
```
```output
pass TestPackage.Checks.TextTests.test_trim_removes_the_spaces_around_text
pass TestPackage.Checks.TextTests.test_split_keeps_empty_pieces
2 tests, 2 passed, 0 failed
```

`run()` walks the classes nested in that class, then those nested in them, recursively, and in each class every function named
`test` or `test_...`, in the order they are declared. The name must be exactly `test` or start with `test_`:
`testing_is_not_a_test` is not run. Keep tests out of the program's entry class: reflection sees no functions
there, so a test written in it is never found. Put them in classes of a folder of their own. For each test it **builds the class with its constructor**, so
a class's constructor is the setup its tests share: whatever it makes, each test starts from it. Then it calls the
test. A test program is never part of the program it tests, so tests take no room in what a hot reload rebuilds.

```gdscript title=test_setup/bank/account.spite
var balance = 0

func deposit(amount: Integer) {
    balance = balance + amount
}

func withdraw(amount: Integer) {
    balance = balance - amount
}
```
```gdscript title=test_setup/bank/account_tests.spite
var account = Account()

func AccountTests() {
    account.deposit(100)
}

func test_withdraws() {
    account.withdraw(30)
    crash account.balance == 70
}

func test_starts_from_its_own_setup() {
    crash account.balance == 100
}
```
```gdscript title=test_setup/test_setup.spite entry
func TestSetup() {
    var tester = Test(Bank)
    tester.run()
}
```
```output
pass TestSetup.Bank.AccountTests.test_withdraws
pass TestSetup.Bank.AccountTests.test_starts_from_its_own_setup
2 tests, 2 passed, 0 failed
```
### Tests in a loaded package

A package may keep its tests in a folder of their own, `pkg/pkg/tests/`: loaded as `../packages/pkg`, that is the
class `Pkg.Tests` (the loaded folder is the root class `Pkg`, and its folder named like it is named without it,
[packages.md](packages.md#a-repositorys-folder-named-like-it)), and its tests print as `Pkg.Tests.TextTests.test_...`. A check program in
another folder loads the package and hands that folder's class to `Test`, with no other line naming its classes:

```gdscript
func PkgCheck() {
    load "../packages/pkg"
    var tester = Test(Pkg.Tests)
    tester.run()
}
```

Naming the folder's class keeps the `load` and reads every file of the folder
([packages.md](packages.md#a-loaded-package-is-read-as-far-as-it-is-used)), and each test is built and run as one of the
program's own.

## Each test runs on its own

`run()` runs each test in a run of its own: it starts the same program again with the setting `SPITE_TEST` naming
one test (`TestSetup.Bank.AccountTests.test_withdraws`), and that run builds the class and calls only that test. So no test
sees what another left behind, and a failing test does not stop the others: a singleton one test changed is fresh in
the next. Under each test's line comes whatever its run printed, to the output and the error stream alike, trimmed,
with the empty lines left out, and indented by four spaces. A test takes no arguments: one that declares a parameter
fails, since a test is called with no arguments, and its report says so; and a value a test returns is dropped. When every test passes, the program exits with status 0; when any fails, the last line
counts it and the program exits with status 1.

**When a test fails**, its `crash` halts its own run, and the report it writes is shown under its line. Break
`test_split_keeps_empty_pieces` by expecting two pieces, and the run says:

```
pass TestPackage.Checks.TextTests.test_trim_removes_the_spaces_around_text
fail TestPackage.Checks.TextTests.test_split_keeps_empty_pieces
    spite: the program stopped at test_package/checks/text_tests.spite:8 in TestPackage.Checks.TextTests.test_split_keeps_empty_pieces, site 4205b4ca (pieces.count()=3)
    spite.frame	test_package/checks/text_tests.spite:8	TestPackage.Checks.TextTests	test_split_keeps_empty_pieces
    spite.frame	test_package/checks/text_tests.spite:1	TestPackage.Checks.TextTests	_call_test_split_keeps_empty_pieces_on
    spite.frame	test_package/test_package.spite:3	TestPackage	TestPackage
2 tests, 1 passed, 1 failed
```

The report is enough: the file and line of the `crash` (`text_tests.spite:8`), the class and the test, and the value
of every part of the condition ([what a crash reports](failure.md#what-a-crash-reports)). There is no
expected-versus-actual prose: the test says `pieces.count() == 2`, the report says `pieces.count()=3`, and the line
is open in front of you.

**One test alone** is the same program with the setting given: `SPITE_TEST=TestPackage.Checks.TextTests.test_split_keeps_empty_pieces`
in the environment runs that test in place, with no report line and no count, so a failure is the bare crash
report and the status is the test's own. That is the loop for fixing a failure: open the line the report names,
fix the code or the test, run that test alone until it passes, then run them all, since a fix can break another
test. To look around inside a test while it runs, build the test program with `--hot-reload --repl-port=4000` and
send it lines of Spite ([repl.md](repl.md#remote---repl-port)).

**The compile in front of the run is part of the test**: a test that cannot compile reports `path:line: error: ...`
and nothing runs.

## Why tests that crash are the best tests

- **A test stops at its first broken fact.** Nothing in that test runs on top of a value already known to be
  wrong, so a failure never cascades into forty more lines that only repeat it, and each failing test hands you
  exactly one line to open.
- **There is nothing to write but the fact.** No `expect(...).toEqual(...)`, no matcher vocabulary, no message to
  keep true: `crash pieces.count() == 3` is the test, and the compiler writes the report from it.
- **The report is the memory, not a story about it.** It points at the line and shows the values there. A model
  reads `text_tests.spite:8 ... pieces.count()=3` and opens the line, which is cheaper and more exact than reading a
  paragraph of assertion output, and nothing in it was written by a person who might have been wrong.
- **The same `crash` guards production code.** A `crash` in a test and a `crash` in the program are one statement
  with one report, so every guard the program already has is a test the moment a test reaches it, and a habit
  learned in one place is right in the other.
- **What the compiler can prove is not a test at all.** A null not checked, a `switch` missing a value, a type that
  does not fit, a `crash` whose condition is known while compiling: each is a compile error before any test runs
  ([proofs.md](proofs.md)). Tests are left for what only running can show.

---

Next: [Optimisations the compiler makes on its own](optimizations.md), what the compiler does to make a program
faster and smaller without being asked.
