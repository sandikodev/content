---
title: "The Workaround Was Not the Fix: Investigating LiberNT Boot Media and Partition Sizing"
description: "The LiberNT guest reached 15.9 GiB after an offline resize, but the boot path and installer behavior that made it necessary still need upstream attention. Here is the evidence and the GitHub issue we are preparing."
date: 2026-11-30T13:05:00+07:00
author: "Sandikodev"
categories: ["DevOps", "Open Source"]
tags:
  [
    "libernt",
    "boot-manager",
    "uefi",
    "efi",
    "vhd",
    "winpe",
    "virtualbox",
    "bug-report",
    "mcp",
  ]
image: "/images/posts/architecture-evolution.png"
draft: false
---

In the [previous article](/libernt-virtualbox-mcp-disk-resize-workflow), a LiberNT guest was expanded from **1.9 GiB** to **15.9 GiB** using `awesome-virtualbox-mcp` as a read-only decision layer and Windows MCP as the execution layer. The VM booted successfully afterward.

That result solved the immediate problem. It did not answer a more interesting question:

> Why did a 16 GiB virtual disk need an offline host-side partition resize at all?

This article separates what was proven from what is still suspected, and turns the remaining uncertainty into an actionable upstream report.

---

## Recap: what the workaround did

The installed system was GPT-based:

```text
Disk: 16.0 GiB
P1: EFI system partition, 100 MiB
P2: Microsoft reserved partition, 16 MiB
P3: Basic data partition, 1.9 GiB, NTFS
```

The virtual disk was already 16 GiB. Partition 3 simply stopped at sector `4,192,255`, leaving about 14 GiB unallocated.

The successful repair was:

1. Back up the VDI.
2. Clone VDI to VHD.
3. Attach the VHD on the Windows host with elevated `diskpart`.
4. Extend partition 3 and NTFS.
5. Detach, verify GPT offline, clone back to VDI.
6. Swap the VM to the resized VDI.
7. Boot and verify.

That is a valid repair. It is not a normal user experience.

---

## Boot matrix: what actually happened

| Boot configuration | Observed result |
|---|---|
| ISO attached through USB storage path `//wsl.localhost/Ubuntu/...` | ISO marked `temp eject`; boot fell through to the installed disk |
| ISO attached as optical/DVD on AHCI port 1 | Tested as a bootable path |
| ISO attached as optical/DVD on IDE port 0 | Tested as a bootable path |
| Firmware temporarily switched to BIOS | WinPE installer environment reachable |
| Firmware restored to EFI | Installed LiberNT OS boots normally |
| WinPE GUI interaction | Unreliable; one accidental installer click caused a runaway setup process |

Two practical conclusions follow:

- The ISO should be treated as **optical media**, not USB storage, in this VirtualBox setup.
- EFI is required for the installed OS because the guest disk is GPT with an EFI system partition.

But those are operational conclusions, not root-cause proof. They tell us how to get the machine to boot; they do not tell us why the installed image ended up undersized or why the bootable path is fragile.

---

## What the ISO actually contains

Inspection of `LiberNT-clang-amd64-release-80f8bbea540.iso` showed a Windows PE-style installer:

```text
ISO 9660, bootable
Volume label: LiberNT

boot.wim
bootmgr
setup.exe
EFI/boot/bootx64.efi
EFI/LiberNT/Boot/winload.efi
```

WinPE setup reported:

```text
LiberNT is already installed on this computer
Upgrade: install this version and keep Files, settings and apps
Drive 0 Partition 3 - LiberNT 7-amd64-dev 20261128-80F8bbe
This version: LiberNT CIAA 7-amd64-dev 20261128-80F8bbe
```

So the ISO is not a simple live image that boots directly into the installed desktop. It is installer media that can detect an existing installation and offer an upgrade path.

