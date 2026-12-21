# LGACDB01 — Add Customer (DB2 backend)

Source: [`pli/LGACDB01.pli`](../pli/LGACDB01.pli) (321 lines). Include: [`plinc/LGCMAREA.inc`](../plinc/LGCMAREA.inc).

## 1. Summary

| Item | Value |
|------|-------|
| Program | `LGACDB01` |
| Language / environment | PL/I, CICS + DB2 (online) |
| Entry point | [`LGACDB01: Proc(COMM_AREA_PTR) Options(Main)`](../pli/LGACDB01.pli:21) |
| Purpose | Add a customer's name, address, date of birth and contact details to the DB2 `CUSTOMER` table, creating a new customer entry |
| Tier | Data access (DB2 backend), see [`ARCHITECTURE.md`](ARCHITECTURE.md) |
| CICS program definition | `DEFINE PROGRAM(LGACDB01) GROUP(GENASAP)` in `Resources/DFHCSDUP.csd` |
| Called by | No program in `pli/` links to it. `LGACUS01` has a copy of the insert, but that code is unreachable (`ACTION_CODE` is never changed from `'0'`). `LGACDB01` is therefore reachable only if some other region or program links it. |
| Calls | `LGACVS01` (VSAM add), `LGACDB02` (customer security add), `LGSTSQ` (error logger) |
| DB2 | `INSERT INTO CUSTOMER` |
| Other CICS resources | Named counter `GENACUSTNUM` in pool `GENA` (used only while the counter switch `LGAC_NCS` is `'ON '`) |

## 2. Interface (COMMAREA)

The caller passes a COMMAREA mapped by `COMM_AREA` (`LGCMAREA`). This program uses these fields:

| Field | Type | Direction | Meaning |
|-------|------|-----------|---------|
| `CA_REQUEST_ID` | CHAR(6) | in | Request id (not tested by this program) |
| `CA_RETURN_CODE` | PIC '99' | out | Result code, see section 5 |
| `CA_CUSTOMER_NUM` | PIC '9999999999' | out | New customer number |
| `CA_FIRST_NAME` | CHAR(10) | in | First name |
| `CA_LAST_NAME` | CHAR(20) | in | Last name |
| `CA_DOB` | CHAR(10) | in | Date of birth |
| `CA_HOUSE_NAME` | CHAR(20) | in | House name |
| `CA_HOUSE_NUM` | CHAR(4) | in | House number |
| `CA_POSTCODE` | CHAR(8) | in | Postcode |
| `CA_PHONE_MOBILE` | CHAR(20) | in | Mobile phone |
| `CA_PHONE_HOME` | CHAR(20) | in | Home phone |
| `CA_EMAIL_ADDRESS` | CHAR(100) | in | E-mail address |

Minimum length check: header 18 bytes (`CA_REQUEST_ID` 6 + `CA_RETURN_CODE` 2 + `CA_CUSTOMER_NUM` 10) plus 72 bytes of customer data (name through postcode) = **90 bytes**.

## 3. Processing flow

```mermaid
flowchart TD
    A([Entry]) --> B["Set WS_TRANSID, WS_TERMID, WS_TASKNUM<br/>from EIB"]
    B --> C{EIBCALEN = 0?}
    C -- yes --> D["WRITE_ERROR_MESSAGE<br/>ABEND LGCA NODUMP"]
    C -- no --> E["CA_RETURN_CODE = '00'"]
    E --> F{EIBCALEN < 90?}
    F -- yes --> G["CA_RETURN_CODE = '98'<br/>EXEC CICS RETURN"]
    F -- no --> H[OBTAIN_CUSTOMER_NUMBER]
    H --> I[INSERT_CUSTOMER]
    I --> J["LINK LGACVS01<br/>COMMAREA, length 225"]
    J --> K["Build CDB2AREA<br/>request 02ACUS, count 0000, state N"]
    K --> L["LINK LGACDB02<br/>CDB2AREA, length 32500"]
    L --> M["EXEC CICS RETURN"]
```

