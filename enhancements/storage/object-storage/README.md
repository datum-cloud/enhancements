---
status: provisional
stage: alpha
---

# Datum Object Storage

## Summary

Datum Object Storage lets a project store data in S3-compatible buckets
without opening an account with another vendor. Datum resells storage from a
third-party provider under a white-label agreement: customers sign up, manage
and pay only through Datum, and never learn who runs the storage. People
create and configure buckets from the Portal and `datumctl` with their Datum
roles, and create S3 access keys whose permissions come from a preset
storage role. Objects are stored and read with any S3 client. The first
release covers buckets with regions, versioning, object lock and tagging, and
access keys that are read-only, read-write or admin. Anything beyond that is planned for v2,
including full S3 IAM.

## Motivation

- **A team moving off another S3 provider wants to switch endpoints, not
  tools.** Its backup jobs, SDK clients and tools like `rclone` already speak
  S3. It wants to point them at a new endpoint with new keys and keep working,
  without a second vendor account or a second bill.
- **A team needs exports that a bad script or a stolen key can't wipe.**
  Its monthly exports must keep every version and be protected from deletion
  for seven years. Today it buys this from a separate storage vendor and
  reconciles that bill with its Datum invoice.
- **A developer wants to manage buckets where the rest of the project
  lives.** They create a bucket, set its region and tags, and issue a key for
  an application from the Portal or `datumctl`, with the same roles that
  govern their other Datum resources.

### Goals

- Let a project enable Object Storage and create buckets from the Portal or
  `datumctl`, choosing the region, versioning, object lock and tags.
- Let a project create S3 access keys with a preset storage role, limited to
  selected buckets if needed, that work with any S3 client.
- Keep every interaction, and every bill, inside Datum. The storage provider
  is never visible to the customer.

### Non-Goals

These are candidates for v2:

- Browsing, uploading or deleting objects in the Portal or `datumctl`.
  Customers manage objects with S3 clients such as the AWS CLI, `rclone` or
  Cyberduck.
- Full S3 IAM: custom users, groups and policies, and an S3-compatible IAM
  API endpoint for tools such as `aws iam` or Terraform's `aws_iam_*`
  resources. Full IAM is the long-term goal; v1 starts with preset storage
  roles.
- S3 roles and temporary credentials (STS).
- Creating, configuring or deleting buckets through the S3 API. In v1,
  buckets are managed only through Datum.
- Console access and MFA for S3 credentials. Access keys are programmatic
  only.
- Bucket access logging.
- Compliance-mode object lock, which nobody can override, Datum included.
- Bucket replication, bucket policies and ACLs, public access, lifecycle
  rules and static website hosting.

Mounting buckets into Compute instances, and building and operating our own
storage, are out of scope.

## Proposal

Object Storage is a Datum service that a project enables from the service
catalog. Enabling it creates one storage account for the project at the
provider, behind the scenes. A project has at most one storage account, and
the customer never sees it.

There are two ways in, each with its own authorization:

- **Managing buckets and keys** goes through the Datum API, from the Portal
  or `datumctl`. Datum roles decide who can create and configure buckets and
  who can issue keys. Datum applies the changes at the provider with a
  credential it keeps for the project.
- **Working with objects** goes straight to a Datum-branded S3 endpoint with
  an S3 access key. The storage role behind the key decides what it can do. Requests
  never pass through Datum, so reads and writes run at the provider's speed
  and Datum pays nothing to move the data.

### Developer Experience

A team adds storage to its `ml` project. A project admin opens **Services**,
chooses **Object Storage** and selects **Enable**. The service shows **Setting
up** for a few seconds, then **Ready**. There is nothing to sign up for and no
second account.

They choose **Create bucket**, enter `audit-exports`, and pick the region
`us-east-1`. They turn on **Versioning**, which makes **Object lock**
available, and enable it with a default retention of seven years in
governance mode. They add the tags `team=data` and `env=prod`. Before
creating, the form warns that object lock can't be turned off later. For the
S3 name they choose **Add a unique suffix** with the prefix `audit-exports-`
rather than an exact name, and the Portal shows the result,
`audit-exports-k3f9x2`, with a copy button.

For their export job, they open **Access keys**, create the key `export-job`,
choose **Read-write** and limit it to `audit-exports`. Behind the form, the
Portal makes two calls: it creates a storage user `export-job` with that role
and bucket, then its first key. If the key fails, the user stays visible and a
retry reuses it. The Portal shows the secret once:

