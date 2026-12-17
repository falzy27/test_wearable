# Operating Instruction: Software Bug Management Using GitHub Issues

**Document Status:** Draft for organization-specific approval and configuration

## 1. Purpose

This instruction defines the process for recording, assessing, resolving, verifying, and closing software bugs in GitHub Issues. It establishes traceability between a bug, affected requirements and software items, software changes, verification evidence, and release information.

## 2. Scope

This instruction applies to bugs identified during internal development or verification and bugs reported through an external process such as Engineering Change. It applies to released and unreleased software. GitHub is a support and traceability system; applicable Engineering Change, verification, configuration-management, and document-control procedures remain controlling.

## 3. Roles and Responsibilities

Responsibility is assigned to the appropriate organizational function. One function may perform multiple responsibilities only where permitted by the applicable process.

- The **reporter** creates the Issue using the approved bug template and provides available facts and the source reference.
- The **assessor** reviews completeness, requests missing information, and completes the initial classification.
- The **assignee** analyzes and implements the disposition and links change evidence.
- The **verifier** executes or records the applicable verification and links objective evidence.
- The **closure approver**, where required, confirms that closure criteria and approvals are satisfied.

## 4. Bug Ticket Creation and Classification

### 4.1 Ticket Creation

Create an Issue using the repository's dedicated bug template. Enter a concise title and the observed behavior, expected behavior, reproduction steps, environment, and available evidence. Record unavailable information as pending rather than inferred.

Issue templates, custom fields, labels, Projects, and automations are repository configurations. This instruction does not assume that they exist as native GitHub fields. Where a field is not configured, record it in a clearly identified template section or controlled Issue comment.

### 4.2 Ticket Fields

**Priority** records the urgency assigned to resolution and supports planning. Use only the organization's approved priority scheme. Update it when planning changes and retain the rationale.

**Requirement IDs** records affected software requirement identifiers. Use identifiers from the authoritative requirements source and reference or link that source when necessary. Mark impact analysis pending until completed and update the Issue afterward.

**Bug Source** records whether the report is **Internal** or **Engineering Change**. Internal includes bugs found during development or verification. Engineering Change includes externally reported problems managed through the Engineering Change process. Link or identify the originating report or change record.

**Affected SW Item(s)** records software items affected or potentially changed. Use identifiers defined by the software architecture or configuration record. Update the field when impact analysis identifies additional items.

**Criticality** records the nature and potential impact of the problem. Use only the organization's approved criticality scheme. Assess it separately from Priority: criticality describes impact; priority describes urgency. Do not equate criticality with the IEC 62304 safety classification.

**Affected Version(s)** records versions in which the bug was observed or confirmed. Enter multiple versions when required and distinguish confirmed versions from versions still under assessment.

**Fix Version / Target Version** records the planned version for introducing the correction. Update it when the plan changes or is deferred. This field does not mean that the correction is released. Preserve it separately from the actual released version.

## 5. Bug Lifecycle Management

### 5.1 Identification and Reporting

Create the Issue after identifying a potential bug and link any external or Engineering Change record. Attach or link approved evidence, including logs, test results, screenshots, or reproductions where available.

Proceed to assessment when sufficient context exists or missing information is explicitly identified.

### 5.2 Initial Assessment and Classification

The assessor shall confirm the reported issue, check for duplication, complete available classifications, and identify missing information. Record affected requirements, software items, versions, and potential impact as evidence becomes available.

Proceed to assignment when the disposition and responsible owner can be established. Keep unconfirmed fields marked pending rather than inferred.

### 5.3 Assignment and Investigation

Assign the Issue through GitHub where configured, or record the responsible owner and reference. Update Priority and Fix Version / Target Version when planning is confirmed.

Document root-cause analysis when required or applicable. Record the analysis method, identified cause or reason for an unresolved cause, and relevant impact. Do not represent a cause as established without supporting evidence.

Proceed to resolution when the disposition and change scope are established under the applicable process.

### 5.4 Resolution and Implementation

For a software change, implement the correction through the controlled branch and change process. Link the Issue to the working branch, Pull Request, and implementing commits. Record changed requirements or software items and any required approval or change record.

