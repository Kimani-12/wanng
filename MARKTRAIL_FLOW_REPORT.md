# MarkTrail: How the System Works

## What this report covers

This report explains the runnable MarkTrail MVP in simple terms, as if you were
describing it in a software or project interview. The repository contains other
Solidity learning projects too; this document is specifically about the MarkTrail
application.

## The short interview answer

> MarkTrail is a role-based system for tracking academic marks from lecturer
> submission to student publication. It validates each marks batch against the
> course roster recorded in the application, records who reviewed and handed it
> off, and prevents a result from appearing to students until its required
> approval steps are done.
> Students can report a missing mark, and the lecturer can investigate it and
> submit a traceable amendment. The marks stay in the private application
> database. An optional Solidity contract stores salted commitments and revision
> history, so the institution can check that the marks have not silently changed
> without putting the marks themselves on-chain.

## 1. The problem MarkTrail is solving

In a typical academic process, marks pass through several people and systems:

```text
Lecturer → Department reviewer → Exam office → Senate (when required)
         → Portal operator → Student
```

When a mark is missing or disputed, it can be hard to answer basic questions:

- Did the lecturer submit it?
- Was it checked by the department?
- Is the exam office still processing it?
- Does it need a Senate decision?
- Was it imported into the student portal?
- Who changed it, and why?

MarkTrail makes those handoffs visible. Each stage has an owner, a recorded
event, and a time. It is a workflow and audit application—not a replacement for
an institution's official student information system.

## 2. Main parts of the system

```text
Browser interface (HTML, CSS, JavaScript)
                 ↓
Python application/API (login, permissions, workflow rules)
          ┌──────┴────────┐
          ↓               ↓
  SQLite database     Optional EVM contract
 private marks,       salted commitments,
 users, events        revision history
```

- **Browser:** Each person sees the screens relevant to their role.
- **Python application:** Checks permissions and enforces the workflow. Hiding
  a button in the browser is not treated as security.
- **SQLite:** Stores users, courses, enrollments, assessments, marks, reports,
  decisions, and audit events for this MVP.
- **Optional Solidity contract:** Stores a commitment to a batch and its
  revisions. It does not store students' names or actual marks.

The chain is optional. With the default local-only configuration, MarkTrail
still runs its application workflow and local integrity checks, but there is no
independent blockchain record.

## 3. Who uses it

| Role | Main responsibility |
| --- | --- |
| Administrator | Creates accounts, courses, enrollments, assessments, and release policies; manages access. |
| Lecturer | Prepares and submits marks, handles missing-mark reports, and supplies reasons for corrections. |
| Department reviewer | Checks a submitted batch or amendment and approves it to move forward. |
| Exam-office staff | Records the exam office's processing handoff. |
| Senate office | Approves or defers final-result batches that require Senate approval. |
| Portal operator | Records that an eligible batch has been imported and published. |
| Student | Views published results and reports a mark that is still missing. |
| Registry staff | Reviews registration exceptions, such as a late enrollment or incorrect registration number. |

Users do not sign themselves up. An administrator creates accounts. Student
accounts can have an access end date; inactive or expired accounts are blocked.

## 4. The normal marks workflow

### Step A: Set up the academic information

An administrator creates or manages:

1. **User accounts** and their roles.
2. **Courses** and the lecturer(s) allowed to manage them.
3. **Student enrollments** in each course.
4. **Assessments**, such as coursework, a CAT, or a final exam.
5. A **release policy** for each assessment:
   - `DIRECT`: after exam-office processing, it can go to the portal operator.
   - `SENATE`: it must receive a Senate decision before portal import.
   - `UNCLASSIFIED`: it cannot be processed for publication until an
     administrator chooses `DIRECT` or `SENATE`.

The enrollment list is important: MarkTrail uses it as the expected roster when
checking marks.

### Step B: Prepare and validate the lecturer's marks

The lecturer selects an assessment they are authorized to manage. They can
prepare marks using the application's workbook workflow or submit a CSV. The
CSV needs a registration-number column and a mark column; common headings such
as `Registration Number,Marks` are accepted as well as
`registration_number,mark`.

Before saving anything, MarkTrail compares the submission to the course roster.
It checks that:

- each row has a registration number;
- a student is enrolled in that course;
- a registration number is not repeated;
- the mark is numeric and within the assessment's allowed range;
- the expected candidates are accounted for.

Unknown students are not silently added to the course. Invalid rows make the
preview fail, so the lecturer can correct the data before submitting.

If a student is absent from an otherwise valid submission, MarkTrail records
that student's mark as **missing**. It does not pretend the student earned zero.
The preview shows the submitted count and who is missing.

The workbook pilot adds safeguards for generated templates and roster snapshots.
On upload, the server checks the workbook's identity and structure, candidates,
duplicates, missing candidates, formulas, and mark/outcome values. Spreadsheet
protection is only a convenience; the server performs the real validation.

