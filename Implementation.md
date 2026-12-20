# Implementation
This page describes how Zest's code is set up: the toolchain, the package layout, the interfaces that the layers share, the platform adapters, and the checks that keep the fast path fast. §n refers to a section of [Architecture](Architecture), and Jn to an entry in [Architecture justifications](Architecture-justifications).

## Project setup
### Toolchain
- The development container has Python 3.11 to 3.13 only. `uv python install 3.14` installs 3.14, and a `.python-version` file containing `3.14` makes `uv` use it.
- `uv sync` creates `.venv` and installs Zest in editable mode with the dev group. The harness looks for `zest` next to `sys.executable` (`zest_command` in `tests/integration/conftest.py`), so tests run through `uv run pytest`.

### pyproject.toml
```toml
[build-system]
requires = ["hatchling>=1.27"]
build-backend = "hatchling.build"

[project]
name = "zest"
dynamic = ["version"]
requires-python = ">=3.14"
dependencies = []                      # standard library only

[project.scripts]
zest = "zest.surfaces.cli:main"

[project.entry-points.pytest11]
zest = "zest.surfaces.pytest_plugin"

[dependency-groups]
dev = ["pytest>=8.4", "pytest-timeout>=2.3", "pytest-xdist>=3.6"]

[tool.hatch.version]
path = "src/zest/_version.py"

[tool.hatch.build.targets.wheel]
packages = ["src/zest"]

[tool.pytest.ini_options]
testpaths = ["tests"]
timeout = 300
markers = ["bench: timing benchmarks, not run by default", "slow: multi-process tests that wait for timeouts"]
addopts = "-m 'not bench'"
```
- **No runtime dependencies.** Everything needed is in the standard library: `tomllib`, `compression.zstd`, `string.templatelib`, `annotationlib`, `pty`, `hashlib`, `concurrent.futures`. That keeps start-up small and the farm environment simple.
- **The version** lives in `zest/_version.py`, so Zest can read it without importing `importlib.metadata`.
- **pytest** is a dev dependency only. The `pytest11` entry point loads the plugin into every pytest run in the environment, Zest's own included.
- **pytest-timeout** stops a hung invocation from hanging the suite. **pytest-xdist** is for Zest's own suite only: each integration test has its own `tmp_path`. It is never combined with Zestfile items (J47).

### Package layout
Source layout under `src/zest/`. The six layers of §1 are subpackages, with dependencies pointing down only. Platform adapters (Principle 6) are a seventh package below them, which `state` and `exec` use and `core` doesn't. A unit test checks the allowed imports between packages.

