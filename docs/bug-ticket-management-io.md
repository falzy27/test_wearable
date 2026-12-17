# Operating Instruction: Software Bug Management Using GitHub Issues

**Document status:** Draft for organization-specific configuration and approval  
**Document owner, identifier, revision, and effective date:** To be assigned through the applicable document-control process.

## 1. Purpose

This instruction defines how software bugs are recorded, classified, assessed, assigned, resolved, verified, and closed using GitHub Issues. It establishes the ticket information and traceability expected to connect an identified problem to affected requirements and software items, the implemented change, its verification, and—when distributed—the software release containing the correction. GitHub supports these activities; its use alone does not establish compliance with IEC 62304 or ISO 13485.

## 2. Scope

This instruction applies to bugs identified during internal software development, review, verification, or testing; bugs reported through an external change-management process, including Engineering Change; and bugs affecting software that has already been released. It covers the traceability of each bug to applicable requirement identifiers, affected software items, change records, software versions, and release records.

The applicable external reporting or Engineering Change process remains the source process for its originating record. The GitHub Issue supplements that record and shall reference it; it does not replace it. Where another controlled procedure defines additional safety, complaint, change-control, verification, or release requirements, that procedure also applies.

## 3. Roles and Responsibilities

The responsibilities below are functional responsibilities, not newly established organizational job titles. The organization assigns them to appropriate personnel or functions under its established procedures. One person may perform more than one function only where permitted by those procedures.

The person reporting or entering a bug shall create or request a GitHub Issue using the approved bug template, provide the information available at reporting, identify its source, and link any originating report or Engineering Change reference. The person or function assigned to assess the issue shall review its completeness, assess and record its classification and traceability, and arrange assignment. The assignee shall investigate the issue, document relevant analysis, implement an approved correction where required, and link the change records. The person or function responsible for verification shall record or link objective evidence that the implemented correction was verified against the applicable acceptance criteria and that relevant regression impact was addressed as required by the applicable verification process. The person or function authorized to approve closure shall review the closure information where approval is required by the applicable process.

The applicable process shall determine any required separation between implementation, verification, and approval. This instruction does not impose an otherwise undefined approval authority or independence requirement.

## 4. Bug Ticket Creation and Classification

### 4.1 Create the Issue

The reporter shall open the repository's dedicated bug Issue template and complete the available fields before submitting the Issue. The title shall identify the problem concisely. The description shall make the reported behavior understandable and, where available, state the observed and expected behavior, reproduction steps, relevant operating or test environment, and supporting evidence. If information is unavailable at initial reporting, identify it as unknown or pending rather than infer it. The organization shall ensure that its approved template provides an appropriate place for this narrative and the fields in Section 4.2.

GitHub Issue templates, labels, custom Issue fields, Projects, and automations are repository or organization configurations; they are not assumed to be present or mandatory native fields in every repository. Where a listed field is not configured as a GitHub custom Issue field, record it in a clearly identified template section or other approved ticket content. Do not treat a label or Project value as a substitute for the authoritative ticket information unless the organization has explicitly defined and controlled that use.

### 4.2 Complete and Maintain the Bug Fields

The assessor shall review the following fields during initial assessment. The reporter or assignee shall update them when new evidence changes the recorded information. Preserve prior decisions or rationale in the Issue history or comments where needed for an auditable record.

**Priority.** Record the priority assigned to resolving the bug. It supports urgency assessment and activity planning; it does not describe the nature or safety impact of the bug. Select only from the priority scheme actually approved for the repository or process. Update it when the planning decision changes and record the reason where that change is material. No priority levels are prescribed by this instruction.

**Requirement IDs.** Record each known identifier of a software requirement affected by the bug. Use the identifiers as maintained in the authoritative requirements source; do not replace them with paraphrased requirement text. If impact analysis has not yet established the relevant requirement, state that it is pending and update the Issue when the analysis is complete. Link or otherwise identify the authoritative requirement source when needed to disambiguate identifiers. This field connects the reported problem to the requirements considered in the correction.

**Bug Source.** Record the process through which the problem was detected, using the configured value corresponding to **Internal** for bugs found during internal activities such as development, verification, or testing, or **Engineering Change** for bugs originating from an external field report managed through Engineering Change. Record the originating report identifier or Engineering Change identifier and a link or reference to its controlled record. If the repository uses a different representation, preserve these two source meanings and identify the mapping. Update the source reference if corrected; do not remove the originating-record trace.