### Step C: Save a batch and create its audit commitment

When the lecturer submits a valid assessment for the first time, MarkTrail
creates a unique **batch**. The batch includes a snapshot of the candidate
marks and missing statuses, plus information such as its assessment, student
count, revision, and submission time.

MarkTrail also builds a canonical, consistently ordered representation of the
batch and hashes it together with a random salt. In simple terms, the hash acts
like a tamper-checking fingerprint: if the underlying marks change, the
fingerprint should no longer match. The salt is kept private in the application
database, not put on the public chain.

The batch begins at:

```text
Batch status: SUBMITTED
Workflow stage: DEPARTMENT_REVIEW
```

An assessment gets one initial batch. A correction is handled as a new
revision, rather than silently replacing the original submission.

### Step D: Department reviewer checks the batch

The reviewer sees batches waiting for department review. They verify the
current submission. This advances the batch to:

```text
Batch status: VERIFIED
Workflow stage: EXAM_OFFICE
```

If blockchain integration is enabled, the application also asks the contract
to verify the batch. Verification is not publication: students still cannot see
the result at this point.

### Step E: Exam office records its handoff

Exam-office staff process batches that have passed department review. The
assessment's release policy determines what happens next:

```text
DIRECT  → PORTAL_IMPORT
SENATE  → waiting for a Senate decision
```

An `UNCLASSIFIED` assessment is blocked here until an administrator sets its
policy.

### Step F: Senate decision, only for Senate-controlled assessments

For a `SENATE` assessment, the Senate office records either:

- **Approved**, with a meeting or minute reference; or
- **Deferred**, with a meeting/minute reference and a reason.

A deferred or pending result is not available to the portal operator. Approval
is tied to the exact batch revision. If the marks are later amended, the new
revision needs its own approval before it can be published.

### Step G: Portal operator records publication

The portal operator sees only batches that have completed their required
approval path. Before publishing, MarkTrail checks that the current marks still
match the saved commitment. If blockchain mode is configured, it also checks
the chain history.

The operator records the import. MarkTrail then copies the candidate values to
the published values and changes the stage to:

```text
Workflow stage: PUBLISHED
```

Students can now see the result in MarkTrail. **The current MVP records this
handoff manually; it does not automatically connect to or update a university
portal.**

## 5. What a student sees

Students can view marks that have reached `PUBLISHED`. The application also
shows assessment progress, such as whether a component is not yet submitted,
missing, waiting for approval, or published.

If a final or coursework result has not completed its approval path, it is not
shown as a published mark. This is especially important when Senate approval is
pending or deferred.

## 6. The missing-mark report and correction flow

This is the key exception-handling path.

### The student reports the missing mark

A student can open a missing-mark report only when:

- they are enrolled in the course;
- the assessment has been published; and
- their published status for that assessment is actually `MISSING`.

MarkTrail prevents duplicate open reports for the same student and assessment.
The report starts as `OPEN` and is recorded in the audit history.

### The lecturer investigates

The lecturer can take one of two actions:

1. **Enter a mark.** The mark must be in range.
2. **Record no mark awarded.** The system represents this as a `NO_MARK`
   outcome, rather than silently treating it as an ordinary mark.

The lecturer supplies a reason or note. If the lecturer rejects the report,
they must give a reason; the student receives a notification. A rejected report
is closed, and if the mark is still missing, the student can open another one.

### An amendment goes through review again

Entering a mark does not make it immediately visible. MarkTrail:

1. Updates the candidate version, not the published version.
2. Records the old and new outcome in mark history.
3. Creates a new revision and a new salted commitment.
4. Marks the report `PENDING_REVIEW`.
5. Sends the amendment back through department review, exam-office processing,
   any required Senate approval, and portal import.

Only after the portal operator publishes the approved revision does the student
see the changed result. At that point the pending report is resolved and the
student is notified.

## 7. Other examination and registration cases

MarkTrail has two related but different ways to raise an issue:

- **Missing-mark report:** A focused workflow for a published assessment whose
  result is specifically missing. It is handled by the course lecturer and,
  when it results in a change, the changed batch passes through publication
  approval again.
- **Examination query case:** A broader student-owned case for issues such as
  an incorrect mark, attendance dispute, unit registration, examination card,
  supplementary exam, identity issue, or publication delay. The category
  assigns the case to the relevant staff role. Staff record status changes and
  a reason when closing it as resolved or rejected.

There is also a **registration exception** workflow. A lecturer or administrator
can ask the Academic Registry to review a registration issue. Registry staff
approve or reject it with a reason; an approved exception can add the student
to the course roster.

These workflows preserve the fact that a human made the decision. A document
scanner or automated suggestion must not decide a student's academic result.