| Module | Layer | Responsibility |
|---|---|---|
| `zest/__init__.py` | public API | Re-exports the declaration objects Zestfiles use: `needs`, `each`, `choose`, `source`, `include`, `parameter`, `settings`, `presets`, `pools`, `executor`, `uses`, `runs_on`, `cached`, `always`, `interactive`, `test`, `creates`, `modifies`, `hidden`, `mark`, `Out`, `Scratch`, `Unkeyed`, `Interactive`, `TaskFailed`. `sh` loads on first use, through a module `__getattr__`. |
| `zest/_version.py` | — | The package version. |
| `zest/_worker.py` | entry | Local worker: checks the plain header, then runs work items from its pipe through `exec.runtime`, one at a time. |
| `zest/_job.py` | entry | Job: reads `<spec>`, runs its items through `exec.runtime`, writes the result next to the spec, exits non-zero if an item failed. |
| `zest/_tidy.py` | entry | Tidy-up: calls `state.tidy`, nothing else. |
| `zest/zestfiles/__init__.py` | frontend | Empty package. The import hook serves `zest.zestfiles.<relpath>` below it (§2). |
| `surfaces/cli.py` | surfaces | `main()`: dispatches `__complete` before importing anything else, then parses and runs the invocation; maps errors to exit codes. |
| `surfaces/args.py` | surfaces | Classifies tokens by shape (`--flag`, `key=value`, `prefix.key=value`, `path:task`, `task`, after `--`) and holds the flag table. Pure. |
| `surfaces/console.py` | surfaces | Everything Zest writes to the terminal during a run, from the scheduler's events: status line on a terminal, named tasks' output with prefixes, output held back for interactive runs, restored lines, warnings, failure chains and rerun commands. |
| `surfaces/reports.py` | surfaces | Text for the task list, `--help`, `--plan`, `--why`, `--what` and `--cache`; failure chains, rerun commands and the list of runs that didn't run. |
| `surfaces/completion.py` | surfaces | `__complete` candidates, and the bash, zsh and fish scripts that `--completions` prints. |
| `surfaces/pytest_plugin.py` | surfaces | pytest hooks: collection of `@test` runs, marks, the replaced run loop, reports. |
| `session/invocation.py` | session | `Invocation`: the lifecycle of §1, one short method per step, each returning what the next needs. The open state and its cleanup (an `ExitStack`), the usage record and file index at the end, eviction, the tidy-up when due. |
| `session/graphing.py` | session | Steps 5–7: expanding the requested tasks, evaluating sources on local workers, the checks; graph growth for the scheduler. |
| `session/items.py` | session | Work items: each run's converted and pickled values, output locations and key. |
| `session/fastpath.py` | session | The task list, `--help`, `--where`, `--what`, `--log` and `--cache`, answered after loading. |
| `session/planning.py` | session | The planner: gathers facts in batches from `state`, calls `core.decide.action_for`, and gives `--plan`, `--why` and the scheduler an action for each run (run, up to date, restore). |
| `session/pytest_session.py` | session | A session driven by the pytest plugin: selected items become requested runs, one session per project root. |
| `exec/scheduler.py` | exec | The event loop of §7, driven through three interfaces (planner, graph growth, event sink): ready queue, deciding just before a start, claims and restores on the I/O pool, placement, failures, deferred fan-outs, Ctrl-C. |
| `exec/resources.py` | exec | CPU budget, `@uses`, `local-resources`, executor capacities and `max_jobs`, pools per owning or including Zestfile, the "runs alone" rule. |
| `exec/executors/base.py` | exec | The internal executor interface and its end events. |
| `exec/executors/local.py` | exec | The pool of local workers, up to `cpus`; pipes; stopping workers and their process trees. |
| `exec/executors/template.py` | exec | Writes specs, renders the submit command, runs it on a waiting thread, reads the result file. |
| `exec/executors/python.py` | exec | Calls a user executor's `submit`, `submit_interactive`, `cancel` and `close` from one thread, and `wait` from a thread per job (J41). |
| `exec/executors/interactive.py` | exec | Interactive runs: the executor's interactive command, or a fresh local `zest._job` with a pseudo-terminal. |
| `exec/runtime.py` | exec | The job runtime, steps 1–5 of §7, shared by `_worker` and `_job`; heartbeats and claim checks while an item runs. |
| `exec/protocol.py` | exec | Work items, result envelopes (including the envelope of a result found in the cache), the plain header, pipe framing, spec and result files under `.zest/runs/<invocation>/`. |
| `exec/capture.py` | exec | Points fds 1 and 2 into the run's log; marks `quiet` output; collects warnings; copies a pseudo-terminal into the log. |
| `exec/sh.py` | exec | `sh` and its result; t-string rendering with quoting; the quote warning. |
| `exec/follow.py` | exec | Follows live logs, local or on the shared filesystem, for the console and for waiting on a claim. |
| `exec/procs.py` | exec | Process groups, subreaping, stopping a run's process tree, and knowing when it has stopped (J7). |
| `frontend/locate.py` | frontend | The nearest `Zestfile.py`, `path:task`, `-C`, the project root (§2). |
| `frontend/importhook.py` | frontend | Meta-path finder for `zest.zestfiles.*`; snapshots and bytecode in `.zest/code/` (J10, J48). |
| `frontend/transform.py` | frontend | The syntax-tree transformation that wraps top-level public functions (J9). Imported only when bytecode isn't cached. |
| `frontend/declarations.py` | frontend | Inert declaration objects: tasks, sources, links, includes, executors, pools, settings, presets, marks, and the parameter and output markers. |
| `frontend/ownership.py` | frontend | The owner of an object, and the module that created it: the nearest module-level frames (J8). |
| `frontend/loader.py` | frontend | Executes Zestfiles as modules in their own directory, collects each namespace's tasks and sources, follows includes, reads the root Zestfile for settings only (J11). |
| `frontend/lower.py` | frontend | Lowers declarations to task specs (§2). |
| `frontend/codedigest.py` | frontend | One pass per Zestfile: normalised body digests, helpers followed transitively, the f-string warning; memoised in `.zest/code/`. |
| `frontend/types.py` | frontend | Converters for the supported types, choice lists and their display (`soc\|alu\|fpu\|… (42)`), "did you mean". |
| `frontend/values.py` | frontend | Raw values and their origins, the precedence chain, prefixes, presets, `zest.local.toml`, conversion, canonical encodings. |
| `frontend/callbacks.py` | frontend | Answers expansion's callbacks: `each(lambda ...)`, choice functions, `@uses` amounts from parameters. |
| `frontend/points.py` | frontend | Named-tuple classes for fan-out keys, served by module `__getattr__` so they pickle (§4). |
| `frontend/walk.py` | frontend | The canonical walk of a return value: its digest and the `Path`s in it (J21). |
| `frontend/settings.py` | frontend | Settings from the five places, read lazily; sizes; `ZEST_*` names with TOML inline tables. |
| `core/ir.py` | core | Task specs, parameter slots, links, output declarations, runs, edges. |
| `core/encoding.py` | core | Canonical encoding of raw typed values. |
| `core/locations.py` | core | Output location hashes (12 hex), templates and `{hash}`, `output-dir`. |
| `core/graph.py` | core | The graph of runs and edges, and walks over it: what a run waits for, which runs consume a result, the chains from a run to the requested runs that need it. |
| `core/expand.py` | core | Expansion (§4): value flow, runs, edges, deferred fan-outs. |
| `core/pathtrie.py` | core | Path trie for write sets and nesting. |
| `core/check.py` | core | The checks before anything runs (§4). |
| `core/keys.py` | core | Named component maps, key digests, component diffs for `--why`. |
| `core/decide.py` | core | `action_for`: what happens to a run before it starts, including the `@modifies` actions (§5). |
| `state/layout.py` | state | Paths under `.zest/`; creating it with `.gitignore` and `CACHEDIR.TAG`; digests of task paths. |
| `state/atomic.py` | state | Write-and-rename, exclusive create, hard-link and directory-rename publishing, moves to `trash/`. |
| `state/fsprobe.py` | state | The probe of atomic, non-replacing operations when `.zest/` is created (J27). |
| `state/hashing.py` | state | sha256 of files and trees, in chunks large enough to release the GIL. |
| `state/fileindex.py` | state | The stat-to-digest memo, fingerprint digests, racily clean files, merging by write-and-rename (J33). |
| `state/manifests.py` | state | One manifest per output location, "being written", fresh identities, walking up for `--what` (J25). |
| `state/entries.py` | state | The entry format, storing and publishing, header lookups (J26). |
| `state/restore.py` | state | Restoring with the restore rule, clones or copies, emptying `out` with rescue (J32, J36). |
| `state/modifies.py` | state | `@modifies` before and after records (J29). |
| `state/history.py` | state | Run records, history per assignment, listings (J34). |
| `state/logs.py` | state | The log record format, zstd for finished logs, reading live and stored logs. |
| `state/usage.py` | state | Usage records and per-task totals. |
| `state/evict.py` | state | Eviction by worth down to the low-water mark (J35). |
| `state/claims.py` | state | Claims, ancestor markers, take-over markers, release (J31). |
| `state/live.py` | state | Heartbeats of invocations and runs; liveness on the same machine and from others. |
| `state/facts.py` | state | The facts interface: headers, manifests, claims and history for a batch of runs. |
| `state/tidy.py` | state | The tidy-up, a slice of `.zest/` at a time (J35). |
| `platform/__init__.py` | platform | Picks the adapter for `sys.platform`. |
| `platform/linux.py` | platform | `FICLONE` clones, `PR_SET_CHILD_SUBREAPER`, boot ID, PID namespace and process start time from `/proc`, pseudo-terminals. |
| `platform/macos.py` | platform | `clonefile`, process groups, boot time, Time Machine exclusion; stubs at first. |
| `platform/windows.py` | platform | Job objects, block cloning, pseudo-console; stubs that raise at first. |

