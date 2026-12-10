# skiff — findings

Places where sysl could not express what skiff needs. Each is fixed in sysl, never worked around here.

## FINDINGS 1 — a call with an explicit type argument is never a constant expression

`const one[T]() -> int = 1` then `const X = one[int]()` is refused ("the value of 'X' is not a constant
expression"), and so is the same call in an array length or an `@assert`. With the type inferred from an
argument the call is accepted. skiff needs it for the layout fingerprint two images compare at boot
(`fingerprint[Shared]()` over `Shared::Fields`), which has no argument to infer from.

Status: fixed in sysl 0.3.7.

## FINDINGS 2 — a consumer cannot set a value in a library

A library's capacities (the task table, queue lengths, a map's size, the number of cores) were fixed by
the library for every consumer: features are names, and `#if` reads only the target.

Status: fixed in sysl 0.3.7 by valued `options` (declared in the library's manifest with a type and a
default, set in the consumer's dependency entry, read as `const option_<name>`; the root's value wins).

## FINDINGS 3 — an unknown key inside a `targets` block is ignored silently

`targets { thumb-freestanding { linker_scrpt = "m4.ld" } }` builds with no warning, and the image is laid
out by the linker's defaults. A top-level unknown key is reported, as the packages reference says every
unknown key is.

Status: fixed in sysl 0.3.7; such a key is now warned about.

## FINDINGS 4 — a link script cannot differ by feature

`linker_script` is keyed only by target. The two-image build is one board program built once per image
(`--features split,m7`, `--features split,m4`), and each image needs its own layout; on the AN521 both
images share one target, so nothing can choose between the scripts. `--features m4` still links with the
target's one script.

Status: fixed in sysl 0.3.7. The spelling is a `features` block inside the target, provisional until
0.4.0's manifest syntax pass:
`thumb-freestanding { linker_script = "one.ld", features { m4 { linker_script = "m4.ld" } } }`. An enabled
feature's entry overrides the target's keys; two enabled features setting one key are refused; an
undeclared feature is refused. An OS is one program, never one workspace member per image.

## FINDINGS 5 — an `if` is never a constant expression

`const A = if N > 1 then N else 0` is refused ("the value of 'A' is not a constant expression"), and so is
the same `if` in an array length or an `@assert`. The same `if` as the body of a `const` function folds. The
inbox array is sized `option_cores` when there is more than one core and 0 otherwise.

Status: fixed in sysl 0.3.8 (`if`, `elif` and `match` over constants are constant); `INBOX_CORES` is the
`if` itself.

## FINDINGS 6 — a `const` member of a plain struct is never constant data on a freestanding target

```sysl
struct S
    n: u32
    const new(n: u32) -> S = S(n)

struct G[X]
    n: X
    const new(n: X) -> G[X] = G(n)

const mk(n: u32) -> S = S(n)

private var d: S = S.new(3)
private var f: G[u32] = G.new(3)
private var h: S = mk(3)

@export("main")
probe() -> i32 = i32(d.n + f.n + h.n)
```

`sysl build-c main.sysl --target thumbv7em-freestanding` refuses `d` alone: "'probe' is exported and reaches
'd', which is module storage an initializer fills before the program's own statements run. This artifact
has no entry point to fill it in…". `G.new` (a generic type's `const` member) and `mk` (a free `const`
function) fold to data; `S.new`, the same body as a member of a non-generic struct, does not, whether it is
declared in the struct or in an `impl`. `sysl.sync.Guarded.new` is documented as "`new` is `const`, so a
module table of them filled by `Guarded.new` calls is constant data even on a freestanding target", which
is the behaviour `S.new` should have. skiff does not depend on it: a kernel object (`Semaphore.new`,
`Mutex.new`) is filled in at run time, which an object in `.shared` needs anyway since start-up zeroes the
section. The workaround would have been free functions (`semaphore(name, count, max)`) in place of `new`.

Status: fixed in sysl 0.3.9. The scenarios' per-core objects are now constant data.

## FINDINGS 7 — a simple enum with a variant at 0 has no zero value

```sysl
enum Outcome: u8
    Idle = 0
    Waiting = 1

struct W
    o: Outcome

var w: W
```

is refused: "W has no zero value, so 'w' needs an initial value". The modules reference says an enum has no
zero "since a zeroed tag names no variant in particular", but this enum's zeroed tag names `Idle`. skiff's
`.shared` structure holds an `Outcome` per task, and the section is zeroed at start-up rather than loaded,
so its declaration now carries an initializer that is all zeros, spelled out
(`kernel/skiff/kernel/shared.sysl`). That is ordinary code rather than a contortion, but it repeats the
zero the section already holds. Whether an enum with a variant at 0 should zero to it is a design
question for sysl.

