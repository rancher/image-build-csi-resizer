# image-build-csi-resizer

This repo builds hardened, statically-linked Go binaries from
[kubernetes-csi/external-resizer](https://github.com/kubernetes-csi/external-resizer) and packages them in a minimal
SLE BCI ([bci-nano](https://registry.suse.com/repositories/bci-bci-nano-16-0)) based image.

Binaries are compiled against [`rancher/hardened-build-base`](https://github.com/rancher/image-build-base),
using the Go native FIPS 140-3 cryptographic module snapshot `v1.26.0`.

## Images produced

- `rancher/hardened-csi-resizer` — CSI Resizer Sidecar

## Building locally

```sh
make build-image-build-image-csi-resizer    # build for the host architecture
make image-scan                             # run Trivy against the built image(s)
```

The upstream version is controlled by the [`TAG`](./TAG) file.
A `-buildYYYYMMDD` suffix (`BUILD_META`) is appended automatically and is required on
release tags.

## Automated updates

[Updatecli](./updatecli) keeps two things current via daily PRs:

- the upstream `external-resizer` version (`TAG`), and
- the `rancher/hardened-build-base` version (`Dockerfile` `GO_IMAGE`).

## CI

- **Build**: builds every image and runs a [Trivy](https://github.com/aquasecurity/trivy) scan
  (`CRITICAL,HIGH`) on each on every PR/push.
- **Release**: on a published GitHub release, builds multi-arch images and pushes them to
  the Rancher Prime registry (`<prime-registry>/rancher/hardened-*`).