### Tests
```
tests/
  integration/   the existing suite, unchanged
  unit/          core/, state/, frontend/, surfaces/: plain-data and single-process tests
  concurrency/   multi-process tests: publishing, the file index, claims, eviction, tidy-up
  fastpath/      the J45 import-discipline test
  bench/         benchmark projects and timings (marked bench)
```
- `uv run pytest tests/unit tests/fastpath` runs in seconds; run it on every change.
- `uv run pytest tests/integration` runs the whole suite; `-n auto` spreads it over CPUs; `-k` or a file path narrows it, e.g. `uv run pytest tests/integration/test_sh.py -k Quoting`.
- `uv run pytest tests/concurrency` is slower, and Linux only at first.
- `uv run pytest -m bench tests/bench` runs the benchmarks.

Unit tests of `core` pass plain data and need no files or processes. Unit tests of `state` work in `tmp_path`.

## Key interfaces
Every later piece of code passes these around. The sketches show fields only. The classes themselves are `typing.NamedTuple`s, or plain classes with `__slots__` where they need behaviour, and the fixed sets of values are enums (see Code conventions). Dataclasses aren't used where the fast path can reach them (J45).

### Task spec (the IR)
```python
TaskId = str                       # hex digest of the full path
Digest = bytes                     # sha256

class TaskSpec:
    id: TaskId
    full_path: str                 # absolute Zestfile path + name (§2)
    locator: Locator               # how a worker finds the object again (§2)
    kind: Kind                     # TASK or SOURCE
    flags: Flags                   # cached, always, interactive, test, hidden, required
    params: tuple[ParamSlot, ...]
    links: tuple[Link, ...]
    outputs: Outputs
    uses: tuple[Use, ...]          # resource name and a fixed amount or a callback id
    runs_on: tuple[str, ...]
    version: str | None
    marks: tuple[str, ...]
    code_digest: Digest | None     # filled when a key is first needed

class ParamSlot:
    name: str
    role: Role                     # VALUE, NEEDS, OUT, SCRATCH, ARGS, INTERACTIVE
    type_ref: str                  # names a converter in frontend.types
    default: Encoded | None
    keyed: bool                    # False for Unkeyed
    settable: bool                 # can take a value from the command line

class Link:
    param: str | None              # None for the decorator form of needs
    target: TaskId
    fixed: tuple[tuple[str, Encoded], ...]
    each: Each | None              # swept names; values from a list, callback, source or task
    choose: Choose | None          # parameter name and branches

class Outputs:
    template: str | None           # e.g. ".build/sim/seed_{seed}/"
    creates: tuple[str, ...]
    modifies: tuple[str, ...]
    local: tuple[str, ...]
    fingerprint: CallbackId | None

class Run:
    id: RunId                      # digest of task id and the full assignment
    task: TaskId
    assignment: tuple[tuple[str, Encoded], ...]   # every value, Unkeyed included (§4)
    location_hash: str             # 12 hex over the keyed part
    writes: tuple[Write, ...]      # path and kind: OUT, CREATES, MODIFIES
    reads: ReadSetId
```