**Affected SW Item(s).** Record every known software item affected by the bug and any item expected to be modified. Use the software-item names or identifiers defined by the applicable software architecture/configuration records. Update the field when analysis identifies additional affected items or when the correction scope changes. If an item is not yet known, mark the information pending and resolve it before closure. This field supports traceability between the correction and the software architecture.

**Criticality.** Record the assessed nature and potential impact of the problem using only the criticality scheme actually adopted by the organization. Assess and document it separately from Priority: Criticality describes the nature and potential impact of the problem; Priority describes the urgency of resolving it. Do not automatically equate Criticality with the software safety class defined under IEC 62304. Update the assessment when impact analysis or new evidence warrants a change and retain the rationale. This instruction does not prescribe criticality categories.

**Affected Version(s).** Record each software version in which the problem was observed or whose presence has been confirmed. Enter multiple versions when applicable, using the organization's version identifiers. Distinguish confirmed affected versions from versions not yet assessed. Update the list when additional versions are examined or evidence changes the assessment.

**Fix Version / Target Version.** Record the planned target version for introducing the correction. This is a planning value, not evidence that the correction has shipped. Set or revise it when the correction is planned, replanned, or deferred, and record material changes in the Issue history or comments. After implementation and release, record the actual version containing the correction separately, together with its Git tag and GitHub Release reference when applicable (see Section 7). Do not overwrite the planned target with the actual version in a way that loses the plan; if only one field is configured, preserve both values in distinct, clearly labeled ticket content.

## 5. Bug Lifecycle Management

GitHub Issues provide a record and collaboration mechanism. Repository-specific labels, Projects, custom fields, automation, and issue states may support workflow, but their names and transitions are configuration-dependent. The Issue content and its links shall retain the required decision and evidence trail regardless of workflow configuration.

### 5.1 Identification and Reporting

The reporter shall create an Issue promptly after identifying a potential bug, select the dedicated bug template, enter the available facts, and link any originating external record. Record the affected environment and reproducible steps when known, and attach or link relevant logs, screenshots, test results, or other evidence in an approved location. Do not include information in GitHub that the applicable data-handling rules prohibit.

The Issue is ready for initial assessment when it identifies the reported problem, its source, and sufficient available context to begin assessment, or explicitly identifies missing information and who is expected to provide it. Repository-specific minimum reporting criteria shall be defined in the approved template or related process.

### 5.2 Initial Assessment and Classification

The assigned assessor shall review the report for completeness, determine whether it is a bug, check for a likely duplicate, and complete or initiate the Section 4.2 classifications. Assess and record the affected requirements, software items, versions, and potential impact as evidence becomes available. Identify any missing information and request it through the Issue or originating process. Link relevant requirements, test records, or Engineering Change records where accessible.

Record the assessment outcome and rationale in the Issue. Proceed to assignment when the issue is sufficiently understood to identify an appropriate assignee or investigation owner. If assessment is incomplete, keep the Issue open and record the outstanding information or analysis; do not represent an unassessed field as confirmed.

### 5.3 Assignment and Investigation

The person or function coordinating the work shall assign the Issue to the responsible assignee using GitHub's assignee feature when available. If assignment is managed outside GitHub, record the responsible owner or reference in the Issue. Update planning information, including Priority and Fix Version / Target Version, using the approved scheme. Record investigation findings and link relevant test, requirement, architecture, or change records.

The assignee shall document root cause analysis when applicable under the issue's nature and the applicable process. Record the analysis method or relevant evidence, identified cause or a reason why a cause was not established, and impact on affected requirements and software items. Root cause analysis is not asserted as mandatory for every bug by this instruction. Proceed to resolution when the disposition and implementation scope are sufficiently established under the applicable change-control process.

### 5.4 Resolution and Implementation

For a bug requiring a software change, implement the correction through the applicable software change-control process. Link the Issue from the working branch, commits, and Pull Request (PR), using repository conventions such as Issue references in PR descriptions or commit messages. A PR shall identify the Issue and describe the correction; the Issue shall identify the PR and relevant commits. Record any changed requirements, software items, or target version. Link associated change approvals or records when required by the applicable process.

If no software modification is required, record the technical disposition and supporting rationale in the Issue, including the relevant analysis or evidence. Examples include an issue determined not to be a defect or a report addressed by an existing behavior or controlled configuration. A decision not to modify software does not by itself establish that the issue is safe to close; apply applicable review and approval requirements and retain the rationale.

