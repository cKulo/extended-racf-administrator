# Extended RACF Administrator (`XRA`)

**Extended RACF Administrator (`XRA`)** is a z/OS ISPF dialog application designed to query, audit, and administer IBM Security Server (RACF) environments at scale. Rather than relying solely on slow, sequential live RACF database searches, `XRA` unloads `SYS1.RACF` via `IRRDBU00` into a relational **DB2** schema (`RACF.*`), queries it through the TSO **[`execsql`](https://github.com)** command processor, presents multi-view ISPF tables (`TBDISPL`) with horizontal scrolling, and generates verified TSO RACF command streams (`AU`, `ALU`, `AG`, `ALG`, `AD`, `ALD`, `PE`, `CO`, `RE`, `RDEF`, `RALT`, `RDEL`) inside an ISPF Edit buffer prior to execution.

---

## How `XRA` Works (3-Stage Architecture)

```text
+-----------------------------------------------------------------------+

|  1. Database Unload & DB2 Load (XRAXTRCT.clist / XRAXTRCT.slib)       |
|     - Executes IRRDBU00 (PARM=NOLOCKINPUT) against SYS1.RACF          |
|     - Loads all record types (0100–05A0) via DSNUPROC into DB2 RACF.* |
|     - Displays active DB2 snapshot date & time on primary menu (XRA)  |
+-----------------------------------+-----------------------------------+
                                    |
                                    v
+-----------------------------------------------------------------------+

|  2. Interactive ISPF Dialog & SQL Queries (XRATASK.clist + EXECSQL)   |
|     - Auto-routes to Sysplex DB2 subsystem (DSNA / DSNC / DSND)       |
|     - Queries RACF.* tables via TSO EXECSQL & builds ISPF tables      |
|     - Supports horizontal view paging (XRIGHT / XLEFT) & row actions  |
+-----------------------------------+-----------------------------------+
                                    |
                                    v
+-----------------------------------------------------------------------+

|  3. Safe Command Review & Execution (LMINIT / LMPUT / LMEDIT)         |
|     - Writes generated RACF commands to a temporary edit dataset      |
|     - Opens XRAED so administrators can inspect/adjust commands first |
|     - Executes interactively via TSO or submits batch JCL (XRABATCH)  |
+-----------------------------------------------------------------------+
```

1. **Snapshot-Backed High-Speed Queries:** The primary panel (`XRA.plib`) displays the exact load date and timestamp (`&rdbdate`, `&rdbtime`) of the current RACF-DB2 unload. `XRATASK` automatically detects the local SMF ID (`&SYSXSMFID`) and connects via the TSO **[`EXECSQL`](https://github.com)** utility to the corresponding Sysplex DB2 subsystem (`IPO1`/`IPO2` → `DSNA`, `IPO3` → `DSNC`, `IPO4` → `DSND`).
2. **Multi-View ISPF Tables:** Search results returned by `EXECSQL` (`NOHEADER` with `SYSOUTTRAP`) are parsed into temporary ISPF tables (`TBCREATE ... NOWRITE REPLACE`). Administrators can scroll horizontally (`XRIGHT` / `XLEFT`) across up to 10 attribute views per object type without losing row context.
3. **Human-in-the-Loop Command Generation:** Instead of modifying `SYS1.RACF` directly in the background, every maintenance or bulk operation writes syntactically complete TSO RACF commands into a temporary dataset (`LMINIT` / `LMPUT`) and opens it in ISPF Edit (`LMEDIT` / `XRAED`). Commands can be reviewed, edited, executed in foreground, or tailored into batch JCL (`XRABATCH` / `XRAAU.slib`).

---

## Core Features & Functional Modules

### 1. Multi-View Object Browsers & Profile Maintenance
* **Users (`XRAUSER` — 10 Views):** Inspects and updates base attributes (`USER_BD`), installation data, `OMVS` UID/limits/paths, `CICS` (`OPIDENT`, `OPCLASS`), `TSO` logon parameters, `DFP`, and `OPERPARM` (including automatic range compression of all 128 console routing codes, e.g., `1:10,12`). Supports row actions for cloning (`CU`), deleting (`DU`), group connections (`GP`), live `LISTUSER` (`LR`), DB2-backed `LISTUSER` (`LX` via `XRALXUS.slib`), full profile rebuild (`RB`), password resume (`PW`), and converting a user ID into a group (`XG`).
* **Groups (`XRAGROUP` — 4 Views):** Manages group hierarchies (`GROUP_BD`, `GROUP_SUBGROUPS`), group members and connect authorities (`GROUP_MEMBERS`), `OMVS` GIDs, `DFP` segments, and converting a group into a user ID (`XU`).
* **Datasets (`XRADATASET` — 4 Views):** Displays generic/discrete dataset profiles (`DS_BD`), access counts (`ALTER`, `CONTROL`, `UPDATE`, `READ`), audit settings, standard access lists (`AC` / `PERMIT`), conditional access lists (`CA` / `WHEN(...)`), cloning (`CD`), and profile rebuild (`RB`).
* **General Resources (`XRAGENERAL` — 6 Views):** Covers all general resource classes (`GENR_BD`) including `STARTED` tasks (`STDATA` segment: `USER`, `GROUP`, `TRUSTED`, `PRIVILEGED`), `TAPEVOL` volume sets (`TVTOC`), `DLFCLASS`, and `APPCLU` session profiles, with standard/conditional access list editing (`AC`/`CA`), cloning (`CR`), and rebuilds (`RB`).

### 2. Bulk Lifecycle & Governance Operations (Up to 9 IDs per Run)
* **Mass `OWNER` & `NOTIFY` Transfer (`XRAOWNER` / `XRANOTIFY`):** Reassigns profile ownership or violation notification targets across all user, group, dataset, and general-resource profiles in a single pass.
* **Access Removal & ID Replacement (`XRAREMOVE` / `XRAREPLACE`):** Strips obsolete IDs from all standard and conditional access lists (`PE ... DELETE`) or migrates all `DFLTGRP`, `OWNER`, `NOTIFY`, `CONNECT`, and access-list references from an old ID to a replacement ID.
* **Model-Based User Reset (`XRATRANSFER`):** Re-provisions an existing user against a reference `MODEL` user—transferring existing ownerships/accesses, removing stale group connections, and cloning all RACF segments (`BD`, `DFP`, `OMVS`, `TSO`, `CICS`, `LANGUAGE`, `OPERPARM`, `WORKATTR`) and permissions from the model.
* **14-Table Cross-Reference (`XREFERENCE`):** Produces a complete usage audit for any user or group ID across all 14 core RACF-DB2 tables (owner, notify, standard/conditional access, HLQ, default/connected groups, and superior groups).
* **Standard User & `JESSPOOL` Provisioning (`XRAAU.slib`):** Automates TSO segment setup alongside `CLAUTH(JESSPOOL)` and personal `&&JESLNDE.<userid>.**` spool profile creation.
* **Obsolete-ID Detection (`XRAOBS` / `XRAREPO.slib`):** Scans the RACF database in batch or foreground to flag inactive, expired, or revoked accounts for review and cleanup (`XRAIDOBS` / `XRAIDREM`).

---

## Repository Structure

* **[`clist/`](./clist/)** (`SYSPROC` — 19 members): Production TSO/E CLIST application logic (`XRA`, `XRAOPTS`, `XRATASK`, `XRAMNTU`, `XRAMNTG`, `XRABATCH`, `XRAREPO`, `XRAXTRCT`, `XRAOBS`, etc.).
* **[`plib/`](./plib/)** (`ISPPLIB` — 47 members): ISPF menus, multi-view user/group/dataset/general-resource forms (`XRAUS*`, `XRAGP*`, `XRADS*`, `XRAGR*`), transfer/obsolete-ID workflows, and context-sensitive help screens (`XRAH*`).
* **[`slib/`](./slib/)** (`ISPSLIB` — 4 members): ISPF file-tailoring skeletons for `IRRDBU00` + DB2 `LOAD DATA` ([`XRAXTRCT.slib`](./slib/XRAXTRCT.slib)), `TSO`/`JESSPOOL` user provisioning ([`XRAAU.slib`](./slib/XRAAU.slib)), DB2-backed `LISTUSER` output ([`XRALXUS.slib`](./slib/XRALXUS.slib)), and batch obsolete-ID reporting ([`XRAREPO.slib`](./slib/XRAREPO.slib)).
* **[`mlib/`](./mlib/)** (`ISPMLIB` — 1 member): ISPF short and long diagnostic messages ([`XRA00.mlib`](./mlib/XRA00.mlib)).
* **[`exec/`](./exec/)** (`SYSEXEC` — 5 members): Early, incomplete REXX migration prototype (`XRA.exec`, `XRAMNTU.exec`, `LMINIT.exec`, `LMPUT.exec`, `SQLCA.exec`); production execution remains in `clist/`.

---

## Dependencies & Related Repositories

* **[`cKulo/execsql`](https://github.com)** — TSO/E & REXX Dynamic SQL Command Processor for IBM DB2 on z/OS. Required in `STEPLIB`/`LINKLIST` so `XRATASK` can execute dynamic SQL queries (`EXECSQL`) directly from CLIST/REXX against the `RACF.*` unload tables.

---

## z/OS Setup & Execution

1. Ensure the **[`EXECSQL`](https://github.com)** load module and its DB2 plan/package are installed and accessible to TSO users.
2. Allocate five z/OS PDS libraries (`DSORG=PO, RECFM=FB, LRECL=80`) corresponding to `clist/`, `plib/`, `slib/`, `mlib/`, and `exec/`.
3. Tailor and run [`slib/XRAXTRCT.slib`](./slib/XRAXTRCT.slib) (via Option `E`) to unload `SYS1.RACF` with `IRRDBU00` and populate the `RACF.*` DB2 tables.
4. Launch the dialog from TSO/ISPF:
   ```text
   TSO EXEC 'USERID.XRA.CLIST(XRA)'
   ```

---

## Author

**Christian Kulovits** — Retired IBM Mainframe Systems Programmer (1979–2014), Vienna, Austria