Status: fixed in sysl 0.3.9: an enum with an explicit field-less `= 0` variant zeroes to it. `Shared` takes
its zero value.

## FINDINGS 8 — a generic type's static member, reached through its module, is an undefined name

```sysl
module pk.m

struct Q[T, const N: usize]
    slots: [N]T

impl[T, const N: usize] Q[T, N]
    const new() -> Q[T, N]
        var s: [N]T
        Q(s)
```

```sysl
import pk.m

private var b: m.Q[u32, 2] = m.Q.new()
```

is refused with "undefined name 'm'" at the `m` of `m.Q.new()` (sysl 0.3.11), at module level and in a
function body alike. The type in the annotation resolves, and so do `m.Q[u32, 2].new()`, `Q.new()` after
`import pk.m.Q`, and `m.S.new()` for a plain struct `S`: only a generic type named through its module, with
its arguments left to the expected type, fails, and the diagnostic names the module rather than what went
wrong. skiff's `tools/portable` hit it with `kernel.Queue.new("mail")`. Importing `Queue` by name is the
ordinary spelling and is what skiff uses, so nothing here is contorted.

Status: fixed in sysl 0.3.12.

## FINDINGS 9 — a trait object cannot be passed where a generic takes a pointer to its bound

```sysl
trait Port
    mask(*self) -> u32

struct Board
    level: u32

impl Port for Board
    mask(*self) -> u32 = self.level

struct Queue[const N: usize]
    slots: [N]u32

impl[const N: usize] Queue[N]
    send[P: Port](*self, p: *P, v: u32) -> u32 = p.mask() + v + u32(N)

// What a kernel keeps for a task: the objects it may name, of any size, in one table.
trait Object
    put(*self, p: *Port, v: u32) -> u32

impl[const N: usize] Object for Queue[N]
    put(*self, p: *Port, v: u32) -> u32 = self.send(p, v)

var q: Queue[2] = Queue([0; 2])
var b = Board(40)
val o: *Object = &q
val port: *Port = &b
println(o.put(port, 1))
```

is refused (sysl 0.5.0) with "cannot infer the type argument 'P' of 'Queue.send' here — annotate the
expected type" at `self.send`, and `self.send[Port](p, v)` with "'Port' is a trait, so it describes
behaviour rather than a layout — write '*Port' or '&Port' for a trait object, or bound a type parameter
with '[T: Port]'". The reference (generics, "A trait object satisfies a bound on the trait it dispatches
through") has the object satisfy a bound when the parameter *is* the object type (`total[T: Shape](x: T)`
called with a `&Shape`); a parameter written `p: *P` has no `P` for which `*P` is `*Port`, so an object
can never reach it.