For a disposition without software change, record the rationale and objective evidence in the Issue. Obtain required review or approval before closure.

Proceed to verification only after the change is implemented and available for testing.

### 5.5 Verification

The verifier shall execute or link applicable verification and record the procedure or test case, tested build or commit, environment, result, date or record identifier, and relevant regression evidence.

A failed verification shall be linked to the Issue and returned to investigation or resolution. A passed verification shall confirm the linked requirements, software items, change, and evidence before closure review.

### 5.6 Closure

The closure approver shall confirm, where applicable, that the final disposition is recorded, classifications and traceability are complete, verification evidence is linked, and required approvals are recorded.

Handle special cases as follows:

- **Duplicate:** link the canonical Issue and document why the report is duplicate.
- **Not reproducible:** record attempts, environment, evidence, and the approved disposition. Do not close solely because one reproduction attempt failed.
- **No software change required:** record rationale and evidence and obtain applicable approval.

Closing the Issue does not prove release or distribution. The rule for closing an Issue before or after distribution shall be defined by the approved process.

## 6. Traceability and Software Change Documentation

The Issue shall connect the bug record to affected requirement IDs and software items, source record, affected versions, target version, implementation branch or Pull Request, commits, verification evidence, and actual released version where applicable.

GitHub references shall use Issue URLs or numbers, Pull Request links, commit identifiers, tags, and Release links. External requirement, test, and Engineering Change records shall remain linked or identified even when maintained outside GitHub. Automation shall not replace assessment, verification, or approval evidence.

At closure, the Issue shall allow reconstruction from the initial report through impact analysis, implementation, verification, and release status. Missing evidence shall be recorded with its justified disposition rather than inferred as complete.

## 7. Software Releases and Git Tags

### 7.1 Git Tags

A Git tag identifies a specific commit and may define a controlled software baseline. Create and name tags according to the approved software configuration-management convention. Confirm that the tag references the intended approved commit before using it as release evidence.

### 7.2 GitHub Releases

A GitHub Release documents a software version made available and associates that version with a Git tag. Release notes shall identify included bug corrections and link relevant Issues and Pull Requests. Release creation shall not substitute for release authorization or distribution records.

### 7.3 Corrected Version Status

For every bug, retain distinct records of affected versions, Fix Version / Target Version, actual corrected version, Git tag, and GitHub Release where applicable. A verified correction that has not been distributed shall remain marked as pending release. Do not describe a target version or merged commit as evidence of distribution.

## 8. Bug Management, Planning and Monitoring

Milestones and Projects support planning only. The Issue remains the authoritative bug record.

### 8.1 GitHub Milestones

Use a Milestone to group Issues associated with a release objective or another defined planning objective and, where configured, a due date. Review open and closed Issues for Milestone progress. A Milestone is not a software Release, Git tag, or baseline.

### 8.2 GitHub Projects

Use a GitHub Project to centralize Issues and organize work by status, priority, assignee, or target version. Use Board, Table, and, where applicable, Roadmap views to monitor workload, blockers, and correction progress.

Project fields and automation require repository configuration and shall remain synchronized with Issue decisions and approved plans.

### 8.3 Relationship Between GitHub Elements

- **Issue:** documents the single bug and its analysis, resolution, verification, and closure.
- **Milestone:** groups Issues against a planning objective.
- **Project:** organizes and monitors Issues and related work.
- **Tag:** identifies a specific repository commit or software baseline.
- **Release:** documents a software version made available.

Do not treat these elements as interchangeable.

## 9. Items Requiring Confirmation Before Approval

Before controlled use, confirm and document:

- Approved Issue template and implementation of required fields.
- Adopted Priority and Criticality schemes and assessment authorities.
- Authoritative requirement and software-item identifiers and external-link conventions.
- Workflow states, duplicate rules, assignment rules, and handling of non-reproducible or no-change bugs.
- Verification, approval, and closure responsibilities.
- Evidence locations and information-handling restrictions.
- Closure rule for verified corrections pending release.
- Version and tag naming conventions, baseline controls, Release process, and actual corrected-version recording.
- Use and review conventions for GitHub Milestones and Projects, if adopted.