Proceed to verification after the correction is implemented and the relevant change is available for verification. A merged PR or completed commit alone is not verification evidence.

### 5.5 Verification

The verifier shall verify the implemented correction against the applicable requirements and acceptance criteria using the verification process and environment appropriate to the change. Record or link the test case or procedure, software build or commit tested, test result, execution date or record identifier, and any relevant regression results. Link controlled verification records or approved evidence locations; do not rely solely on an unsubstantiated statement that the fix works.

If verification fails, record the failure and evidence, return the Issue to investigation or resolution, and update the correction as necessary. If verification passes, record the result and confirm that the Issue links the relevant requirement(s), affected software item(s), PR/commit, and verification evidence. Proceed to closure review when all applicable closure information is available and any required approvals are recorded.

### 5.6 Closure

The authorized person or function shall review the Issue against applicable closure requirements and approve closure where required. Before closing, ensure that the final disposition is documented; required classifications and traceability are complete or have a justified not-applicable disposition; implementation links and verification evidence are present for a software correction; and required review or approval evidence is linked. Record the actual released version, tag, and Release when the correction has been distributed, or explicitly record that release is pending/not applicable. Close the GitHub Issue only in accordance with the organization's approved rule for the relationship between verified completion and release. GitHub's closed state alone does not demonstrate verification, approval, or distribution.

For special dispositions, apply these rules:

- **Duplicate:** identify and link the canonical Issue, record why the report is considered duplicate, and preserve any distinct affected-version or external-source information on the duplicate report. Close it using the duplicate disposition only if supported by the repository's configured workflow; otherwise record the disposition and close with the approved method.
- **Not reproducible:** record the versions, environment, steps and evidence reviewed, and investigation attempts. Request further information where appropriate. Do not close solely because an initial reproduction attempt failed; close only after the applicable disposition decision and any required approval are documented.
- **No software change required:** document the analysis, evidence, and decision rationale, link the applicable record, and obtain any required approval before closure.

If the correction is verified but not yet released, clearly distinguish that technical status from distribution. Whether such an Issue remains open until release or may be closed after verification is an organization-specific rule to confirm in Section 9.

## 6. Traceability and Software Change Documentation

The Issue shall serve as the central record connecting the reported bug to its disposition. The reporter or assessor shall record Requirement IDs, Affected SW Item(s), Bug Source and its originating reference, Affected Version(s), and the planned Fix Version / Target Version. The assignee shall link the working branch where useful, the PR, and the commits that implement the correction. The verifier shall link the verification procedure or test records and results. The Issue shall then be updated with the actual corrected version and, when released, the relevant Git tag and GitHub Release.

Use stable, navigable GitHub references, including Issue numbers/URLs, PRs, commit identifiers, tags, and Release links. PR and commit references should point back to the Issue; avoid relying on title text alone. Preserve external requirement, test, and Engineering Change record identifiers and links even when those records are maintained outside GitHub. GitHub automation may close or cross-reference Issues when configured, but automation shall not substitute for the required verification and closure review.

At closure, a reviewer shall be able to reconstruct the path from the initial report and its source through the assessment, affected requirements and software items, change implementation, verification evidence, and the released baseline or documented pending-release status. Record any unavailable link or evidence and its approved disposition rather than implying complete traceability.

## 7. Software Releases and Git Tags

### 7.1 Git Tags

A Git tag identifies a specific repository reference, normally the commit selected as a software-version baseline. The release process shall create or identify the tag according to the software configuration-management procedure and its approved naming convention. Confirm that the tag resolves to the intended commit and that the commit represents the approved baseline before using the tag as release evidence. Record the tag name and repository reference in the release record and in each applicable bug Issue.

Tag naming conventions, whether tags are annotated or signed, who may create them, and the controlled baseline approval method are governed by the configuration-management process; this instruction does not define them.

### 7.2 GitHub Releases

A GitHub Release documents a software version made available and is associated with a Git tag. When GitHub Releases are used for a distributed version, create or maintain the Release against the correct tag and document the version and relevant release information in its release notes. Identify the Issues and PRs whose corrections are included, using links or an approved generated change list. Review release notes and links for accuracy against the released baseline. A GitHub Release is a documentation and distribution-support feature; its presence alone does not establish authorization, validation, or actual delivery under the applicable release process.

### 7.3 Version Status for Each Bug

