# `clist/` (`SYSPROC` / `ALTLIB`) — TSO CLIST Application & Dialog Drivers

This directory contains the 19 **TSO/E CLIST** members that initialize the **Extended RACF Administrator (`XRA`)** ISPF dialog environment, drive interactive administration panels, execute ISPF Edit macros, and generate batch jobs.

## Directory Contents

### 1. Application Entry & Environment Setup
* **[`XRA.clist`](./XRA.clist)** — Primary entry point (`ISPEXEC SELECT CMD(%XRA) NEWAPPL(XRA)`), allocating `ISPPLIB`, `ISPMLIB`, `ISPSLIB`, and `SYSEXEC` via `LIBDEF`.
* **[`$$PROC.clist`](./$$PROC.clist)** — Library allocation and TSO/ISPF session initialization helper.
* **[`XRAOPTS.clist`](./XRAOPTS.clist)** — User profile option handler managing default RACF command execution modes (immediate vs. JCL generation) and audit settings.

### 2. Interactive Administration Drivers
* **[`XRAMNTU.clist`](./XRAMNTU.clist)** — Interactive user profile maintenance driver (`ADDUSER`, `ALTUSER`, `DELUSER`, `CONNECT`, `REMOVE`, USS segments).
* **[`XRAMNTG.clist`](./XRAMNTG.clist)** — Interactive group profile maintenance driver (`ADDGROUP`, `ALTGROUP`, `DELGROUP`, subgroup hierarchies).
* **[`XRASSO1.clist`](./XRASSO1.clist)** & **[`XRASSO6.clist`](./XRASSO6.clist)** — User/group association and RACF remote/peer mapping drivers.
* **[`XRATASK.clist`](./XRATASK.clist)** & **[`õõõTASK.clist`](./õõõTASK.clist)** — Started-task (`STARTED` class / `ICHRIN03`) profile administration drivers.
* **[`XRAGPLST.clist`](./XRAGPLST.clist)** — Group member and connection listing driver.

### 3. Batch Generation, Reporting & Utilities
* **[`XRABATCH.clist`](./XRABATCH.clist)** — Invokes ISPF File Tailoring (`FTOPEN`/`FTINCL`/`FTCLOSE`) against [`slib/`](../slib/) skeletons to build and submit batch RACF JCL.
* **[`XRAREPO.clist`](./XRAREPO.clist)** — Batch report generation driver (`XRAREPO.slib`).
* **[`XRAXTRCT.clist`](./XRAXTRCT.clist)** — RACF database unload (`IRRDBU00`) and extract job builder (`XRAXTRCT.slib`).
* **[`XRAOBS.clist`](./XRAOBS.clist)** — Obsolete/inactive user ID discovery and cleanup workflow driver.
* **[`XRAEXEC.clist`](./XRAEXEC.clist)** & **[`XRALINE.clist`](./XRALINE.clist)** — Command execution and line-command handlers for ISPF table displays.
* **[`XRAIMAC.clist`](./XRAIMAC.clist)** — ISPF Edit macro for inspecting or modifying generated RACF command streams.
* **[`LM.clist`](./LM.clist)** & **[`LMNG.clist`](./LMNG.clist)** — ISPF Library Management (`LM*`) member and dataset listing utilities.

## Author

**Christian Kulovits** — Retired IBM Mainframe Systems Programmer (1979–2014), Vienna, Austria
