---
status: implementable
stage: alpha
latest-milestone: "v0.1"
---

# Agreements System

- [Agreements System](#agreements-system)
  - [Summary](#summary)
  - [Motivation](#motivation)
    - [Goals](#goals)
    - [Non-Goals](#non-goals)
  - [Proposal](#proposal)
    - [Background](#background)
    - [Notes/Constraints/Caveats](#notesconstraintscaveats)
    - [Risks and Mitigations](#risks-and-mitigations)
  - [Design Details](#design-details)
    - [Architecture Overview](#architecture-overview)
    - [Resource Model](#resource-model)
      - [Document](#document)
      - [DocumentRevision](#documentrevision)
      - [DocumentAcceptance](#documentacceptance)
      - [Customer-Specific Agreements](#customer-specific-agreements)
    - [Lifecycle Flows](#lifecycle-flows)
    - [Admission and Integrity](#admission-and-integrity)
    - [Controllers and Status](#controllers-and-status)
    - [Access Control](#access-control)
    - [Integrations](#integrations)
    - [Monitoring](#monitoring)
    - [Activity](#activity)
  - [Open Decisions](#open-decisions)
  - [Delivery Plan](#delivery-plan)
  - [Implementation History](#implementation-history)

## Summary

Milo's `agreements.miloapis.com` API stores legal documents,
such as the Terms of Service and Privacy Policy, as versioned revisions that
can't be changed. It records every acceptance as a tamper-evident record: who
accepted, on whose behalf, which version, when, and how. Other Milo components
and the portals can then ask one question, "has this user or organization
accepted the current terms?", and act on the answer.

**Audience:** Milo platform engineers who build and review the API, and the
portal and staff-tooling teams who consume it. Readers should already know
Kubernetes custom resources, admission webhooks, and Milo's IAM model.

**Scope:** the API, its admission rules, its controllers, access control, and
the integration points. Portal screens appear only as consumers. Tracked by
[milo-os/milo#707](https://github.com/milo-os/milo/issues/707).

## Motivation

Today Datum records no acceptance at all. The cloud-portal onboarding page
shows "By continuing, you agree to Datum's Terms of Service and Privacy Policy,
and to receive periodic emails with updates", with links to datum.net. Clicking
**Agree and continue** stores nothing about who agreed, to which version, or
when. The platform needs a versioned, auditable record for compliance, and a way
to require acceptance before users reach features.

### Goals

- Define agreement types (`Document`) and their versioned revisions
  (`DocumentRevision`), which can't be changed.
- Record each acceptance (`DocumentAcceptance`) with the user, the subject they
  accepted for, the revision, a server-set timestamp, and the acceptance
  context.
- Guarantee that a caller can record acceptances only for themselves, and only
  for the current revision or a scheduled later one.
- Show whether a user or organization has accepted the current terms, so that
  features and platform access can depend on it.
- Expose agreement and acceptance history to users (their own records) and to
  staff (all records).
- Use generic names so that any Milo deployment can adopt the system, not only
  Datum Cloud.
- Leave room for agreements negotiated with specific organizations, such as
  enterprise MSAs and custom DPAs, so that adding them later isn't a breaking
  change.

### Non-Goals

- E-signature workflows such as DocuSign.
- PDF or file uploads; content is Markdown or HTML only.
- Notifications, reminders, and translations. A later phase may add them on top
  of the controllers.
- The portal user interface itself. This enhancement defines only the API that
  the portals call.
- Building customer-specific agreements in v1. v1 reserves their fields and
  visibility rule; see [Customer-Specific Agreements](#customer-specific-agreements).

## Proposal

### Background

A first version of this design was written here in October 2025 and
implemented in [milo-os/milo#337](https://github.com/milo-os/milo/pull/337).
That PR was closed without merging on 2026-11-02, and the branch is now about
1,470 commits behind Milo's main branch.

This revision keeps the 2025 resource model and field names, and fixes the gaps
found when reviewing that code:

| Topic | 2025 design and code | This design |
| --- | --- | --- |
| API group | `agreements.miloapis.com` in the design; the code split it into `agreement` and `documentation` | One group, `agreements.miloapis.com` |
| Scope | A `legal-documents` namespace; acceptances in organization namespaces | All three kinds cluster-scoped |
| Subjects | Organization only (in code) | `User` and `Organization` |
| Accepting for someone else | Stated as forbidden; never enforced | Enforced by Milo's owner-field access rules |
| Only the latest revision can be accepted | Required by [milo#699](https://github.com/milo-os/milo/issues/699); never built | Enforced by webhook |
| Acceptance timestamp | Supplied by the client | Set by the server |
| `category` and `jurisdiction` | Top-level `documentMetadata` field outside `spec` | Moved into `spec` |
| Requiring acceptance | A goal with no design | `requiresAcceptance` flag and a `TermsAccepted` condition |
| Enum values | Lowercase (`web-ui`, `checkbox`, `markdown`) | PascalCase (`Web`, `Checkbox`, `Markdown`) per Kubernetes API conventions |
| Customer-specific agreements | Not considered | Fields and a visibility rule reserved in v1 |
| Acceptance integrity | Hash only on the revision; acceptance name chosen by the client | Revision hash copied into each acceptance; the server enforces the acceptance name |

### Notes/Constraints/Caveats

- Revisions and acceptances can't be changed or deleted after creation.
- Integrity rests on admission. Controllers only derive status and never decide
  whether a record is valid.
- Real document text is deployment data, not Milo code. Milo ships samples only.

### Risks and Mitigations

The record proves identity, version, and time. It doesn't prove where a request
came from.

| Threat | Mitigation | Remaining limit |
| --- | --- | --- |
| A user records an acceptance for someone else | The owner rule ties `accepterRef` to the caller in user and organization contexts | Platform-context callers can write any accepter; only trusted services get that role |
| A client backdates an acceptance | A mutating webhook overwrites `acceptedAt` with server time | None |
| Staff silently edit published terms | A CRD rule freezes revision `spec`; `contentHash` lets anyone verify the text | Direct storage access can still alter records; backups and audit logs are the control |
| Records are deleted to hide history | Admission refuses every delete of revisions and acceptances | Same storage-level limit |
| A forged IP address or user agent | None at admission: webhooks never see the client's network address | Treat `context` as caller-reported; values from cloud-portal's backend are as trustworthy as the portal |
| A customer-specific document leaks to every user | Restricted documents and revisions are hidden by Milo's `hidden-field` access rule, which the public read binding can't override | Customer read access isn't designed yet; see [Open Decisions](#open-decisions) |
| A webhook outage lets records through unchecked | `failurePolicy: Fail` on every agreements webhook | An outage blocks sign-up; the webhook server runs two replicas, like Milo's other webhooks |

Every create also lands in Milo's audit log with the authenticated identity,
which gives a second, independent record of each acceptance.
`DocumentAcceptance` stores an IP address, which is personal data; retention
and export must follow the platform's privacy policy.

## Design Details

### Architecture Overview

The system adds no new server. It is one API group served by the existing Milo
API server, guarded by Milo's access rules and new agreements webhooks, with
reconcilers in the existing controller manager.

```mermaid
flowchart TB
    staff["Staff tooling<br/>publishes documents and revisions"]
    portal["cloud-portal<br/>records acceptances in user context"]
    staffportal["staff-portal<br/>reads acceptance history"]

    subgraph apiserver["Milo API server"]
        rules["Access rules<br/>owner field ties accepter to caller"]
        hooks["Agreements webhooks<br/>set accepter and server time;<br/>check revision, subject, name;<br/>refuse edits and deletes"]
        store["Stored records<br/>Document, DocumentRevision,<br/>DocumentAcceptance"]
        rules --> hooks --> store
    end

    controllers["Agreements controllers<br/>contentHash, latestRevisionRef,<br/>TermsAccepted"]
    status["User and Organization status<br/>TermsAccepted condition"]
    gate["Platform access gate<br/>(separate issue, optional)"]

    staff --> apiserver
    portal --> apiserver
    staffportal --> apiserver
    store -- "watches, writes status" --> controllers
    controllers --> status
    status -.-> gate
```

Every request passes the owner rule and the agreements webhooks before anything
is stored. A controller outage delays `TermsAccepted` but can't let a bad
record in.

### Resource Model

Three cluster-scoped resources in `agreements.miloapis.com/v1alpha1` make up
the system. A `Document` names an agreement, each `DocumentRevision` freezes
one version of its text, and each `DocumentAcceptance` records one user
accepting one revision.

| Kind | Scope | Written by | Changeable after create | Deletable |
| --- | --- | --- | --- | --- |
| `Document` | Cluster | Staff | Metadata only (title, description) | Only when it has no revisions |
| `DocumentRevision` | Cluster | Staff | No | No |
| `DocumentAcceptance` | Cluster | The accepting user, or a platform service acting for them | No | No |

All three are cluster-scoped because legal documents apply to the whole
platform, and Milo's `User` is cluster-scoped too. The 2025 design used a
`legal-documents` namespace, which has no owner in Milo's tenancy model.

#### Document

```yaml
apiVersion: agreements.miloapis.com/v1alpha1
kind: Document
metadata:
  name: terms-of-service
spec:
  title: Terms of Service
  description: The Master Services Agreement between Datum and the customer organization.
  documentType: TermsOfService   # free-form PascalCase type, used for grouping
  category: Legal
  jurisdiction: US
  requiresAcceptance: true       # counts toward the TermsAccepted condition
  appliesTo:                     # reserved; omitted = every customer (v1 refuses a value)
    organizations: []
  supersedes: null               # reserved; the standard Document this one replaces
  restricted: false              # set by the server: true when appliesTo is set
status:
  latestRevisionRef:             # set by the controller
    name: terms-of-service-v2-0-0
    version: v2.0.0
    effectiveDate: "2026-12-01T00:00:00Z"
  conditions:
    - type: Ready
      status: "True"
```

#### DocumentRevision

```yaml
apiVersion: agreements.miloapis.com/v1alpha1
kind: DocumentRevision
metadata:
  name: terms-of-service-v2-0-0
spec:
  documentRef:
    name: terms-of-service
  version: v2.0.0                # v<major>.<minor>.<patch>; must be higher than every earlier revision
  effectiveDate: "2026-12-01T00:00:00Z"
  changesSummary: Updated the dispute resolution section.
  content:
    format: Markdown             # Markdown | HTML
    data: |
      # Terms of Service
      ...
  expectedSubjectKinds:          # what an acceptance may be on behalf of
    - apiGroup: resourcemanager.miloapis.com
      kind: Organization
  expectedAccepterKinds:         # who may accept
    - apiGroup: iam.miloapis.com
      kind: User
  restricted: false              # copied from the Document by the server at create
status:
  contentHash: sha256:9f2c...    # computed by the controller from content.data
```

The expected kinds live on the revision, not the document, so each acceptance
is checked against the rules frozen with the text the user saw.

`expectedSubjectKinds` also decides who owes a document. The Terms of Service
is Datum's Master Services Agreement (MSA), which binds the customer
organization, so its revisions list only `Organization`, and an organization
owner accepts it. The Privacy Policy's revisions list only `User`, and each
user acknowledges it at sign-up. See
[Controllers and Status](#controllers-and-status) for how the kinds feed
`TermsAccepted`.

Users acknowledge the Privacy Policy rather than accept it. The API doesn't
distinguish the two: an acknowledgement is stored as a `DocumentAcceptance` and
counts toward `TermsAccepted` like any other. Only the wording that clients
show differs.

#### DocumentAcceptance

```yaml
apiVersion: agreements.miloapis.com/v1alpha1
kind: DocumentAcceptance
metadata:
  name: terms-of-service-v2-0-0-7c41d0a9e3  # enforced by the server; see below
spec:
  documentRevisionRef:
    name: terms-of-service-v2-0-0
    version: v2.0.0
    contentHash: sha256:9f2c...  # the hash of the text the user saw; checked by the server
  subjectRef:                    # on whose behalf
    apiGroup: resourcemanager.miloapis.com
    kind: Organization
    name: example-org
  accepterRef:                   # who clicked; filled from the request when omitted
    apiGroup: iam.miloapis.com
    kind: User
    name: 3a1f9c2e-user-id
  acceptedAt: "2026-12-02T09:30:00Z"  # always set by the server
  context:
    method: Web                  # Web | CLI | API
    ipAddress: 192.0.2.10
    userAgent: Mozilla/5.0 ...
    language: en-US
  signature:
    type: Checkbox
```

The CRD declares `spec.accepterRef.name` as its owner field
(`iam.miloapis.com/owner-field`) and as a `selectableField`. Milo's existing
[access rules](https://github.com/milo-os/milo/blob/main/docs/architecture/access-rules.md)
then limit users to their own acceptances in the user and organization
contexts, with no agreements-specific filter. `acceptedAt` sits in `spec`
rather than `status` so it is part of the frozen record; a mutating webhook
overwrites any value the client sends.

The acceptance name is the revision name, a dash, and the first 10 hexadecimal
characters of SHA-256 over `<subject apiGroup>/<subject kind>/<subject name>/<accepter name>`.
The validating webhook refuses any other name, so a second acceptance for the
same revision, subject, and accepter always fails with `AlreadyExists`,
whichever client sends it.

`documentRevisionRef.contentHash` ties the record to the exact text. The portal
sends the hash of the text it displayed; the webhook computes SHA-256 from the
revision's `content.data` and refuses a mismatch. When the client omits the
hash, the webhook fills it in. The webhook computes the hash itself rather than
reading `status.contentHash`, which the controller may not have written yet.

#### Customer-Specific Agreements

Some customers will negotiate their own agreements, such as an enterprise MSA
or a custom DPA. v1 doesn't build this, but it fixes the parts that would be
breaking to change later:

- **Fields.** `Document.spec.appliesTo.organizations` lists the organizations a
  document applies to; omitted means every customer. `Document.spec.supersedes`
  names the standard `Document` it replaces for those organizations. Both are
  unchangeable after create. In v1 the webhook refuses a non-empty value, so
  enabling the feature later only relaxes a check.
- **Visibility.** The server sets `spec.restricted: true` on a `Document` whose
  `appliesTo` is set, and copies it onto each of its revisions. Both CRDs
  declare it with Milo's `iam.miloapis.com/hidden-field` access rule and as a
  `selectableField`, so
  restricted objects drop out of lists and named reads unless the caller has
  `get` on the `hidden` subresource. The public read binding in
  [Access Control](#access-control) therefore can't expose them.
- **`TermsAccepted`.** The definition already counts only documents that apply
  to the subject, minus any document superseded for it. See
  [Controllers and Status](#controllers-and-status).

How a customer's own members read their restricted document, and how an
acceptance signed outside the platform is recorded, are open; see
[Open Decisions](#open-decisions).

### Lifecycle Flows

A revision becomes current on its `effectiveDate`. Users may accept it from the
moment it is published, so they can accept new terms before the switch.

The clients in this design ask only for the current revision, which they read
from `latestRevisionRef`. Before a document's first `effectiveDate` that field
is empty, so they record nothing. No client offers early acceptance yet.

#### Publish a new revision (staff)

1. Staff create a `DocumentRevision` with a higher version and a future
   `effectiveDate`.
2. The validating webhook checks that the `Document` exists, the name is the
   document name and version (`terms-of-service-v2-0-0`), the version is
   higher than every earlier one, and the expected kinds are supported.
3. The controller computes `status.contentHash` and marks the revision `Ready`.
4. On the `effectiveDate`, the controller moves
   `Document.status.latestRevisionRef` to the new revision.
5. Subjects of a kind the new revision lists (organizations, for the Terms of
   Service) whose last acceptance was for an older revision now report
   `TermsAccepted=False` until they accept again.

#### Accept at sign-up (user)

The sign-up flow records the documents a `User` owes, such as the Privacy
Policy. The Terms of Service bind the organization and follow the next flow.
The [agent onboarding design](../../experiences/datumctl/agent-onboarding/README.md)
has the user agree to both at sign-up; this design stands, and that one needs
correcting separately.

Users who signed up before acceptance was recorded follow the same steps at
their next sign-in, once the first revision takes effect. Nothing is backdated.

Marketing email isn't part of this flow's records. It gets its own optional
box, unchecked by default. A ticked box is stored as a contact group
membership, never as a `DocumentAcceptance`.

```mermaid
sequenceDiagram
    actor user as User
    participant portal as cloud-portal
    participant api as Milo API server
    participant hooks as Agreements webhooks
    participant ctrl as Agreements controllers

    portal ->> api: Read Documents with requiresAcceptance
    api -->> portal: latestRevisionRef and revision text
    portal ->> user: Show terms
    user ->> portal: Agree and continue
    portal ->> api: Create DocumentAcceptance<br/>(user context)
    api ->> hooks: Mutate: fill accepterRef, set acceptedAt
    api ->> hooks: Validate: revision, hash, name, subject
    api ->> api: Owner rule: accepterRef is the caller
    api -->> portal: Created
    api ->> ctrl: DocumentAcceptance event
    ctrl ->> api: Set TermsAccepted on the subject
```

1. cloud-portal reads each `Document` with `requiresAcceptance: true` whose
   current revision lists `User` in `expectedSubjectKinds`, and shows the text
   of its `latestRevisionRef`.
2. The user clicks **Agree and continue**.
3. The portal creates one `DocumentAcceptance` per document in the user context
   (`/apis/iam.miloapis.com/v1alpha1/users/{user}/control-plane`). It names
   each one by the server's rule and passes the hash of the text it displayed,
   plus the IP address and user agent it saw.
4. The mutating webhook fills `accepterRef` from the request when it is empty
   and sets `acceptedAt`.
5. The validating webhook checks the revision, the content hash, the name, and
   the subject. The server-enforced name refuses a duplicate.
   Milo's owner rule then checks that `accepterRef` names the caller.
6. The controller recomputes the user's `TermsAccepted` condition.

#### Accept the Terms for an organization (organization owner)

An organization owner accepts the Terms of Service, and any other document
whose current revision lists `Organization`, on the organization's behalf.

1. cloud-portal asks an owner of the organization to accept when the
   organization's `TermsAccepted` is `False`:
   - **New organization:** the portal asks the person creating it, as part of
     creating it. It records the acceptance once that person holds the owner
     role, because the webhook refuses it earlier.
   - **Existing organization:** the portal asks an owner at their next sign-in
     after the first revision takes effect. Nothing is backdated.
2. The portal creates one `DocumentAcceptance` per document in the user
   context, with the organization as `subjectRef` and the owner as
   `accepterRef`.
3. The webhooks and the owner rule check the record as in the sign-up flow.
   The validating webhook checks that the accepter holds the owner role on
   the organization, so a member who isn't an owner can't bind it. Callers in
   the platform context are exempt from this check.
4. The controller recomputes the organization's `TermsAccepted` condition.

Customers onboarded through crm take a different path. When crm finalizes an
onboarding submission, it creates the `DocumentAcceptance` itself in the
platform context, with the organization as subject and the user who redeemed
the invitation as accepter, and stores a reference to it in its own status.
The owner check doesn't apply, because that user may not be a member yet when
onboarding finalizes. crm can't do this until it holds the platform-service
role, which waits for an audit owner; see [Access Control](#access-control).
Until then, cloud-portal asks an owner of an onboarded organization, as for any
other organization.
See [Integrations](#integrations).

#### Re-accept after a change (user or organization owner)

1. The portal sees `TermsAccepted=False` on the user or organization, or a
   `latestRevisionRef` newer than the subject's last acceptance.
2. It shows `changesSummary` and the new text, and asks the user, or an
   organization owner, to accept.
3. Acceptance follows the flow for that subject. Earlier acceptances stay in
   place as history.

### Admission and Integrity

An invalid or forged record never reaches storage. Each rule below runs in the
Milo webhook server with `failurePolicy: Fail`, unless the Enforced by column
says otherwise.

| Resource | Rule | Enforced by |
| --- | --- | --- |
| `Document` | Delete is refused while any `DocumentRevision` references it | Validating webhook |
| `Document` | `appliesTo` and `supersedes` are empty (v1 only) and unchangeable | Validating webhook and CRD rule |
| `Document` | `restricted` is `true` exactly when `appliesTo` is set | Mutating webhook and CRD rule |
| `DocumentRevision` | `restricted` is copied from its `Document` | Mutating webhook |
| `DocumentRevision` | `spec` is unchangeable | CRD rule `self == oldSelf` |
| `DocumentRevision` | Delete is always refused; a mistaken revision is replaced by publishing a higher version whose `effectiveDate` is no later than its own | Validating webhook |
| `DocumentRevision` | `documentRef` names an existing `Document` | Validating webhook |
| `DocumentRevision` | `version` is `v<major>.<minor>.<patch>`: numbers without leading zeros, no pre-release or build suffix, at most 32 characters | CRD schema |
| `DocumentRevision` | `version` is higher than every earlier revision of the same document | Validating webhook |
| `DocumentRevision` | The name is the document name, a dash, and the version with each dot replaced by a dash (`terms-of-service-v2-0-0`); `generateName` is refused | CRD rule and validating webhook |
| `DocumentAcceptance` | `accepterRef` defaults to the caller; `acceptedAt` is always the server time | Mutating webhook |
| `DocumentAcceptance` | `accepterRef.name` equals the caller's user ID (user and organization contexts) | Milo owner rule (`AccessRuleOwnerEnforcement`) |
| `DocumentAcceptance` | The revision exists, its `version` matches, and it is the current revision or a later scheduled one | Validating webhook |
| `DocumentAcceptance` | `subjectRef` and `accepterRef` kinds appear in the revision's expected kinds, and both objects exist | Validating webhook |
| `DocumentAcceptance` | `documentRevisionRef.contentHash` equals SHA-256 of the revision's `content.data`; filled in when omitted | Mutating and validating webhooks |
| `DocumentAcceptance` | The name follows the server's rule (revision name plus a hash of subject and accepter) | Validating webhook |
| `DocumentAcceptance` | For a `User` subject, `subjectRef.name` equals `accepterRef.name`, with no exemption for platform-context callers | CRD rule and validating webhook |
| `DocumentAcceptance` | For an `Organization` subject, the accepter holds the owner role on that organization. Platform-context callers (crm, cloud-portal's backend) are exempt | Validating webhook |
| `DocumentAcceptance` | A second acceptance for the same revision, subject, and accepter fails with `AlreadyExists` | API server name uniqueness, with the server-enforced name |
| `DocumentAcceptance` | `spec` is unchangeable; delete is always refused | CRD rule and validating webhook |

**Content hash.** The controller computes SHA-256 over `spec.content.data`
exactly as stored, with no normalization, and writes it as `sha256:<hex>`.
Because the `spec` can't change, the hash never needs recomputing. Each
acceptance carries the same hash, so the record proves which text was accepted
even without reading the revision. Anyone holding the text a user saw can
recompute the hash and compare.

**Duplicates.** The webhook doesn't look for an earlier acceptance. The
server-enforced name is the only duplicate check: a second create for the same
revision, subject, and accepter fails with `AlreadyExists`, even when two
requests arrive together.

**One revision per version.** The version check reads a list and can race when
two publishes of the same version arrive together. The revision name closes
that race: it is fixed by the document and version, so the API server stores
one revision and answers the other with `AlreadyExists`. The limit on `version`
syntax keeps the version part of the name valid in Kubernetes, which a `+` or an
uppercase letter from a suffix wouldn't be, and makes each name map back to one
version. Deletes stay refused even for a revision no acceptance names yet,
because that check races with an acceptance created at the same moment.

**Replacing a mistaken revision.** Staff publish a higher version whose
`effectiveDate` is no later than the mistaken one's. Once the replacement is
current, every subject that accepted the mistaken revision reports
`TermsAccepted=False` until it accepts the replacement, through the normal
re-accept flow. The acceptances of the mistaken revision stay as history.

### Controllers and Status

Three reconcilers in the Milo controller manager keep derived state current.
None of them changes a `spec`, and none of them is needed for a record to be
valid. They run only when the controller manager's `Agreements` feature gate is
on; it is off by default.

| Reconciler | Watches | Writes | Notes |
| --- | --- | --- | --- |
| Revision | `DocumentRevision` | `status.contentHash`, `Ready` condition | Runs once per revision, since the `spec` is frozen |
| Document | `Document`, `DocumentRevision` | `status.latestRevisionRef`, `Ready` condition | Picks the highest version whose `effectiveDate` has passed; requeues at the next scheduled `effectiveDate`; refuses to pick, and sets `Ready` to `False`, if two revisions share the highest version |
| Acceptance status | `DocumentAcceptance`, `Document`, `User`, `Organization` | `TermsAccepted` condition on each subject | Recomputes one subject per acceptance and per new `User` or `Organization`; recomputes all subjects when a `latestRevisionRef` moves |

The acceptance-status reconciler watches `User` and `Organization` creates so
that every subject gets a `TermsAccepted` condition, including one that has
never accepted anything. Without that watch a consumer can't tell "not
accepted" from "not computed yet". When a `latestRevisionRef` moves, the
reconciler enqueues every subject of any kind that the old or the new revision
lists in `expectedSubjectKinds`. The old kinds matter because a subject whose
kind the new revision drops no longer owes the document, and its condition would
otherwise stay stale. Milo recomputes every `User` and `Organization` on any
`Document` change, which covers both sets without recording the old kinds. That
fan-out is acceptable at today's user count; it runs through the controller's
rate-limited work queue so it can't flood the API server.

`TermsAccepted` is the single signal that the rest of the platform checks. It
is `True` when the subject has an acceptance for the current revision of every
`Document` that:

- has `requiresAcceptance: true`,
- has a current revision whose `expectedSubjectKinds` lists the subject's
  kind, so a user doesn't owe the MSA and an organization doesn't owe the
  Privacy Policy,
- applies to the subject (no `appliesTo`, or `appliesTo` lists the subject's
  organization), and
- isn't superseded for the subject by another document that applies to it.

In v1 no document sets `appliesTo` or `supersedes`, so the last two conditions
always hold; they're defined now so the meaning doesn't change later. The
subject-kind rule needs no new field: the kinds are already on each revision
and frozen with its text.

```yaml
# on User.status.conditions (or Organization.status.conditions)
- type: TermsAccepted
  status: "False"
  reason: NewRevisionPending
  message: "terms-of-service v2.0.0 is effective and has not been accepted"
  observedGeneration: 4
```

The agreements controller owns only this condition type. It writes the
condition by read-modify-update: get the subject, set `TermsAccepted` with
`meta.SetStatusCondition`, and call `Status().Update`, retrying on a conflict.
The existing `User` controller writes its conditions the same way.

Server-side apply would clobber the other controllers' conditions.
`User.status.conditions` and `Organization.status.conditions` don't declare
`+listType=map`, so server-side apply treats each list as atomic. An apply
carrying only `TermsAccepted` would replace `Ready` and every other condition
on the subject. Switching to server-side apply would first need
`+listType=map` and `+listMapKey=type` on both types, which is a separate API
change with its own review.

### Access Control

Staff publish; users read and accept for themselves; services act in the
platform context. The agreements IAM configuration ships in Milo under
`config/services/agreements/iam/`, laid out like the quota service:
`protected-resources/` holds one `ProtectedResource` per kind, `roles/` holds
the roles below, and `policies/` holds the public read bindings.

| Who | Context | Documents and revisions | Acceptances |
| --- | --- | --- | --- |
| Staff (`agreements-admin`) | Platform | Create, read; update `Document` metadata | Read all |
| Staff support (`agreements-viewer`) | Platform | Read | Read all |
| Any signed-in user (`agreements.miloapis.com-document-viewer`) | Any | Read | None |
| A user, for themselves | User only today: no shipped organization role grants `documentacceptances` permissions | Read | Create and read their own |
| Platform services, such as cloud-portal's backend and crm (`agreements.miloapis.com-acceptance-recorder`) | Platform | Read | Create for any user; read all |

Users get acceptance permissions through the existing `iam-user-self-manage`
role, which Milo binds to each user's own `User` object. The role, in
`config/roles/iam-user-self-manage.yaml`, grants
`documentacceptances.create`, `.get`, and `.list`. The `DocumentAcceptance`
protected resource declares both `iam.miloapis.com/User` and
`resourcemanager.miloapis.com/Organization` as parent resources, so permissions
granted on either one can reach acceptances. The only shipped grant to users is
the one on the `User`.

Nobody is granted `agreements.miloapis.com-acceptance-recorder` until the team
that audits its writes is named, because its holders skip the organization owner
check. That team is an open question in [Open Decisions](#open-decisions).

Every signed-in user can read documents and revisions through the pattern Milo
already uses for public catalogs, such as quota `ResourceRegistration`, billing
`MeterDefinition`, and service-catalog `Service`. A read-only role is bound to
the `system:authenticated` group for each kind. The OpenFGA provider adds every
`User` to that group, so no per-user setup is needed. A `PolicyBinding`
`resourceSelector` takes one kind, so the role needs two bindings, in
`config/services/agreements/iam/policies/`.

The bindings apply in every context, including the user context the portal
calls from. For each request, the OpenFGA provider checks the kind-level
`Root` object alongside the named object or its parent, and a kind-wide
binding grants its role on that `Root` object. Quota's
`authenticated-user-resource-registration-read` binding relies on the same
check. The Chainsaw test in step 5 doesn't confirm it: its environment has no
authorization provider and grants the reads through RBAC. A check in staging
must confirm the bindings before cloud-portal relies on them.

```yaml
apiVersion: iam.miloapis.com/v1alpha1
kind: Role
metadata:
  name: agreements.miloapis.com-document-viewer
spec:
  includedPermissions:
  - agreements.miloapis.com/documents.get
  - agreements.miloapis.com/documents.list
  - agreements.miloapis.com/documents.watch
  - agreements.miloapis.com/documentrevisions.get
  - agreements.miloapis.com/documentrevisions.list
  - agreements.miloapis.com/documentrevisions.watch
---
apiVersion: iam.miloapis.com/v1alpha1
kind: PolicyBinding
metadata:
  name: authenticated-user-document-read
spec:
  roleRef:
    name: agreements.miloapis.com-document-viewer
  subjects:
    - kind: Group
      name: "system:authenticated"
  resourceSelector:
    resourceKind:
      apiGroup: agreements.miloapis.com
      kind: Document
---
apiVersion: iam.miloapis.com/v1alpha1
kind: PolicyBinding
metadata:
  name: authenticated-user-document-revision-read
spec:
  roleRef:
    name: agreements.miloapis.com-document-viewer
  subjects:
    - kind: Group
      name: "system:authenticated"
  resourceSelector:
    resourceKind:
      apiGroup: agreements.miloapis.com
      kind: DocumentRevision
```

These bindings make every revision readable from the moment it is created,
including scheduled ones; that matches the rule that users may accept early.
Revisions have no draft state and can't be deleted, so staff must not create a
revision until its text is final. Signed-out visitors can't read documents
through Milo; datum.net remains the public copy.

The public read binding covers every object of each kind, so restricted
documents rely on the `hidden-field` rule described in
[Customer-Specific Agreements](#customer-specific-agreements). Both protected
resources declare a `hidden` subresource with `get` permission. Only
`agreements-admin` and `agreements-viewer` grant it, so staff see restricted
documents and every other user doesn't.

No role grants `update`, `patch`, or `delete` on revisions or acceptances. Even
with such a grant, admission refuses those requests, so a misconfigured role
can't erase history.

### Integrations

Four consumers turn the API into user-visible behavior. Each ships in its own
repository.

| Consumer | Repository | What it does | Depends on |
| --- | --- | --- | --- |
| Sign-up and re-accept | `datum-cloud/cloud-portal` | Replaces the "By continuing, you agree" line with real acceptances: the Privacy Policy, acknowledged by the user at sign-up, and the Terms of Service, accepted for the organization by an owner; prompts again when `TermsAccepted` is `False`; moves marketing email to its own optional box | Regenerated SDK; current revisions loaded in the deployment |
| Command line | `datum-cloud/datumctl` | Records acceptances in the user context, for the user and for an organization they own. It follows each revision's `expectedSubjectKinds`, so it already handles both kinds. Merged in datumctl#394 (2026-12-14) and not yet released. Three changes remain, listed in [Delivery Plan](#delivery-plan) step 6 | Current revisions loaded in the deployment |
| Agreement history | `datum-cloud/staff-portal` | Shows each user's and organization's acceptances, and lists users and organizations still pending on the current revision | `agreements-viewer` role |
| Customer onboarding | `milo-os/crm` | When it finalizes an onboarding submission, records a `DocumentAcceptance` with the organization as subject and the redeeming user as accepter, and keeps a reference to it in its own status. The owner check doesn't apply to it | The platform-service role in [Access Control](#access-control), because crm writes in the platform context |

Gating `PlatformAccess` on `TermsAccepted` is out of scope for milo#707. It
will get its own issue once `TermsAccepted` carries production data.

cloud-portal already holds a generated SDK for the never-merged 2025 API
(`app/modules/control-plane/{agreement,documentation}`); it will be regenerated
against this one. Datum's deployment configuration loads the real Terms of
Service and Privacy Policy objects; Milo ships only samples under
`config/samples/agreements/`.

### Monitoring

Agreements metrics come from a `ResourceMetricsPolicy`, the way every Milo
service now generates resource metrics, not from hand-written counters. The
policy lives in `config/services/agreements/telemetry/metrics/` and exports,
for each of the three kinds, an info gauge and a creation-time gauge. Those
gauges give revisions published per document and acceptances recorded per
document, version, and method.

Pending subjects come from the `TermsAccepted` condition. Milo's IAM and
resource-manager metrics policies export it as a status-condition metric for
`User` and `Organization`. A subject without the condition emits nothing.
Counting the subjects whose condition is `False` gives the number still pending.

### Activity

Accepting terms belongs on the user's and the organization's activity
timeline, and [milo-os/milo#697](https://github.com/milo-os/milo/issues/697)
asks for an accepted and a published record. Milo adds `ActivityPolicy`
objects under `config/services/activity/policies/agreements/` for two events:

- a `DocumentAcceptance` create, shown as the accepter accepting a document
  version on behalf of the subject;
- a `DocumentRevision` create, shown as staff publishing a new version.

With Milo's audit log, these policies cover only part of what #697 asks for.
These stay open on milo#697: the agreement type in the record, the IP address
masked to /24 (IPv4) or /64 (IPv6), a documented log schema, and a retention
period.

## Open Decisions

Three questions remain open, and none has an answer yet. The first two are for
the platform; the audit question holds back the crm work in step 6. The third is
for legal, and affects only the marketing email box in cloud-portal.

<<[UNRESOLVED open decisions ]>>

| Question | Recommendation | Why | Affects |
| --- | --- | --- | --- |
| Who audits the acceptances platform services write? | None yet; the owner is not yet named | A platform service can record an acceptance for any organization without the owner check, so an owning team has to audit those writes | Access control, Delivery Plan step 6 (crm) |
| Does cloud-portal's backend still need the platform-context exemption? | None yet | Every portal flow in this design writes in the user context | Admission, access control |
| Do people who already receive marketing email stay subscribed? | Ask legal; until then keep them, and don't show them the box | They signed up under a line that bundled marketing email with the legal terms. Legal's answer covers how consent is asked from now on, not consent given before | cloud-portal marketing email box |

<<[/UNRESOLVED]>>

Resolved:

| Question | Decision | Why | Affects |
| --- | --- | --- | --- |
| How do all signed-in users get read access to documents? | Bind `agreements.miloapis.com-document-viewer` to `system:authenticated` for `Document` and `DocumentRevision` | Same pattern as the quota, billing, and service-catalog public catalogs; the portal can't show terms without it | Access control |
| Cluster-scoped or namespaced documents? | Cluster-scoped `Document` and `DocumentRevision` | Platform-wide documents; no tenant owns a `legal-documents` namespace | Resource model |
| Which subjects in v1? | `User` and `Organization` | The Privacy Policy is per user; the Terms of Service (MSA) and contracts such as a DPA are per organization | Resource model, admission |
| Who is the subject of each launch document? (2026-12-08) | The Terms of Service, now a Master Services Agreement, bind the `Organization` and are accepted by an organization owner. The Privacy Policy is accepted by the `User` at sign-up | The MSA on datum.net binds the customer, which is the organization; privacy is personal to each user | Lifecycle flows, integrations |
| What happens to users who signed up before acceptance was recorded? (legal, 2026-12-10) | They accept at their next sign-in. Nothing is backdated | The platform stored nothing when they clicked **Agree and continue**. A backfilled `DocumentAcceptance` would record an event the system never saw | Lifecycle flows, Delivery Plan step 6 |
| Which documents does Datum require at launch? (legal, 2026-12-10) | The Terms of Service and the Privacy Policy. The Terms cover the Acceptable Use Policy, SLA, and DPA, so those need no separate acceptance. The Privacy Policy is acknowledged, not accepted. The subjects are those in the row above, confirmed on 2026-12-31 | The Terms pull in the other three documents | Resource model, Delivery Plan step 6 |
| Does the sign-up line keep marketing-email consent bundled with the legal terms? (legal, 2026-12-10) | No. Marketing email gets its own optional box, unchecked by default, stored as a contact group membership and never as a `DocumentAcceptance` | Acceptances can't be deleted, but marketing consent must be withdrawable | cloud-portal and `datumctl` agreement text |
| Which documents count toward a subject's `TermsAccepted`? (2026-12-08) | A document counts only if its current revision's `expectedSubjectKinds` lists the subject's kind. No new field | The kinds are already on each revision and frozen with its text; without the rule every user would owe the MSA and every organization the Privacy Policy | Controllers |
| How does crm onboarding record acceptance? (2026-12-08) | crm creates a `DocumentAcceptance` with the organization as subject and the redeeming user as accepter, and keeps a reference in its own status. crm gets the platform-service role | One system of record, and `TermsAccepted` turns `True` for onboarded organizations | Integrations, access control |
| Where does `TermsAccepted` live? | A condition on the subject's own status | One place for every consumer to look; no extra resource per user | Controllers, integrations |
| Does v1 block platform access? (2026-12-08) | No. Gating `PlatformAccess` on `TermsAccepted` is out of milo#707 and gets its own issue later | Ships the record first, without risking locked-out users; the gate needs real `TermsAccepted` data to design against | Integrations |
| Grace period after a new revision takes effect? | None in the API; the API accepts a scheduled revision before its `effectiveDate`, but no client offers that yet | Keeps the rule simple; a client that offers early acceptance would make the window before the date a grace period | Lifecycle, controllers |
| Can a minor revision skip re-acceptance? | Not in v1 | Every revision is a legal change until legal says otherwise | Resource model |
| Can organization admins see members' acceptances for the organization? | Staff only in v1 | The owner rule shows each user only their own records | Access control |
| Who owns milo#699? | Folded into milo#707; #699 closed as a duplicate | Same work; one tracking issue | Delivery plan |
| How do a customer's own members read their restricted document? | Deferred to the phase that builds customer-specific agreements; likely a `PolicyBinding` on each restricted `Document` granting read to that organization's members | Milo has no ready way to grant a kind's `hidden` subresource to one organization; v1 has no restricted documents | Access control |
| How is an agreement signed outside the platform recorded? | Deferred to the same phase; likely staff record it in the platform context, with new values such as `method: Offline` and a signature type for an external contract | Negotiated contracts are usually signed outside the portal; adding enum values in `v1alpha1` is non-breaking | Resource model, admission |

## Delivery Plan

The plan has six steps. The Milo work is one API group in four reviewable
steps: 2–4 have merged, and 5 has merged in part. The consumer work in step 6
follows in parallel once the API is deployed. The 2025 branches are a reference
to port from, not a base to rebase.

1. **Settle the design.** Done: the engineering decisions above are resolved
   and this enhancement is `implementable`. Legal answered its three questions
   on 2026-12-10. Three questions raised since are open; one of them gates the
   crm work in step 6.
2. **API types** (`milo-os/milo`). Merged in milo#1085 (2026-12-09).
   Add `pkg/apis/agreements/v1alpha1` and
   register the group everywhere a new group needs it. The Notes graduation
   commit `3376b3c3` is the starting checklist (scheme, controller manager,
   CRD kustomization, and webhook manifests), with two changes since it
   landed: the IAM configuration goes under `config/services/agreements/iam/`
   and joins `config/services/kustomization.yaml`, and each CRD declares
   `discovery.miloapis.com/parent-contexts=Platform,Organization,User` so the
   kinds appear in discovery where the portals call from.
3. **Admission** (`milo-os/milo`). Merged in milo#1085 (2026-12-09).
   Mutating and validating webhooks for all
   three kinds, plus the owner-field and selectable-field annotations.
4. **Controllers and access** (`milo-os/milo`). Merged in milo#1088
   (2026-12-10), with the controllers off by default behind the `Agreements`
   feature gate. The three reconcilers, the
   `TermsAccepted` condition, the roles in [Access Control](#access-control),
   the `ResourceMetricsPolicy` in [Monitoring](#monitoring), and the
   `ActivityPolicy` objects in [Activity](#activity).
5. **Tests** (`milo-os/milo`). Partly done; see the gaps below.
   Unit tests for every admission rule, and a
   Chainsaw end-to-end test: publish, read the revision as a non-staff user in
   the user context, accept, refuse a duplicate, refuse an outdated revision,
   refuse acceptance for another user, refuse a `User` acceptance whose
   subject is another user, refuse a wrong name or content hash, refuse a
   `Document` with `appliesTo` set, refuse a misnamed revision and one sent
   with `generateName`, refuse a version with a pre-release or build suffix,
   refuse a second publish of the same version, refuse a revision delete, show
   `TermsAccepted=False` on a new user and a new organization, accept for an
   organization as an owner, refuse a non-owner member, accept for an
   organization from a platform-context caller, flip `TermsAccepted` when a new
   revision takes effect, and recompute it for subjects of a kind that revision
   drops. The `TermsAccepted` write must leave the subject's other conditions in
   place. The user-context read can't confirm the `system:authenticated`
   bindings, because the test environment has no authorization provider and
   grants reads through RBAC; a check in staging must confirm them before
   cloud-portal relies on them.

   The Chainsaw test merged in milo#1092 (2026-12-10) doesn't cover the whole
   list:
   - No test at all: refusing a version with a pre-release or build suffix, and
     recomputing subjects of a dropped kind. Unit tests cover the computation
     for a dropped kind and the recompute on a `Document` change, but not the
     two together.
   - Unit tests only: refusing a misnamed revision, `generateName`, a second
     publish of a version, and a revision delete; `TermsAccepted=False` for an
     organization; accepting as an owner; refusing a non-owner member;
     accepting from a platform-context caller; and keeping the subject's other
     conditions when `TermsAccepted` is written, which the Chainsaw test never
     checks.
6. **Consumers** (other repositories, separate issues).

   Turn on acceptance in this order:

   1. Route the agreements webhooks to the controller manager in Datum's
      deployment configuration. They fail closed, so until then every write to
      the API is refused.
   2. Load the Terms of Service and the Privacy Policy with a future
      `effectiveDate`. The date isn't chosen yet.
   3. Turn on the controller manager's `Agreements` feature gate. Until the
      `effectiveDate`, every `User` and `Organization` reads
      `TermsAccepted=True` with reason `NoneRequired`.
   4. Ship cloud-portal before the `effectiveDate`, with both the user prompt
      and the organization owner prompt. Until that date the portal finds no
      current revision, so it records nothing and keeps today's "By continuing,
      you agree" line for the Terms and the Privacy Policy only. The separate
      marketing email box needs no revision, so it doesn't wait for the date.
      On that date every existing user and organization turns
      `TermsAccepted=False`, and the portal starts asking them.

   The work in each repository:

   - cloud-portal: regenerate the SDK, record the Privacy Policy at sign-up
     and the Terms of Service from an organization owner, add the next-sign-in
     and re-accept prompts, word the Privacy Policy as acknowledged, and split
     marketing email into its own box.
   - datumctl: split marketing email out of the agreement text, word the
     Privacy Policy as acknowledged, and ask for the Terms of Service on every
     new organization. Today it asks only before a person's first one. Then
     release.
   - staff-portal: agreement and acceptance history views.
   - crm: record a `DocumentAcceptance` when onboarding finalizes. This waits
     until the audit owner is named, because crm needs the
     `agreements.miloapis.com-acceptance-recorder` role.

## Implementation History

- 2025-10-08: First version of this enhancement (enhancements#371).
- 2025-10-14 to 2025-10-21: Implemented in
  [milo-os/milo#337](https://github.com/milo-os/milo/pull/337); never merged.
- 2026-11-02: milo-os/milo#337 closed as stale.
- 2026-11-20: Design revised to fix the gaps found in the 2025 code and to use
  Milo's access rules. Customer-specific agreements reserved and acceptance
  integrity tightened after review.
- 2026-11-22: Open decisions resolved and status moved to `implementable`.
  Milo paths updated to the current `config/services/` layout. The pre-launch
  sign-up question added as the one remaining open item.
- 2026-12-08: Kevin Williams decided who owes each document, how documents
  count toward `TermsAccepted`, how crm records onboarding acceptances, and
  that the `PlatformAccess` gate leaves milo#707. `TermsAccepted` is now
  written by read-modify-update and computed for every subject; metrics move
  to a `ResourceMetricsPolicy`; `ActivityPolicy` objects added. The launch
  documents and bundled marketing consent added as open questions for legal.
- 2026-12-08: An owner role required to accept for an organization, and each
  revision's name fixed by its document and version.
- 2026-12-09: API types and admission merged
  ([milo-os/milo#1085](https://github.com/milo-os/milo/pull/1085)).
- 2026-12-10: Controllers, access, metrics, and activity policies merged
  ([milo-os/milo#1088](https://github.com/milo-os/milo/pull/1088)), then the
  Chainsaw test ([milo-os/milo#1092](https://github.com/milo-os/milo/pull/1092)).
- 2026-12-30: Version syntax limited, subjects of dropped kinds recomputed, and
  open questions on platform-written acceptances added.
- 2026-12-31: Confirmed that an organization owner accepts the Terms of Service.
  Legal's answers of 2026-12-10 recorded, `datumctl` added as a consumer, and
  the rollout order and the timing of the owner prompt written down.