### Canonical value encoding
```python
class Encoded:
    tag: str      # "none", "bool", "int", "float", "str", "path", "list", "tuple", "dict", "set",
                  # "enum:<module>.<qualname>", "param:<owner>::<name>"
    data: bytes   # canonical bytes of the raw typed form
    text: str     # display form, for templates, --help, --where and rerun commands
```
The bytes are tagged and length-prefixed. Integers are decimal; floats use `float.hex`; strings are UTF-8; a `Path` is absolute and has its own tag, so `"a"` and `Path("a")` differ; lists and tuples keep their order; dicts and sets are sorted by the encodings of their keys or elements; an `Enum` is its class and member name; a `@parameter` value is the argument its function takes (§3).

### Key component map
```python
ComponentMap = Mapping[str, bytes]    # digested in name order
# One component per item of §5:
#   "task", "key-format", "code", "version",
#   "param:<name>", "args",
#   "location:out", "location:creates:<path>", "location:modifies:<dir>",
#   "content:<param>" -> digest of the per-file digests, kept in state/listings/
#   "result:<param>"  -> result digest of each dependency and source
def key(components: ComponentMap) -> Digest
def diff(old: ComponentMap, new: ComponentMap) -> list[Change]   # for --why
```

### The decision function's facts and outcomes
```python
class Action(StrEnum):                 # what happens to a run before it starts
    EVALUATE; UP_TO_DATE; RESTORE; RUN; WAIT; UNKNOWN
    RESTORE_AFTER; SKIP; COMPLETE; STOP          # @modifies only (§6)

class Reason(StrEnum):                 # why: SOURCE, INTERACTIVE, RERUN, ALWAYS, NOT_CACHED, PENDING, NO_ENTRY, ...
    ...

class RunFacts(NamedTuple):
    kind: Kind; flags: Flags
    rerun: bool; force: bool
    downstream_of_interactive: bool
    key: Digest | None                 # None while a dependency hasn't finished
    pending: RunId | None              # the run that makes the key unknown
    entry: EntryHeader | None          # after the task and parameter check
    locations: tuple[LocationState, ...]
        # HOLDS(entry) / BEING_WRITTEN / OTHER / MISSING:
        # from the manifest when planning, from every file's stat when executing
        # The restore rule (`restore.blocked`, and `--force`) and the `local=` copies check
        # (`restore.local_intact`) are applied by the restoration step, not by the decision.
    claim: ClaimHolder | None
    modifies: ModifiesState | None     # current file states against the records
    last: ComponentMap | None          # last run of this assignment, for the reason

class Decision(NamedTuple):
    action: Action
    reason: Reason
    detail: tuple[str, ...]            # the pending run's id, or the changed component and path for --why
```

