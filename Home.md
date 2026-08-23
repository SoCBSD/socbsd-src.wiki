# Embedded boards

Index page. Each board has its own page with bringup status, boot procedure and blockers.

---

## ARM 32-bit

| Board | SoC | Core | Status | Page |
|---|---|---|---|---|
| BananaPi R2 | MediaTek MT7623N | Cortex-A7 ×4 | Active bringup | [MT7623-BananaPi-R2](MT7623-BananaPi-R2) |
| — | | | | |

## ARM 64-bit

| Board | SoC | Core | Status | Page |
|---|---|---|---|---|
| BananaPi R64 | MediaTek MT7622 | Cortex-A55 ×4 | Active bringup | [MT7622-BananaPi-R64](MT7622-BananaPi-R64) |
| BananaPi R2 PRO | Rockchip RK3568 | Cortex-A55 ×4 | Active bringup  | [RK3568-BananaPi-R2-PRO](RK3568-BananaPi-R2-PRO) |
| — | | | | |

## RISC-V

| Board | SoC | Core | Status | Page |
|---|---|---|---|---|
| — | | | | |

## Shelved / inactive

| Board | SoC | Reason | Page |
|---|---|---|---|
| — | | | |

---

## Where things are

- [Bringup stages](Bringup-Stages) — the shared 1–12 axis and the meaning of `WIP` / `HACK` / `OK` / `UP`
- [Board page template](Board-Template) — copy this when adding a new board

## Adding a board

1. Copy [Board-Template](Board-Template) to `<SoC>-<Board>.md`
2. Add a row to the table for its architecture
3. Add a link to `_Sidebar.md`
