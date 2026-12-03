---
status: provisional
stage: alpha
---

# Mount S3 buckets as Compute volumes

## Summary

Bucket volumes let developers read and save files in object storage through a
local directory on a Compute instance. Checkpoints and application outputs
remain in the bucket after the instance is replaced. The first release targets
external S3-compatible buckets. Future Datum Object Storage users will be able
to mount a project bucket without configuring a storage connection.

## Motivation

- **A training team wants to resume, not restart.** Its trainer accepts a dataset path and a checkpoint directory. Today the team can stage data and upload checkpoints itself, but then it must coordinate uploads with shutdown and decide which checkpoint is safe to resume. It wants a protected input directory and a clear answer when saving progress succeeds or fails.
- **A media or batch-processing team wants a handoff between jobs.** Each worker writes a distinct output, such as `exports/job-42/preview.mp4`. A downstream service needs to read the finished object directly from the bucket after that worker is gone. Neither service should need to find the original instance or copy its local disk.
- **A platform operator wants to limit what each workload can change.** An inference server should be able to read a published model without being able to change it. A trainer needs permission to create checkpoints, not blanket write access to the training dataset. Replacing either instance must not delete the team's data.

### Goals

- Let users mount an existing bucket or prefix, protect inputs as read-only, and explicitly enable creation of output files.
- Give applications an observable point at which a file is saved remotely and can be recovered independently of the writer's instance.
- Use the same Compute API for third-party and future Datum-backed buckets, without requiring a Datum storage account for external mounts.

### Non-Goals

- A general-purpose persistent disk. Databases, concurrent writers to one file, and programs that require append, in-place edits, file locking, or atomic rename are not the target. Replacing or deleting existing objects through the mount is outside the initial write contract.
- Provisioning or deleting buckets, changing their access or retention policies, or automatically copying all instance scratch data to S3.
- Selecting a storage driver or promising local NVMe capacity or performance.

## Proposal

Developers attach an existing bucket or prefix to a directory in a container
or VM. Compute handles the mount. The storage provider controls access and
retention; the application does not need storage credentials.

### Developer Experience

- **Datum bucket (future):** Select a bucket in the current project and choose
  its mount path. For example, select `training-runs`, enter `/checkpoints`,
  and enable **Allow writes** to save training progress. Optionally select a
  prefix to isolate one run. Datum supplies the endpoint, configures scoped
  credentials, and handles renewal. Developers do not create a Secret, look up
  a region, or manage access keys. A developer without permission to use the
  bucket cannot grant access by selecting it.
- **External S3 bucket (initial release):** Choose the same path and access mode,
  then provide the bucket name, provider endpoint (if not AWS), and a credential
  Secret. No Datum Object Storage account is required.

### User Stories

#### Resume a training run

As a developer, I want to replace a training instance without starting over.
I mount my dataset read-only at `/training` and allow my trainer to save new
files at `/checkpoints`. The trainer creates `/checkpoints/step-120.bin`, writes it sequentially, and closes it. A successful close means the storage provider has acknowledged the complete object. The trainer can now report step 120 as saved. If the instance disappears halfway through step 121, its replacement can mount the same prefix and resume from step 120; the application must not rely on the unfinished file. A denied upload or an unconfirmed completion returns an error, not a successful save. If confirmation was lost, the application should check the bucket before retrying.

That promise applies to **one file at a time**. For a checkpoint made of several shards, the trainer can write each under a unique name, then write a completion manifest after all shards have closed successfully. A replacement uses only checkpoints with a completed manifest. Compute does not coordinate writers, choose a checkpoint, or resume the application itself.

#### Hand off a finished export

As a media developer, I want the publishing service to pick up an export after
the rendering worker shuts down. The worker closes `exports/job-42/preview.mp4`
before reporting success. The publisher then reads that object from the bucket;
it does not need to locate the worker or copy its disk.

If a required mount cannot be established, the workload should identify the volume and the reason instead of starting with an empty directory. Removing a workload removes its mounts; it does not remove the input data or completed outputs. The bucket's own lifecycle and retention rules still apply.

### API Design

**External S3: protect inputs and save outputs.** In this proposed Workload fragment, the two volumes use different credentials and permissions at the same provider. A VM uses the same volume definitions and attaches them at its own guest paths.

```yaml
spec:
  template:
    spec:
      volumes:
        - name: dataset
          s3:
            endpoint: https://objects.example.com  # Service endpoint; omit for AWS S3.
            bucketName: training-data
            prefix: releases/v2/                  # Omit to mount the whole bucket.
            credentialsSecretRef: {name: dataset-reader}
            readOnly: true                        # Default: reject writes even if the credential permits them.
        - name: progress
          s3:
            endpoint: https://objects.example.com
            bucketName: training-runs
            prefix: runs/run-17/                  # step-120.bin is saved as runs/run-17/step-120.bin.
            credentialsSecretRef: {name: run-writer}  # Needs list/read to resume, and permission to create objects.
            readOnly: false                       # Opt in to creating new files; no overwrite or delete.
            # region: us-east-1                   # Signing region, if required by the provider.
            # addressingStyle: Path               # Override if needed: Path or VirtualHosted.
      runtime:
        sandbox:
          containers:
            - name: trainer
              image: registry.example.com/trainer:v2
              volumeAttachments:
                - {name: dataset, mountPath: /training}
                - {name: progress, mountPath: /checkpoints}
```

The referenced Secrets belong to the workload's namespace and contain `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and `AWS_SESSION_TOKEN` for temporary credentials. A prefix selects what appears at the mount path; scope the credentials at the provider to enforce that boundary.

For a Datum-backed mount, the Portal or CLI would produce the equivalent S3
configuration from the developer's bucket selection. The connection fields in
the external example are not a second form for Datum users to fill out. Both
workflows use the same Compute volume API, and external mounts do not depend
on the Datum Storage control plane.

### Where local NVMe fits

**Repeated reads.** A training job may read the same dataset once per epoch. [Mountpoint for Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mountpoint-usage.html) can keep fetched data on instance storage. In [AWS's vision-training benchmark](https://aws.amazon.com/blogs/machine-learning/applying-data-loading-best-practices-for-ml-training-with-amazon-s3-clients/), local NVMe caching made little difference on the first pass, but later passes could read the dataset from disk. For a Compute user, a read cache would be disposable: replacing the instance might make the next read slower, but would not lose the dataset. The proposed mount does not guarantee local NVMe capacity or a warm cache.

**Saving progress.** Local writes solve a different problem. During [SmolLM3 training](https://huggingface.co/spaces/HuggingFaceTB/smol-training-playbook/blob/7b02d0887a75e28a176c68c4bb76f00b56966e3a/app/src/content/article.mdx#L788), Hugging Face wrote checkpoints to node-local SSDs and uploaded them to S3. The team chose what to save; it did not mirror the entire scratch disk. A filesystem can also perform uploads in the background: [JuiceFS write-back](https://juicefs.com/docs/community/guide/cache/) stages writes locally before sending them to object storage. If the instance and its staging disk are lost before upload completes, the latest local writes can be lost. For a training job, the recovery point is the last checkpoint **fully uploaded**, not the last file written locally.

For this proposal, the distinction is what the application hears when it saves a file: a writable bucket mount must not report a successful close merely because bytes reached local NVMe. Teams that prefer to acknowledge fast local writes and upload later can still use separate scratch storage and manage their own checkpoints. That is a different durability choice, not the behavior of this mount.
