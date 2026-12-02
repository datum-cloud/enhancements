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

This example mounts one release from a third-party bucket. It shows the relevant part of a proposed Workload, not a complete manifest:

```yaml
spec:
  template:
    spec:
      volumes:
        - name: models
          s3:
            endpoint: https://objects.example.com
            bucketName: inference-assets
            credentialsSecretRef:
              name: model-reader
            prefix: releases/v2/
            readOnly: true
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

| Field under `s3` | Meaning |
| --- | --- |
| `bucketName` | Name of the existing bucket at the provider. |
| `endpoint` | HTTPS service endpoint, without the bucket name. Omit for AWS S3; specify it for other services, including a future Datum endpoint. |
| `credentialsSecretRef.name` | Name of an authorized Secret in the workload's namespace containing `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and, for temporary credentials, `AWS_SESSION_TOKEN`. The mount uses the Secret; the application does not receive it. |
| `prefix` | Optional directory prefix ending in `/`. Omit to mount the bucket root. This changes which keys appear under the mount path; the storage provider still enforces access. |
| `readOnly` | Defaults to `true`. In the initial release, requesting `false` is rejected rather than silently mounting read-only. |
| `region`, `addressingStyle` | Optional signing region and choice of `Path` or `VirtualHosted` addressing for endpoints that require them. |

If the runtime does not support bucket mounts, the Secret is unavailable, or the endpoint denies access, the workload should identify the affected volume and why it cannot start. An unavailable bucket must not look like a successfully mounted empty directory.

When Datum Object Storage is available, a user could select a Datum bucket in the console or CLI and choose **Mount at `/models`**. With the user's authorization, that integration would fill in the same S3 fields and arrange credentials, including renewal if needed. The resulting workload would remain usable through the Compute API alone: no Datum-specific source type, bucket lookup, or Storage control-plane call would be required from Compute.
