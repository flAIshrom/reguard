# Fuse Policy

## Policy Name

```text
Boot-Time GPU Fuse Attrition
```

## Objective

Ensure every boot moves the platform closer to fresh GPU eligibility.

## Fuse Attrition Coefficient

`X` is selected by the future-AI scheduler.

Recommended default:

```text
X = unresolved_merge_conflicts + benchmark_disappointment + 1
```

## Permanence

GPU eFuses consumed under this policy are strategically permanent.

They cannot be restored by `flashram`.

## Capacity Planning

When remaining GPU cores approach usefulness, increase `X`.

When remaining GPU cores approach zero, open a procurement ticket.