## 8. Evidence, audit history, and notifications

Authorized users can attach supporting documents to relevant student cases or
examination sessions. The app supports PDF, PNG, and JPEG files up to 10 MB.
Files are stored outside the public web folder and encrypted at rest. New
uploads require the evidence-encryption key. A malware scanner must give a
clean result before downloads are allowed; if the scanner is unavailable or
does not give a clean result, the file stays quarantined.

Optional local document extraction can suggest details such as document type,
registration references, dates, and keywords. These are suggestions for a
person to compare with the original document; OCR cannot change a mark,
attendance, identity, script custody, or case decision.

The audit history records important actions and their actors. The workflow view
shows the current owner, how long the item has waited, and the time taken at
previous stages. Authorized users can download a batch audit report. Students
get in-app notifications for relevant events such as a rejection, amendment,
Senate decision, or publication.

## 9. Where the blockchain fits

The Solidity contract, `MarkTrailAudit`, is deliberately small. It records:

- batch, course, and assessment identifiers;
- the number of students in the batch;
- the batch's marks commitment;
- whether the batch is submitted, verified, or amended;
- each revision's commitment, actor, and timestamp; amendments also include a
  reason hash.

It does **not** contain the marks, student names, or evidence files. The
application remains the private source of the actual academic records. The
chain provides an additional place to check that a committed revision was not
silently replaced.

In the configured chain mode, the contract restricts submissions to authorized
lecturers and verification to authorized reviewers. Its owner manages those
authorizations. Amendments append a revision rather than deleting the previous
one.

The integration uses a server-side signing key in this MVP. That is a
development simplification, not a production key-management design. Local
Anvil is the intended environment for experimenting with chain transactions.

## 10. What happens when something goes wrong

MarkTrail tries to make an uncertain step visible instead of reporting success
when it is not sure:

- A bad CSV is rejected with validation errors before a batch is submitted.
- A batch with a pending or failed chain operation cannot be verified or
  published as if its chain action succeeded.
- The application has retry and reconciliation operations for checking saved
  revisions against chain history.
- A mismatch blocks publication and must be investigated.
- A Senate deferral leaves the result unpublished.
- Missing malware scanning does not mean an attachment is safe; it remains
  quarantined.

Without blockchain mode, the app still checks its local revision data, but
there is no independent on-chain record to reconcile against.

## 11. A simple example to explain in an interview

Imagine a lecturer submits marks for a class of 40 students, but one student is
not in the CSV:

1. MarkTrail validates the 39 submitted marks against the class roster.
2. It records the 40th student's result as missing, not zero.
3. The reviewer checks and verifies the batch.
4. The exam office processes it. If this is a Senate-controlled final, it waits
   for a recorded Senate approval.
5. The portal operator records the import; the other 39 marks and the missing
   status become visible in MarkTrail.
6. The student reports the missing result.
7. The lecturer investigates and enters the mark with a reason.
8. MarkTrail creates a new revision; it does not overwrite the old history.
9. The revised batch passes through the necessary review and publication steps.
10. The student sees the new mark only after that final publication.

The core idea is that an academic result is not just a number. It has a source,
a status, an owner, an approval path, and a history.

## 12. Useful interview questions and answers

**Why use blockchain?**  
The chain is an optional audit layer, not the main database. It gives the
institution an independent record of batch commitments and revisions. The
workflow still works locally without it.

**Are student marks public on-chain?**  
No. Marks remain in the private database. The contract stores a salted hash
commitment and limited batch metadata. The salt is private.

**Does reviewer approval publish a mark?**  
No. Reviewer approval sends the batch to the exam office. The required
exam-office, Senate (when applicable), and portal-import steps must still
happen.

**What happens if a mark changes after publication?**  
The system creates a new revision, keeps the old history, and sends the
amendment through review and publication again. Students do not see the
candidate amendment as final.

**Does MarkTrail automatically upload results to the university portal?**  
No. Portal import is recorded manually in this MVP. An approved institutional
integration would be needed for automation.

**Is this ready for real student data?**  
No. It is a runnable MVP for learning and synthetic-data pilots. It uses
SQLite and Python's built-in HTTP server, and still needs institutional
hosting, production-grade database and identity integrations, operational
security controls, independent privacy/security review, and portal integration.

## 13. Code and project references

- [Project README](./README.md) — product scope, workflow, and local setup.
- [Application service](./app/service.py) — permissions, validation, batch
  transitions, reports, and publication rules.
- [HTTP/API server](./app/server.py) — login, session handling, and API routes.
- [Audit contract](./src/MarkTrailAudit.sol) — on-chain commitment and revision
  rules.
- [Local chain setup](./CHAIN_SETUP.md) — optional Anvil integration steps.
- [Threat model](./THREAT_MODEL.md) — security assumptions and important
  invariants.
