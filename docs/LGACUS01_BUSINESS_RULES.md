# LGACUS01 — Business rules

Source: [`pli/LGACUS01.pli`](../pli/LGACUS01.pli) (535 lines), include [`plinc/LGPOLICY.inc`](../plinc/LGPOLICY.inc) (supplies `WS_CUSTOMER_LEN` = 72 and `DB2_POLICYTYPE`) and [`plinc/LGCMAREA.inc`](../plinc/LGCMAREA.inc).
Method: static reading of the source. The program was not run.

## 1. What the program is meant to do

The header says "Business logic for adding a new customer & update policy" ([lines 15-17](../pli/LGACUS01.pli:15)). It is the orchestrator behind the "add customer" option of the customer menu `LGTESTC1`. It was ported from COBOL, and the header notes say what was kept from the original.

## 2. Rules that are actually in force

Only the validation rules run. The dispatch that would reach the business logic never selects a branch (see rule R5).

| ID | Rule | Where | Outcome |
|----|------|-------|---------|
| R1 | A COMMAREA must be supplied | [lines 179-183](../pli/LGACUS01.pli:179) | If `EIBCALEN = 0`, write the message ` NO COMMAREA RECEIVED` to the error queues and abend `LGCA` (no dump) |
| R2 | Start every request with a clean result | [lines 186-187](../pli/LGACUS01.pli:186) | `CA_RETURN_CODE = '00'`, `CA_NUM_POLICIES = 0` |
| R3 | The COMMAREA must be long enough | [lines 191-198](../pli/LGACUS01.pli:191) | Minimum = 18-byte header + 72 customer bytes = **90 bytes**. If shorter, `CA_RETURN_CODE = '98'` and return |
| R4 | Every error is logged with context | [lines 502-533](../pli/LGACUS01.pli:502) | Message (date, time, program, customer number, policy number, SQL request, SQLCODE) is passed to `LGSTSQ`. Up to the first 90 bytes of the COMMAREA are logged as a second message |
| R5 | Action selection | [lines 116](../pli/LGACUS01.pli:116), [135-157](../pli/LGACUS01.pli:135) | `ACTION_CODE` is set to `'0'` and never changed. None of the four branches is selected, so after R1-R3 the program just does `EXEC CICS RETURN`. This matches the COBOL original, according to the header notes |

**Practical effect today:** `LGACUS01` validates the COMMAREA and returns `00` or `98` without touching DB2 or VSAM. A customer menu "add" request does not create a customer through this program.

## 3. Rules that are coded but never reached

These apply only if `ACTION_CODE` is ever set. The request id placed in `CA_REQUEST_ID` is the one written in the code.

### 3.1 `ACTION_CODE = '1'`: onboard a customer (request `01ICUS`)
| ID | Rule | Where |
|----|------|-------|
| B1 | Customer numbers come from the CICS named counter `GENACUSTNUM`, pool `GENA` | [lines 233-248](../pli/LGACUS01.pli:233) |
| B2 | If the counter cannot be read, do not fail. Switch to DB2-generated numbers (`LGAC_NCS = 'NO'`) | [lines 240-243](../pli/LGACUS01.pli:240) |
| B3 | Insert the customer row with name, date of birth, house name and number, postcode, mobile, home phone and e-mail from the COMMAREA. With the counter, `CUSTOMERNUMBER` is the counter value. Without it, `DEFAULT` (identity) is used and the number is read back with `IDENTITY_VAL_LOCAL()` | [lines 253-321](../pli/LGACUS01.pli:253) |
| B4 | Any non-zero `SQLCODE` on the customer insert: `CA_RETURN_CODE = '90'`, log, return | [lines 280-284](../pli/LGACUS01.pli:280), [309-313](../pli/LGACUS01.pli:309) |
| B5 | After the insert, the customer number is returned in `CA_CUSTOMER_NUM` | [line 319](../pli/LGACUS01.pli:319) |
| B6 | The new customer is also written to the VSAM customer file (`LINK LGACVS01`, length 225) | [lines 213-215](../pli/LGACUS01.pli:213) |
| B7 | A security record is created for the customer (`LINK LGACDB02`) with request `02ACUS`, counter `0000`, state `N` | [lines 217-224](../pli/LGACUS01.pli:217) |
| B8 | If `CA_RETURN_CODE` is not `00` after those steps, return immediately | [lines 226-228](../pli/LGACUS01.pli:226) |

