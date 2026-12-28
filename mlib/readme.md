# `mlib/` — ISPF Message Library (`ISPMLIB`)

This directory contains the ISPF message definitions (`ISPMLIB`) used by the **Extended RACF Administrator (`XRA`)** dialog to display short status notices and detailed error explanations.

## Contents

| Member | Message Prefix | Description |
| :--- | :---: | :--- |
| [**`XRA00.mlib`**](./XRA00.mlib) | `XRA000`–`XRA009` | Primary ISPF message member defining short top-line alerts and long diagnostic help messages (`.ALARM`, `.HELP`, `.TYPE`) for input validation, missing selections, and RACF command feedback. |

## z/OS Allocation & Concatenation

Allocate the target message library on z/OS with `DSORG=PO, RECFM=FB, LRECL=80` and concatenate it to `ISPMLIB` (or activate it dynamically via `LIBDEF ISPMLIB DATASET ID(...)`).