That matters because LiberNT’s `INSTALL.md` says Setup can create, delete, format, shrink, and extend partitions, and PR #122 verified shrink/grow behavior against Windows 11. The question is therefore not “does LiberNT support resize?” It is why this detected-installation, upgrade-style path left the partition at 1.9 GiB and did not expose a supported in-guest step to extend it.

---

## Host context: this is not purely a LiberNT lab

The VirtualBox log contained evidence that the host was running Hyper-V underneath VirtualBox:

```text
Provider <string> = "HyperV"
NEM: WHvCapabilityCodeHypervisorPresent is TRUE
CPUM: Enabled fixed-range MTRRs and 16 (virtualized) variable-range MTRRs
```

This matters because LiberNT issue [#68](https://github.com/LiberNT/LiberNT/issues/68) documents a VirtualBox UEFI firmware crash on Hyper-V hosts involving exactly that 16-variable-MTRR condition. A maintainer also documented a mitigation using `VBoxInternal/CPUM/MtrrVarCountIsVirtual`.

That does **not** mean the LiberNT guest in this session failed the same way:

- the installed EFI OS booted successfully;
- the fragile path was the bootable installer ISO;
- the temporary BIOS boot was used only to reach WinPE for testing.

It does mean an upstream report must include the host virtualization context instead of blaming the guest OS. The most accurate framing is a combination of at least three layers: LiberNT installer behavior, bootable-media handling, and VirtualBox firmware behavior on this host.

---

## Hypotheses, ranked by evidence strength

```mermaid
flowchart TD
    S[Symptom: 16 GiB disk, 1.9 GiB system partition] --> H1[H1: upgrade-style path leaves partition undersized]
    S --> H2[H2: boot media path is fragile under VirtualBox/Hyper-V handling]
    S --> H3[H3: WinPE GUI input is unreliable in this guest]
    S --> H4[H4: VHD/VDI assumptions differ in boot manager setup]

    H1 --> E1[Strong: GPT evidence + successful offline extension]
    H2 --> E2[Strong: USB temp eject, optical path worked, NEM/MTRR log evidence]
    H3 --> E3[Medium: repeated input failures, OCR observation worked]
    H4 --> E4[Weak: VHD used only as host repair container]

    E1 --> Q[Need maintainer clarification]
    E2 --> Q
    E3 --> Q
    E4 --> Q
```

### H1 — The detected-installation path left the partition undersized

**Evidence: strong.**

The virtual disk was 16 GiB and partition 3 was 1.9 GiB. After only extending that partition and NTFS, the same installed OS booted normally. That strongly suggests the installed image itself was healthy; the partition boundary was the limiting factor.

**What is not proven:** whether this is intended behavior, a limitation of the CI image, or a bug in the installer flow.

### H2 — Boot media path handling is inconsistent

**Evidence: strong for the symptom, uncertain for the cause.**

USB-attached ISO media was marked `temp eject` and boot fell through to disk. Optical/DVD media worked better. EFI was needed for the installed GPT system, while BIOS firmware helped reach WinPE for testing. The log also shows the Hyper-V/NEM MTRR condition from issue #68.

**What is not proven:** whether LiberNT’s boot manager mishandles USB mass-storage boot, whether VirtualBox’s EFI implementation is the limiting factor, or whether both are involved.

### H3 — WinPE GUI input is unreliable in this guest

**Evidence: medium.**

Keyboard and mouse input through the virtual console frequently had no effect, and one accidental click started setup and drove CPU usage to about 100%. Screenshot/OCR observation remained reliable.

**What is not proven:** whether this is LiberNT-specific, WinPE-specific, VirtualBox-specific, or a host input-capture issue.

### H4 — VHD/VDI boot manager assumptions differ

**Evidence: weak.**

A VHD was used as an offline repair container because Windows `diskpart` can attach and extend VHDs cleanly. The final VM disk was converted back to VDI. This does **not** prove that LiberNT has a VHD boot-manager bug.

It only means the repair workflow depended on a format conversion. Issue [#572](https://github.com/LiberNT/LiberNT/issues/572) shows that virtual disk format and sector geometry can affect bootloader installation, but the exact failure reported there was not observed here.

---

## Proven vs unknown

| Statement | Status |
|---|---|
| The virtual disk was 16 GiB | Proven |
| Partition 3 was 1.9 GiB before the fix | Proven |
| The OS was on GPT partition 3 | Proven |
| EFI firmware was used for the installed OS | Proven in this setup |
| Extending partition 3 + NTFS fixed guest capacity | Proven |
| The ISO is WinPE-style installer media | Proven |
| USB ISO boot fell through to disk | Proven in this setup |
| The host was using Hyper-V/NEM with 16 virtualized MTRRs | Proven from `VBox.log` |
| LiberNT’s boot manager is definitively broken | Not proven |
| The installer is definitively at fault | Not proven |
| VHD boot support is definitively broken | Not proven |

This distinction is why the upstream report should be framed as an investigation request, not as an accusation.

---

## Why this belongs in the LiberNT issue tracker

A workaround that works for one operator is not documentation. If other LiberNT users install into larger virtual disks and still get a 1.9 GiB system partition, they will hit the same confusion. If the bootable ISO only works reliably through optical media or temporary BIOS boot, that should be documented or fixed.

The community needs three things:

1. **Expected behavior**: should the installer grow the system partition to fill the disk?
2. **Supported resize path**: if not, what is the recommended in-guest tool or procedure?
3. **Boot media guidance**: which firmware and attachment types are officially supported for the installer ISO?

Before opening a new issue, I reviewed several existing reports so the new one adds evidence rather than duplicating them:

- [#591](https://github.com/LiberNT/LiberNT/issues/591) — UEFI ISO boot failures on real hardware; a maintainer noted that the boot store and `winload.efi` were added to the ISO tree from 2026-11-25 onward. This case uses a 20261128 build and VirtualBox, so it may be distinct.
- [#717](https://github.com/LiberNT/LiberNT/issues/717) — second-stage boot problems when starting from USB while CD/Ventoy paths behaved differently. This is the closest match to the USB-versus-optical observation here.
- [#68](https://github.com/LiberNT/LiberNT/issues/68) — UEFI boot black screen on VirtualBox, linked to Hyper-V/MTRR behavior. This session shares the host condition but not the same observed failure.
- [#572](https://github.com/LiberNT/LiberNT/issues/572) — VHDX vs VHD bootloader failure on a BIOS Hyper-V VM. Relevant to media-format sensitivity, but not the same error.
- [#678](https://github.com/LiberNT/LiberNT/issues/678) — installer partition-selection feature request. Related to upgrade-only behavior, but not to the sizing result.
- [PR #122](https://github.com/LiberNT/LiberNT/pull/122) — verified NTFS shrink and grow, so the report asks about this specific upgrade-style path instead of claiming resize support is absent.

---

## Draft issue body

The following is the issue text published as [LiberNT issue #1083](https://github.com/LiberNT/LiberNT/issues/1083). It is preserved here so the evidence trail stays readable even if the issue thread grows.

````markdown
# Title

Installed system partition is 1.9 GiB on a 16 GiB GPT disk after upgrade-style setup; ISO boot path needs workarounds in VirtualBox on a Hyper-V host

# Body

## Summary

When running LiberNT in VirtualBox 7.2.22 with a 16 GiB GPT virtual disk, the installed guest reported only a 1.9 GiB NTFS system partition. The virtual disk capacity was correct, but the installed partition did not use the available space. Booting the installer ISO also required optical/DVD attachment and, for WinPE testing, a temporary switch from EFI to BIOS firmware. The installed OS itself booted normally after the partition was extended offline.

I am reporting this as an investigation request rather than asserting a single root cause. The workaround succeeded, but it may be compensating for an installer sizing issue, boot-media handling issue, a VirtualBox-on-Hyper-V firmware issue, or a combination of these.

## Environment

- Architecture: amd64
- Build type: release, clang
- Build shown by setup: `LiberNT CIAA 7-amd64-dev 20261128-80f8bbe`
- Build identifier from the ISO name: `LiberNT-clang-amd64-release-80f8bbea540.iso`
- Host: Windows 11, VirtualBox 7.2.22r175245
- Host virtualization: Hyper-V is active; `VBox.log` contains `Provider = "HyperV"`, `NEM:` lines, and `CPUM: Enabled fixed-range MTRRs and 16 (virtualized) variable-range MTRRs`
- VM: `LiberNT`, firmware EFI, Secure Boot off, no snapshots
- Virtual disk: `LiberNT.vdi`, 16384 MB, GPT
- Storage controller: AHCI port 0 for the installed disk

## Expected behavior

1. `INSTALL.md` says Setup can create, delete, format, shrink, and extend partitions. On a 16 GiB target disk, I expected the installed system partition to use the disk, or the documented reason for keeping it at 1.9 GiB to be visible.
2. The bootable ISO should boot through a documented, supported firmware and attachment path.
3. After installation, a 16 GiB virtual disk should not leave roughly 14 GiB unallocated without explanation.

I am not claiming that LiberNT Setup cannot resize partitions in general. PR #122 verified shrink/grow behavior on LiberNT against Windows 11. This report asks why that capability did not produce a full-disk partition in this detected-installation path.

## Actual behavior

Before the fix, the disk layout was:

```text
Disk: 33554432 sectors, 16.0 GiB
P1: 2048    - 206847   100.0 MiB  EF00  EFI system partition
P2: 206848  - 239615   16.0 MiB   0C01  Microsoft reserved
P3: 239616  - 4192255  1.9 GiB    0700  Basic data partition
```

The installed OS was on partition 3. WinPE setup identified it as:

```text
Drive 0 Partition 3 - LiberNT 7-amd64-dev 20261128-80F8bbe
```

The ISO contained Windows PE-style installer media:

```text
boot.wim
bootmgr
setup.exe
EFI/boot/bootx64.efi
EFI/LiberNT/Boot/winload.efi
```

Boot observations:

- ISO attached through a USB-storage path was marked `temp eject`; boot fell through to the installed disk.
- ISO attached as optical/DVD media was reachable.
- A temporary BIOS firmware boot reached the WinPE installer environment.
- Restoring EFI firmware preserved the installed OS boot path.
- GUI input inside WinPE was unreliable; one accidental installer click caused a runaway setup process and the VM was powered off without applying an install.

The VirtualBox log evidence overlaps with the Hyper-V/MTRR issue described in #68. I am not claiming that this is the same failure: the installed EFI OS booted successfully here, while the boot ISO path was the fragile part. I include the log details because they may explain part of the boot behavior.

Documentation note: `INSTALL.md` states that Setup can create, delete, format, shrink, and extend partitions, and PR #122 verified shrink/grow behavior. The WinPE run here detected an existing installation and offered only the upgrade-style path on the 1.9 GiB partition. I did not find a supported in-guest step in that path to extend it into the remaining free space, so I used the offline host-side method described below.

## Workaround used

No guest credentials were passed in command-line arguments. No snapshot or installer change was applied.

1. Backed up the VDI.
2. Cloned VDI to VHD with `VBoxManage clonehd`.
3. Attached the VHD on the Windows host with elevated `diskpart`.
4. Ran `select disk`, `select partition 3`, `extend`.
5. Verified partition and NTFS sizes, detached the VHD.
6. Verified GPT offline with `gdisk`.
7. Cloned the VHD back to VDI and swapped the VM to it.
8. Booted the installed OS successfully.

After the workaround:

```text
P3: 239616 - 33554398, 15.9 GiB
NTFS volume: 17057167360 bytes
```

The same installed system booted to the desktop afterward.

## Questions for maintainers

1. Is a 1.9 GiB system partition expected when installing to a larger disk?
2. Given that Setup documents shrink/extend support, why did this upgrade-style path leave roughly 14 GiB unallocated?
3. Is there a supported in-guest extend step for an already installed system on GPT/NTFS?
4. Which ISO boot paths are supported in VirtualBox: USB storage, optical/DVD, EFI, BIOS, or a subset?
5. Is `EFI/LiberNT/Boot/winload.efi` intended to be the normal EFI boot entry for this ISO?
6. Are there known WinPE input issues under VirtualBox that should be documented?
7. Does LiberNT distinguish between VHD and VDI boot layouts, or is the format irrelevant to the boot manager?

## Related issues reviewed

- #591 — ISO bootcd installer image fails to boot properly in UEFI mode on real hardware. A maintainer noted that the UEFI boot store and `winload.efi` were added to the ISO tree in builds from 2026-11-25 onward. This report uses a 20261128 build and VirtualBox rather than a real-hardware USB writer, so it may be distinct.
- #717 — Boot hang/freeze/loop with a second-stage issue when booting the ISO from USB, while CD/Ventoy paths behaved differently. This is the closest match to the USB-versus-optical observation here, though on different hardware/hypervisors.
- #68 — UEFI boot mode not supported on VirtualBox. It documents a VirtualBox firmware MTRR crash on Hyper-V hosts and the `VBoxInternal/CPUM/MtrrVarCountIsVirtual` workaround. The VM log here shows the same Hyper-V/NEM and 16-variable-MTRR environment, but the installed EFI OS booted successfully, so this report does not duplicate the black-screen case.
- #572 — Setup from bootcd on BIOS fails at "Installing the bootloader" on a VHDX target, works on VHD. It confirms that virtual disk format and sector geometry can affect bootloader installation. This report used VDI/VHD conversions only for offline repair and did not observe that exact setup error.
- #678 — Feature request to let the Windows-hosted installer select an existing partition. It is related to the upgrade-only behavior seen in WinPE setup, but this report is about partition sizing and boot media rather than partition selection UI.
- PR #122 — Verified NTFS shrink and grow inside LiberNT against Windows 11. This is why the report asks about the specific upgrade-style path rather than claiming that resize support is absent.
- PR #784 — Current live media carries `boot.wim` and behaves like Windows PE, matching the ISO structure observed here.

## Evidence notes

The resize result was verified offline with `gdisk` and in Windows with `Get-Partition` / `Get-Volume`. The VM booted successfully after the swap. The original VDI and temporary repair files were retained during verification and removed only afterward at the operator's request.

I can provide additional logs, raw GPT dumps, or a minimal reproduction ISO/disk set if useful.
````

---

## What happens next

[Issue #1083](https://github.com/LiberNT/LiberNT/issues/1083) is intentionally written to invite clarification rather than force a diagnosis. If maintainers confirm that installer sizing is expected, the right outcome is documentation. If it is not expected, the 1.9 GiB boundary becomes a concrete bug report with exact sector numbers and a verified workaround.

If they point to issue #68 instead, that is also useful: it means the boot-media symptoms should be treated as a VirtualBox-on-Hyper-V interaction, and the LiberNT-specific question becomes narrower.

Either way, the community gains something useful:

- a clear expected-behavior answer,
- a supported resize path, or
- a confirmed bug with reproducible evidence.

That is better than leaving the next user to discover the same 14 GiB of unallocated space by accident.

## Related reading

- [Resizing LiberNT in VirtualBox with Two MCPs](/libernt-virtualbox-mcp-disk-resize-workflow)
- [`awesome-virtualbox-mcp`](https://github.com/sandikodev/awesome-virtualbox-mcp)
- [LiberNT repository](https://github.com/LiberNT/LiberNT)