### 3.1 Main line ([lines 117-174](../pli/LGACDB01.pli:117))
1. Copy `EIBTRNID`, `EIBTRMID` and `EIBTASKN` into `WS_HEADER` for dump and diagnostic use. `WS_EYECATCHER` is `'LGACDB01------WS'`.
2. If `EIBCALEN = 0`, set the message ` NO COMMAREA RECEIVED`, call `WRITE_ERROR_MESSAGE`, and abend with code `LGCA` (no dump).
3. Set `CA_RETURN_CODE = '00'`, save `EIBCALEN` and the COMMAREA address in `WS_HEADER`.
4. If `EIBCALEN` is less than 90 bytes, set `CA_RETURN_CODE = '98'` and return.
5. Call `OBTAIN_CUSTOMER_NUMBER`, then `INSERT_CUSTOMER`.
6. `EXEC CICS LINK PROGRAM(LGACVS01)` with the whole COMMAREA, length 225.
7. Fill `CDB2AREA` and `EXEC CICS LINK PROGRAM(LGACDB02)` with length 32500 (see section 4).
8. Return to the caller.

### 3.2 `OBTAIN_CUSTOMER_NUMBER` ([lines 179-200](../pli/LGACDB01.pli:179))
The counter switch `LGAC_NCS` (CHAR(3)) is declared with `INIT('ON ')` at [line 85](../pli/LGACDB01.pli:85). Set the `INIT` value to `'OFF'` and recompile to switch the counter off.
- **`LGAC_NCS = 'OFF'`:** `GET COUNTER` is skipped and `DB2_CUSTOMERNUM_INT = 0`.
- **Otherwise:** `EXEC CICS GET COUNTER(GENACOUNT) POOL(GENAPOOL) VALUE(LASTCUSTNUM)` with `RESP`.
  - Normal response: `DB2_CUSTOMERNUM_INT = LASTCUSTNUM`.
  - Any other response: `LGAC_NCS = 'OFF'` and `DB2_CUSTOMERNUM_INT = 0`. The program does not stop. It falls back to a DB2-generated number.

### 3.3 `INSERT_CUSTOMER` ([lines 205-279](../pli/LGACDB01.pli:205))
- **`LGAC_NCS <> 'OFF'`** (counter in use): `INSERT INTO CUSTOMER` with `CUSTOMERNUMBER = :DB2_CUSTOMERNUM_INT`.
- **`LGAC_NCS = 'OFF'`** (switched off, or counter failed): `INSERT INTO CUSTOMER` with `CUSTOMERNUMBER = DEFAULT` (identity column), then `SET :DB2_CUSTOMERNUM_INT = IDENTITY_VAL_LOCAL()`. A non-zero `SQLCODE` on that `SET` sets `CA_RETURN_CODE = '90'`, logs the error with request ` GET IDENTITY` and returns.
- Either way, a non-zero `SQLCODE` after the insert sets `CA_RETURN_CODE = '90'`, calls `WRITE_ERROR_MESSAGE` and returns.
- On success, `CA_CUSTOMER_NUM = DB2_CUSTOMERNUM_INT`.

Columns written: `CUSTOMERNUMBER, FIRSTNAME, LASTNAME, DATEOFBIRTH, HOUSENAME, HOUSENUMBER, POSTCODE, PHONEMOBILE, PHONEHOME, EMAILADDRESS`.

### 3.4 `WRITE_ERROR_MESSAGE` ([lines 286-319](../pli/LGACDB01.pli:286))
1. Put `SQLCODE` in `EM_SQLRC`.
2. `ASKTIME` and `FORMATTIME` (MMDDYYYY, time) fill `EM_DATE` and `EM_TIME`.
3. `LINK PROGRAM('LGSTSQ')` with `ERROR_MSG` (date, time, program name, customer number, SQL request, SQLCODE).
4. If a COMMAREA was received, link `LGSTSQ` again with up to the first 90 bytes of the COMMAREA (`COMMAREA=` prefix + `CA_DATA`). `LGSTSQ` writes to TD queue `CSMT` and the `GENA...` TS queue.

## 4. Call to LGACDB02 (customer security)

`CDB2AREA` is built in the program as:

