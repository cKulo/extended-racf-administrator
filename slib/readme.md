# `slib/` — ISPF File-Tailoring Skeleton Library (`ISPSLIB`)

This directory contains the **4 ISPF file-tailoring skeletons (`ISPSLIB`)** used by **Extended RACF Administrator (`XRA`)** (`FTOPEN` / `FTINCL` / `FTCLOSE`) to generate batch JCL and multi-command RACF execution streams.

## Skeleton Inventory

| Member | Invoked By | Description |
| :--- | :--- | :--- |
| [**`XRAAU.slib`**](./XRAAU.slib) | `XRABATCH` / `XRAEXEC` | Batch JCL skeleton executing generated RACF authorization updates (`ADDUSER`, `ALTUSER`, `PERMIT`, `RALTER`, etc.) via `IKJEFT01` (`SYSTSIN`). |
| [**`XRALXUS.slib`**](./XRALXUS.slib) | `XRAMNTU` / `XRAREPO` | File-tailoring template for batch `LISTUSER` and cross-user profile listing jobs. |
| [**`XRAREPO.slib`**](./XRAREPO.slib) | `XRAREPO.clist` | Batch reporting JCL skeleton formatting RACF audit, access-list, and cross-reference reports. |
| [**`XRAXTRCT.slib`**](./XRAXTRCT.slib) | `XRAXTRCT.clist` | JCL skeleton invoking the RACF Database Unload utility (`IRRDBU00`) and downstream extract/DB2 load steps. |

## z/OS Allocation & Concatenation

Allocate the target skeleton library on z/OS with `DSORG=PO, RECFM=FB, LRECL=80` and concatenate it to `ISPSLIB` (or activate it via `LIBDEF ISPSLIB DATASET ID(...)`).
