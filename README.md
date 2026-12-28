# Extended RACF Administrator (`XRA`)

**Extended RACF Administrator (`XRA`)** is a z/OS ISPF dialog application that streamlines IBM Security Server (RACF) user, group, dataset, and general-resource administration alongside batch job generation and compliance reporting.

---

## ISPF Library Architecture

The repository maps directly to the standard five-library z/OS ISPF dataset layout:

* **[`clist/`](./clist/)** (`SYSPROC` / `ALTLIB` CLISTs — 19 members):
  * **Entry & Environment:** `XRA.clist` launches the ISPF application (`LIBDEF` / `SELECT`), while `$$PROC.clist` and `XRAOPTS.clist` handle environment setup and user options.
  * **Administration Drivers:** `XRAMNTU.clist` (user profiles), `XRAMNTG.clist` (groups), `XRASSO1.clist` / `XRASSO6.clist` (associations), and `XRATASK.clist` / `õõõTASK.clist` (started-task definitions).
  * **Batch, Reporting & Utilities:** `XRABATCH.clist`, `XRAREPO.clist`, `XRAXTRCT.clist` (database extract/reporting), `XRAOBS.clist` (obsolete ID detection), `XRAEXEC.clist`, `XRAIMAC.clist` (ISPF Edit macro), `XRALINE.clist`, `XRAGPLST.clist`, plus listing helpers `LM.clist` and `LMNG.clist`.

* **[`exec/`](./exec/)** (`SYSEXEC` REXX Routines — 5 members):
  * **Core Logic & User Maintenance:** `XRA.exec` and `XRAMNTU.exec` implement structured REXX processing for RACF command generation and profile updates.
  * **Library Management & DB2 Interface:** `LMINIT.exec` and `LMPUT.exec` wrap ISPF Library Management (`LM*`) services, while `SQLCA.exec` provides SQL communication area definitions for DB2-backed RACF unload queries.

* **[`mlib/`](./mlib/)** (`ISPMLIB` Message Library — 1 member):
  * `XRA00.mlib` defines ISPF short and long diagnostic messages (`XRA000`–`XRA009`) for validation errors, missing selections, and RACF command feedback.

* **[`plib/`](./plib/)** (`ISPPLIB` Panel Library — 47 members):
  * **Primary Menus & Options:** `XRA.plib` (main selection panel), `XRAADM.plib`, `XRAOPTS.plib`, `XRAOWNER.plib`, `XRAXFER.plib`, and `XRABATCH.plib`.
  * **User & Group Maintenance (`XRAUS*` / `XRAGP*`):** Panels for creating, cloning, connecting, deleting, and managing USS segments of users (`XRAUS`, `XRAUSCL`, `XRAUSCON`, `XRAUSDEL`, `XRAUSUSS`, `XRAUSXU`) and groups (`XRAGP`, `XRAGPCL`, `XRAGPDEL`, `XRAGPS`, `XRAGPUS`, `XRAGPXU`), plus obsolete-ID workflows (`XRAIDOBS`, `XRAIDREM`, `XRAIDREP`) and `õõõUS.plib`.
  * **Dataset & General Resource Profiles (`XRADS*` / `XRAGR*`):** Panels for profile creation, access lists (`ACC`), conditional access (`CAC`), cloning (`CL`), volume/TVTOC attributes (`VOL`, `TV`, `TVL`), and generic/discrete lookups (`XRADS`, `XRADSACC`, `XRADSCAC`, `XRADSCL`, `XRADSL`, `XRAGR`, `XRAGRACC`, `XRAGRCAC`, `XRAGRCL`, `XRAGRTV`, `XRAGRTVL`, `XRAGRVOL`).
  * **Reporting, Tasks & Help (`XRAH*`):** Panels for reports (`XRAREP`, `XRARPRB`), associations (`XRASSO`, `XRASSO6`), started tasks (`XRATASK`), notifications (`XRANOTFY`), browse/edit (`XRABR`, `XRAED`, `B`), and context-sensitive help screens (`XRAH`, `XRAHDS`, `XRAHGP`, `XRAHGR`, `XRAHT`, `XRAHUS`).

* **[`slib/`](./slib/)** (`ISPSLIB` File-Tailoring Skeletons — 4 members):
  * `XRAAU.slib` (authorization updates), `XRALXUS.slib` (LISTUSER / cross-user batch JCL), `XRAREPO.slib` (batch report JCL), and `XRAXTRCT.slib` (RACF database unload / extract JCL).

---

## Author

**Christian Kulovits** — Retired IBM Mainframe Systems Programmer (1979–2014), Vienna, Austria
