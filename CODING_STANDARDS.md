# Go coding standards

These standards apply to Go code only. They are based on Ardan Labs' Ultimate Go, plus current Go idioms (checked against Go 1.27).

- **MUST** and **MUST NOT** are requirements. A violation blocks the change.
- **SHOULD** and **AVOID** are defaults. Depart from one only with a reason you can state in the review.

Follow the conventions of the surrounding code first. Where a rule names a Go version, check the `go` line in `go.mod` before applying it.

## 1. Design

Judge code in this order: integrity, readability, simplicity, performance.

- **MUST** keep every read, write, and data transformation accurate and consistent. Error handling is part of the main path.
- **MUST** make code correct before making it fast.
- **SHOULD** write less code, with thin layers of abstraction. Prefer a little duplication over the wrong abstraction.
- **SHOULD** make costs visible to the reader: allocations, copies, locks, I/O, and indirect calls.
- **SHOULD** split work into layers that can each be tested, with one responsibility per layer.
- **AVOID** clever code. An average developer on the team should be able to understand, debug, and extend it.

## 2. Values, pointers, and memory

Choose value or pointer semantics when you define a type:

| Data | Default |
|---|---|
| Numbers, strings, bools | Value. Use a pointer only to represent "not set". |
| Slices, maps, channels, functions, interfaces | Pass the value itself. Use a pointer only when the callee must replace it, as in decoding. |
| Structs where a change makes a new thing (`time.Time`) | Value |
| Structs that keep their identity when changed, are expensive to copy, or cannot be copied (they hold a mutex) | Pointer |
| Structs, when unsure | Pointer |

- **MUST** use one choice consistently for a type, across parameters, returns, and all of its method receivers.
- **MUST NOT** copy a value that was shared by pointer. Taking the address of a value in a small scope is fine.
- **MUST** release what is no longer needed: close files and response bodies, bound caches, and copy small pieces out of large backing arrays.
- **SHOULD** use `var` for zero values and `:=` for everything else, and design types so the zero value is useful.
- **SHOULD** construct locals as values, and take the address where the value is returned or passed on.
- **SHOULD** use `const` for fixed values and `iota` for related sequences and bit flags.
- **SHOULD** order struct fields for readability. Reorder to save padding only when many instances are live.
- **AVOID** unnecessary allocations in loops and hot paths.
- **AVOID** `unsafe`. Use explicit conversions.

## 3. Slices, strings, and maps

### Slices

- **MUST** assign the result of `append` back: `s = append(s, v)`.
- **MUST** check any `append` to a slice that shares its backing array. With spare capacity, it overwrites data the other slice can see. Limit capacity with `s[low:high:max]`, or copy with `slices.Clone`.
- **MUST NOT** keep pointers to elements across an `append` that may reallocate.
- **MUST NOT** change a slice's length while looping over it, unless the loop is written for that.
- **SHOULD** use a slice as the default collection, and preallocate with `make([]T, 0, n)` when the size is known.
- **SHOULD** use `for i := range s` with `s[i]` to modify elements. In `for _, v := range s`, `v` is a copy.
- **SHOULD** use the `slices` and `maps` packages instead of hand-written sorting, searching, and cloning.

### Strings

- **MUST NOT** cut a string at an arbitrary byte offset when the result must be valid UTF-8. `len(s)` and `s[i]` work on bytes; `range` yields runes.

### Maps

- **MUST** initialize a map before writing to it. Writing to a nil map panics.
- **MUST** use `v, ok := m[k]` when a missing key and a zero value mean different things.
- **MUST NOT** depend on iteration order. Sort the keys when output must be deterministic.
- **MUST** synchronize access if any goroutine writes to the map.

## 4. Methods, interfaces, and composition

- **MUST** have a present-day reason for every interface: callers supply the implementation, several implementations exist, or a part that will change has been identified.
- **MUST** use the comma-ok form or a type switch for type assertions, unless a mismatch is a programming error that should panic.
- **SHOULD** start with concrete types and discover interfaces by refactoring.
- **SHOULD** keep interfaces small (one to three methods) and define them in the package that uses them.
- **SHOULD** accept interfaces only for behavior the function needs, and return concrete types.
- **SHOULD** use generics when only the types differ, and interfaces when the behavior differs.
- **SHOULD** embed a type only to promote its behavior as part of the outer type's API. Otherwise use a named field.
- **SHOULD** name constructors `New` or `NewT`, and return a fully usable value.
- **AVOID** interfaces that exist only for mocking.
- **AVOID** `any`, except for data whose type is genuinely unknown.
- **AVOID** getters and setters that add nothing.
- **AVOID** deep embedding, and embedding several types that promote the same name.
- **AVOID** returning unexported types from exported functions, and embedding unexported types in exported structs.

Method sets: a value `T` satisfies an interface only through value-receiver methods. A pointer `*T` satisfies it through both kinds.

## 5. Errors

- **MUST** check every error. If ignoring one is intentional, assign it to `_` and say why.
- **MUST** handle an error once: either log it and recover, or return it with context. Never both.
- **MUST** declare error returns as `error`, never as a concrete type, and return a literal `nil` on success. A nil pointer stored in an `error` is not nil.
- **MUST** use `errors.Is`, `errors.As`, or `errors.AsType` (Go 1.26) to inspect errors, not `==` or a type assertion.
- **MUST NOT** use `panic` and `recover` for normal control flow. Panic only for programming errors and unrecoverable states, and recover only at a deliberate boundary.
- **SHOULD** add context when returning: `fmt.Errorf("load user %d: %w", id, err)`. Use `%v` instead of `%w` when the cause should stay private.
- **SHOULD** use the simplest error that lets the caller decide:
  1. `errors.New` or `fmt.Errorf` for a message.
  2. A sentinel (`ErrNotFound`, or `errNotFound` if unexported) when callers must recognize it.
  3. A custom type when callers need details, or a small behavior interface when they only need to know what to do.
