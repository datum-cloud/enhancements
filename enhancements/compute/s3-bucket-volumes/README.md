---
status: provisional
stage: alpha
---

# Mount S3 buckets as Compute volumes

## Summary

A training job has run for six hours when its instance is replaced. The team doesn't need the old machine back. It needs the last checkpoint the trainer said it saved. A media team faces the same question on a shorter timescale: when a worker finishes an export and shuts down, can the next stage open the finished file?

We propose **S3 bucket volumes** for workloads whose persistent state consists of files such as checkpoints, reports, uploads, or rendered media. A container or VM could read inputs and save new files through ordinary directory paths. Completed files would live in the team's bucket, not on the instance. The first release would support both reads and writes on third-party S3-compatible storage; future Datum Object Storage would offer the same experience.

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

A workload names the bucket, the credentials to use, and where to mount it. A training job might mount a shared dataset at `/training` (read-only) and its own checkpoint prefix at `/checkpoints` (writable). The application sees directories; the bucket owner retains control over the objects and who may access them. The mount makes no permissions grant and does not expose credentials to the application.

**What counts as saved?** The trainer creates `/checkpoints/step-120.bin`, writes it sequentially, and closes it. A successful close means the storage provider has acknowledged the complete object. The trainer can now report step 120 as saved. If the instance disappears halfway through step 121, its replacement can mount the same prefix and resume from step 120; the application must not rely on the unfinished file. A denied upload or an unconfirmed completion returns an error, not a successful save. If confirmation was lost, the application should check the bucket before retrying.

That promise applies to **one file at a time**. For a checkpoint made of several shards, the trainer can write each under a unique name, then write a completion manifest after all shards have closed successfully. A replacement uses only checkpoints with a completed manifest. Compute does not coordinate writers, choose a checkpoint, or resume the application itself.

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

**Datum-backed S3 (future): select the bucket rather than supplying connection details.** The team could select its Datum bucket, choose the checkpoint prefix, and allow the trainer to save new files. With the user's authorization, the CLI or console would fill in the endpoint and arrange scoped credentials and their renewal. Only the `progress` volume changes; the trainer still saves to `/checkpoints`:

```yaml
volumes:
  - name: progress
    s3:
      endpoint: https://objects.datum.example  # Illustrative; supplied by the integration.
      bucketName: training-runs
      prefix: runs/run-17/
      credentialsSecretRef: {name: datum-run-writer}
      readOnly: false
```

Compute would use the same S3 interface for both. An external mount would not need to contact the Datum Storage control plane.

### Where local NVMe fits

**Repeated reads.** A training job may read the same dataset once per epoch. [Mountpoint for Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mountpoint-usage.html) can keep fetched data on instance storage. In [AWS's vision-training benchmark](https://aws.amazon.com/blogs/machine-learning/applying-data-loading-best-practices-for-ml-training-with-amazon-s3-clients/), local NVMe caching made little difference on the first pass, but later passes could read the dataset from disk. For a Compute user, a read cache would be disposable: replacing the instance might make the next read slower, but would not lose the dataset. The proposed mount does not guarantee local NVMe capacity or a warm cache.

**Saving progress.** Local writes solve a different problem. During [SmolLM3 training](https://huggingface.co/spaces/HuggingFaceTB/smol-training-playbook/blob/7b02d0887a75e28a176c68c4bb76f00b56966e3a/app/src/content/article.mdx#L788), Hugging Face wrote checkpoints to node-local SSDs and uploaded them to S3. The team chose what to save; it did not mirror the entire scratch disk. A filesystem can also perform uploads in the background: [JuiceFS write-back](https://juicefs.com/docs/community/guide/cache/) stages writes locally before sending them to object storage. If the instance and its staging disk are lost before upload completes, the latest local writes can be lost. For a training job, the recovery point is the last checkpoint **fully uploaded**, not the last file written locally.

For this proposal, the distinction is what the application hears when it saves a file: a writable bucket mount must not report a successful close merely because bytes reached local NVMe. Teams that prefer to acknowledge fast local writes and upload later can still use separate scratch storage and manage their own checkpoints. That is a different durability choice, not the behavior of this mount.
