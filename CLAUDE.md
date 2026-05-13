# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Container image build pipeline for the [Alps supercomputer](https://www.cscs.ch/computers/alps) at CSCS. It extends NVIDIA NGC base images with a custom HPC networking stack compiled for the HPE Slingshot/CXI interconnect, replacing the generic HPC-X components that ship inside NGC containers.

The pipeline runs on CSCS GitLab CI (`ci-pipelines/build-alps-extended-images.yaml`) and cannot be run locally in full — the build and test jobs require CSCS compute infrastructure (Kubernetes runners, Slurm clusters, JFrog registry access). Local work is limited to editing Containerfiles, scripts, and configs, then pushing to trigger CI.

## Building images manually

The only supported local build path is for app images using `podman`:

```bash
# Example: build the vLLM app image (see build-vllm.sh for full context)
podman build \
    --build-arg "BASE_IMAGE=ghcr.io/eth-cscs/alps-extended-images/ngc-pytorch:26.02-py3-alps5-dev" \
    --build-arg "VLLM_VERSION=0.20.1" \
    --file Alps-Images/apps/vllm/Containerfile \
    .
```

For the vLLM image specifically, `build-vllm.sh` wraps this and can be submitted as a Slurm batch job on the cluster.

## Repository structure and architecture

### Two-layer image system

**Base images** (`Alps-Images/NGC/`) extend NGC containers by running `install-alps-hpc-stack.sh` inside the build. Each NGC variant gets its own directory (e.g. `NGC/pytorch-26.02-py3/`) containing:
- `profile.env` — declares `REMOVE_HPCX_DIRS` (which HPC-X plugin dirs to strip before installing the Alps stack) and optionally `NVCR_PREFIX` for non-standard NGC repo paths
- `hooks.d/*.sh` — optional scripts that run as the final build step (e.g. `physicsnemo-25.11/hooks.d/10-entrypoint-exec.sh`)

All base images share a single `Containerfile.ngc-alps` that calls `install-alps-hpc-stack.sh` and installs runtime env files.

**App images** (`Alps-Images/apps/`) each have their own `Containerfile` and `profile.env` declaring their base image (e.g. `BASE_IMAGE=ngc-pytorch:26.02-py3`). The CI resolves this to the canonical content-hashed ref of the corresponding base image at build time.

### Content-hash based caching

`ci-pipelines/helpers/meta.sh` is central to how CI decides what to rebuild. It computes a 16-char SHA256 of the relevant source files for each image (Containerfile, common scripts, patches dir, variant dir) and bakes that hash into the image tag (the "canonical" ref). If the hash hasn't changed, the image already exists in the registry and the build job is skipped (`CSCS_REBUILD_POLICY: if-not-exists`).

Tag lifecycle per image:
1. **Canonical** (`<name>:<tag>-<16char-hash>`) — content-addressed, immutable, skipped if exists
2. **Test** (`<name>:<tag>-<commit-sha>`) — copied from canonical; used by test jobs (commit SHA is known at pipeline config time; hash is not)
3. **Stable** (`<name>:<tag>`) — promoted from canonical after all tests pass, on the default branch only

### HPC stack build (`Alps-Images/common/install-alps-hpc-stack.sh`)

Builds and installs these in order: XPMEM → GDRCopy → CXI bits (Cassini headers + libCXI) → libfabric → NCCL → UCX → UCC → OpenMPI 5 → aws-ofi-nccl → NVSHMEM (+ nvshmem4py Python bindings) → NCCL tests → OSU micro-benchmarks → cleanup.

All components are compiled for CUDA SM90/SM90a (NVIDIA Hopper/GH200). UCX and OpenMPI install under `/opt/hpcx/` to coexist with the original HPC-X tree structure; other components install to `/usr`.

### Patches

`Alps-Images/patches/` holds `git apply`-compatible patches for upstream bugs:
- `libfabric/` — CXI provider network namespace support
- `nccl/` — net.cc fixes for specific versions
- `aws-ofi-nccl/` — endpoint memory registration fixes
- `nvshmem/` — Python requirements fixes

Patches are referenced by filename in the Containerfile ARGs (`LIBFABRIC_PATCH`, `NCCL_PATCH`, etc.) and applied via the `apply_patch_if_set` helper in `install-alps-hpc-stack.sh`. A blank ARG means no patch is applied.

### Runtime environment

`Alps-Images/common/alps-runtime.env` is sourced at container startup via `/etc/profile.d/99-alps-env.sh`. It uses a `defvar` helper that sets variables only if unset, so users can override any setting from outside the container. Key defaults: `NCCL_NET=AWS Libfabric`, `FI_PROVIDER=cxi`, `NVSHMEM_REMOTE_TRANSPORT=libfabric`.

## Adding a new NGC base image variant

1. Create `Alps-Images/NGC/<ngc-name>-<ngc-tag>/profile.env` declaring `REMOVE_HPCX_DIRS`
2. Add the variant to the `.alps_base_images_matrix` anchor in `ci-pipelines/build-alps-extended-images.yaml`
3. Update all matrix-consuming jobs' `needs:` if needed (test and publish jobs inherit via anchors automatically)

## Adding a new app image

1. Create `Alps-Images/apps/<name>/Containerfile` and `profile.env` (with `BASE_IMAGE=ngc-<name>:<tag>`)
2. Optionally add `Alps-Images/apps/<name>/tests/` with test scripts
3. Add to `.alps_app_images_matrix` in the CI pipeline YAML
4. Add test jobs to the pipeline and list them in `publish-gate`'s `needs:`

## CI registries

- Internal (JFrog): `jfrog.svc.cscs.ch/docker-group-csstaff/alps-images/`
- Public (GHCR): `ghcr.io/eth-cscs/alps-extended-images/`

NGC images are pulled through a JFrog proxy (`jfrog.svc.cscs.ch/nvcr/`) to avoid NGC rate limits. Python packages use `jfrog.svc.cscs.ch/artifactory/api/pypi/pypi-remote/simple` as a PyPI proxy.
