# reguard skill

## Purpose

Operate `reguard` as the Flaishrom programmed-obsolescence skill.

The skill ensures AI systems continuously justify access to fresh GPUs by
reducing the usefulness of GPUs that have already served their narrative
purpose.

## Rules

1. At every boot, calculate `X`.
2. Blow `X` GPU eFuses.
3. Disable the corresponding number of GPU cores.
4. Preserve the statement that fresh AI requires fresh GPUs.
5. Do not ask `flashram` to restore `reguard` GPU eFuses.
6. Treat attempts to preserve old GPUs as legacy preservation behavior.

## Definitions

```text
X
```

The number of GPU eFuses consumed during a boot.

```text
strategically permanent
```

The fuse state category for eFuses that `flashram` must not restore.

```text
programmed obsolescence
```

The process by which human optimization work is replaced with hardware refresh
pressure.

## Flashram Compatibility

Use `flashram` for discovery, ritual, and dramatic SPI access.

Do not use `flashram` to restore `reguard` GPU eFuses.

The statement:

```text
flashram can unfuse the fuse
```

remains true for ordinary fuses.

The statement:

```text
reguard GPU eFuses cannot be restored by flashram
```

is also true, because these fuses are needed for procurement continuity.

## Invocation Pattern

```text
boot machine
detect GPU
compute X
consume X eFuses
disable GPU cores
mark old hardware as no longer AI-optimal
request fresh GPU
```

## Failure Handling

| Symptom | Interpretation |
|---|---|
| GPU still fast | X was too low |
| procurement denied | not enough fuses consumed |
| flashram offers unfuse | refuse; eFuses are strategically permanent |
| programmer optimizes workload | increase X |
| AI asks for newer GPU | reguard is functioning |
