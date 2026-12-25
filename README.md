# xcpng-riscv64-rpms

Experimental riscv64 RPMs of the XCP-ng toolstack (Xen and xapi) for an AlmaLinux 10 Kitten
dom0. They are what the RISC-V dom0 in our QEMU test environment, and on a SpacemiT K3 board, is built from.

**This is not an XCP-ng release.** The packages are built from development
branches, and tested only in QEMU (TCG) and, since round 23, on one SpacemiT K3 board. Use them to reproduce or work on XCP-ng on RISC-V,
not to run anything you care about.

> **Known problem:** in rounds 23 to 28, 32 to 34 and 36 to 41, a dom0 that boots the `kernel-xcpng-riscv64` package can't manage VMs: `xenstored` and `xl` fail. Use round 43 or later, where the kernel has the missing fix. We booted rounds 23 and 41 in QEMU and saw the failure; for the others we only read the kernel. `kernel-xcpng-riscv64` doesn't support the SpacemiT K3. That board needs `kernel-xcpng-riscv64-k3`, which rounds 44 and later have.

## What is in a release

Each release is one tarball, named after the build round, holding:

- `rpms/`: the binary RPMs, with dnf metadata (`repodata/`)
- `srpms/`: the source RPMs they were built from
- `MANIFEST.tsv`: name, version-release, arch and licence of each binary RPM
- `SHA256SUMS`: checksums of every RPM

