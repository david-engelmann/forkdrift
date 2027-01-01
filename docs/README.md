# How forkdrift works

Forkdrift answers two questions about recorded files. Do two artifacts that state the same interface actually disagree, and if they do, what does it take to reconcile the disagreement across two branches. The compare and sweep commands answer the first, and the reconcile subcommand answers the second from the records compare prints. Nothing is run, and nothing beyond the files named on the command line is read.

[CONTRACT.md](../CONTRACT.md) is the specification. This page is a reader's guide to it, and where the two differ the contract wins.

## Artifacts

An artifact is the plain text statement of one interface that a run left behind.

```
interface shard-store

replicas = 3
timeout = 30
operation fetch = record
label primary = node-a
excludes = legacy-mode
```

Blank lines and lines whose first non-space character is `#` are skipped. The first remaining line names the interface. Every later line is one of four statements.

| Statement | Form | Compared |
|---|---|---|
| Term | `<name> = <value>` | by value |
| Operation | `operation <name> = <result type>` | by result type |
| Label | `label <name> = <value>` | never, labels are local notes |
| Excludes | `excludes = <name>, <name>, ...` | against what the other side defines |

Leading and trailing whitespace is stripped, runs of spaces inside a value count as one, and statement order never matters. Two values that both read as numbers compare by worth, so `30` and `30.0` agree. An artifact that repeats a name, leaves a value empty, matches no statement form, or defines a name its own excludes line forbids is refused.

## The four divergence kinds

| Kind | Raised when |
|---|---|
| term-value | Both sides state a term and the values differ |
| result-type | Both sides state an operation and the result types differ |
| excluded-but-defined | One side excludes a name the other side defines |
| presence | One side states a term or operation the other side does not state in the same form |

A divergence prints as one block, naming the interface, the name, and the kind, then quoting the line from each side with the source it came from. A side with nothing to quote for a presence divergence quotes its interface line. Blocks are sorted by interface, then name, then kind, so the same pair always prints the same bytes.

```console
$ ./target/debug/forkdrift compare examples/run-a.tape examples/presence-a.tape
divergence shard-store purge presence
  left (examples/run-a.tape) interface shard-store
  right (examples/presence-a.tape) operation purge = ack
divergence shard-store store presence
  left (examples/run-a.tape) operation store = ack
  right (examples/presence-a.tape) interface shard-store
```

## compare and sweep

`forkdrift compare <left> <right>` prints the divergence blocks for one pair. Two artifacts that name different interfaces are refused, because the comparison is defined over one interface.

`forkdrift sweep <baseline> <other>...` runs the same pairwise comparison of the baseline against each other artifact in turn. Each pair prints under its own `pair` header line, so every divergence is attributed to the pair that raised it. The other artifacts are not compared with each other.

## Reconcile

The reconcile subcommand reads the records compare prints and two recorded branch states, and does the session work over them. It detects nothing on its own and never re-derives a divergence the record does not carry. It checks a record against the branch states by interface: when the two states name different interfaces, or a record names an interface other than theirs, the session is refused. It does hold a record to its own shape, so a record whose blocks name different sources in their rows is refused.

### Divergence records

A record is one divergence block exactly as compare prints it. A file may hold several blocks. A sweep document is not a record, because its blocks stand under pair headers, and reconcile refuses it whole.

### Branch states

A branch state is an artifact with an author line after the interface line, and optional `breaking <name>` lines that mark a change as breaking.

```
interface shard-store
author engineer-b

replicas = 3
timeout = 30
operation store = receipt
breaking store
```

### stage

`forkdrift reconcile stage <left> <right> <record>` reads two branch states and one record and prints the cross-apply report. Every name the report covers is staged as clean, conflicting, one-sided, or missing across the two states.

The first-run command in the README is also captured here.

<picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/forkdrift-reconcile-stage-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="media/forkdrift-reconcile-stage-light.svg">
    <img alt="forkdrift reconcile stage of two recorded branch states" src="media/forkdrift-reconcile-stage-light.svg" width="880">
</picture>

### handback

`forkdrift reconcile handback <left> <right> <record>...` reads two branch states and a bundle of one or more records and prints one sized task per divergence in the bundle. A task names the authors and the kind, quotes the two lines from the record, and carries a size, a score, the factors behind the score, and the staging counts.

```console
$ ./target/debug/forkdrift reconcile handback examples/branch-a.state examples/branch-b.state examples/reconcile-divergences.txt
task shard-store store
authors engineer-a engineer-b
kind result-type
  left (examples/branch-a.state) operation store = ack
  right (examples/branch-b.state) operation store = receipt
size large score 7
factors definitions 2, result-type yes, breaking yes
staging clean 2, conflicting 1, one-sided 1, missing 0
```

<picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/forkdrift-reconcile-handback-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="media/forkdrift-reconcile-handback-light.svg">
    <img alt="forkdrift reconcile handback of two recorded branch states" src="media/forkdrift-reconcile-handback-light.svg" width="880">
</picture>

Both record and branch state formats stand at version 1 in the contract, and any change to either grammar raises its version.

## Exit codes

| Status | Meaning |
|---|---|
| 0 | compare or sweep found no divergence, or reconcile printed its report or handback |
| 1 | compare or sweep found at least one divergence, or had to convert a value whose exponent runs past the conversion limit |
| 2 | A refusal, printed as one line starting `error:` on standard error |

When standard output or the error stream cannot take the text, the status is 120 or another nonzero status the contract names.

A refusal covers a file that cannot be read, a malformed artifact, record or branch state, two different interfaces, a source name with a line break in it, and a malformed invocation. A refusal never prints a partial report.

```console
$ ./target/debug/forkdrift compare examples/run-a.tape examples/nope.tape
error: cannot read examples/nope.tape, No such file or directory
```

## Where it lives in the source

| Part | File |
|---|---|
| Artifact reader and number worth | [src/artifacts.rs](../src/artifacts.rs) |
| Comparison, the compare and sweep documents | [src/divergence.rs](../src/divergence.rs) |
| Refusals of compare and sweep | [src/errors.rs](../src/errors.rs) |
| Record reader | [src/reconcile/records.rs](../src/reconcile/records.rs) |
| Branch state reader | [src/reconcile/states.rs](../src/reconcile/states.rs) |
| Staging, the cross-apply report | [src/reconcile/staging.rs](../src/reconcile/staging.rs) |
| Sized tasks, the handback | [src/reconcile/tasks.rs](../src/reconcile/tasks.rs) |
| Command line and exit codes | [src/main.rs](../src/main.rs) |
