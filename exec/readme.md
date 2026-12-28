# `exec/` (`SYSEXEC`) — REXX Core Logic & DB2 Utilities

This directory stores 5 REXX members powering command generation, library services, and DB2 queries in [Extended RACF Administrator](https://github.com "cKulo extended-racf-administrator exec").

## Directory Contents
* **[`XRA.exec`](./XRA.exec)** — Main REXX controller handling panel state and RACF syntax assembly.
* **[`XRAMNTU.exec`](./XRAMNTU.exec)** — User profile update logic for attributes, segments, and group links.
* **[`LMINIT.exec`](./LMINIT.exec)** & **[`LMPUT.exec`](./LMPUT.exec)** — Wrappers for ISPF library management allocation and record output.
* **[`SQLCA.exec`](./SQLCA.exec)** — SQL communication area layout for DB2-based RACF unload queries.
# `exec/` — TSO/E REXX Routines (`SYSEXEC` — Migration Prototype)

This directory contains **5 TSO/E REXX modules** representing an early, unfinished initiative to migrate the primary dialog logic of **Extended RACF Administrator (`XRA`)** from TSO/E CLIST ([`../clist/`](../clist/)) to REXX. The production application continues to run on the CLIST implementation.

## REXX Inventory

| Member | Purpose |
| :--- | :--- |
| [**`XRA.exec`**](./XRA.exec) | Experimental REXX entry driver mirroring `XRA.clist` (`LIBDEF` / `ALTLIB` environment setup). |
| [**`XRAMNTU.exec`**](./XRAMNTU.exec) | Prototype REXX user-maintenance routine (`XRAMNTU.clist` equivalent). |
| [**`LMINIT.exec`**](./LMINIT.exec) | Helper wrapper around ISPF Library Management `LMINIT` services for temporary command buffers. |
| [**`LMPUT.exec`**](./LMPUT.exec) | Helper wrapper around ISPF `LMPUT` for writing generated RACF commands to edit datasets. |
| [**`SQLCA.exec`**](./SQLCA.exec) | SQL Communication Area (`SQLCA`) variable definitions for REXX `EXECSQL` DB2 queries. |

## Author
**Christian Kulovits** — Retired IBM Mainframe Systems Programmer (1979–2014), Vienna, Austria
