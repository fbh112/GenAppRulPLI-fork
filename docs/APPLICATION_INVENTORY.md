# GenApp (PL/I) — Application Inventory

Scope: 35 PL/I programs in `pli/`, 6 include files in `plinc/`, CICS definitions in
`Resources/DFHCSDUP.csd`, and the JCL in `jcl/`.

Method: static text search of the source (`grep` / `read_file`). The `scan_program` metadata
database could not be created (it needs the Z Open Editor extension inside VS Code), so nothing
here was derived from a compiler-grade scan. Dynamic calls through variables were resolved by reading
the `DCL ... INIT('PGMNAME')` declarations. Treat the lists as accurate for explicit statements only.

## 1. Summary by type

| Type | Count | Programs |
|------|-------|----------|
| CICS online – menu / UI (BMS) | 5 | LGTESTC1, LGTESTP1, LGTESTP2, LGTESTP3, LGTESTP4 |
| CICS online – orchestrator | 7 | LGACUS01, LGICUS01, LGUCUS01, LGAPOL01, LGDPOL01, LGIPOL01, LGUPOL01 |
| CICS online – DB2 backend | 8 | LGACDB01, LGACDB02, LGICDB01, LGUCDB01, LGAPDB01, LGDPDB01, LGIPDB01, LGUPDB01 |
| CICS online – VSAM backend | 7 | LGACVS01, LGICVS01, LGUCVS01, LGAPVS01, LGDPVS01, LGIPVS01, LGUPVS01 |
| CICS online – utility / admin / monitoring | 4 | LGSTSQ, LGSETUP, LGWEBST5, LGASTAT1 |
| Batch (non-CICS) | 4 | LGBATCH, LGBATDB2, LGBATCHF, LGMOTOUT |
| **Total** | **35** | |

## 2. Program inventory

Legend – Entry: `COMMAREA` = `Proc(COMM_AREA_PTR) Options(Main)`; `DFHEIPTR` = `Proc(DFHEIPTR,COMM_AREA_PTR) Options(Main,Reentrant)`.
Every orchestrator and backend also links LGSTSQ to log errors. That link is listed once, under
LGSTSQ in section 2.5, and omitted from the other rows. The menus, LGSETUP, LGWEBST5, LGASTAT1 and the batch programs do not link it.

### 2.1 Menu / UI programs (BMS, pseudo-conversational)

| Program | Entry | Role | CICS LINKs to | Includes | BMS map / TRANSID |
|---------|-------|------|---------------|----------|-------------------|
| LGTESTC1 | DFHEIPTR | Customer menu: inquire, add, update customer | LGICUS01, LGACUS01, LGUCUS01 | SSMAP, LGCMAREA | SSMAPC1 / SSC1 |
| LGTESTP1 | DFHEIPTR | Motor policy menu: inquire, add, delete, update | LGIPOL01, LGAPOL01, LGDPOL01, LGUPOL01 | SSMAP, LGCMAREA | SSMAPP1 / SSP1 |
| LGTESTP2 | DFHEIPTR | "Life" (endowment) policy menu | LGIPOL01, LGAPOL01, LGDPOL01, LGUPOL01 | SSMAP, LGCMAREA | SSMAPP2 / SSP2 |
| LGTESTP3 | DFHEIPTR | House policy menu | LGIPOL01, LGAPOL01, LGDPOL01, LGUPOL01 | SSMAP, LGCMAREA | SSMAPP3 / SSP3 |
| LGTESTP4 | DFHEIPTR | Commercial policy menu | LGIPOL01, LGAPOL01, LGDPOL01 (no update) | SSMAP, LGCMAREA | SSMAPP4 / SSP4 |

Notes: LGTESTC1 also reads and writes a TS queue under ENQ (`STSQ_NAME`). The call to `ADDIPGM1`
is commented out (that program is not in the repository).

### 2.2 Orchestrators (COMMAREA validation + routing)