### The five interfaces (§9)
```python
class Expander:
    def __init__(self, specs: Mapping[TaskId, TaskSpec], raw: Mapping[str, str], ask: Callbacks): ...
    def __call__(self, requested: Sequence[TaskId]) -> Graph: ...        # runs, edges, deferred
    def deferred(self, graph: Graph, node: DeferredId,
                 values: Mapping[str, Sequence[Encoded]]) -> GraphDelta: ...   # swept parameter -> its values

def check(graph: Graph, specs: Mapping[TaskId, TaskSpec]) -> list[CheckError]: ...

def action_for(facts: RunFacts) -> Decision: ...

class Hash(Protocol):                                                     # state
    def files(self, paths: Sequence[str]) -> list[FileDigest]: ...
    def tree(self, root: str) -> TreeDigest: ...

class FactsSource(Protocol):                                              # state
    def __call__(self, queries: Sequence[FactQuery]) -> list[StateFacts]: ...
```
`Callbacks` is the one way out of `expand`: `convert(task, name, raw) -> Encoded | Error`, `each(callback, assignment) -> list[Encoded] | Error`. Its arguments are ids and encodings, so a compiled core could call it through a thin shim.

### Work item, result envelope and executor
```python
class Header:                          # plain text, read before anything is unpickled
    protocol: int; zest_version: str; project_root: str

class WorkItem:
    invocation: str; run: RunId
    task: TaskRef                      # full path, locator, Zestfile snapshot digest
    values: BlobRef                    # converted values, pickled once per invocation
    raw_values: tuple[...]             # only values that couldn't be pickled
    inputs: dict[str, ResultRef]       # dependency and source results
    locations: Locations               # out, creates, modifies directories, local=
    scratch_dir: str | None
    key: Digest | None; components: ComponentMap | None; store: bool
    input_sets: tuple[InputSetRef, ...]          # files with the stats they had when hashed
    dep_manifests: tuple[tuple[str, ManifestId], ...]
    claims: tuple[ClaimRef, ...]       # empty when the run holds no claims
    log: str; interactive: bool

class ResultEnvelope:
    run: RunId
    status: Status                     # OK, FAILED, CANCELLED, NOT_STORED
    value: bytes | None; result_digest: Digest | None
    paths: tuple[str, ...]             # Paths in the return value
    outputs: dict[str, Digest]
    stored: bool
    error: ErrorInfo | None            # type, message, traceback text, TaskFailed or not
    warnings: tuple[str, ...]
    started: float; duration: float

class Executor(Protocol):              # internal (§7)
    name: str
    capacity: Mapping[str, int]        # a resource it doesn't list is unlimited
    max_jobs: int | None
    has_interactive: bool
    def start(self, item: Dispatch, amounts: Mapping[str, int]) -> Handle: ...
    def cancel(self, handle: Handle) -> None: ...
    def close(self) -> None: ...
    # an end reaches the scheduler as an event: (handle, ResultEnvelope or exit status)
```
A spec file holds a header and a list of work items, so a job can take several (§7, §10).

