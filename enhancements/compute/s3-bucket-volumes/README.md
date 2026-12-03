---
status: provisional
stage: alpha
---

# Mount S3 buckets as Compute volumes

## Summary

We propose letting a Compute workload mount an existing S3-compatible bucket, or a prefix within it, as a read-only directory. An application that expects files at `/models` could read them there without downloading the entire bucket at startup or using an S3 SDK. The initial scope is third-party S3 endpoints. Future Datum Object Storage buckets would use the same API.

## Motivation

Consider a team that publishes model weights to object storage and runs inference on Compute. Its serving software accepts a directory, not a bucket URL. Baking the weights into the image ties data releases to image builds; copying them onto each instance adds a startup step and requires space for a second copy. The team should be able to select a release in its bucket and give the application the directory it already expects.

### Goals

- Let an instance list and read objects as files without changes to the application or a driver installed by the user.
- Support existing buckets at AWS and other S3-compatible endpoints without requiring a Datum storage account or a provider-specific volume type.
- Let future Datum Object Storage offer a guided mount without making it a prerequisite for third-party mounts.

### Non-Goals

- Creating, importing, or deleting buckets; setting retention policies; or granting bucket access as a side effect of mounting.
- Writable mounts in the initial release, boot volumes, raw block devices, or full POSIX filesystem behavior such as file locking and atomic rename.
- Selecting a particular CSI driver or exposing driver-specific flags in the workload API.

## Proposal

The user declares an `s3` volume on the instance template and attaches it at an absolute path in the consuming container or VM. Compute needs a reachable S3 endpoint and authorized credentials; it does not need a `Bucket` or `BucketConnection` resource. Removing the mount or deleting the instance leaves the bucket and its objects untouched.

### API Design

**Mount an external bucket.** Suppose a team already stores its model releases at an S3-compatible provider. It creates a Secret in the workload's namespace with credentials allowed to list the release prefix and read its objects. The workload then names the bucket and chooses where the application sees it. This is a Workload fragment:

```yaml
spec:
  template:
    spec:
      volumes:
        - name: models
          s3:
            endpoint: https://objects.example.com  # Service URL without the bucket name; omit for AWS S3.
            bucketName: inference-assets
            credentialsSecretRef:
              name: model-reader  # Secret keys: AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY; AWS_SESSION_TOKEN if temporary.
            prefix: releases/v2/  # Optional directory prefix ending in /; omit to mount the bucket root.
            readOnly: true        # Default; false is rejected in the initial release.
            # region: us-east-1       # Set if the provider requires a signing region.
            # addressingStyle: Path  # Override if required: Path or VirtualHosted.
      runtime:
        sandbox:
          containers:
            - name: inference
              image: registry.example.com/inference:v2
              volumeAttachments:
                - name: models
                  mountPath: /models
```

The application opens `/models/weights.bin` to read the object `releases/v2/weights.bin` in `inference-assets`. It does not need the bucket credentials. A VM uses the same named volume and specifies the mount path in its own `volumeAttachments`.

**Mount a Datum-backed bucket (future).** The user would select an existing Datum bucket and choose **Mount at `/models`** in the console or CLI. With the user's authorization, the integration would supply the endpoint and arrange a scoped credential Secret, including renewal for temporary credentials. The resulting volume would look like this; the container attachment stays exactly as above:

```yaml
volumes:
  - name: models
    s3:
      endpoint: https://objects.datum.example  # Illustrative; supplied by the integration.
      bucketName: inference-assets
      credentialsSecretRef:
        name: datum-model-reader
      prefix: releases/v2/
```

In both cases the bucket remains the source of truth. Selecting a prefix changes the paths visible to the application, not the permissions on the bucket. The provider enforces access. Compute consumes the same mount definition either way; it never has to discover a Datum bucket or call the Datum Storage control plane.

If the runtime does not support bucket mounts, the Secret is unavailable, or the endpoint denies access, the workload should identify the affected volume and why it cannot start. An unavailable bucket must not look like a successfully mounted empty directory.

### Where local NVMe fits

**Repeated reads.** A training job may read the same dataset once per epoch. [Mountpoint for Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mountpoint-usage.html) can keep fetched data on instance storage. In [AWS's vision-training benchmark](https://aws.amazon.com/blogs/machine-learning/applying-data-loading-best-practices-for-ml-training-with-amazon-s3-clients/), local NVMe caching made little difference on the first pass, but later passes could read the dataset from disk. For a Compute user, a read cache would be disposable: replacing the instance might make the next read slower, but would not lose the dataset. The proposed mount does not guarantee local NVMe capacity or a warm cache.

**Saving progress.** Local writes solve a different problem. During [SmolLM3 training](https://huggingface.co/spaces/HuggingFaceTB/smol-training-playbook/blob/7b02d0887a75e28a176c68c4bb76f00b56966e3a/app/src/content/article.mdx#L788), Hugging Face wrote checkpoints to node-local SSDs and uploaded them to S3. The team chose what to save; it did not mirror the entire scratch disk. A filesystem can also perform uploads in the background: [JuiceFS write-back](https://juicefs.com/docs/community/guide/cache/) stages writes locally before sending them to object storage. If the instance and its staging disk are lost before upload completes, the latest local writes can be lost. For a training job, the recovery point is the last checkpoint **fully uploaded**, not the last file written locally.

This proposal is for reading existing bucket data, not for syncing a writable NVMe directory. A workload could use a bucket mount for inputs and separate scratch storage for outputs. A future synced volume would need to tell the user when outputs are safe to recover on another instance; simply setting `readOnly: false` would not define that behavior.
