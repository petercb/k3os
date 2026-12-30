# AGENTS.md

Guidance for AI coding agents (Claude Code, Kiro, Cursor, Copilot, etc.) working in this repository.

## What this repo is

k3OS is a minimal, immutable Linux distribution that boots straight into [k3s](https://k3s.io). This is a hard fork of the discontinued Rancher project, maintained by `petercb`; images are published to `ghcr.io/petercb/k3os`. It targets amd64 and arm64 (including Raspberry Pi 4) on bare metal, VMs and clouds (AWS, GCP, Hetzner, OpenStack, Proxmox).

**This repo is the final assembly step only.** Its components come from other repos and are pulled in at build time (pinned in `scripts/version`):

| Component | Source | Pinned by |
|-----------|--------|-----------|
| Kernel, modules (image `ghcr.io/petercb/k3os-kernel`) | [petercb/k3os-kernel](https://github.com/petercb/k3os-kernel) | `KERNEL_VERSION` |
| `k3os` CLI/init binary | [petercb/k3os-bin](https://github.com/petercb/k3os-bin) | `K3OS_BIN_VERSION` |
| Alpine userspace tarball | [petercb/k3os-base](https://github.com/petercb/k3os-base) | `BASE_VERSION` |
| k3s | rancher/k3s release | derived from the git tag |

Changes to kernel config, the Go binary, or the base userspace belong in those repos; here you bump versions (defaults live in the `echo "... ${VAR=default}"` lines of `scripts/version`) and edit the overlay, installer, boot configs and Dockerfile.

## Commands

Only Docker (BuildKit) is needed on the host; nothing is compiled locally.

```bash
scripts/version              # print computed version/tag info (sourced by the other scripts)
scripts/build                # build the `image` target -> ghcr.io/petercb/k3os:<tag>
scripts/test                 # container-structure-test against that image (cst/k3os.yaml)
scripts/package              # build `output` target, extract ISO/initrd/kernel/rootfs to dist/
scripts/run-qemu [args]      # boot dist/ artifacts in QEMU (default: k3os.mode=live k3os.password=rancher)
pre-commit run --all-files   # shellcheck, yamllint, codespell, circleci validate, whitespace hooks
```

- Set `ARCH=amd64|arm64` to override the host arch. Exit QEMU with `Ctrl+a c`, then `q`.
- There is no single-test runner: `cst/k3os.yaml` is a small file/command-existence suite. The real end-to-end test is the CI QEMU install, which you can reproduce locally after `scripts/package`:
  `scripts/run-qemu k3os.mode=install k3os.install.silent k3os.install.device=/dev/vda k3os.install.power_off=true`
- `scripts/test` and `run-qemu` need `container-structure-test` / `qemu-system-*` respectively; QEMU uses KVM if `/dev/kvm` is writable, else TCG.

## Architecture

`Dockerfile` is the whole build system (multi-stage, per-arch via `TARGETARCH`):

1. `k3s` — installs k3s into `/output` via the upstream install script
2. `rootfs` — unpacks the k3os-base userspace, layers `overlay/` and `install.sh` on top, seds `%VERSION%`/`%ARCH%` into `lib/os-release`, and makes `rootfs.squashfs`
3. `bin` — takes the k3os-bin binary and **appends `_sqmagic_` + the rootfs squashfs to it**; the `k3os` executable is therefore self-contained and is also PID 1 (`/sbin/init` -> `k3os`)
4. `kernel` — starts from the k3os-kernel image, installs firmware/microcode, builds the initrd with dracut (embedding the k3os binary), and squashes kernel modules plus a *selective* firmware set (from `/boot/firmware-list.txt` in the kernel image)
5. `package` — lays out `/k3os/system/{k3s,k3os,kernel}/<version>` with `current` symlinks
6. `output` — builds the ISO (grub-mkrescue; all arches), the RPi4 disk image (arm64 only), the rootfs tarball, and checksums
7. `image` — `FROM scratch` image with just `/k3os/system`; this is what `scripts/build`/`scripts/test` use and what CI pushes

Runtime layout, boot modes (`live`, `disk`, `install`, `local`, `shell`), cloud-config keys and the immutable-rootfs design are documented in `README.md`; read it rather than re-deriving.

### Where things live

- `overlay/` mirrors the target filesystem 1:1 and is copied into the rootfs. `overlay/init` and `overlay/libexec/k3os/` hold the boot scripts (`bootstrap`, `boot`, `mode`, `mode-*`, `functions`). Init system is OpenRC (`overlay/etc/init.d`, `conf.d`).
- `install.sh` — installer run on the target machine (shipped as `libexec/k3os/install` and `k3os-install.sh`).
- `iso-files/` — `grub.cfg`, `rpi-live-grub.cfg`, default `config.yaml` baked into media.
- `package/packer/<provider>/` — Packer templates for cloud images.
- `examples/system-upgrade-plans/` — Kubernetes System Upgrade Controller plans.
- `dist/` and `build/` are generated output (see `.gitignore`).

## Conventions

- Build/scripts are bash with strict mode (`set -eu`/`-euxo pipefail`); runtime scripts in `overlay/` run under busybox ash, so avoid bashisms there. shellcheck runs at `--severity=warning`.
- Version comes from git: tag `vX.Y.Z` maps to k3s `v1.Y.Z+k3sN` (see `scripts/version`). Untagged builds are `<last-tag><branch>[-dirty]`.
- Architecture is always explicit: artifacts and tags are suffixed `-amd64` / `-arm64`.
- Commits follow Conventional Commits (`feat:`, `fix:`, `chore:`, `test:`).
- yamllint uses the relaxed preset; codespell is enforced.

## CI (CircleCI, `.circleci/config.yml`)

Per arch (amd64 `large`, arm64 `arm.large`): `scripts/build` -> `scripts/test` -> `scripts/package` -> QEMU install test (10 min timeout). Workflows: `continuous` (RC build, no push), `publish` (push `<branch>-<arch>` images on master), `release` (tags `v*`: push images, upload `dist/*` to the GitHub release, assemble multi-arch manifest). Validate config changes with `circleci config validate` (also a pre-commit hook).