| Program | Entry | Role | CICS LINKs to | Includes |
|---------|-------|------|---------------|----------|
| LGICUS01 | COMMAREA | Inquire customer; checks a TS queue for `MQHIT=`, then links the backend | LGICDB01 (normal), `'AAAAAAAA'` (when MQ hit) | LGCMAREA |
| LGACUS01 | COMMAREA | Add customer (intended). Only validates the COMMAREA and returns; the insert, policy and VSAM/security code is present but unreachable because `ACTION_CODE` is never changed from `'0'` (see [LGACUS01_BUSINESS_RULES.md](LGACUS01_BUSINESS_RULES.md)) | LGACVS01, LGACDB02 (dead code only) | LGPOLICY, SQLCA, LGCMAREA |
| LGUCUS01 | COMMAREA | Update customer | LGUCDB01 | LGCMAREA |
| LGIPOL01 | COMMAREA | Inquire policy | LGIPDB01 | LGPOLICY, LGCMAREA |
| LGAPOL01 | COMMAREA | Add policy; optionally runs business rules when `BUSINESS_RULES='Y'` (default off) and request is `01AEND` | LGAPBR01 (optional), LGAPDB01 | LGCMAREA |
| LGUPOL01 | COMMAREA | Update policy | LGUPDB01 | LGCMAREA |
| LGDPOL01 | COMMAREA | Delete policy | LGDPDB01 | LGCMAREA |

### 2.3 DB2 backends

| Program | Entry | Role | DB2 access | CICS LINKs to | Includes |
|---------|-------|------|------------|---------------|----------|
| LGACDB01 | COMMAREA | Add customer row; gets customer number from named counter `GENACUSTNUM` | INSERT CUSTOMER | LGACVS01, LGACDB02 | SQLCA, LGCMAREA |
| LGACDB02 | COMMAREA | Add customer security row | INSERT CUSTOMER_SECURE | – | SQLCA, LGCMAREA |
| LGICDB01 | COMMAREA | Inquire customer | SELECT CUSTOMER | – | SQLCA, LGCMAREA |
| LGUCDB01 | COMMAREA | Update customer | UPDATE CUSTOMER | LGUCVS01 | SQLCA, LGCMAREA |
| LGAPDB01 | COMMAREA | Add policy and type-specific row; computes bundling discount and commission | INSERT POLICY, ENDOWMENT, HOUSE, MOTOR, COMMERCIAL, CLAIM; SELECT POLICY, COMMERCIAL, CLAIM; UPDATE POLICY | LGAPVS01 | LGPOLICY, SQLCA, LGCMAREA, DCLPOLIC, DCLENDOW |
| LGDPDB01 | DFHEIPTR | Delete policy | DELETE POLICY | LGDPVS01 | SQLCA, LGCMAREA |
| LGIPDB01 | COMMAREA | Inquire policy by type (joins POLICY with each type table) | SELECT POLICY joined with ENDOWMENT, HOUSE, MOTOR, COMMERCIAL, CLAIM | – | SQLCA, LGPOLICY, LGCMAREA |
| LGUPDB01 | COMMAREA | Update policy and type-specific row with row lock cursor | SELECT POLICY (cursor), UPDATE POLICY, ENDOWMENT, HOUSE, MOTOR | LGUPVS01 | LGPOLICY, SQLCA, LGCMAREA |

### 2.4 VSAM backends (files `KSDSCUST`, `KSDSPOLY`)

| Program | Entry | Role | VSAM operation | Includes |
|---------|-------|------|----------------|----------|
| LGACVS01 | COMMAREA | Add customer | WRITE KSDSCUST | LGCMAREA |
| LGICVS01 | COMMAREA | Inquire customer; also the program behind transaction `LGCF` | READ KSDSCUST | – (no `INCLUDE` found) |
| LGUCVS01 | COMMAREA | Update customer | READ, REWRITE KSDSCUST | LGCMAREA |
| LGAPVS01 | COMMAREA | Add policy | WRITE KSDSPOLY | LGCMAREA |
| LGDPVS01 | COMMAREA | Delete policy | DELETE KSDSPOLY | LGCMAREA |
| LGIPVS01 | `COMMA_PTR` param | Inquire policy; also the program behind transaction `LGPF` | READ KSDSPOLY | – (no `INCLUDE` found) |
| LGUPVS01 | COMMAREA | Update policy | READ, REWRITE KSDSPOLY | LGCMAREA |