```sh
export AWS_ACCESS_KEY_ID=<access-key-id>
export AWS_SECRET_ACCESS_KEY=<secret>   # shown once; create a new key if lost
aws s3 cp export-2026-12.parquet s3://audit-exports-k3f9x2/ \
  --endpoint-url https://s3.us-east-1.<datum-domain>
```

The same works from the CLI, which prints the secret once:

```sh
datumctl objectstorage keys create export-job \
  --role read-write --bucket audit-exports
```

Labels, commands and the endpoint here illustrate the flow; they are not
final.

### User Stories

#### Move backups from another S3 provider

As a platform engineer, I want to move our backups without changing our
backup tool. I create the buckets we need in Datum, then create the key
`backup-agent` with **Read-write** access to the `backups` bucket. I point
our backup tool at the Datum endpoint with the new key, and it runs
unchanged.

If the tool tries to write to a bucket the key isn't limited to, the S3 API
returns `AccessDenied`, as any S3 service would. If it tries to create a
bucket, the request is also denied: buckets are created in Datum.

#### Protect exports from deletion

As a platform lead, I want our monthly exports to survive a bad script or a
stolen key. Our bucket has versioning and object lock with a seven-year
governance retention. When an application with a **Read-write** key tries to
delete a version of `export-2026-12.parquet`, the request is refused because
the version is locked. Only someone with an **Admin** key can override the
lock, and only by asking for it explicitly.

If I try to enable object lock without versioning, the request is rejected:
"Object lock requires versioning." If I try to turn off object lock or
suspend versioning on a locked bucket, the request is rejected, because object
lock can't be undone.

#### Hand out a read-only key

As a developer, I want to give a partner read access to one bucket without
exposing anything else. I create the key `partner-reports` with
**Read-only** access to `reports`. The partner can list and download objects
in that bucket and nothing more. When the engagement ends, I delete the key,
or the storage user behind it, and its requests are refused from then on.

Datum roles decide who can do this. If I only have the viewer role, creating
a key is refused: "You don't have permission to create access keys in
project `ml`."

### API Design

Buckets, storage users and access keys are Datum resources in the project.
Datum is the source of truth for buckets and storage users; access keys are
served live from the provider. A storage user is an identity with a storage
role and a set of buckets; its access keys are its credentials, and all of
them share its permissions. In this proposed fragment, a protected bucket is
written to by one key. The API group name is not final.

```yaml
apiVersion: objectstorage.datumapis.com/v1alpha1
kind: Bucket
metadata:
  name: audit-exports            # Datum name. Keys and the Portal refer to the bucket by it.
spec:
  bucketNamePrefix: audit-exports-   # The controller adds a suffix and guarantees the name is free.
  # bucketName: audit-exports    # Or an exact name; the validating webhook checks it's free. Set exactly one; both immutable.
  region: us-east-1              # Chosen at creation; immutable.
  versioning: Enabled            # Enabled or Suspended. Can't be suspended while object lock is on.
  objectLock:                    # Set at creation, only with versioning; can't be removed.
    enabled: true
    defaultRetention:            # Optional. Applies to new objects without their own retention.
      mode: Governance           # Only Governance in v1. Compliance is planned for v2.
      years: 7                   # Set exactly one of years or days, as a whole number.
      # days: 90                 # For example, 90 days instead of 7 years.
  tags:                          # Standard S3 bucket tags.
    team: data
    env: prod
status:
  bucketName: audit-exports-k3f9x2   # The final S3 name clients use, in both modes.
  endpoint: https://s3.us-east-1.<datum-domain>
  conditions:
    - type: Ready                # False with a reason while the provider is unreachable.
      status: "True"
---
apiVersion: objectstorage.datumapis.com/v1alpha1
kind: ObjectStoreUser            # An identity at the provider. Holds permissions, not credentials.
metadata:
  name: export-job
spec:
  roleRef:                       # A storage role. Datum provides ReadOnly, ReadWrite and Admin.
    name: ReadWrite
  bucketRefs:                    # References to Bucket resources. Set this or allBuckets, not both.
    - name: audit-exports
  # allBuckets: true             # Every bucket in the project, including ones created later.
status:
  conditions:
    - type: Ready                # True once the provider has applied this generation's policy.
      status: "True"
      observedGeneration: 2
---
apiVersion: keys.objectstorage.datumapis.com/v1alpha1   # Its own group: served by an aggregated API server.
kind: AccessKey
metadata:
  name: export-job-2026
spec:
  userRef:                       # The storage user this key belongs to. Immutable.
    name: export-job
status:
  accessKeyId: <access-key-id>
  secretAccessKey: <secret>      # Only in the create response. Never stored or returned again.
  user:                          # Filled in when keys are read: the user's role and buckets.
    roleRef:
      name: ReadWrite
    bucketRefs:
      - name: audit-exports
```

