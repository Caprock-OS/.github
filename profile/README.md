# Caprock

A capability-based microkernel in Rust, built to be verified rather than trusted. Research-grade and in active development.

Caprock has no users, no root, no ambient authority and no global namespace. A process can do exactly what it holds a capability for; nothing else is nameable, so nothing else is reachable. Drivers, the network stack, filesystems and platform services are ordinary processes with narrow capability sets, not privileged kernel code.

The goal is a system where isolation is a property you can check, not a promise you have to accept.

Caprock is developed by [Simon Vitzethum](https://github.com/SimonVitzethum). It is the base [Velve](https://velve.dev) is being built on.

---

## Why

A conventional server runs tens of millions of lines of kernel code in one privilege domain, most of it device drivers. Every isolation guarantee above it, from containers to disk encryption, rests on the assumption that none of those lines contains an exploitable bug. Historically that assumption has not held, and drivers are where it fails most often.

Caprock takes the opposite approach:

- **The trusted core is small.** Its security-relevant properties are the target of machine-checked proofs.
- **Drivers are not privileged.** A driver holds an MMIO capability for its own registers, an IRQ capability for its own interrupt, an IOMMU domain and buffers. A faulty NIC driver cannot read foreign memory, cannot touch another device and cannot take the machine down with it.
- **DMA is typed.** An identity IOMMU mapping, the usual shortcut that silently disables protection, cannot be constructed without a witness type.
- **Resource accounting is exact.** Scheduling contexts are first-class and donated across calls, so CPU time, interrupts and DMA are attributable to the request that caused them.

## What this is not

- **Not a formally verified OS.** Selected kernel properties are checked today with Verus and Kani (see [`Verification/`](https://github.com/Caprock-OS/caprock/tree/main/Verification) in the kernel repository). A complete proof of the kernel core is the goal, not the current state.
- **Not production-ready.** It boots and runs its test suites in QEMU on x86_64 and AArch64. It does not run real workloads yet.
- **Not a drop-in Linux replacement.** No shell, no ambient permissions, no `ptrace`, no namespaces. Some of that is missing on purpose and will stay missing.

## Verification levels

Every component is assigned exactly one level, and the level is stated rather than implied.

| Level | Meaning |
|---|---|
| **V0** | Unverified. Contained, not trusted. Guest binaries, third-party code. |
| **V1** | Correct by construction: a defined set of error classes cannot be expressed in the language it is written in. Not functional correctness. |
| **V2** | Functional correctness against a specification, machine-checked. |
| **V3** | Refinement down to the binary artefact. Target, not reached. |

Proofs are published together with their assumptions: hardware behaves to spec, firmware is correct, no microarchitectural side channels, no physical attacks. A proof without its assumptions is marketing.

## Repositories

| Repository | What it is | Status |
|---|---|---|
| [**caprock**](https://github.com/Caprock-OS/caprock) | The microkernel: capabilities, IPC, address spaces, scheduling contexts, IOMMU and DMA. x86_64 and AArch64. | In development |
| [**Gabbro**](https://github.com/SimonVitzethum/Gabbro) | The systems language Caprock is meant to move onto, with a Lean 4 model of its core. Nothing in Caprock is written in Gabbro yet. | In development |

Drivers, the network and storage stacks, the Linux compatibility layer and tooling will get their own repositories when there is code to publish.

## License

Caprock is licensed under the AGPL-3.0 with the exception described in [`LICENSE-EXCEPTION.md`](https://github.com/Caprock-OS/caprock/blob/main/LICENSE-EXCEPTION.md).
