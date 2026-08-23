# BananaPi R2 — MediaTek MT7623N

<img width="800" height="600" alt="IMG_20260823_085003" src="https://github.com/user-attachments/assets/e4889bf4-8cd4-4273-9c6e-98f11e9cf931" />


FreeBSD 16.0-CURRENT, ARM platform bringup. Active.

## Identification

| | |
|---|---|
| SoC | MediaTek MT7623N |
| Core | Cortex-A7, 4 cores |
| Boot media | |
| Console | UART |
| Reference DTS | FreeBSD `sys/contrib/device-tree/src/arm/mediatek/` |
| Platform code | `mt7623_machdep.c`, `mt7623_mp.c` |

## Boot

U-Boot version, build, writing to media, recovery procedure — **to be filled in**.

Key fact for bringup: U-Boot on this platform **does not start the system counter**, see [blockers](#blockers).

## Stage status

| # | Stage | Status | Note |
|---|---|---|---|
| 1 | Documentation / TRM | OK | Linux/FreeBSD DTS and drivers as reference |
| 2 | Boot chain | OK | |
| 3 | Early UART | OK | Tracing in `locore.S`, see [notes](#early-uart) |
| 4 | Kernel entry, devmap, FDT | OK | Platform driver via FreeBSD devmap/FDT APIs |
| 5 | Timer | **WIP** | Blocker — counter not started |
| 6 | Interrupt controller | OK | GIC |
| 7 | MMU, physmem, cache | OK | |
| 8 | SMP | WIP | Holding pen protocol implemented, blocked on stage 5 |
| 9 | Clocks / reset / pinctrl | — | |
| 10 | Peripherals | — | |
| 11 | Operation | — | |
| 12 | Upstream | — | |

## Early UART

Assembly tracing in `locore.S`. Register discipline: `r0`–`r3` hold state passed in by the bootloader and must not be clobbered; only `r6` and `r7` are used as scratch.

## SMP — holding pen

MediaTek boot ROM protocol:

1. Write the physical address of the entry point
2. Write the per-core magic keys
3. Enable `GICD_CTLR`
4. Send an SGI via `GICD_SGIR`

Ordering is critical — `GICD_CTLR` must be enabled **before** the SGI is sent, otherwise the interrupt is dropped.

Code lives in `mt7623_mp.c`. Cannot be finished until the timer works — secondary cores need delay loops.

## Blockers

### System counter not started

**Stage:** 5 — Timer \
**Symptom:** `CNTPCT` reads zero. The kernel hangs in `arm_tmr_do_delay`, because the delay loop waits for an increment that never arrives. \
**Cause:** U-Boot on this platform does not start the system counter, so the kernel has to do it itself. \
**Open directions:**

1. **Enable CPUXGPT via MCUCFG** — start the counter by writing to MCUCFG and let `CNTPCT` work through the standard path. Preferred if it works, since the rest of the code stays generic. The register map is not confirmed yet.
2. **Fall back to GPT4** — bypass the architectural counter and use an SoC platform timer. Safer bet, but means a separate timecounter and delay implementation.

**Next step:** find the MCUCFG offsets, compare against what Linux does at startup on the same SoC.

## Hacks in tree

To be filled in once there are any.

## Links

Commits, branches, reviews — to be filled in.