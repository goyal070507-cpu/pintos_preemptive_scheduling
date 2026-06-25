# PintOS — Preemptive CPU Scheduling

Implementation of preemptive CPU scheduling in the **PintOS** kernel's Threads module, built as an Operating Systems course project. The project replaces PintOS's default busy-wait/FIFO scheduling with a non-busy-wait alarm clock, a priority-based preemptive scheduler with priority donation, and a Multi-Level Feedback Queue Scheduler (MLFQS).

📄 **[Full technical report](./REPORT.pdf)** — design rationale, implementation details, test results, and scheduler comparison.

---

## What was implemented

| Phase | Component | Files changed |
|---|---|---|
| 1 | Environment setup | `Make.vars` |
| 2 | Alarm Clock + Priority Scheduler | `timer.c`, `thread.c`, `thread.h` |
| 3 | Priority Donation | `synch.c`, `synch.h`, `thread.c`, `thread.h` |
| 4 | MLFQS (advanced scheduler) | `thread.c`, `thread.h`, `fixed-point.h` (new) |

**Alarm Clock.** `timer_sleep()` no longer busy-waits. The calling thread is blocked and added to a sleep list with its wake-up tick; the timer interrupt handler unblocks threads whose wake-up time has arrived.

**Priority Scheduling.** The ready queue, semaphore wait lists, and condition variable queues use ordered insertion (`list_insert_ordered`) instead of FIFO, so the highest-priority ready thread always runs next.

**Priority Donation.** Solves priority inversion: a thread waiting on a lock temporarily donates its priority to the lock holder. Nested donation is supported by walking the lock-holder chain. `base_priority`, `locks_held`, and `waiting_on_lock` were added to `struct thread` to track this.

**MLFQS.** Dynamically recalculates thread priority from `recent_cpu`, `load_avg`, and `nice`, using 17.14 fixed-point arithmetic (`fixed-point.h`, since the kernel has no floating point). Priority donation is disabled in this mode, per the PintOS spec.

---

## Test results

22 of 27 tests pass under QEMU. The 5 remaining MLFQS tests (`mlfqs-recent-1`, `mlfqs-load-60`, `mlfqs-load-avg`, `mlfqs-fair-2`, `mlfqs-fair-20`) time out — they simulate several minutes of real-time execution and QEMU on the dev VM runs slower than real-time. MLFQS correctness is confirmed by the shorter passing tests (`mlfqs-load-1`, `mlfqs-nice-2`, `mlfqs-nice-10`, `mlfqs-block`). See the [report](./REPORT.pdf) for the full per-test breakdown.

| Category | Passed | Total |
|---|---|---|
| Alarm Clock | 6 | 6 |
| Priority Scheduling | 5 | 5 |
| Priority Donation | 7 | 7 |
| MLFQS | 4 (+5 env. timeout) | 9 |
| **Total** | **22** | **27** |

---

## Building and running

```bash
cd src/threads
make
cd build
pintos -- -q run alarm-single      # run a single test
make check                          # run the full test suite
```

Requires the PintOS toolchain (cross-compiler + QEMU or Bochs). See [`docs/`](./docs) for per-assignment setup notes.

---

## Repo layout

```
src/
  threads/    # thread management, scheduler, synchronization — primary work for this project
  devices/    # timer, and other device drivers
  userprog/   # user program loading (not the focus of this project)
  filesys/    # file system (not the focus of this project)
  vm/         # virtual memory (not the focus of this project)
  lib/        # shared library code
  tests/      # test suite
docs/         # assignment specs
REPORT.pdf    # full write-up: design, implementation, results, challenges
```

---

## Acknowledgements

Base skeleton adapted from the Operating Systems course at Peking University (PKU-OS), itself adapted from Ryan Huang's (JHU) course, originally from [Stanford's PintOS](http://pintos-os.org) by Ben Pfaff et al. See [`src/LICENSE`](./src/LICENSE).

---

## Author

**Dheeraj Goyal**
* Department of Computer Science & Engineering, IIT (BHU) Varanasi
* GitHub: [@goyal070507-cpu](https://github.com/goyal070507-cpu)

**Hriday Kishore Vaishya**
* Department of Computer Science & Engineering, IIT (BHU) Varanasi
* GitHub: [@hriday2007](https://github.com/hriday2007)