### Which are versioned
| Interface | Crosses | Versioned by |
|---|---|---|
| Task spec | frontend to core, in one process | an `IR_VERSION` constant that a compiled core would check (§9); never stored |
| Canonical encoding | stored inside keys and location hashes | the key format version: changing the encoding changes every key |
| Key component map | stored in entries and history | the key format version, itself a component (§5) |
| Facts, actions, the five interfaces | one process | not versioned; `IR_VERSION` covers their data |
| Work item, result envelope, spec files | processes and machines | the plain header: protocol and package versions (§7) |
| Internal executor interface | one process | not versioned; the public Python executor protocol is the guide's |
| Records under `.zest/` | invocations of different Zest versions on one cache | a format version in each header; a record of another version counts as missing |

## Cross-cutting rules
### The fast-path import test (J45)
- `tests/fastpath/test_imports.py` runs the installed `zest` with `PYTHONPROFILEIMPORTTIME=1` and reads the imported modules from stderr. It runs each command twice and checks the second, so the Zestfiles' bytecode is cached.
- Commands: `zest`, `zest --list --all`, `zest synth --help`, `zest synth --where`, `zest __complete synth w` and `zest __complete ''`.
- Never imported by these: `pickle`, `_pickle`, `subprocess`, `threading`, `pytest`, `_pytest`, `inspect`, `dataclasses`, `concurrent.futures`, `multiprocessing`, `zest.exec.*`, and `zest.state.*`.
- `--what`, `--log` and `--cache` have their own list: they may import the `state` modules that read records, but not `pickle`. Entry headers, manifests and history records are therefore in a plain format; only return values are pickled.
- The test project imports only `zest` and the standard library. A second project uses `@pytest.mark` and is expected to import pytest, which documents the cost (J46).
- It also checks that these commands create no `.zest/runs/` directory and no cache entries.

### Platform adapters
- **Linux, first and complete:** clones with the `FICLONE` ioctl and a plain copy when it fails; `prctl(PR_SET_CHILD_SUBREAPER)` through `ctypes`, in workers and in the invoker only, never on the fast path; process groups and `os.pidfd_open` for stopping and waiting; boot ID from `/proc/sys/kernel/random/boot_id`; the PID namespace from `/proc/self/ns/pid`; process start time from `/proc/<pid>/stat`; pseudo-terminals with `pty.openpty` and `os.login_tty`.
- **macOS, stubbed:** `clonefile` through `ctypes` with a copy fallback; process groups without subreaping (an accepted risk, J7); boot time from `sysctl`; the Time Machine exclusion. Anything not yet written raises an error that names the platform and the operation.
- **Windows, stubbed:** one module whose functions raise, so `zest` stops at start with a clear message. The adapter's operations are the ones Windows will need: job objects, a non-replacing rename, block cloning on ReFS, and the pseudo-console.
- The adapter's operations: `clone_file`, `become_subreaper`, `start_in_group`, `stop_tree`, `wait_stopped`, `boot_id`, `pid_namespace`, `process_start_time`, `is_alive`, `open_pty`, `exclude_from_backup`.

### Errors and exit codes
- Exit codes are those of §7 and J49: 0 on success; 1 when a task or source fails; 2 for a usage error; 130 after Ctrl-C. Lower layers raise Zest's own exception classes (`UsageError`, `CheckError`, `RunFailed`), `surfaces/cli` maps each to one exit code, and a unit test checks that every error class has a code.
- Errors go to stderr, starting with `error:`, the first line saying what is wrong and the next what to do: "did you mean" suggestions, `--force`, or a rerun command. Warnings start with `warning:` and don't change the exit status. Zest never reads the terminal to ask a question.
- Failure chains follow the guide's example: `check_timing → synth (top=alu width=16) failed`, then `rerun with: zest synth top=alu width=16`.
- `NO_COLOR` turns colour off and `COLUMNS` sets the width, as the harness expects.

## Code conventions
These hold for all code under `src/zest/`. The wording of docstrings and comments follows `CLAUDE.md` in the repository.