For each bug, retain distinct records for (1) every version in which the bug was observed or confirmed, (2) the planned Fix Version / Target Version, and (3) the actual version in which the correction was included and released. For the actual released version, record the Git tag identifying its baseline and the corresponding GitHub Release link when applicable. Where a correction has been verified but not released, state that release is pending and do not describe the target version as an actual released version. Where GitHub Releases are not used, record the applicable controlled release reference.

The actual-version information is not among the specified ticket fields. Until a dedicated field is configured, record it in a clearly labeled Issue section or comment and link to the Release/tag. Do not replace or erase the planned target value when recording actual release information.

## 8. Bug Management, Planning and Monitoring

GitHub Milestones and Projects may support planning and monitoring in addition to the individual Issue process. They do not replace the Issue as the authoritative record of a specific bug's analysis, implementation, verification, and disposition. Use these features only where configured and in accordance with the organization's planning conventions.

### 8.1 GitHub Milestones

A Milestone may group Issues associated with a common objective, planned delivery, or time-bound activity. When assigning a bug to a Milestone, select the Milestone that represents the relevant planning objective, not merely a similar title. Use its due date, where configured, to represent the planning deadline or objective date, and review its open and closed Issues to monitor progress and identify outstanding work. Update membership or due-date information when the plan changes and preserve relevant decisions in the Issue or planning record.

A Milestone is a planning grouping and may be associated with an intended release objective, but it is not itself a software version, Git tag, approved baseline, or GitHub Release. One Release may correspond to multiple Milestones, and a Milestone need not result in a Release.

### 8.2 GitHub Projects

A GitHub Project may provide a centralized view of bug Issues and related work. Where configured, add the relevant Issues to the Project and use its configured fields to organize work by status, priority, assignee, target version, or other approved planning attributes. Keep Project data synchronized with the Issue and approved plan; the Issue remains the detailed record for the individual bug. Use the Project to review workload, identify blockers or work awaiting resolution, monitor correction progress, and support coordination and periodic review. Record decisions requiring a durable bug-specific rationale in the Issue, not only in a Project field or view.

Use the available Project views as follows: a **Board view** may display work by configured status to support workflow review; a **Table view** may provide sortable/filterable issue and planning attributes; and a **Roadmap view**, when available and suitable, may display target dates or planned version groupings. View names, fields, workflows, and automation depend on Project configuration. Do not assume a view is present or that Project updates automatically modify the Issue unless that integration has been configured and verified.

### 8.3 Relationship Between Issues, Milestones, Projects and Releases

Use a GitHub **Issue** to document one bug, its classification, investigation, correction or other disposition, verification, and closure. Use a **Milestone** to group Issues against a planning objective or due date. Use a **Project** to organize, display, and monitor Issues and related work. Use a Git **tag** to identify a specific repository reference or software baseline. Use a GitHub **Release** to document a software version made available and associate it with the relevant tag and release notes.

Milestones and Projects support planning and monitoring; they do not replace the Issue's bug record. A target version in an Issue, a Milestone, a Project iteration, a Git tag, and a Release are different concepts and shall not be represented as interchangeable. Record the link from a bug to the actual tag and Release only when the correction is included in that released baseline.

## 9. Items to Confirm Before Approval for Use

The following organization-specific information is not defined by this instruction and shall be confirmed through the applicable document/configuration approval process before controlled use:

1. The approved bug Issue template and how each required field is implemented (custom Issue field, template field, or other controlled ticket content), including minimum narrative and evidence requirements.
2. The adopted Priority and Criticality schemes, permitted values, assessment guidance, and who is authorized to make or change those assessments.
3. The canonical identifiers and sources for requirements and software items, and the method for linking controlled records not hosted in GitHub.
4. The GitHub workflow conventions, including any labels, issue types, statuses, assignment rules, duplicate disposition, and handling of non-reproducible or no-change-required reports.
5. The approval and verification responsibilities, including whether independent verification or approval is required for any bug category.
6. The evidence repository or approved method for linking verification records and any constraints on information stored in GitHub.
7. The rule for closing a technically verified Issue when the correction has not yet been released, and the required closure approval, if any.
8. The software version and Git tag naming conventions, baseline/tag creation and approval controls, Release creation and distribution records, and how actual corrected-version information is captured in the Issue.
9. The use, fields, ownership, and review frequency of GitHub Milestones and Projects, if these features are adopted for this repository.

Until these choices are approved, this document intentionally does not invent organization-specific levels, workflow states, naming conventions, or approval authorities.