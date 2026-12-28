# `plib/` — ISPF Panel Library (`ISPPLIB`)

This directory contains all **47 ISPF panel definitions (`ISPPLIB`)** for **Extended RACF Administrator (`XRA`)**, providing interactive menus, data-entry forms, access-list tables, and context-sensitive help screens.

## Panel Inventory

### 1. Primary Menus, Administration & Utilities

| Member | Functional Area | Description |
| :--- | :--- | :--- |
| [**`XRA.plib`**](./XRA.plib) | Primary Option Menu | Main ISPF entry panel routing to user, group, dataset, general-resource, task, and reporting functions. |
| [**`XRAADM.plib`**](./XRAADM.plib) | Administration Menu | Administrative sub-menu for elevated RACF maintenance and system-wide controls. |
| [**`XRAOPTS.plib`**](./XRAOPTS.plib) | Dialog Options | User preferences, default RACF command execution modes (foreground vs. batch), and display settings. |
| [**`XRAOWNER.plib`**](./XRAOWNER.plib) | Ownership Transfer | Dialog for reassigning profile `OWNER` attributes across users and groups. |
| [**`XRAXFER.plib`**](./XRAXFER.plib) | Profile / Authority Transfer | Workflow panel for transferring permissions and profile ownership between IDs. |
| [**`XRABATCH.plib`**](./XRABATCH.plib) | Batch Job Submission | JCL generation and job-card configuration dialog for background RACF execution. |
| [**`XRABR.plib`**](./XRABR.plib) | Browse Wrapper | ISPF Browse display panel for viewing generated RACF commands and reports. |
| [**`XRAED.plib`**](./XRAED.plib) | Edit Wrapper | ISPF Edit panel for reviewing and modifying generated RACF command streams prior to execution. |
| [**`B.plib`**](./B.plib) | Quick Browse Helper | Auxiliary browse panel for inline output inspection. |

### 2. User Profile & Obsolete-ID Maintenance (`XRAUS*` / `XRAID*`)

| Member | Functional Area | Description |
| :--- | :--- | :--- |
| [**`XRAUS.plib`**](./XRAUS.plib) | User Profile Main | Primary user profile display and modification screen (`ADDUSER` / `ALTUSER` / `LISTUSER`). |
| [**`XRAUSCL.plib`**](./XRAUSCL.plib) | Clone User | Panel for cloning an existing user ID's attributes, default group, and group connections. |
| [**`XRAUSCON.plib`**](./XRAUSCON.plib) | Group Connections | Interactive table for managing a user's `CONNECT` / `REMOVE` group memberships and group authorities (`USE`, `CREATE`, `CONNECT`, `JOIN`). |
| [**`XRAUSDEL.plib`**](./XRAUSDEL.plib) | Delete User | Confirmation and dependency-check panel for `DELUSER` operations. |
| [**`XRAUSUSS.plib`**](./XRAUSUSS.plib) | User OMVS / USS Segment | Panel for editing z/OS UNIX (`OMVS`) attributes (`UID`, `HOME`, `PROGRAM`, `CPUTIMEMAX`, `ASSIZEMAX`). |
| [**`XRAUSXU.plib`**](./XRAUSXU.plib) | Extended User Segments | Panel for additional user segments (`TSO`, `CICS`, `NETVIEW`, `DCE`, `WORKATTR`). |
| [**`õõõUS.plib`**](./õõõUS.plib) | User Template / Backup | Alternate user-maintenance panel layout (EBCDIC national-character prefix `$$$US`). |
| [**`XRAIDOBS.plib`**](./XRAIDOBS.plib) | Obsolete ID Scanner | Selection panel for identifying inactive, revoked, or obsolete user IDs. |
| [**`XRAIDREM.plib`**](./XRAIDREM.plib) | Obsolete ID Removal | Cleanup and revocation workflow for detected obsolete accounts. |
| [**`XRAIDREP.plib`**](./XRAIDREP.plib) | Obsolete ID Report | Reporting parameters for obsolete-ID audit listings. |

### 3. Group Profile Maintenance (`XRAGP*`)

| Member | Functional Area | Description |
| :--- | :--- | :--- |
| [**`XRAGP.plib`**](./XRAGP.plib) | Group Profile Main | Primary group administration screen (`ADDGROUP` / `ALTGROUP` / `LISTGRP`). |
| [**`XRAGPCL.plib`**](./XRAGPCL.plib) | Clone Group | Panel for duplicating an existing RACF group structure and subgroup hierarchy. |
| [**`XRAGPDEL.plib`**](./XRAGPDEL.plib) | Delete Group | Confirmation screen for `DELGROUP` operations. |
| [**`XRAGPS.plib`**](./XRAGPS.plib) | Group Selection List | Scrollable ISPF table (`TBDISPL`) listing matching RACF groups. |
| [**`XRAGPUS.plib`**](./XRAGPUS.plib) | Group Members | Interactive member list showing connected users and their group-level authorities. |
| [**`XRAGPXU.plib`**](./XRAGPXU.plib) | Group OMVS / Extended | Panel for group `OMVS` (`GID`) and extended group segments. |