### Imports
- Imports are absolute (`from zest.state import manifests`) and at the top of the module.
- The fast-path import test (J45) is the only reason to import inside a function. `surfaces/cli` imports `session.invocation` only for commands that go past lifecycle step 4, so `session.invocation`, `session.graphing`, `session.planning`, `session.items`, `exec` and `state` import everything at the top. A module the fast path reaches (`surfaces`, `frontend`, `core`, `session.fastpath`) imports a module the test forbids inside the one function that needs it, with a comment naming what it keeps off the fast path.

### Types and values
- Every function and method annotates its parameters and its return type, and ruff's `ANN` rules enforce it. `Any` is for values from a Zestfile only.
- A record is a `typing.NamedTuple` with a docstring under each field that needs one. A class with behaviour is a plain class; one that the fast path reaches has `__slots__`.
- A fixed set of values is an enum: `IntFlag` for flags, `StrEnum` or `IntEnum` for the rest. Where a value is hashed or written to `.zest/`, its bytes are what the key format or record format says, not the enum's `repr`.

### State and guards
- An object's attributes are set in its constructor and aren't None afterwards. Something that exists only after a step (the open `.zest/`, the executor, the graph) belongs to an object that step returns, and code that needs it takes that object as a parameter.
- A condition is checked once. A function doesn't check again what its caller or a decision has already established, and doesn't handle a case that can't happen.
- A function returns None for one documented reason ("no entry for this key"). One that can fail to give a result in several ways returns a type that names each, or raises.
- An `except` names the failure it expects, as narrowly as the standard library allows, and a comment says why ignoring it is safe when that isn't obvious. A reader of a record under `.zest/` treats a missing file, bytes it can't parse and another format version as missing (§6, *Which are versioned*). A `KeyError` or `TypeError` from a record of the right format is a bug, and propagates.
- `getattr` with a default is for objects from a Zestfile or the standard library whose type varies, not for Zest's own classes.
- Cleanup that has to happen in order uses `contextlib.ExitStack`, with each step registered where its resource is acquired.

### Names
- `run_id` is a `RunId` and `run` is a `Run`; likewise `task_id` and `spec`. A parameter doesn't change meaning halfway through a function.
- A name says what the value is for: `MAX_NOT_RUN_LISTED`, not `_NOT_RUN_SHOWN`.

### Docstrings
Docstrings are Google style, and ruff's `D` rules check them with `convention = "google"`.

- Every module, class and function has one, private functions included. A function so short that its name and types say everything (a one-line property, a `__repr__`) may have a one-line docstring.
- The first line says what a caller uses it for. A paragraph after it adds what the caller can't see from the signature: when it returns None, what it costs, what it assumes.
- `Args:` lists every parameter, with what it means rather than its type. `Returns:` says what comes back, `Yields:` for a generator, and `Raises:` lists each exception a caller is expected to handle. `Attributes:` documents a class's public attributes; a `NamedTuple` documents its fields with a docstring under each instead.
- References name a page and section that exist: "wiki Architecture §7, *Scheduler*", "J45".

```python
def entry_facts(spec: TaskSpec, key: bytes, locations: Sequence[str], check_files: bool) -> EntryFacts | None:
    """Look up the cache entry for a run's key, and say whether its output locations hold that entry.

    The decision function needs both to tell "up to date" from "restore" (wiki Architecture §5).

    Args:
        spec: The task the run belongs to.
        key: The run's cache key.
        locations: The run's output locations, as absolute paths.
        check_files: Compare every file's stat with its location's manifest. Without it, a location
            holds the entry when its manifest names the entry, which is what `--plan` uses.

    Returns:
        The entry's header and one state per location, in the order of `locations`; None when there is
        no entry for this key, or the entry belongs to another task or other parameter values.
    """
```

**What Zestfile authors use** (everything `zest/__init__.py` exports, and `sh`) has fuller docstrings, because editors show them to people writing Zestfiles. Each has the sections above plus:
- an `Examples:` section with at least one short Zestfile snippet, written the way the guide writes them;
- the rules a user can break, and the error they get when they do;
- a link to the section of [Zestfiles.md](https://github.com/Jezza672/zest/blob/main/docs/Zestfiles.md) that describes it.

The guide stays the reference; the docstring is what a reader needs without leaving the editor.