Storage roles are `ObjectStoreRole` resources. Each lists the S3 actions it
allows, and Datum provides three that every project can use. Customers can
define their own roles in v2. How roles map to the provider is defined in
the object storage and provider repositories.

The storage roles cover objects only. None of them can create, configure or
delete buckets.

| Role | Allows |
| --- | --- |
| `ReadOnly` | List and download objects |
| `ReadWrite` | `ReadOnly`, plus upload and delete objects |
| `Admin` | `ReadWrite`, plus object versions, tags, retention and legal holds |

- **Buckets.** A user names its buckets in `bucketRefs`, or sets
  `allBuckets` to reach every bucket in the project. One of the two is
  required, so an empty list never means every bucket. Deleting a bucket
  only narrows access: it drops out of every user's policy, and a user left
  with no buckets can reach nothing and reports `Ready=False` until it's
  given one.
- **Changes.** A user's role and buckets can be changed, and the change
  applies to all of its keys. The provider controller applies it with
  retries, and `Ready` with an `observedGeneration` matching the user's
  generation means the provider has accepted the new policy. The provider
  can take a few more seconds to enforce it everywhere. To revoke access
  right away, delete the key.
- **Who can issue keys.** Creating a key requires permission to create keys
  and permission to change the storage user it names. In the roles Datum
  provides, both come together, so the same people manage storage users and
  issue their keys, and nobody can issue a key with more access than a user
  they could edit.
- **Rotation.** A key's secret can't be shown again. To rotate, create a
  second key for the same user, switch to it, and delete the old one. The
  permissions don't change. This needs two keys per user; the provider's
  per-user key limit is expected to be two and is to be confirmed.
- **Deleting a user** deletes its keys at the provider first, then its
  policy and identity. A finalizer keeps the user until all of that is gone,
  so a failed delete never leaves working keys without a user.

**How users and keys are served.** Storage users are stored in Datum like
buckets: the provider controller creates each user's identity at the provider
and applies the policy for its role and buckets, retrying until it matches.
Access keys work like Datum service account keys: they're served by an
aggregated API server in the provider controller, not stored in Datum.
Creating a key is a single call to the provider for a user that's ready, and
returns the secret in the create response. That is the only time the secret
is shown. If the call fails, no key exists, and nothing is left to clean up.
Listing and reading keys asks the provider live, adds each key's user, role
and buckets from Datum, and never returns the secret. The provider is the
only record of a key, so Datum never stores customer secrets. If the provider
is unreachable, creating, listing and deleting keys fail until it's back,
while buckets and storage users stay readable.

### How it works

