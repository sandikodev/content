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

Bootable ISO does not boot when an installed VHD is also attached, even with boot priority set

# Body

## Summary

I installed LiberNT into a small (~2 GB) VHD initially, only to test the installer ISO with the smallest practical VM specification. That installation completed normally. I then raised the VM resources step by step — CPU, VRAM, processor count, RAM, and finally the disk size up to 16 GB — to find a stable minimal configuration.

After the disk was enlarged, Disk Management inside the installed LiberNT sees the 16 GB disk correctly, but the volume that contains the OS is still about 2 GB. The virtual disk grew; the system volume did not, so it needs to be stretched.

My intended next step was to stretch that volume from a bootable recovery environment, the same way I would with a mainstream Windows or Linux system using recovery/WinPE media. This is where the actual problem starts: when the installed VHD and the LiberNT bootable ISO are both attached to the VM, the machine will not boot from the ISO, even after I set the ISO as the boot device. I do not know the cause.

As a workaround I extended the VHD from the Windows host with `diskpart`. The same installed system then booted normally with a ~15.9 GiB volume. That confirms the OS and its partition were healthy and could be extended, but it does not solve the bootable-media problem. Booting into the LiberNT bootable environment is the issue I want to raise here, not the resize itself.

## Chronology

1. Created a VM with a ~2 GB VHD and installed LiberNT from the ISO. The goal was only to test the installer with minimal specs, and the install succeeded.
2. Gradually increased CPU, VRAM, processor count, RAM, and the virtual disk size, ending at a 16 GB disk, to reach a stable minimal configuration.
3. Booted the installed system and checked Disk Management: the disk is 16 GB, but the OS volume is still ~2 GB. It needs to be stretched.
4. To stretch a system volume, I expected to boot from a bootable/recovery environment, as is common with Windows and Linux recovery or WinPE media.
5. Attached the LiberNT bootable ISO while the installed VHD remained attached, and set the ISO as the first boot device. The VM still did not boot into the bootable ISO. Changing boot priority did not help.
6. Workaround: on the Windows host running VirtualBox, I attached the VHD with elevated `diskpart`, extended the partition and NTFS volume, detached it, and booted the VM again. The OS booted normally at ~15.9 GiB.

## Expected behavior

With the installed VHD and the LiberNT bootable ISO both attached, selecting the ISO as the boot device should boot into the LiberNT bootable/recovery environment, where the system volume can be extended. I would also like to know the supported way to extend the system volume after an installed VHD has been enlarged.

## Actual behavior

The VM continues to boot into the installed system instead of the bootable ISO. Setting the ISO as the first boot device does not change this. I could only complete the volume stretch from the Windows host with `diskpart`, not from the bootable environment I expected to use.

Layout evidence before and after the workaround:

```text
Before:
Disk: 33554432 sectors, 16.0 GiB, GPT
P1: 2048    - 206847   100.0 MiB  EF00  EFI system partition
P2: 206848  - 239615   16.0 MiB   0C01  Microsoft reserved
P3: 239616  - 4192255  1.9 GiB    0700  Basic data partition (OS volume)

After the host-side extend:
P3: 239616  - 33554398  15.9 GiB
NTFS volume: 17057167360 bytes
```

The installed system booted normally after the extend. No installer or snapshot change was applied, and no guest credentials were passed in command-line arguments.

## Questions for maintainers

1. Why does the bootable ISO not boot when the installed VHD is also attached, even with boot priority set to the ISO?
2. Which attachment path and firmware combination is supported for booting the ISO on a VM that already has an installed disk (USB storage, optical/DVD, EFI, BIOS, or a subset)?
3. What is the supported way to extend the system volume after enlarging an installed VHD — from the bootable/WinPE environment, or in-guest?
4. Is `EFI/LiberNT/Boot/winload.efi` the intended EFI boot entry for this ISO?
5. Does LiberNT treat VHD and VDI boot layouts differently, or is the disk format irrelevant to the boot path?

## Environment notes

- Architecture: amd64, release build (clang)
- Build shown by setup: `LiberNT CIAA 7-amd64-dev 20261128-80f8bbe`
- ISO name: `LiberNT-clang-amd64-release-80f8bbea540.iso`
- Host: Windows 11, VirtualBox 7.2.22r175245
- VM firmware: EFI, Secure Boot off, no snapshots
- The host had Hyper-V active; `VBox.log` shows `Provider = "HyperV"`, `NEM:` lines, and `CPUM: Enabled fixed-range MTRRs and 16 (virtualized) variable-range MTRRs`. I am listing this as environment context only, not as a conclusion about the cause. The installed EFI OS itself booted fine.

## Related issues reviewed

- #591 — UEFI ISO boot failures on real hardware, with `winload.efi` and the boot store added to ISO builds from 2026-11-25 onward. This report uses a 20261128 build in VirtualBox, so it may be distinct.
- #717 — Second-stage boot problems when booting the ISO from USB while CD/Ventoy paths behaved differently. Close to the boot-media observation here, though on different hardware/hypervisors.
- #68 — VirtualBox UEFI black screen on Hyper-V hosts involving MTRR behavior. The host environment overlaps, but the installed EFI OS booted here, so this is not the same observed failure.
- #572 — Bootloader installation differs between VHDX and VHD on BIOS Hyper-V VMs. Relevant to media-format sensitivity, not the same error.
- #678 — Installer partition-selection feature request. Related to existing-installation handling, but not the bootable-media problem described here.

The resize result was verified offline with `gdisk` and in Windows with `Get-Partition` / `Get-Volume`. I can provide additional logs, raw GPT dumps, or a minimal reproduction set if useful.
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