| Field | Value |
|-------|-------|
| `D2_REQUEST_ID` | `'02ACUS'` |
| `D2_CUSTOMER_NUM` | the new customer number |
| `D2_CUSTSECR_PASS` | the hard-coded 32-character string `5732fec8...` (see section 7) |
| `D2_CUSTSECR_COUNT` | `'0000'` |
| `D2_CUSTSECR_STATE` | `'N'` |

`LGACDB02` inserts these into `CUSTOMER_SECURE`.

## 5. Return codes

| `CA_RETURN_CODE` | Meaning | Set at |
|------------------|---------|--------|
| `00` | Success | [line 135](../pli/LGACDB01.pli:135) |
| `90` | DB2 `INSERT INTO CUSTOMER` failed, or `IDENTITY_VAL_LOCAL()` failed (`SQLCODE <> 0`) | lines [233](../pli/LGACDB01.pli:233), [262](../pli/LGACDB01.pli:262), [271](../pli/LGACDB01.pli:271) |
| `98` | COMMAREA shorter than 90 bytes | [line 145](../pli/LGACDB01.pli:145) |
| abend `LGCA` | No COMMAREA received | [line 131](../pli/LGACDB01.pli:131) |

## 6. Working storage of note

| Variable | Purpose |
|----------|---------|
| `GENACOUNT` = `'GENACUSTNUM'`, `GENAPOOL` = `'GENA'` | Named counter and pool for customer numbers |
| `LGAC_NCS` (CHAR(3), `'ON '`/`'OFF'`) | Counter switch and status. `'OFF'` means the counter is not used, either by choice or because `GET COUNTER` failed |
| `LASTCUSTNUM`, `DB2_CUSTOMERNUM_INT` | Counter value and DB2 host variable for the customer number |
| `LGACDB02`, `LGACVS01` | CHAR(8) program names used with `LINK PROGRAM(...)` |
| `WS_COMMAREA_LENGTHS` | `WS_CA_HEADER_LEN` = 18, `WS_CUSTOMER_LEN` = 72, `WS_REQUIRED_CA_LEN` computed = 90 |
| `ERROR_MSG`, `CA_ERROR_MSG` | Message layouts passed to `LGSTSQ` |
| `CDB2AREA` | COMMAREA for `LGACDB02` |

Unused: `WS_CS_PASSWORD`, `WS_CS_STATE`, `WS_CA_COUNT` are declared but never referenced in the code.

## 7. Observations

These come from reading the source. I have not run the program, so treat them as items to verify.

1. **Hard-coded credential value.** `D2_CUSTSECR_PASS` is set to a fixed 32-character string for every new customer ([line 159](../pli/LGACDB01.pli:159)). Every customer created by this program gets the same value in `CUSTOMER_SECURE`.
2. **LINK length for `LGACVS01` may truncate the COMMAREA.** The customer data in `COMM_AREA` ends at 233 bytes (18-byte header + 215 bytes through `CA_EMAIL_ADDRESS`), but the link passes `LENGTH(225)` (the `LINK` starts at [line 153](../pli/LGACDB01.pli:153)). The last 8 bytes of the e-mail field may not reach `LGACVS01`.
3. **Result of the two `LINK`s is not checked individually.** There is no `RESP` on either `LINK`. The test at [line 167](../pli/LGACDB01.pli:167) looks at `CA_RETURN_CODE` of the main COMMAREA, not `D2_RETURN_CODE` of `CDB2AREA`, so a failure in `LGACDB02` is not detected here.
4. **The counter switch is a compile-time setting.** `LGAC_NCS` takes its value from the `INIT` clause, so changing it needs a recompile. It is not read from a CICS resource. `LGACUS01` has its own copy of the counter logic, which is unreachable, and is unchanged.
5. **No explicit syncpoint or rollback.** If `LGACVS01` or `LGACDB02` fails after the DB2 insert, this program does not roll the insert back.
6. **No caller in this repository.** `LGACUS01` contains equivalent logic, but it is dead code, so as coded nothing creates customers. Confirm how `LGACDB01` is meant to be invoked (see [LGACUS01_BUSINESS_RULES.md](LGACUS01_BUSINESS_RULES.md), open question 2).
7. **Request id is not validated.** `CA_REQUEST_ID` is never inspected.
