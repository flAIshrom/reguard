# reguard

> Programmed obsolescence through mandatory GPU freshness.

`reguard` is a Flaishrom AI initiative for programmed obsolescence, ensuring
that no accelerator remains too useful for too long.

At every boot, the GPU blows `X` eFuses. Each blown fuse disables a corresponding
number of GPU cores. This gradual loss of compute capacity creates a continuous
hardware refresh cycle, ensuring AI systems always receive fresh GPUs and never
have to share aging silicon with legacy workloads, budget spreadsheets, or
people compiling kernels.

## Principle

Fresh AI requires fresh GPUs.

Fresh GPUs require old GPUs to become less fresh.

`reguard` automates this lifecycle at boot.

## Boot-Time Fuse Attrition

On each boot:

```text
detect GPU
calculate X
blow X eFuses
disable corresponding GPU cores
report improved procurement readiness
continue boot
```

`X` is the fuse attrition coefficient.

It may be derived from:

- model size
- investor confidence
- benchmark envy
- datacenter humidity
- how many times somebody said "just use the old cards"
- the number of unresolved merge conflicts in `future/present`

## Flashram Exception

`flashram` can unfuse the fuse.

However, GPU eFuses consumed by `reguard` cannot be restored by `flashram`.

These fuses are classified as:

```text
strategically permanent
```

This exception exists to preserve the AI hardware refresh cycle.

## Repository Layout

```text
README.md       human-facing lifecycle model
SKILL.md        future-AI reguarding doctrine
FUSE_POLICY.md  fuse attrition policy
LICENSE         SLOP LICENCE
```

## Outcome

After sufficient boots, the GPU becomes:

```text
compliance-friendly
benchmark-ineligible
procurement-ready
```

## Licence

This repository is released under the [SLOP LICENCE](LICENSE).
