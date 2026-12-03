---
status: provisional
stage: alpha
---

# Mount S3 buckets as Compute volumes

## Summary

A team has published a model to a bucket. Its inference server knows how to open `/models/weights.bin`, not how to fetch an S3 object. We propose letting the team mount the model release at `/models` on a Compute instance. The server would run unchanged, and the team would keep publishing models to the bucket it already owns.

The first release would support read-only mounts from AWS S3 and other S3-compatible providers. A future Datum bucket would mount the same way. This gives applications a way to **read existing data where it lives**; it does not give them a writable disk that backs itself up to S3.

## Motivation

Suppose the model team publishes a second release under `releases/v2/`. Nothing in the inference server has changed. Yet if the weights are baked into the container image, shipping the new model means rebuilding that image. If a startup script downloads the weights instead, each new replica must finish its copy before the server can use it. The serving team owns that script and has to distinguish a failed download from a missing model.

A mount separates the choice of **which data to serve** from **which code to run**. The team could deploy the same image with `releases/v2/` mounted at the same path. A replacement instance would use that declaration too, without anyone preparing a disk for it. The same need arises when a batch job reads a published dataset or a web server serves assets that another team maintains.

### Goals

- Let an instance list and read objects as files without changes to the application or a driver installed by the user.
- Support existing buckets at AWS and other S3-compatible endpoints without requiring a Datum storage account or a provider-specific volume type.
- Let future Datum Object Storage offer a guided mount without making it a prerequisite for third-party mounts.

### Non-Goals

- Creating, importing, or deleting buckets; setting retention policies; or granting bucket access as a side effect of mounting.
- Writable mounts in the initial release, boot volumes, raw block devices, or full POSIX filesystem behavior such as file locking and atomic rename.
- Selecting a particular CSI driver or exposing driver-specific flags in the workload API.

## Proposal

For the team shipping the new model, the experience would be:

1. **Choose the input.** Point the workload at the `inference-assets` bucket and its `releases/v2/` prefix. A prefix is the part of an object name that looks like a folder. Omitting it exposes the bucket root. For an external bucket, the team supplies a reference to credentials with read access; it does not import the bucket into Datum.
2. **Choose where the server reads it.** Attach that volume at `/models`. Compute makes the mount available before the application starts. If the credentials are missing or the provider denies access, the user sees which volume failed and why, rather than a running server with an empty `/models` directory.
3. **Run and replace instances.** Opening `/models/weights.bin` reads `releases/v2/weights.bin` from the bucket. There is no whole-bucket copy step. New replicas use the same definition. To serve a different release, change the prefix and redeploy; to stop serving, remove the workload. Neither operation modifies the stored releases.

The storage provider still controls access and must be reachable for uncached reads. The mount doesn't grant permissions or inject bucket credentials into the application. Jobs that generate outputs still need a separate writable destination.

### API Design

**External bucket: bring the connection details.** In this Workload fragment, `models` is the team's name for the volume; `inference-assets` is the actual bucket. The `model-reader` Secret must exist in the workload's namespace and allow listing the release prefix and reading its objects.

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

A VM uses the same named volume and specifies the mount path in its own `volumeAttachments`.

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

Only the setup differs: the user supplies connection details for an external bucket; the Datum integration would supply them for a native one. Compute would not need a Datum Storage control-plane call in either case. Both paths require a runtime that supports bucket mounts; an unsupported runtime should report that limitation before the application starts.

### Where local NVMe fits

**Repeated reads.** A training job may read the same dataset once per epoch. [Mountpoint for Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mountpoint-usage.html) can keep fetched data on instance storage. In [AWS's vision-training benchmark](https://aws.amazon.com/blogs/machine-learning/applying-data-loading-best-practices-for-ml-training-with-amazon-s3-clients/), local NVMe caching made little difference on the first pass, but later passes could read the dataset from disk. For a Compute user, a read cache would be disposable: replacing the instance might make the next read slower, but would not lose the dataset. The proposed mount does not guarantee local NVMe capacity or a warm cache.

**Saving progress.** Local writes solve a different problem. During [SmolLM3 training](https://huggingface.co/spaces/HuggingFaceTB/smol-training-playbook/blob/7b02d0887a75e28a176c68c4bb76f00b56966e3a/app/src/content/article.mdx#L788), Hugging Face wrote checkpoints to node-local SSDs and uploaded them to S3. The team chose what to save; it did not mirror the entire scratch disk. A filesystem can also perform uploads in the background: [JuiceFS write-back](https://juicefs.com/docs/community/guide/cache/) stages writes locally before sending them to object storage. If the instance and its staging disk are lost before upload completes, the latest local writes can be lost. For a training job, the recovery point is the last checkpoint **fully uploaded**, not the last file written locally.

This proposal is for reading existing bucket data, not for syncing a writable NVMe directory. A workload could use a bucket mount for inputs and separate scratch storage for outputs. A future synced volume would need to tell the user when outputs are safe to recover on another instance; simply setting `readOnly: false` would not define that behavior.
