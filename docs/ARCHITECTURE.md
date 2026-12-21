# GenApp (PL/I) — Tiered Architecture

Source of facts: [`APPLICATION_INVENTORY.md`](APPLICATION_INVENTORY.md) (static source analysis, not a scan database).

## 1. Tier overview
adding text

```mermaid
flowchart TB
    subgraph T0["Tier 0 - Users and channels"]
        U1["3270 terminal user<br/>(transactions SSC1, SSP1-SSP4)"]
        U2["Operator<br/>(transaction LGSE)"]
        U3["Event adapter<br/>(DFHEP channel)"]
        U4["Batch job (JCL)"]
    end

    subgraph T1["Tier 1 - Presentation (CICS, BMS)"]
        direction LR
        C1["LGTESTC1<br/>Customer menu<br/>map SSMAPC1"]
        P1["LGTESTP1<br/>Motor menu<br/>map SSMAPP1"]
        P2["LGTESTP2<br/>Life/Endowment menu<br/>map SSMAPP2"]
        P3["LGTESTP3<br/>House menu<br/>map SSMAPP3"]
        P4["LGTESTP4<br/>Commercial menu<br/>map SSMAPP4"]
    end

    subgraph T2["Tier 2 - Business logic / orchestration (CICS)"]
        direction LR
        CUS["Customer orchestrators<br/>LGICUS01 inquire<br/>LGACUS01 add (validates only)<br/>LGUCUS01 update"]
        POL["Policy orchestrators<br/>LGIPOL01 inquire<br/>LGAPOL01 add<br/>LGUPOL01 update<br/>LGDPOL01 delete"]
        BR["LGAPBR01<br/>Business rules (optional)<br/>no source in repo"]
    end

    subgraph T3["Tier 3 - Data access (CICS)"]
        direction LR
        subgraph DB2A["DB2 access programs"]
            CDB["LGICDB01 / LGACDB01 / LGACDB02 / LGUCDB01<br/>(customer)"]
            PDB["LGIPDB01 / LGAPDB01 / LGUPDB01 / LGDPDB01<br/>(policy)"]
        end
        subgraph VSAMA["VSAM access programs"]
            CVS["LGICVS01 / LGACVS01 / LGUCVS01<br/>(customer)"]
            PVS["LGIPVS01 / LGAPVS01 / LGUPVS01 / LGDPVS01<br/>(policy)"]
        end
    end

    subgraph T4["Tier 4 - Data stores"]
        direction LR
        DB2[("DB2<br/>CUSTOMER, CUSTOMER_SECURE<br/>POLICY, ENDOWMENT, HOUSE<br/>MOTOR, COMMERCIAL, CLAIM")]
        VSAM[("VSAM KSDS<br/>KSDSCUST<br/>KSDSPOLY")]
        CNT[("CICS named counters<br/>GENACUSTNUM, GENA...")]
    end

    subgraph XC["Cross-cutting services (CICS)"]
        direction LR
        LOG["LGSTSQ<br/>error logger"]
        TSQ[("TS queues GENA...")]
        TDQ[("TD queue CSMT")]
        SET["LGSETUP<br/>queues and counters setup"]
        STAT["LGWEBST5 statistics collector<br/>LGASTAT1 counter update"]
    end

    subgraph BT["Batch tier (non-CICS)"]
        direction LR
        B1["LGBATCH<br/>customer report"]
        B2["LGBATDB2<br/>DB2 test driver"]
        B3["LGBATCHF<br/>format subroutine"]
        B4["LGMOTOUT<br/>MOTOR extract"]
        FIN[("CUSTIN<br/>sequential")]
        FOUT[("CUSTRPT, MOTOROUT<br/>sequential")]
    end

    U1 --> T1
    U2 --> SET
    U3 --> STAT
    U4 --> BT

    C1 -- "CICS LINK" --> CUS
    P1 & P2 & P3 & P4 -- "CICS LINK" --> POL

    POL -. "optional LINK" .-> BR
    CUS -- "CICS LINK" --> CDB
    CUS -- "CICS LINK" --> CVS
    POL -- "CICS LINK" --> PDB
    PDB -- "CICS LINK" --> PVS

    CDB -- "EXEC SQL" --> DB2
    PDB -- "EXEC SQL" --> DB2
    CVS -- "EXEC CICS file I/O" --> VSAM
    PVS -- "EXEC CICS file I/O" --> VSAM
    CDB -- "GET COUNTER" --> CNT

    CUS & POL & CDB & PDB & CVS & PVS -- "CICS LINK (errors)" --> LOG
    LOG --> TSQ
    LOG --> TDQ
    SET --> TSQ
    SET --> CNT
    STAT --> CNT
    STAT --> TSQ

    B1 --> FIN
    B1 --> FOUT
    B1 --> B3
    B2 --> B3
    B1 --> DB2
    B2 --> DB2
    B4 --> DB2
    B4 --> FOUT
```