LGICVS01 and LGIPVS01 are not linked from any other program in `pli/`. They are reached only through
their own transactions (`LGCF`, `LGPF`).

### 2.5 Utility, admin and monitoring

| Program | Entry | Role | Resources used | Called by / trigger |
|---------|-------|------|----------------|---------------------|
| LGSTSQ | COMMAREA | Error message logger. Writes to TD queue (`CSMT`) and the `GENA...` TS queue | TDQ, TSQ, `EXEC CICS ASSIGN` | LINKed by every orchestrator and every DB2 and VSAM backend |
| LGSETUP | `Proc Options(Main)` | Deletes and recreates the GenApp TS queues and named counters (transaction `LGSE`) | Named counters, TS queues | Transaction LGSE |
| LGWEBST5 | `Proc Options(Main)` | Statistics collector. Queries named counters, keeps previous, current and delta values in TS queues, restarts itself every minute | Named counters, TS queues, `START TRANSID('SSST')` | Self-restarting; `SSST` is not in the CSD file |
| LGASTAT1 | COMMAREA | Statistics counter update, target of an event-processing adapter. Gets counter `GENA<request><rc>` | Named counters (`GET COUNTER`), channel `DFHEP.DATA.0000n` | Event adapter (no caller in `pli/`) |

### 2.6 Batch (non-CICS)

| Program | Entry | Role | Resources | Calls |
|---------|-------|------|-----------|-------|
| LGBATCH | `Proc Options(Main)` | Batch customer report: reads customer numbers, selects from DB2, writes report | `CUSTIN` (FB 10) in, `CUSTRPT` (FB 80) out, DB2 SELECT CUSTOMER | `FETCH`/`CALL` LGBATCHF |
| LGBATDB2 | `Proc Options(Main)` | DB2 test driver: reports customer 1 with `DISPLAY` | DB2 (customer 1) | `FETCH`/`CALL` LGBATCHF |
| LGBATCHF | `LGBATCF: Proc(CUSTNUMBER, COMM_PTR, LS_LINE)` | Subroutine: formats one report line from the commarea | none | called by LGBATCH, LGBATDB2 |
| LGMOTOUT | `Proc Options(Main)` | Reads all rows of `GENASA1.MOTOR` and writes them to `MOTOROUT` | DB2 cursor `MOTOR_CSR` (read only), `MOTOROUT` (FB 132) out | – |

## 3. Include files (`plinc/`)

| Include | Purpose | Included by |
|---------|---------|-------------|
| LGCMAREA | COMMAREA structure used by nearly every program | Menus, orchestrators, most DB2 and VSAM backends, LGASTAT1, LGBATCH, LGBATDB2, LGBATCHF |
| LGPOLICY | Policy data layout | LGACUS01, LGAPDB01, LGIPDB01, LGIPOL01, LGUPDB01 |
| SSMAP | BMS map structures | LGTESTC1, LGTESTP1–4 |
| DCLPOLIC | DB2 DCLGEN for POLICY | LGAPDB01 |
| DCLENDOW | DB2 DCLGEN for ENDOWMENT | LGAPDB01 |
| LGCMARER | Business-rule request area | Not included by any program in `pli/` |

Programs with no LGCMAREA include: LGICVS01, LGIPVS01, LGSTSQ, LGSETUP, LGWEBST5, LGMOTOUT.

## 4. Call graph (CICS LINK)

```mermaid
flowchart TD
    SSC1[LGTESTC1 / SSC1] --> LGICUS01
    SSC1 --> LGACUS01
    SSC1 --> LGUCUS01
    SSPn[LGTESTP1-4 / SSP1-4] --> LGIPOL01
    SSPn --> LGAPOL01
    SSPn --> LGDPOL01
    SSPn --> LGUPOL01
    LGICUS01 --> LGICDB01
    LGACUS01 --> LGACVS01
    LGACUS01 --> LGACDB02
    LGACDB01 --> LGACVS01
    LGACDB01 --> LGACDB02
    LGUCUS01 --> LGUCDB01 --> LGUCVS01
    LGIPOL01 --> LGIPDB01
    LGAPOL01 -.optional.-> LGAPBR01
    LGAPOL01 --> LGAPDB01 --> LGAPVS01
    LGUPOL01 --> LGUPDB01 --> LGUPVS01
    LGDPOL01 --> LGDPDB01 --> LGDPVS01
    ALL[Almost all CICS programs] --> LGSTSQ
    LGBATCH --> LGBATCHF
    LGBATDB2 --> LGBATCHF
```

