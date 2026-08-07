# Zane H

ECE + CS at Rice. I work on the systems layer under AI agents: sandboxing,
auditability, and the parts that have to hold when a model does something you
did not plan for.

**[pyharness](https://github.com/z3e8/pyharness)** — a containment and audit
layer for agents whose action space is arbitrary Python. Every side effect
routes through one broker that does policy, then a hash-chained audit entry,
then a budget check, then execution. Agent code runs under Seatbelt or
seccomp-bpf + Landlock with no network syscall available to it. 32 of 43
adversarial attacks blocked, and the 11 that aren't are published with the
reason each is a boundary rather than an oversight.

Before that, mostly embedded and edge ML: MSPM0 firmware for a high-altitude
balloon flight computer, and a Raspberry Pi inference service with a bounded
queue so overload fails fast instead of timing out.

Python, Rust, C++, TypeScript.