Notes on the diagram:
- Arrows show direct links found in the source. Orchestrators link the DB2 access programs. Customer orchestrators also link the VSAM access programs directly. `LGACUS01` has `LINK LGACVS01` and `LINK LGACDB02` coded, but they are unreachable (see below). For policy updates, adds and deletes the DB2 program links its VSAM twin. The diagram simplifies these cases.
- `LGICVS01` and `LGIPVS01` have no caller in `pli/`. They are entry points for transactions `LGCF` and `LGPF`.
- `LGACDB01` has no caller in `pli/`. `LGACUS01` contains a copy of the customer insert, but its `ACTION_CODE` is never set, so that code never runs; it only validates the COMMAREA. See [LGACUS01_BUSINESS_RULES.md](LGACUS01_BUSINESS_RULES.md).
- `LGAPBR01` has no source in this repository. It is only invoked when `BUSINESS_RULES = 'Y'` (off by default).
- `LGWEBST5` restarts itself with `START TRANSID('SSST')`. `SSST` is not in the CSD file.

## 2. Tier responsibilities

| Tier | Programs | Responsibility | Communication |
|------|----------|----------------|---------------|
| 0 Channels | 3270 users, operator, event adapter, batch JCL | Entry points | CICS transactions, DFHEP channel, JCL |
| 1 Presentation | LGTESTC1, LGTESTP1–4 | BMS screens (`SSMAP*`), input checks, request id selection (for example `01IMOT`) | `EXEC CICS SEND/RECEIVE MAP`, `LINK` with COMMAREA (`LGCMAREA`) |
| 2 Business logic | LGICUS01, LGACUS01, LGUCUS01, LGIPOL01, LGAPOL01, LGUPOL01, LGDPOL01 (+ LGAPBR01) | COMMAREA length validation (`CA_RETURN_CODE` `98`), routing, optional business rules | `EXEC CICS LINK` |
| 3 Data access | 8 DB2 programs, 7 VSAM programs | SQL and file I/O, counters, return codes (`99` for DB2/system errors) | `EXEC SQL`, `EXEC CICS READ/WRITE/REWRITE/DELETE FILE` |
| 4 Data | DB2 tables, KSDSCUST, KSDSPOLY, named counters | Persistence | DB2 and CICS file control |
| Cross-cutting | LGSTSQ, LGSETUP, LGWEBST5, LGASTAT1 | Error logging, environment setup, statistics | TS/TD queues, named counters |
| Batch | LGBATCH, LGBATDB2, LGBATCHF, LGMOTOUT | Reporting and extract, outside CICS | Sequential files, DB2, `FETCH`/`CALL` |

## 3. Example flow: add a motor policy

```mermaid
sequenceDiagram
    actor User as 3270 user (SSP1)
    participant Menu as LGTESTP1
    participant Orch as LGAPOL01
    participant Db as LGAPDB01
    participant Vs as LGAPVS01
    participant DB2 as DB2
    participant Ksds as KSDSPOLY
    participant Log as LGSTSQ

    User->>Menu: Enter policy data (BMS map SSMAPP1)
    Menu->>Orch: LINK with COMMAREA
    Orch->>Orch: Check EIBCALEN (RC 98 if short)
    Note over Orch: LGAPBR01 is linked only for endowment adds (01AEND) when BUSINESS_RULES = 'Y', so not here
    Orch->>Db: LINK
    Db->>DB2: INSERT POLICY and MOTOR (RC 90 on failure)
    Db->>Vs: LINK
    Vs->>Ksds: WRITE
    alt error
        Db->>Log: LINK (message to TSQ and TDQ)
    end
    Db-->>Orch: CA_RETURN_CODE
    Orch-->>Menu: CA_RETURN_CODE
    Menu-->>User: Result on screen
```

## 4. Deployment view

- CICS programs go to `CICSLOAD`. Batch programs go to `LOAD`. PL/I compile options: `SYSTEM(CICS),PP(MACRO,CICS)` for CICS programs.
- CICS resources come from `Resources/DFHCSDUP.csd` (groups `GENASAP` and `GENASAT`). `jcl/CreateCSDDefs.jcl` loads the definitions.
- DB2 objects come from `jcl/GenAppDDL.jcl`. Plans and packages are bound with `jcl/GenAppBind.jcl`.
- The CSD marks every program `LANGUAGE(COBOL)`, even though these programs are PL/I. See the observations in the inventory.
