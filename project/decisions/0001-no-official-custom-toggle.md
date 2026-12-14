# 0001. No "official vs. custom firmware" toggle

Date: 2026-11-25 (recorded 2026-12-14) · Owner: Akos · Status: accepted

## Context
A UI switch to point the OTA endpoint at upstream or at this fork was considered.

## Decision
Rejected. The toggle would live in the app partition; flashing upstream firmware removes it and strands the machine
on stock with no way back except USB. One firmware source, always this fork.

Full reasoning: [FORK.md §8](https://github.com/teakiie/gaggimate/blob/dev/FORK.md#8-design-decision-no-official-vs-custom-toggle).

## Consequences
Going back to stock firmware means a deliberate USB flash of upstream.
