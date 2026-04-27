# Category-Partition JUnit Test Suite for `mutatetxt`

A 66-test JUnit 5 suite for a small CLI text-mutation utility called
`mutatetxt`, derived systematically by applying the
[Category-Partition method](https://en.wikipedia.org/wiki/Category-partition_method)
to a Test Specification Language (TSL) for the program.

The point of this repository is **the test design**, not the implementation:
each test maps back to a numbered frame in the TSL, and together they cover
every documented partition (happy paths, error paths, and constrained
combinations) generated from the categories listed in
[`spec/categories-and-partitions.txt`](./spec/categories-and-partitions.txt).

## What `mutatetxt` is supposed to do

`mutatetxt` is a Unix-style filter with the usage line:

```
mutatetxt [ -i | -e substring | -k substring | -f style substring | -d num | -n padding ] FILE
```

| Flag                | Effect                                                         |
|---------------------|----------------------------------------------------------------|
| `-d num`            | Duplicate each output line `num` additional times (`0..9`)     |
| `-f style substr`   | Wrap occurrences of `substr` in the file with the given Markdown style (`bold`, `italic`, `code`) |
| `-k substr`         | Keep only lines containing `substr`                            |
| `-e substr`         | Exclude lines containing `substr`                              |
| `-i`                | Case-insensitive matching for `-k` / `-e`                      |
| `-n pad`            | Prefix each line with a 1..9-wide left-padded line number      |

Invalid input → usage line on `stderr`, nothing on `stdout`.

The test file under `src/test/java/com/maxwellv/mutatetxt/MutateTxtTest.java`
encodes those rules as 66 black-box tests.

## What's interesting in this code

| Concern | Where it shows up |
|---|---|
| Black-box test design | TSL → category-partition test frames → 66 fully-spelled JUnit 5 tests; each test cites its frame number and the TSL row it covers. |
| Proper test isolation | A `@TempDir` per test creates a fresh `input.txt`; an `@RegisterExtension OutputCapture` redirects `System.out`/`System.err` per-test and restores them afterwards. |
| Per-test timeouts | `@Timeout(value = 1, threadMode = SEPARATE_THREAD)` defends the suite against an implementation that hangs on a particular input. |
| Failure surface | Tests assert exact `stdout` and `stderr` contents — including line separators and usage strings — so any regression is pinpointed precisely. |

## Layout

```
category-partition-junit-tests/
├── build.gradle / settings.gradle
├── spec/
│   └── categories-and-partitions.txt   # the TSL we drove the tests from
└── src/
    ├── main/java/com/maxwellv/mutatetxt/
    │   └── Main.java                   # unimplemented stub for the CLI
    └── test/java/com/maxwellv/mutatetxt/
        ├── OutputCapture.java          # JUnit 5 extension for stdout/stderr
        └── MutateTxtTest.java          # the 66-test suite
```

## Running the suite

Requires JDK 17+ and Gradle.

```bash
./gradlew test
```

Or:

```bash
gradle test
```

Out of the box, every test will *fail* — `Main.main` is a deliberate no-op
because the implementation is not part of this artifact. The expected
behaviour is fully specified by the test asserts; replacing `Main` with a
real implementation should drive the suite to green and serves as a clean
TDD-style starting point.

## What this project demonstrates

- Translating a written specification into categories, choices, and
  constraints, then mechanically generating test frames from them.
- Writing JUnit 5 tests that each have a single, traceable purpose and that
  use stable output capture / temp-directory primitives.
- Designing for fault localization: every assert pins down both stdout and
  stderr exactly so failures point at the precise behaviour that broke.