### 3.2 `ACTION_CODE = '2'`: offer a policy to a customer (request `02OCUS`)
| ID | Rule | Where |
|----|------|-------|
| O1 | Only proceeds when `CA_REQUEST_ID` is not `'01ACLM'` (a claim request) | [lines 342-343](../pli/LGACUS01.pli:342) |
| O2 | Insert a `POLICY` row: DB2 assigns the policy number, `LASTCHANGED` is `CURRENT TIMESTAMP`, issue and expiry dates, broker reference come from the COMMAREA, broker id and payment are converted to integers | [lines 351-377](../pli/LGACUS01.pli:351) |
| O3 | `SQLCODE 0` is success (`00`). `SQLCODE -530` (foreign key violation, so the customer does not exist) returns `70`. Anything else returns `90`. Errors are logged and the program returns | [lines 379-392](../pli/LGACUS01.pli:379) |
| O4 | After a successful insert, return the new policy number (`IDENTITY_VAL_LOCAL()`) in `CA_POLICY_NUM` and the stored timestamp in `CA_LASTCHANGED` | [lines 394-406](../pli/LGACUS01.pli:394) |

### 3.3 `ACTION_CODE = '3'`: transfer customer and policy (request `02UCUS`)
Same guard on `'01ACLM'` as O1, then the same policy insert, error mapping and read-back as O2-O4 ([lines 414-471](../pli/LGACUS01.pli:414)). The code is a copy of 3.2. Nothing in it moves or removes the old policy.

### 3.4 `ACTION_CODE = '4'`: delete customer and policy (request `02DCUS`)
| ID | Rule | Where |
|----|------|-------|
| D1 | Same `'01ACLM'` guard as O1 | [lines 334-335](../pli/LGACUS01.pli:334) |
| D2 | Delete the `POLICY` row matching customer number **and** policy number. Child rows go with it through the foreign keys | [lines 473-485](../pli/LGACUS01.pli:473) |
| D3 | Any non-zero `SQLCODE` returns `90` | [lines 489-493](../pli/LGACUS01.pli:489) |

## 4. Return codes

| `CA_RETURN_CODE` | Meaning | Reachable today |
|------------------|---------|-----------------|
| `00` | Success / nothing to do | Yes |
| `98` | COMMAREA shorter than 90 bytes | Yes |
| abend `LGCA` | No COMMAREA | Yes |
| `70` | Foreign key violation on policy insert (`SQLCODE -530`) | No |
| `90` | Other DB2 error | No |

## 5. Problems in the coded rules

These matter if someone sets `ACTION_CODE`, or if you want the rules to match the comments.

1. **Dispatch never happens (R5).** `ACTION_CODE` is initialised to `'0'` and nothing assigns it, so no business logic runs.
2. **The `'01ACLM'` guard cannot fail.** `CA_REQUEST_ID` is overwritten with `02OCUS`, `02UCUS` or `02DCUS` in the mainline ([lines 143-153](../pli/LGACUS01.pli:143)) before the `IF (CA_REQUEST_ID ^= '01ACLM')` tests, so the tests are always true.
3. **Key fields are never loaded.** `DB2_CUSTOMERNUM_INT`, `DB2_POLICYNUM_INT` and `DB2_POLICYTYPE` are not copied from the COMMAREA in the offer, transfer or delete paths. The inserts and delete would use 0 and a blank type. An offer or transfer insert for customer 0 would fail the foreign key (`-530`, return code `70`).
4. **Comment and code disagree on SQLCODE 100.** The comment says 0 and 100 are both treated as success ([lines 487-488](../pli/LGACUS01.pli:487)), but the code `IF (SQLCODE <> 0)` treats 100 (row not found) as an error `90`.
5. **Transfer and offer are identical.** [`TRANSFER_CUSTOMER_POLICY`](../pli/LGACUS01.pli:414) duplicates [`INSERT_CUSTOMER_POLICY`](../pli/LGACUS01.pli:351). A "transfer" only inserts a new policy.
6. **No password is set for new customers.** Unlike [`LGACDB01`](../pli/LGACDB01.pli:159), this program does not fill `D2_CUSTSECR_PASS` before linking `LGACDB02` ([lines 217-224](../pli/LGACUS01.pli:217)). `CDB2AREA` is not initialised with a value there, so the contents are whatever the storage held.
7. **No check after `IDENTITY_VAL_LOCAL()`** on either the customer or the policy path ([line 316](../pli/LGACUS01.pli:316), [396](../pli/LGACUS01.pli:396), [459](../pli/LGACUS01.pli:459)).
8. **No individual check of the two `LINK`s** in onboarding. The test at [line 226](../pli/LGACUS01.pli:226) looks at `CA_RETURN_CODE` of the main COMMAREA, not at `D2_RETURN_CODE`.

## 6. Open questions for the business owner

1. Should "add customer" through the menu create a customer? Today it does not. Who sets `ACTION_CODE`, or should the logic key off `CA_REQUEST_ID`?
2. Which program should own customer creation: `LGACUS01`, or the DB2 backend `LGACDB01` (which has the live insert logic and no caller)?
3. What should "transfer" and "delete customer" actually do? The coded versions do not match their names.