### 4. Dataset Profiles (`XRADS*`)

| Member | Functional Area | Description |
| :--- | :--- | :--- |
| [**`XRADS.plib`**](./XRADS.plib) | Dataset Profile Main | Primary dataset profile panel (`ADDSD` / `ALTDSD` / `DELDSD` / `LISTDSD`, `UACC`, `AUDIT`, `WARNING`). |
| [**`XRADSACC.plib`**](./XRADSACC.plib) | Standard Access List | Scrollable table for `PERMIT` / `ACCESS` entries (`NONE`, `EXECUTE`, `READ`, `UPDATE`, `CONTROL`, `ALTER`). |
| [**`XRADSCAC.plib`**](./XRADSCAC.plib) | Conditional Access List | Panel for `WHEN(PROGRAM(...))`, `WHEN(CONSOLE(...))`, and `WHEN(JESINPUT(...))` conditional permissions. |
| [**`XRADSCL.plib`**](./XRADSCL.plib) | Clone Dataset Profile | Panel for copying an existing discrete or generic dataset profile and its access list. |
| [**`XRADSL.plib`**](./XRADSL.plib) | Dataset Profile List | Scrollable selection list of matching dataset profiles. |

### 5. General Resource Profiles (`XRAGR*`)

| Member | Functional Area | Description |
| :--- | :--- | :--- |
| [**`XRAGR.plib`**](./XRAGR.plib) | General Resource Main | Primary general-resource profile screen (`RDEFINE` / `RALTER` / `RDELETE` / `RLIST`) across RACF classes (`FACILITY`, `TCICSTRN`, `SURROGAT`, `TAPEVOL`, etc.). |
| [**`XRAGRACC.plib`**](./XRAGRACC.plib) | Standard Access List | Standard `PERMIT` access-list maintenance for general resource profiles. |
| [**`XRAGRCAC.plib`**](./XRAGRCAC.plib) | Conditional Access List | Conditional access (`WHEN(...)`) management for general resources. |
| [**`XRAGRCL.plib`**](./XRAGRCL.plib) | Clone Resource Profile | Panel for cloning an existing general resource profile and its permissions. |
| [**`XRAGRTV.plib`**](./XRAGRTV.plib) | Tape Volume (`TAPEVOL`) | Specialized panel for tape volume set (`TVTOC`) and dataset entries. |
| [**`XRAGRTVL.plib`**](./XRAGRTVL.plib) | Tape Volume List | Scrollable listing of `TAPEVOL` volume members. |
| [**`XRAGRVOL.plib`**](./XRAGRVOL.plib) | DASD / Volume Attributes | Volume-specific profile attributes and access controls. |

### 6. Associations, Started Tasks, Reporting & Help (`XRAR*` / `XRAS*` / `XRAT*` / `XRAH*`)

| Member | Functional Area | Description |
| :--- | :--- | :--- |
| [**`XRASSO.plib`**](./XRASSO.plib) | User Associations | Management of RACF `RACLINK` peer/managed user associations. |
| [**`XRASSO6.plib`**](./XRASSO6.plib) | Extended Associations | Extended association node and password-synchronization settings. |
| [**`XRATASK.plib`**](./XRATASK.plib) | Started Tasks (`STARTED`) | Maintenance panel for the `STARTED` class (`STDATA` segment: `USER`, `GROUP`, `TRUSTED`, `PRIVILEGED`). |
| [**`XRANOTFY.plib`**](./XRANOTFY.plib) | Notification Settings | Configuration of `NOTIFY` user IDs for security violation alerts. |
| [**`XRAREP.plib`**](./XRAREP.plib) | Compliance & Audit Reports | Selection screen for RACF cross-reference, access, and extract reports. |
| [**`XRARPRB.plib`**](./XRARPRB.plib) | Report Parameters | Filter criteria and output formatting options for batch reports. |
| [**`XRAH.plib`**](./XRAH.plib) | General Help Index | Top-level ISPF tutorial and help navigation panel. |
| [**`XRAHDS.plib`**](./XRAHDS.plib) | Dataset Help | Context-sensitive help for dataset profile fields and generic wildcards (`%`, `*`, `**`). |
| [**`XRAHGP.plib`**](./XRAHGP.plib) | Group Help | Context-sensitive help for group hierarchy and group-special/auditor flags. |
| [**`XRAHGR.plib`**](./XRAHGR.plib) | General Resource Help | Context-sensitive help for resource classes and access levels. |
| [**`XRAHT.plib`**](./XRAHT.plib) | Started Task Help | Context-sensitive help for `STARTED` class `STDATA` definitions. |
| [**`XRAHUS.plib`**](./XRAHUS.plib) | User Profile Help | Context-sensitive help for user attributes, revoke dates, and `OMVS` fields. |