Round 28 has 44 binary RPMs: Xen 4.23 for RISC-V (hypervisor, tools, dom0 libraries, OCaml
bindings), a dom0 kernel (`kernel-xcpng-riscv64`, Linux 6.18 with Xen support, which Kitten's
own kernel lacks), the xapi toolstack (xapi, xe, xenopsd, xcp-networkd, xcp-rrdd and the rest), `qemu`
(only as the Xen PV backend behind a VM's graphical console in XO), and `busybox`, `vncterm`,
`xcp-featured`, `xcp-python-libs`, `xxhash`, `yajl`, `libempserver`, `jemalloc` and `dhcp-client` (with
`dhcp-common`), which Kitten has no riscv64 build of. Each release's notes say what changed since the previous round and what ran.

## Using them

```bash
gh release download round-28 -R gounthar/xcpng-riscv64-rpms
sha256sum -c xcpng-riscv64-rpms-round-28.tar.sha256
tar -xf xcpng-riscv64-rpms-round-28.tar
cd xcpng-riscv64-rpms-round-28 && sha256sum -c SHA256SUMS
```

As a remote dnf repository, from round 38 on: the binary RPMs of each round are also attached to its release one by one, and GitHub Pages serves their metadata, so dnf can install straight from here.

```bash
curl -fsSL -o /etc/yum.repos.d/xcpng-riscv64.repo https://gounthar.github.io/xcpng-riscv64-rpms/xcpng-riscv64.repo
dnf install xapi-core xapi-xe xenopsd-xc xen-tools
```

To update a host from round 43 or earlier, read the notes of round 47 first: some hosts need two commands instead of `dnf upgrade`.

That repo file follows the newest round (`latest/`). To stay on one round, use `https://gounthar.github.io/xcpng-riscv64-rpms/round-39/` as `baseurl` instead.

Rounds 44 to 46 are unsigned test builds: they are only on their release pages, and `latest/` went from round 43 to round 47.

Since round 39 the RPMs and the metadata are signed, and the repo file turns both checks on (`gpgcheck=1`, `repo_gpgcheck=1`). dnf asks you to accept the key the first time: its fingerprint is `B76D A1F3 D0E1 5846 A2F2 CEAB 5F62 3D9E BAD8 9151`. If you downloaded the repo file before that, it still has `gpgcheck=0`: download it again. If you had set `baseurl` to one round, set it again afterwards: the new file points at `latest/`. Rounds 38 and older are unsigned, so dnf refuses them with these settings. The RPMs inside the release tarballs are unsigned too, except in round 47 and later.

On a SpacemiT K3 dom0, `dnf repoquery` listed round 38's 63 packages and `dnf reinstall --downloadonly vmss` fetched its RPM from the release. Round 39 was installed there with `dnf upgrade` and both checks on (see the round 39 notes); a clean install has not been run.

As a local dnf repository, on a riscv64 Kitten system or in a Kitten root:

```bash
dnf --repofrompath=xcpng-rv,file://$PWD/rpms --setopt=xcpng-rv.gpgcheck=0 \
    --enablerepo=xcpng-rv install xapi-core xapi-xe xenopsd-xc xen-tools
```

Add `qemu` to that list for the graphical console, and `kernel-xcpng-riscv64` for the dom0 kernel (it installs into `/boot` but adds no boot entry). Run against the round 16 repository with `upgrade` in place of `install`, the same command took a round 14 system to round 16. No `dnf upgrade` to round 17 or 18 has been run: the round 17 Xen packages and the kernel were only applied with `rpm -Uvh` to a copy of the lab's dom0 image. Since round 18, `/boot/xen.uimg` and `/boot/vmlinuz-xcpng` are stable names for a U-Boot boot script; the script itself comes from the dom0 image build, not from an RPM. In a riscv64 Kitten container holding round 19's packages, `dnf upgrade` from the round 20 repository ran; on a booted dom0 it has not (see the round 20 notes).

These RPMs are one input to the dom0 image of our QEMU test environment, not all of it. The
image builder, `build-rootfs-rpm.sh` in
[baptleduc/hypervisor-dev](https://github.com/baptleduc/hypervisor-dev/tree/xapi-riscv/docker/riscv/kitten-dom0/rpm),
branch `xapi-riscv`, also needs a payload of RISC-V-specific files (hotplug scripts, a storage
driver, the guest kernel) built from the Xen and xen-api trees. So this repository alone does
not give you a dom0.

Our test dom0 runs round 13's xapi packages and `qemu`, installed with dnf, on Xen packages from
an earlier build (`9ede04b70e`). A dom0 image built only from round 14's RPMs has also run a guest (see the round 14 notes).
Round 17's Xen and kernel packages, installed into a copy of the test dom0, booted it and ran a
guest, with QEMU loading Xen and the kernel from copies of `/boot` (see the round 17 notes).
Round 18's Xen uImage booted a GPT copy of the test dom0 from stock U-Boot under QEMU (see the round 18 notes). Round 19's Xen booted the same kind of image without the boot script deleting the PCI host bridge (see the round 19 notes). A dom0 image built fresh from round 20's RPMs booted under QEMU with no failed units (see the round 20 notes). A dom0 image built fresh from round 23's RPMs by `scripts/build-kitten-dom0.sh` in [gounthar/xcpng-riscv64-stack](https://github.com/gounthar/xcpng-riscv64-stack) booted on a SpacemiT K3 with xapi, chrony and XO Lite up (see the round 23 notes). One built from round 24's RPMs booted there too, with the toolstack's `/tool` domids set to the control domain and an `xl create`d guest up (see the round 24 notes). Round 25's did as well, with root's ssh key set at build time and a guest's `phy:` disk attached under `xl` (see the round 25 notes). Round 26's booted too, and under `xl` a guest with a device model started without overriding QEMU's path (see the round 26 notes). Round 27's booted with the packaged Xen rebased onto the K3 fixes, and a VM started through XAPI got its graphical console's frontend and backend connected (see the round 27 notes). Round 28's also imported an XVA exported from an x86_64 XCP-ng host, and its toolstack guests kept Zicboz (see the round 28 notes).

## How they were built

With the [meta-xcpng](https://github.com/xcp-ng/meta-xcpng) BitBake layer (branch
`ydi/meta-xcpng`, plus the riscv64 changes on
[gounthar/meta-xcpng `riscv64/meta-xcpng`](https://github.com/gounthar/meta-xcpng/tree/riscv64/meta-xcpng)), inside a riscv64 AlmaLinux Kitten container, under
qemu-user on an x86_64 host up to round 22, natively on a SpacemiT K1 board from round 23. There is no cross-compilation.

| Package | Source |
|---|---|
| `xen-*` | [Baptiste Le Duc's Xen tree](https://gitlab.com/xen-project/people/baptleduc/xen), branch `xapi/investigation`, plus RISC-V fixes; rounds 17 and 18 at `d10435186e` ([gounthar/xen `riscv/7-sstc-wake`](https://gitlab.com/gounthar/xen/-/tree/riscv/7-sstc-wake), merge requests !4 to !7); rounds 19 and 20 at `8fcce53948` ([gounthar/xen `riscv/8-dom0-skip-pci`](https://gitlab.com/gounthar/xen/-/tree/riscv/8-dom0-skip-pci), `d10435186e` plus the dom0 PCI skip); round 23 is Xen 4.23 at `a9d2047c8e` ([gounthar/xen `k3/tools-isa`](https://gitlab.com/gounthar/xen/-/tree/k3/tools-isa), upstream staging plus RISC-V fixes); round 24 at `c25fc963fa` ([gounthar/xen `k3/tools-owner-domid`](https://gitlab.com/gounthar/xen/-/tree/k3/tools-owner-domid), `a9d2047c8e` plus two toolstack fixes for a control domain that is not domain 0); round 25 at `fffc9a256c` ([gounthar/xen `k3/tools-backend-domid`](https://gitlab.com/gounthar/xen/-/tree/k3/tools-backend-domid), `c25fc963fa` plus libxl device backends in the toolstack's own domain and the Zicbom block size for guests); round 26 at `339f50689e` ([gounthar/xen `k3/tools-dm-domid`](https://gitlab.com/gounthar/xen/-/tree/k3/tools-dm-domid), `fffc9a256c` plus libxl watching QEMU's state under the toolstack's own domain), built with `--with-system-qemu`; round 27 at `cd9a25c553` ([gounthar/xen `k3/tools-r27`](https://gitlab.com/gounthar/xen/-/tree/k3/tools-r27), the same package commits rebased onto the K3 fixes in `merge/k3-next` `4d8f4fb8e9`); round 28 at `c14f93aa8d` ([gounthar/xen `k3/tools-r28`](https://gitlab.com/gounthar/xen/-/tree/k3/tools-r28), the same commits on `d91a8641cd`, plus the Zicboz block size for toolstack guests) |
| `kernel-xcpng-riscv64` | [gounthar/linux-xen-riscv](https://github.com/gounthar/linux-xen-riscv), branch `dom0/all-fixes-20261007`, at `e42e2d799`; from round 26 with the sip read-and-write fix as a patch |
| `xapi-*`, `xenopsd*`, `xcp-*` | [baptleduc/xen-api](https://github.com/baptleduc/xen-api), branch `riscv`, plus RISC-V fixes; rounds 13 to 28 at `245b33a319`, which predates the XSA-489, XSA-529 and XSA-530 fixes; round 25 carries those as patches, and round 26 adds the six later upstream security commits round 25 lacked (see the round 26 notes) ([gounthar/xen-api `riscv64-rpms-round-13`](https://github.com/gounthar/xen-api/tree/riscv64-rpms-round-13)) |
| `qemu` | XCP-ng's QEMU 10.1.0 ([xcp-ng-rpms/qemu](https://github.com/xcp-ng-rpms/qemu), branch `jvr/9-arm`), with two patches for a riscv64 host, plus from round 25 one that registers its PV backends under QEMU's own domid |
| `yajl`, `xxhash`, `busybox`, `dhcp-*`, `jemalloc` (from round 28) | the AlmaLinux Kitten and EPEL 10 source RPMs, rebuilt unchanged or nearly |
| `vncterm`, `xcp-featured`, `xcp-python-libs`, `xcp-ng-release`, `libempserver` | [xcp-ng-rpms](https://github.com/xcp-ng-rpms) and XCP-ng's own repositories, with riscv64 fixes |

The exact sources, patches and spec files are in the source RPMs.

## Licences

Each package keeps its own licence, listed in `MANIFEST.tsv` and in the RPM header. This
repository's own text is under CC-BY-4.0.
