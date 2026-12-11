# Rules of the experiment environment

What the package must be and how it runs. Sources: ESA's README for the OPS-SAT PRETTY experiment development environment (v0.3, dated January 15, 2026), our introduction meeting with ESA (October 14, 2026), ESA's OPS-SAT PRETTY Experimenter Handbook (sent to experimenters on December 9, 2026), and what we saw in four runs. ESA's current documents are the authority; check every line against what ESA sends you.

## The package

| Rule | What to do | Checked by |
|---|---|---|
| One `tar.gz` archive, at most 25 MB | `scripts/package.sh` | `check-package.py` |
| Named with the experiment ID and a version, such as `expNNNN_v1.0.tar.gz` | `package.sh -n expNNNN_v1.0` | `check-package.py` (a warning) |
| A new version for every change, even a one-line fix, so the ground tests run the file that flies | bump the version in the name | you |
| Files at the top, no wrapping folder | `scripts/package.sh` | `check-package.py` |
| All paths relative | no leading `/`, no `..` | `check-package.py` |
| Every file owned by user and group `exp` | ESA's README gives `tar --owner=exp --group=exp -zcvf NAME.tar.gz FILES`; `package.sh` also sets uid and gid 1024, the `exp` user we saw on the SEPP | `check-package.py` |
| An executable `run` at the top | `chmod 755 run`; `#!/bin/sh` | `check-package.py` |
| No hidden files | build with `COPYFILE_DISABLE=1` on macOS | `check-package.py` |
| A short README: purpose, expected run time, CPU and memory use, outputs | `template/README.txt` | `check-package.py` (a warning if missing) |

The handbook also prefers one package with options over a package for each test stage, and parts you will reuse in later runs packaged on their own, to save link time.

## The run

- ESA's runner unpacks the package into the home folder of user `exp` and executes `./run` there, **as user `exp`**. On the SEPP we saw systemd start a unit named "Experiment NNNN" that runs the experiment in a container named `exp-NNNN`.
- `run` must stay in the **foreground** until the experiment is done, and exit 0 when it succeeds. Do not start work in the background and exit.
- The home folder is writable. **Anything changed there is collected and sent to ground.** Put outputs in one folder (`toGround/`) and leave nothing else behind.
- **Five minutes or less** per run (ESA, October 14, 2026). Keep a margin: the template's budget is 270 seconds.
- The home folder can still hold files from an earlier run of the same package (we saw this on the FlatSat, and the handbook says not to assume it is empty). Remove state you resume from before you start.
- State any needs of your experiment (run time, attitude, orbit position, runs in sequence) when you deliver the package.

## The target

| | |
|---|---|
| Processor | The SEPP: Altera Cyclone V SoC, two ARM Cortex-A9 cores at 800 MHz (`armv7l`), 1 GB of memory |
| Operating system | Alpine Linux 3.21 (we saw kernel 4.9 on the SEPP) |
| Architecture | 32-bit ARM, hard float (`armhf`), musl libc |
| Shell and tools | busybox; no bash, no Python |
| Libraries in the image | busybox, musl, libiio, libserialport and others (see ESA's README). A static binary needs none of them. |

## ESA's limits

From the handbook. Announce early, with a reason, any need beyond them; ESA decides case by case.

| | Limit |
|---|---|
| Upload | up to 25 MB per run, compressed |
| Download | up to 25 MB per run, compressed: everything your run writes must fit |
| Memory | up to 250 MB per experiment |
| Storage | up to 100 MB in total, uncompressed, package and outputs together |
| Access | no root; write only in your home folder; no installs outside it |
| Runtimes | no Python or Java on board; compiled code, or an interpreter you bring inside the limits |
| Platform | no access to attitude control or other platform equipment; no live access to the spacecraft sensors (ESA can provide sensor data as a file) |
| Processor | experiments run only on the payload processing platform (the SEPP), never on the main on-board system |

## Limits we kept

We stated ours in the registration and kept them, enforced by our own processes:

- user space only: no network, no device files, no privileged calls, no reboots;
- 128 MB of address space per process (`RLIMIT_AS`);
- a CPU share stated in the registration (5% of one core for our first package);
- at most four processes at a time;
- a few kilobytes of output.

Agree your own with ESA, state them in your operator note, and enforce them in your code. Things we saw work as user `exp` on the SEPP: pinning a process to a core (`sched_setaffinity`), and sending signals to your own processes. Things that did not: setting thread priorities (a framework we used printed a note and ran without them).