Datum stores `Bucket` resources in the project, and the provider controller
(see [Providers](#providers)) applies them to the provider. For buckets,
Datum doesn't depend on the provider to answer: if the provider is
unreachable, the Datum API still lists and shows buckets, and changes are
applied once it's back. Access keys are the exception and are read from the
provider, as described above. Because keys
can't create or change buckets, nothing changes a bucket behind Datum's back,
and there is nothing to sync.

Each storage user is a separate identity at the provider with a standard S3
policy that Datum generates from its role and buckets. That keeps v2 simple:
full IAM lets customers write their own policies and groups, and today's
roles become built-in templates.

> [!NOTE]
> **Datum holds a storage credential for every project.** When the provider
> controller creates a project's storage account, the provider returns the
> account's root key. The provider controller stores it in a secret and uses
> it for everything it does in that account: creating buckets, applying their
> settings, and issuing access keys.
> Customers never see it, and their access keys can't change or remove it.
> Each project has its own key, so a leaked key exposes one project, not all
> of them. Datum can rotate it at any time without customer impact.

Storage is billed by usage. v1 doesn't limit how many buckets a project can
create, beyond the provider's own per-account limit.

### Providers

This is the approach we want: the Object Storage service is
provider-agnostic, and each storage provider is integrated by its own
provider controller.

- **The Object Storage service** defines the customer-facing resources
  (`Bucket`, `ObjectStoreUser`, `ObjectStoreRole`, `AccessKey`) and
  validates them. It never calls a provider.
- **An operator configures an `ObjectStorageClass`**, a cluster-scoped
  resource that names the provider controller and points at provider-owned
  configuration through `parametersRef`. The class has no provider-specific
  fields, so adding a provider doesn't change the service's schemas. One
  class is marked as the default.
- **When a project enables Object Storage**, the service creates the
  project's `ObjectStore` and injects the default class. The class can't be
  changed afterwards, because the provider holds state for it. Customers
  never choose or see a provider.
- **The provider controller** watches resources of its class. It creates the
  storage account, keeps the provider's identifiers and the root key in its
  own resources, applies buckets and storage users at the provider and
  writes normalized status back: endpoint, `Ready`. It runs an admission webhook that checks
  exact bucket names with the provider, and the aggregated API server
  for `AccessKey`, creating, listing and deleting keys directly at the
  provider.

```yaml
apiVersion: objectstorage.datumapis.com/v1alpha1
kind: ObjectStorageClass         # Cluster-scoped. Configured by operators, never by customers.
metadata:
  name: default
  labels:
    objectstorage.datumapis.com/is-default-class: "true"
spec:
  provider: <provider>           # Identity of the provider controller that reconciles this class.
  parametersRef:                 # Provider-owned configuration: endpoints, regions, account credentials.
    group: <provider>.objectstorage.datumapis.com
    kind: ProviderConfig
    name: default
---
apiVersion: objectstorage.datumapis.com/v1alpha1
kind: ObjectStore                # One per project, created when Object Storage is enabled.
metadata:
  name: default
spec:
  objectStorageClassRef:         # Injected from the default class. Immutable.
    name: default
status:
  conditions:
    - type: Ready                # True once the provider controller has created the storage account.
      status: "True"
```

The provider-specific resources, and how the provider controller maps
buckets, users, keys and roles to the provider, are defined in the provider
controller's repository, not in this document.

### Bucket options and their limits

- **Name.** `metadata.name` is the Datum name, used by keys and the Portal.
  The S3 name is set with exactly one of two fields, with no default, and
  the result is in `status.bucketName`:
  - **`bucketNamePrefix`:** the controller adds a short suffix and
    guarantees the name is free, retrying with a new suffix if needed.
  - **`bucketName`:** an exact name. The validating webhook checks with the
    provider that it's free, and rejects it right away if not: "Bucket name
    `audit-exports` is already taken. Choose a different name." Someone
    else could take the name between the webhook check and the moment the
    controller creates the bucket. That race is extremely rare, but the
    controller handles it: the bucket reports `Ready=False` with reason
    `NameTaken`, and the customer recreates it under another name.

  S3 names are unique across all customers, and a deleted bucket's name
  becomes available to anyone.
- **Region** is chosen when the bucket is created and can't be changed.
- **Versioning** can be enabled and later suspended, unless object lock is on.
- **Object lock** requires versioning and is set when the bucket is created.
  Once on, it can't be turned off. The default retention is set in days or
  years. v1 offers governance mode only: locked versions can be deleted
  early only with an `Admin` key that explicitly bypasses the lock.
- **Tags** are standard S3 bucket tags, visible in Datum and through the S3
  API.

### Deleting buckets, the service and the project

- **A bucket** can be deleted only when it's empty, including every object
  version and delete marker. Customers empty it with an S3 client; locked
  versions need an `Admin` key that bypasses the lock. Otherwise deletion is
  refused: "Bucket `audit-exports` still has 1,240 object versions. Delete
  them with an S3 client before deleting the bucket."
- **Turning off Object Storage, or deleting the project,** is never blocked
  and deletes everything. The provider controller empties every bucket,
  overriding governance locks with the project's root key, deletes the
  buckets and access keys, and closes the storage account. It can't be
  undone, and the confirmation lists the buckets and their size. The
  deletion runs in the background.
- **Who pays.** The customer pays for storage until it's deleted. The
  provider keeps billing deleted data for a minimum period, and that appears
  on the customer's final invoice.

Governance mode is what makes this possible: Datum can always remove the
data. Compliance mode would leave data that nobody can delete for years,
which is why it waits for v2.

### White label and isolation

Every response, endpoint, error and invoice line is Datum's. The provider's
name, account and endpoints never appear. Each project's storage account is
separate at the provider, so a key from one project can never reach another
project's buckets, whatever its role.
