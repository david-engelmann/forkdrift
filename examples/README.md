# Examples

Every file here is synthetic and written for this repo. The output files are what the commands in the Outputs table print for the inputs beside them.

## Artifacts

| File | What it states |
|---|---|
| [run-a.tape](run-a.tape) | The shard-store interface from run a, the baseline of most examples |
| [run-b.tape](run-b.tape) | Run b, with a different timeout, a different store result type, and a renamed label |
| [presence-a.tape](presence-a.tape) | Run c, which drops the store operation and adds a purge operation |
| [presence-b.tape](presence-b.tape) | Run d, with a different replica count and no store operation |
| [presence-run-a.tape](presence-run-a.tape) | Run e, the source of the reconcile records, with cache-ttl, purge, and an excludes line |
| [presence-run-b.tape](presence-run-b.tape) | Run f, which defines the name run e excludes |

## Branch states and records

| File | What it is |
|---|---|
| [branch-a.state](branch-a.state), [branch-b.state](branch-b.state) | Two authors' branch states for the first reconcile session |
| [reconcile-divergences.txt](reconcile-divergences.txt) | One divergence record for that session |
| [presence-branch-a.state](presence-branch-a.state), [presence-branch-b.state](presence-branch-b.state) | Two authors' branch states for the second session |
| [bundle-divergences-a.txt](bundle-divergences-a.txt), [bundle-divergences-b.txt](bundle-divergences-b.txt) | Two record files lifted from the compare of run e and run f, sharing the timeout block, read together as one bundle |

## Outputs

| File | Command that prints it |
|---|---|
| [divergences.txt](divergences.txt) | `./target/debug/forkdrift compare examples/run-a.tape examples/run-b.tape` |
| [presence-divergences.txt](presence-divergences.txt) | `./target/debug/forkdrift compare examples/presence-a.tape examples/presence-b.tape` |
| [reconcile-presence-divergences.txt](reconcile-presence-divergences.txt) | `./target/debug/forkdrift compare examples/presence-run-a.tape examples/presence-run-b.tape` |
| [sweep-divergences.txt](sweep-divergences.txt) | `./target/debug/forkdrift sweep examples/run-a.tape examples/run-b.tape examples/presence-a.tape examples/presence-b.tape` |
| [handback.txt](handback.txt) | `./target/debug/forkdrift reconcile handback examples/branch-a.state examples/branch-b.state examples/reconcile-divergences.txt` |
| [presence-handback.txt](presence-handback.txt) | `./target/debug/forkdrift reconcile handback examples/presence-branch-a.state examples/presence-branch-b.state examples/reconcile-presence-divergences.txt` |
| [bundle-handback.txt](bundle-handback.txt) | `./target/debug/forkdrift reconcile handback examples/presence-branch-a.state examples/presence-branch-b.state examples/bundle-divergences-a.txt examples/bundle-divergences-b.txt` |

The README first-run also runs `./target/debug/forkdrift reconcile stage examples/branch-a.state examples/branch-b.state examples/reconcile-divergences.txt`. That report is shown there and is not stored as a committed output file in this directory.

Run them from the repository root after `cargo build`. To check one against its committed output, compare the two.

```sh
./target/debug/forkdrift compare examples/run-a.tape examples/run-b.tape | diff - examples/divergences.txt
```

The diff prints nothing when they match.