- **SHOULD** return early on errors and keep the successful path unindented.

## 6. Packages and layout

- **MUST** give each package one clear purpose, and name it after what it provides.
- **MUST NOT** create catch-all packages such as `util`, `common`, `helpers`, or `models`.
- **MUST** keep imports pointing down the layout below.
- **MUST NOT** log, panic, or choose policy (a logger, a database) in reusable packages. Return errors and let the application decide.
- **SHOULD** keep identifiers unexported until another package needs them.
- **SHOULD** keep external dependencies few.

Larger applications use this layout, top to bottom. A small project can start with one package.

| Location | Holds |
|---|---|
| `cmd/<name>/` | Entry points: startup, shutdown, and wiring only |
| `internal/` | Business and service logic |
| `internal/platform/` | Project-specific foundations, such as database and logging setup |
| A separate kit module | Foundations shared by several applications |

## 7. Concurrency

### Goroutines and context

- **MUST** know how and when every goroutine stops, including on errors and cancellation.
- **MUST** wait for goroutines before returning or exiting, unless their lifetime is owned elsewhere and documented.
- **MUST** bound concurrency. Take a semaphore slot before starting the goroutine, not inside it.
- **MUST** pass `context.Context` as the first parameter to anything that blocks or does I/O, and propagate the caller's context.
- **MUST** call every `cancel` function, usually with `defer`.
- **MUST NOT** store a context in a struct. Use context values only for request-scoped data.
- **SHOULD** set a timeout or deadline on every external call.
- **SHOULD** use about one goroutine per hardware thread for CPU-bound work. For I/O-bound work, choose a higher limit by measuring.
- **SHOULD** use `wg.Go` (Go 1.25) for simple groups, and `errgroup` when goroutines can fail or need a limit.
- **AVOID** adding concurrency unless the gain clearly outweighs the complexity.

### Shared state

- **MUST** synchronize shared memory whenever at least one access is a write.
- **MUST NOT** use `time.Sleep` to synchronize.
- **SHOULD** protect state with a mutex, or with atomics for a single value. Use channels for signaling and handing over work.
- **SHOULD** keep critical sections short.

### Channels

- **MUST** close a channel only from the sending side, and only once. With several senders, a coordinator closes it after they all finish.
- **MUST** give a result channel a buffer of one when the receiver may stop waiting. Otherwise the sender leaks.
- **SHOULD** use an unbuffered channel when the sender must know the signal was received.
- **SHOULD** justify any buffer larger than one. A known number of results is a good reason; hiding a backlog is not.
- **SHOULD** restrict direction in function signatures: `chan<- T`, `<-chan T`.
- **SHOULD** close a `chan struct{}`, or cancel a context, to signal many goroutines at once.

### Under load

- **SHOULD** drop nonessential work instead of blocking on it, using a bounded buffer and `select` with `default`. Logging must not be able to stall a server.
- **MUST** limit retries to transient errors and operations that are safe to repeat, with a maximum number of attempts, backoff, and a stop on cancellation.

## 8. Testing

- **MUST** test new behavior and bug fixes, including the error paths.
- **MUST** pass `go test -race ./...`. A clean run does not prove there are no races, so still review shared state.
- **SHOULD** use table-driven tests with named `t.Run` subtests when several inputs share the same logic.
- **SHOULD** make each test's precondition, action, and expected result clear (given, when, should).
- **SHOULD** use `t.Fatal` when continuing is pointless and `t.Error` otherwise, `t.Helper()` in helpers, and `t.Cleanup` for teardown.
- **SHOULD** test real data through concrete code. Mocks are a last resort, for external systems and failures that are hard to reproduce.
- **SHOULD** fake external HTTP services with `httptest.NewServer`, and test handlers with `httptest.NewRequest` and `httptest.NewRecorder`.
- **SHOULD** use `testing/synctest` (Go 1.25) for concurrent code that depends on time.
- **SHOULD** add example tests for exported APIs, and fuzz tests for code that parses untrusted input.
- **SHOULD** use coverage to find gaps on critical paths, not as a target.

## 9. Performance

- **MUST** have a benchmark or profile behind every change made for speed, with before and after results.
- **MUST NOT** trade readability for a marginal gain.
- **MUST** keep `net/http/pprof` and other debug endpoints off public interfaces.
- **SHOULD** find the bottleneck in the whole program first, then optimize the function.
- **SHOULD** write benchmarks with `for b.Loop()` (Go 1.24), report allocations with `-benchmem`, and compare several runs (`-count`) on a quiet machine.
- **SHOULD** use `go build -gcflags=-m` for escapes, `pprof` for CPU and memory, and `go tool trace` for scheduling and blocking.

## 10. Review checklist

Run `gofmt -l .`, `go vet ./...`, `go build ./...`, and `go test -race ./...` first. Then ask:

1. Is it as small and clear as it can be, and is there code to delete?
2. Does each type use value or pointer semantics consistently?
3. Could any `append` overwrite data that another slice can see?
4. Does every interface have a reason to exist today?
5. Is each error handled or returned with context, but not both?
6. Is everything that was opened closed, and is every cache bounded?
7. Does every goroutine have a known end, a limit, and a context?
8. Is shared state synchronized, and is it clear who closes each channel?
9. Do imports point the right way, and is the exported API minimal?
10. Do tests cover the failures as well as the successes?
11. Is there a measurement behind every optimization?
