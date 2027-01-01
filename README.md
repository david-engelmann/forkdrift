# forkdrift

Tells whether two recorded artifacts that state the same interface actually diverge, and reconciles the divergences over recorded branch states. Everything works from recorded files, and nothing is executed.

Forkdrift is a command line tool that works over recorded artifacts, the plain text statements of one interface that two runs of a system leave behind. Its compare command reads two artifacts, compares their statements one by one, and prints a report of every divergence it finds, quoting the lines that disagree. A sweep compares one baseline artifact against several others in turn and attributes every divergence to the pair that raised it. The reconcile subcommand takes those divergences as records, one divergence block at a time in the form compare prints, and reconciles the pair over two recorded branch states. Everything forkdrift does works from recorded files, and nothing is executed.

[![CI](https://github.com/david-engelmann/forkdrift/actions/workflows/ci.yml/badge.svg)](https://github.com/david-engelmann/forkdrift/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

```console
$ ./target/debug/forkdrift compare examples/run-a.tape examples/run-b.tape
divergence shard-store store result-type
  left (examples/run-a.tape) operation store = ack
  right (examples/run-b.tape) operation store = receipt
divergence shard-store timeout term-value
  left (examples/run-a.tape) timeout = 30
  right (examples/run-b.tape) timeout = 45
```

## Run it

Clone the repository, build it, and stage one recorded divergence across two authors' branch states. The top of this page shows the detector's half. This is the reconcile half, reading the record the detector prints.

```sh
git clone https://github.com/david-engelmann/forkdrift.git
cd forkdrift
cargo build --quiet
./target/debug/forkdrift reconcile stage examples/branch-a.state examples/branch-b.state examples/reconcile-divergences.txt
```

```text
interface shard-store
authors engineer-a engineer-b
clean: replicas, timeout
conflicting: store
one-sided: cache-ttl (left only)
missing: none
```

Both branches agree on replicas and timeout, they disagree on the result type of store, and only engineer-a's branch sets cache-ttl.

<picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/media/forkdrift-reconcile-stage-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/media/forkdrift-reconcile-stage-light.svg">
    <img alt="forkdrift reconcile stage of two recorded branch states, captured from the command above" src="docs/media/forkdrift-reconcile-stage-light.svg" width="880">
</picture>

The same pair, handed back as one sized task, is the output below.

```sh
./target/debug/forkdrift reconcile handback examples/branch-a.state examples/branch-b.state examples/reconcile-divergences.txt
```

```text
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
    <source media="(prefers-color-scheme: dark)" srcset="docs/media/forkdrift-reconcile-handback-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/media/forkdrift-reconcile-handback-light.svg">
    <img alt="forkdrift reconcile handback of two recorded branch states, captured from the command above" src="docs/media/forkdrift-reconcile-handback-light.svg" width="880">
</picture>

## Scope and boundaries

| forkdrift does | forkdrift does not |
|---|---|
| Compare two recorded artifacts of one interface and quote both lines of every divergence | Watch, run, or query a live system |
| Compare values by numeric worth when both sides read as numbers, and ignore statement order | Treat a renamed or revalued label as a divergence |
| Sweep one baseline against several artifacts and attribute each divergence to its pair | Compare the other artifacts of a sweep with each other |
| Stage a divergence record across two recorded branch states, and hand back one sized task per divergence | Detect divergences in reconcile, or check a record against the branch states |
| Refuse a malformed or unreadable file, or two different interfaces, with one error line and exit status 2 | Edit a run, a branch, or a definition to settle a divergence |

## Related repos

These tools sit beside forkdrift in the same fleet operations group. Each one reads recorded files and works on its own.

- [thirdshift](https://github.com/david-engelmann/thirdshift) runs a stocked backlog of agent tasks through a usage window and writes a morning brief of the run.
- [cuesheet](https://github.com/david-engelmann/cuesheet) lists the actions available to an agent at one decision point, in context, and never executes one.
- [odradek](https://github.com/david-engelmann/odradek) reads a recorded cluster snapshot, sorts its entries into proven zombies and suspects with the evidence for each, and plans a quarantine for a proven zombie.
- [muda](https://github.com/david-engelmann/muda) charges reverted diffs, redone tasks, and fix-forwards to the instruction that caused them.
- [paceghost](https://github.com/david-engelmann/paceghost) reads recorded task runs and field days and prints reports over them.
- [deadheat](https://github.com/david-engelmann/deadheat) races two attempts at the same task and decides the winner from the recorded results.

## Docs

- [How forkdrift works](docs/README.md) covers the artifact, divergence record and branch state formats, the four divergence kinds, compare, sweep and reconcile, and the exit codes.
- [docs/media/](docs/media/forkdrift-reconcile-stage-light.svg) holds captured runs of the reconcile stage and [handback](docs/media/forkdrift-reconcile-handback-light.svg) commands shown above.
- [examples/](examples/README.md) lists every committed input and the output each command prints for it.
- [CONTRACT.md](CONTRACT.md) is the specification every behaviour is held to.

## Install

Forkdrift is a Rust crate that builds from source with cargo.

```sh
git clone https://github.com/david-engelmann/forkdrift.git
cd forkdrift
cargo build
```

The binary lands at target/debug/forkdrift, and the test suite runs with `cargo test`.

## Quickstart

From the repository root, with the committed examples.

```sh
./target/debug/forkdrift compare examples/run-a.tape examples/run-b.tape
```

The command prints the divergence report at the top of this page and exits with status 1, because the two artifacts diverge. Two artifacts that agree print nothing and exit with status 0.

## Usage

### compare

`forkdrift compare <left> <right>` reads two recorded artifacts and prints one block for each divergence, naming the interface, the name the divergence stands over, and its kind, and quoting the line each side states. The kinds are term-value, where a term carries a different value, result-type, where an operation states a different result type, excluded-but-defined, where one side excludes a name the other defines, and presence, where one side makes a statement, a term or an operation, that the other side does not make in the same form. A value compares by exact decimal worth only when it matches the number grammar of the format, and a value outside the grammar compares as text. The run at the top of this page is a compare, and the committed examples carry its output beside the inputs as examples/divergences.txt.

### sweep

`forkdrift sweep <baseline> <other>...` compares one baseline artifact against each of several others in turn. Every comparison in a sweep is exactly the pairwise comparison, and the document prints one pair header per pair and attributes every divergence to the pair that raised it.

```console
$ ./target/debug/forkdrift sweep examples/run-a.tape examples/run-b.tape examples/presence-b.tape
pair left (examples/run-a.tape) right (examples/run-b.tape)
divergence shard-store store result-type
  left (examples/run-a.tape) operation store = ack
  right (examples/run-b.tape) operation store = receipt
divergence shard-store timeout term-value
  left (examples/run-a.tape) timeout = 30
  right (examples/run-b.tape) timeout = 45
pair left (examples/run-a.tape) right (examples/presence-b.tape)
divergence shard-store replicas term-value
  left (examples/run-a.tape) replicas = 3
  right (examples/presence-b.tape) replicas = 4
divergence shard-store store presence
  left (examples/run-a.tape) operation store = ack
  right (examples/presence-b.tape) interface shard-store
```

### reconcile

`forkdrift reconcile` does the session work over the detector's records. The divergence record format the detector prints and the branch state format each stand at version 1 under the contract, and the reconcile forms read the detector's records as printed, against two recorded branch states. A record is one divergence block. A sweep document is not a record, because it carries its blocks under pair headers, and the forms refuse it whole, while a block lifted out of it reads as the record it is. The subcommand performs no detection of its own.

The stage form, `forkdrift reconcile stage <left> <right> <record>`, reads the two branch states and one record and prints the cross-apply report, staging each reported name as clean, conflicting, one-sided, or missing across the two states. The handback form, `forkdrift reconcile handback <left> <right> <record>...`, reads the two branch states and a bundle of one or more records and prints the handback, one sized task per divergence in the bundle.

The committed examples carry one session as `examples/branch-a.state`, `examples/branch-b.state`, and `examples/reconcile-divergences.txt`, and the handback it prints stands beside the inputs as `examples/handback.txt`.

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

Every command reads only the files it is handed. An artifact that cannot be read or does not parse refuses with one error line and exit status 2, and a malformed invocation exits with status 2. A source name that carries a line break is refused before anything prints it, so a name cannot splice a forged row into a report. A value whose exponent runs past the conversion limit refuses at exit status 1 when the comparison has to convert it, and two values written identically agree before any conversion.

## Status

The tool is complete at the surface its contract describes, with no stubbed or held back part, and the full CI gate runs on every change. Round 10 landed in PR 22, widening the help short guard to every command in the tree and closing the root table gap in the long pin. Round 11 landed in PR 24, stating the fold contract for crosscurrent to join this repo as a reconcile subcommand, with the hand-off formats standing as versioned contracts. Round 12 landed in PR 26, building the reconcile subcommand with crosscurrent's suite and corpus carried across, proven against the standing crosscurrent binary with no behavioural difference. Round 13 landed in PR 28, closing the fold in the storefront and the voice, with the one description restated for the combined tool and the two carried print failure lines renamed to name forkdrift under a stated amendment. Round 14 landed in PR 30, completing the description pin's positional form and closing the fold's three open notes, the key construction's double clone removed, the bundle identity's two readings reconciled on the record, and the never equal sentence adjudicated with pins. Round 15 landed in PR 32, pinning the preprocess walk's branches by sixty-seven direct unit tests, with the separator arms separated on the empty tail the census had first stated as a bound. Round 16 landed in PR 34, firing the branch state reader behind the handback command in thirty-one committed corpus cases. Round 17 landed in PR 36, firing the divergence record reader behind the handback command in thirty-two committed corpus cases. Round 18 landed in PR 38, firing the divergence record reader's sibling shapes behind the handback command in fifteen committed corpus cases. Round 19 landed in PR 40, firing the branch state reader's keyword spellings behind the handback command in twelve committed corpus cases. Round 20 landed in PR 42, firing the cross-apply classification behind the stage command in eight committed corpus cases. Round 21 landed in PR 44, firing the handback sizing rule behind the handback command in six committed corpus cases. Round 22 landed in PR 46, firing the comparison values and documents behind the compare and sweep commands in six committed corpus cases. Round 23 landed in PR 48, firing the staging value grammar behind the reconcile stage command in six committed corpus cases. Round 24 landed in PR 50, firing the bundle union behind the reconcile handback command in six committed corpus cases. Round 25 landed in PR 52, firing the result kind block rule behind the reconcile handback command in six committed corpus cases. Round 26 landed in PR 54, firing the excluded block row sorting behind the reconcile handback command in six committed corpus cases. Round 27 landed in PR 56, firing the presence block shapes behind the reconcile command in six committed corpus cases. Round 28 landed in PR 58, firing the handback task ordering behind the reconcile handback command in six committed corpus cases. Round 29 landed in PR 60, firing the stage report composition behind the reconcile stage command in seven committed corpus cases. Round 30 landed in PR 62, firing the branch state reader line order behind the handback command in six committed corpus cases. Round 31 landed in PR 64, firing the branch state reader edges behind the reconcile command in six committed corpus cases. Round 32 landed in PR 66, firing the whole record order behind the reconcile handback command in six committed corpus cases. Round 33 landed in PR 68, firing the stage value equality spellings behind the reconcile stage command in six committed corpus cases. Round 34 landed in PR 70, firing the stage report treatment of label only definitions behind the reconcile stage command in six committed corpus cases. Round 36 landed in PR 78, pinning the compare command's reading of the two source definitions in eight committed corpus cases. Round 37 landed in PR 82, pinning the right source definition in six committed corpus cases. Round 38 landed in PR 85. Round 39 landed in PR 90. Round 40 landed in PR 96. Round 41 landed in PR 99. Round 42 landed in PR 103. Round 43 landed in PR 107. Round 44 landed in PR 111. Round 45 landed in PR 115. Round 46 landed in PR 119. Round 47 landed in PR 123. Round 48 landed in PR 127. Round 49 landed in PR 131. Round 50 landed in PR 135. Round 51 landed in PR 139. Round 52 landed in PR 143. Round 53 landed in PR 147. Round 54 landed in PR 151. Round 55 landed in PR 153. Round 56 landed in PR 156. Round 57 landed in PR 162. Round 58 landed in PR 165. Round 59 landed in PR 168. Round 60 landed in PR 172. Round 66 landed in PR 195. Round 67 landed in PR 199. Round 68 landed in PR 203. Round 69 landed in PR 205. Round 70 landed in PR 208. Round 71 landed in PR 211. Round 72 landed in PR 214. Round 73 landed in PR 217. Round 74 landed in PR 222. Closed rounds 74 of 100.

## License

MIT. See [LICENSE](LICENSE).
