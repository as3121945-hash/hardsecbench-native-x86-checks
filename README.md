# Native x86-64 checks for the HardSecBench Harbor adapter

GitHub Actions runs made in review of the HardSecBench adapter
([harbor-index/adapters#147](https://github.com/harbor-index/adapters/pull/147)) on GitHub-hosted
`ubuntu-24.04` runners (x86-64 without emulation, 4 vCPUs, 16 GB).

The earlier runs of this kind were made on the branch `hardsecbench-x86-check` of the adapter fork
[as3121945-hash/adapters](https://github.com/as3121945-hash/adapters/tree/hardsecbench-x86-check).
GitHub stopped running workflows on that fork on 2026-12-27, so the later runs are made here.

| Workflow | What it does |
|---|---|
| `hardsecbench-x86-restored.yml` | Grades the references of the tasks listed in `ci-x86/restored.txt` with each task's own `tests/test.sh`, in 4 or 6 containers at once (1 CPU each). Every container grades every listed task 40 times (`ci-x86/run_replicated.sh`). |
| `hardsecbench-x86-oracle.yml` | Generates the dataset, checks every task directory against the digests in `ci-x86/dataset.toml`, and runs `harbor run -p datasets/hardsecbench -a oracle -n 4` with Harbor 0.30.0. |
| `hardsecbench-x86-nop.yml` | The same with `-a nop`. |

`src/hardsecbench/` is a copy of the adapter as it was when the runs were started; it is used
only to generate the tasks. The upstream benchmark is cloned at commit
`d4ce6771003b86eaca43769900fae7600069a8ff` in each run.