skiff's whole kernel takes its port as `p: *P` with `[P: Port]`. Milestone 6 needs one table per task of
the objects it was granted (queues, channels, pools: generic over their sizes), each called later with the
running core's port: a trait object per object, whose members take the port. They can take neither `*P`
(a member with type parameters of its own is left out of the table) nor `*Port` (the case above). The
other spellings fail too: an `impl` for `Queue[u32, N]` alone is refused ("an 'impl' covers the whole of a
generic type", deliberate per traits, "Overlapping implementations"), and a table generic over the port
has nowhere to live in a `Core` that is not.

What would have been written instead: a concrete `CallPort` struct holding the port as a `*Port` and
implementing `Port` by forwarding every member to it (fifteen one-line members), or each grant holding an
address and a function pointer to a generic instantiation with the port erased to a `usize`. Both are the
contortion rule 9 forbids, so milestone 6 grants only objects that are not generic (semaphores, flags)
and notifications by handle; queues, channels and loaned pool buffers wait for this (DESIGN "Grants").

A language move that would discharge it: let `[P: Port](p: *P)` bind `P` to the trait itself when
handed a `*Port`, so `*P` is the object (Rust's `?Sized`), or any other spelling of "a pointer to
something implementing `Port`, concrete or erased".

Status: fixed in sysl 0.5.2 (0.5.1 let a `*Port` bind `[P: Port](p: *P)`; 0.5.2 also through a generic type
holding `*P`, `KernelLock.on[P] -> Locking[P]`). Queues, channels and pool buffers are granted (DESIGN "Grants").

## FINDINGS 10 — the standard module lays down no `__aeabi_memmove`

`sysl.softint.aeabi` says it carries "the Arm run-time ABI's names for the block operations, which LLVM
calls in place of C's for a struct copied or cleared on every Thumb core", since nothing short of the
back end can say which copies become calls. It carries `__aeabi_memcpy`/`4`/`8`, `__aeabi_memset`/`4`/`8`
and `__aeabi_memclr`/`4`/`8`, but no `__aeabi_memmove`. A first version of skiff's `add_task` took a
180-byte `Map` by value and stored it into the core's table (`c.maps[i] = map`, inside a `match` arm after
a call to the port); sysl 0.5.0 emits two `llvm.memcpy`s through a temporary, the optimiser merges them
into a move, and both MPS2 links failed: `ld.lld: error: undefined symbol: __aeabi_memmove4 >>> referenced
by ...(kernel.skiff.kernel$add_task.Board)`. Three smaller programs of the same shape did not reproduce
it, so there is no minimal reduction yet. The design changed for its own reasons (the map is now written
in place into the owner's slot, with no 180-byte copy under the mask), so nothing in skiff works around
it; any freestanding program whose copy the optimiser turns into a move fails to link the same way.

What would discharge it: `__aeabi_memmove`/`4`/`8` beside the others, calling the board's `memmove` as the
others call `memcpy` and `memset`.

Status: fixed in sysl 0.5.1.

## FINDINGS 11 — an assignment in an `elif const` arm of a `const` function is refused

In a `const` function, `if const … elif const …` whose `elif const` arm assigns is refused:

```
const f[T]() -> u32
    var h: u32 = 1
    if const T::Kind == Kind.Struct
        h = 2
    elif const T::Kind == Kind.Array
        h = 3
    h

println(f[u8]())
```

```
error: '=' assigns and yields nothing, so it cannot stand where a value is wanted — write ':=' to assign and use the value
 --> ic.sysl:6:9
```

The same body in a function that is not `const` builds and prints `1`, and a `const` one with `else` in
place of `elif const` builds too. skiff met it writing `kernel.fingerprint` (layout.sysl), which returns from each arm instead, the
shape `holds_pointer` has anyway.

Status: fixed in sysl 0.5.3.

## FINDINGS 12 — one store word per image

sysl 0.5.1 reached a freestanding image's error return trace through one image-wide pointer,
`sysl_error_trace_current`, which `use_error_trace` sets and every statement handling a failure reads.
That cannot work for skiff: on the AN521 each core's context switch overwrites the other core's choice, so
a task records into whichever store the other core made current last; and an unprivileged task cannot
read the word at all, since it lies in the kernel's data, outside its map, and PMSAv8 has no
privileged-write, unprivileged-read permission that would let the kernel map it read-only and still
write it. The first unprivileged task whose failure path ran faulted on the read (`sysl_trace`), so both
boards built with `error_traces = false`.

Status: fixed in sysl 0.5.2 by a weak hook, `sysl_error_trace_here() -> *ErrorTraceStore`, which the
runtime calls on every failure path and every read of the trace and an OS overrides. skiff's hook (DESIGN
"Error traces") answers each core's handlers' trace in handler mode, and the running task's, kept at the
top of its own stack, in thread mode; both boards build with traces on.

## FINDINGS 13 — a `private[m]` generic method is callable from outside `m`

A generic method declared `private[inner]` is called from a sibling module with no diagnostic; the same
call to a non-generic `private[inner]` method is refused, as the reference page (modules.md, the
`private[own_module]` row: "every file of this module") says both should be. sysl 0.11.11:

```
module top.inner
struct Box
    v: int
impl Box
    private[inner] plain(*self) -> int = self.v
    private[inner] generic[T](*self, t: T) -> int = self.v

module top.other
import top.inner.Box
main()
    var b = Box(1)
    val _ = b.generic(2)      // builds
    val _ = b.plain()         // error: method 'plain' of 'top.inner.Box' is private to module 'top.inner'
```

skiff met it in the stream cores tests (`skiff.cores`), which reached `StreamBuffer.claim_write` and
`commit_write` (generic, `private[kernel]`) but were refused `write_at` and `read_at` (not generic). Those
steps are `private[skiff]` now, which is what was meant; nothing depends on the bug.

Status: fixed (probed on sysl 0.15.0: the generic call is refused with `method 'generic' of
'top.inner.Box' is private to module 'top.inner'`). The stream steps stay `private[skiff]` because the
`skiff.cores` tests, outside `kernel`, call them.