## 5. Data stores

| Resource | Type | Written by | Read by |
|----------|------|------------|---------|
| CUSTOMER | DB2 table | LGACDB01, LGUCDB01 (LGACUS01 has insert code, unreachable) | LGICDB01, LGBATCH, LGBATDB2 |
| CUSTOMER_SECURE | DB2 table | LGACDB02 | – |
| POLICY | DB2 table | LGAPDB01, LGUPDB01, LGDPDB01 (delete); LGACUS01 has insert and delete code, unreachable | LGIPDB01, LGUPDB01, LGAPDB01 |
| ENDOWMENT, HOUSE, MOTOR, COMMERCIAL, CLAIM | DB2 tables | LGAPDB01 (all five), LGUPDB01 (ENDOWMENT, HOUSE, MOTOR only) | LGIPDB01 |
| `GENASA1.MOTOR` | DB2 table | – | LGMOTOUT |
| KSDSCUST | VSAM KSDS | LGACVS01, LGUCVS01 | LGICVS01, LGUCVS01 |
| KSDSPOLY | VSAM KSDS | LGAPVS01, LGUPVS01, LGDPVS01 | LGIPVS01, LGUPVS01 |
| `GENACUSTNUM` | CICS named counter | LGSETUP | LGACDB01, LGWEBST5 (LGACUS01 has unreachable code) |
| `GENA...` counters | CICS named counters | LGSETUP | LGASTAT1, LGWEBST5 |
| TS queues `GENA...` | CICS TS queue | LGSTSQ, LGSETUP, LGWEBST5, LGTESTC1 | LGWEBST5, LGICUS01, LGTESTC1 |
| TD queue `CSMT` | CICS TD queue | LGSTSQ | – |
| CUSTIN / CUSTRPT / MOTOROUT | Sequential files | LGBATCH (CUSTRPT), LGMOTOUT (MOTOROUT) | LGBATCH (CUSTIN) |

## 6. CICS definitions (`Resources/DFHCSDUP.csd`)

Transactions: `LGCF`→LGICVS01, `LGPF`→LGIPVS01, `LGSE`→LGSETUP, `SSC1`→LGTESTC1,
`SSP1`→LGTESTP1, `SSP2`→LGTESTP2, `SSP3`→LGTESTP3, `SSP4`→LGTESTP4.

## 7. Observations and gaps

1. **`LGAPBR01` has no source here.** It is defined in the CSD and linked (optionally) from LGAPOL01, but there is no `pli/LGAPBR01.pli`. The LGCMARER include (its request area) is also unused.
2. **`LGACDB01` has no caller** in `pli/`. LGTESTC1 links LGACUS01, but `LGACUS01` only validates the COMMAREA: its `ACTION_CODE` is initialised to `'0'` and never changed, so its insert logic (which duplicates `LGACDB01` and links LGACVS01 and LGACDB02) is never executed. As coded, the customer menu "add" creates no customer.
3. **No program uses `DYNAMIC_LINK`.** Every backend call is a plain `EXEC CICS LINK`, some by variable name (`DCL name CHAR(8) INIT('...')`). This differs from the statement in `AGENTS.md`.
4. **The CSD declares every program `LANGUAGE(COBOL)`**, including these PL/I ones, and does not define LGWEBST5, LGASTAT1, LGMOTOUT or the `SSST` transaction. Check this before deploying the PL/I variant.
5. **LGBATCHF's procedure label is `LGBATCF`** (one `H` short of the member name). LGBATCH and LGBATDB2 reach it with `FETCH LGBATCHF` / `CALL LGBATCHF`, which depends on the load module name matching.
6. **LGMOTOUT only reads** `MOTOR`. `AGENTS.md` lists it as read/write.
7. LGICUS01 links the placeholder program name `'AAAAAAAA'` when an `MQHIT=` record is found in a TS queue. That program is not defined anywhere in the repository.
