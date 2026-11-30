---
title: "Resizing LiberNT in VirtualBox with Two MCPs: Evidence, Gates, and a Working 15.9 GiB Guest"
description: "A complete case study of using awesome-virtualbox-mcp as a read-only decision layer and Windows MCP as the execution layer to expand a LiberNT guest from 1.9 GiB to 15.9 GiB."
date: 2026-11-30T12:40:00+07:00
author: "Sandikodev"
categories: ["DevOps", "Tools"]
tags:
  [
    "virtualbox",
    "libernt",
    "mcp",
    "windows-mcp",
    "disk-resize",
    "diskpart",
    "gpt",
    "ntfs",
    "efi",
    "safety",
  ]
image: "/images/posts/libernt-disk-resize-thumbnail.webp"
draft: false
---

The LiberNT VM was first installed on a small (~2 GB) VHD to test the installer with minimal specifications. The install succeeded. Its resources were then raised step by step — CPU, VRAM, processor count, RAM, and finally the disk to 16 GB. The enlarged disk reported 16 GB everywhere except where it mattered: inside the guest, LiberNT still saw a **1.9 GiB** NTFS volume. The task was not “run a resize command.” It was to prove what kind of problem this was, choose a safe path, get explicit approval for the only mutating step, and leave a clean, bootable VM.

This post is the full record of how that was done with two MCP servers that have very different jobs:

- **`awesome-virtualbox-mcp`** acted as a **read-only decision layer**. It never called `VBoxManage`, never touched the VM, and never guessed missing facts.
- **Windows MCP** acted as the **host execution layer**: PowerShell, filesystem access, screenshots/OCR, process checks, and controlled GUI input on the Windows desktop.

> [!NOTE]
> This article documents the successful workaround. It does **not** claim that the underlying boot/media behavior is fixed. The follow-up article examines why the workaround was needed and records the [published upstream issue](https://github.com/LiberNT/LiberNT/issues/1083).

---

## The result first

| Measurement | Before | After |
|---|---:|---:|
| Virtual disk capacity | 16 GiB | 16 GiB |
| GPT partition 3 start sector | 239,616 | 239,616 |
| GPT partition 3 end sector | 4,192,255 | 33,554,398 |
| Partition 3 size | 1.9 GiB | 15.9 GiB |
| NTFS volume size | ~1.9 GiB | 17,057,167,360 bytes |
| Unallocated tail | ~14 GiB | ~1 MiB alignment tail |
| Guest boot status | Booted | Booted |

The guest filesystem was extended from **1.9 GiB to 15.9 GiB**. The VM was then booted successfully to the LiberNT desktop on the resized disk.

---

## Why this was not a normal VirtualBox resize

The runbook in `awesome-virtualbox-mcp` separates two failure modes that are often conflated:

1. **New VHD attached**: a fresh, uninitialized disk with no partition table. This needs partitioning and formatting.
2. **Expanded VHD/VDI**: the virtual disk is larger, but the existing GPT partition and filesystem still end at the old boundary. This needs partition extension plus filesystem growth.

This case was the second one. The evidence was unambiguous:

- VirtualBox reported `Capacity: 16384 MBytes` for `LiberNT.vdi`.
- A read-only raw clone inspected with `gdisk` showed `33,554,432 sectors, 16.0 GiB`.
- Partition 3 ended at sector `4,192,255`, leaving roughly 14 GiB unallocated.
- The installed guest was on partition 3, identified in WinPE setup as `Drive 0 Partition 3 - LiberNT 7-amd64-dev 20261128-80F8bbe`.

Recommendations such as “install VirtualBox Extension Pack” or “enable Guest Additions” would have been guesses. The runbook explicitly treats that as an error: capacity at the virtual disk layer was already correct. The missing work was in the guest partition and filesystem.

---

## Architecture: two MCPs, two boundaries

```mermaid
flowchart LR
    U[Operator] --> C[OpenCode MCP client]

    C --> A[awesome-virtualbox-mcp<br/>read-only decision layer]
    C --> W[Windows MCP<br/>host execution layer]

    A --> A1[status]
    A --> A2[assess_environment]
    A --> A3[recommend_for_client]
    A --> A4[list_virtualbox_mcp_servers]
    A --> A5[compare_servers]
    A --> A6[get_blindspots]

    W --> W1[PowerShell]
    W --> W2[FileSystem]
    W --> W3[Screenshot / Snapshot]
    W --> W4[Process]
    W --> W5[ControlStatus]

    W1 --> H[Windows host<br/>VBoxManage, diskpart, gdisk via WSL]
    W2 --> H
    W3 --> H
    W4 --> H

    H --> V[VirtualBox VM: LiberNT<br/>EFI/GPT, 16 GiB VDI]
```

The important boundary is that the left side **decides**, and the right side **acts**. The decision layer is deliberately not allowed to act.

The live tool catalog exposed six `awesome-vbox` tools, all annotated:

```text
readOnlyHint: true
destructiveHint: false
idempotentHint: true
openWorldHint: false
execution.taskSupport: forbidden
```

The live `status` call confirmed:

```json
{"generatedAt":"2026-11-30","serverCount":11,"readOnly":true,"invokesVBoxManage":false}
```

That is not a documentation claim only; it was negotiated over stdio and observed in the session log.

---

## Step 1: read-only diagnosis before any mutation

The first commands were host-side and read-only. They were run through Windows MCP PowerShell against `VBoxManage`:

```powershell
& 'C:\Program Files\Oracle\VirtualBox\VBoxManage.exe' showvminfo LiberNT --machinereadable
& 'C:\Program Files\Oracle\VirtualBox\VBoxManage.exe' showhdinfo 'C:\Users\<user>\VirtualBox VMs\LiberNT\LiberNT.vdi'
```

Key findings:

```text
VM UUID: 79337b7d-b1eb-49c0-ab69-695c02def056
Firmware: EFI
Secure Boot: off
Snapshots: none
Storage: AHCI port 0 -> LiberNT.vdi
VDI UUID: 0ff9daf6-42b3-4c5e-ab41-72accdb39df0
Capacity: 16384 MBytes
Size on disk: about 824 MB
```

The GPT layout came from a byte-for-byte raw clone, not from a live guest mount:

```text
Disk: 33,554,432 sectors, 16.0 GiB
P1: 2048     - 206847   100.0 MiB  EF00  EFI system partition
P2: 206848   - 239615   16.0 MiB   0C01  Microsoft reserved
P3: 239616   - 4192255  1.9 GiB    0700  Basic data partition
```

This is the point where the problem was correctly classified: **virtual capacity complete, guest capacity incomplete**.

---

## Step 2: environment-first steering, not popularity-based selection

The `awesome-virtualbox-mcp` server does not rank servers until the environment is complete. With an empty profile it returned:

```text
Environment assessment: needs_input (missing).
Missing required fields: host.os, host.virtualboxVersion, host.accessMode,
host.privileges, guest.os, guest.mode, workflow.taskClass, client.name,
safety.readOnlyRequired, safety.allowGuestCredentials, constraints.tokenBudget
No values were inferred. Hard gates are enforced in code.
```

For this disk-resize task, four extra facts were required:

```text
guest.existingVmUuid
host.diskIdentifier
host.snapshotPolicy
workflow.storageAction
```

Without them, the correct output is `Block until confirmed (Recommended)`. With them confirmed, the route became `auto` with no assumptions:

```text
route=auto missing=[] pendingOptional=[] assumptions=[]
```

Recommendation then ran with:

```text
passedCount=3 rejectedCount=8 assumptions=[]
top=chryaner/mcp-virtualbox score=0.764
why=["Guest exec feature","WinRM feature","Snapshot feature","CI/e2e evidence"]
```

This was selection, not installation. The provisioning plan for `chryaner/mcp-virtualbox` stayed unapplied and pinned to commit `e821a757b8325cd110c350ad88946becf5d7c83c` (`v1.0.1`). No candidate was installed just because it scored well.

The score is a composite heuristic, not a benchmark. Hard gates run before scoring. Current gates include, among others:

- `host_os`
- `client_support`
- `protocol_revision`
- `read_only`
- `guest_credentials`
- `token_budget`
- `required_evidence`
- `guest_command_channel`
- `workflow_fit`

The `guest_command_channel` gate is especially relevant: for `disk_resize`, a candidate without SSH or WinRM is disqualified because partition and filesystem work require a real guest command channel.

---

## Step 3: ISO forensics and the boot detour

The ISO was not what its presence next to the VM suggested. Inspection showed a Windows PE-style installer:

```text
ISO 9660, bootable, volume label LiberNT
boot.wim
bootmgr
setup.exe
EFI/boot/bootx64.efi
EFI/LiberNT/Boot/winload.efi
```

Several boot experiments were performed, all reversible and backed up:

| Experiment | Result |
|---|---|
| ISO on USB storage path `//wsl.localhost/Ubuntu/...` | Marked `temp eject`; boot fell through to the disk |
| ISO on optical/DVD, AHCI port 1 | Bootable path tested |
| ISO on optical/DVD, IDE port 0 | Bootable path tested |
| Temporary BIOS firmware boot | WinPE could be reached for testing |
| Restore EFI firmware | Installed OS boot path preserved |

WinPE setup confirmed the installed system:

```text
LiberNT is already installed on this computer
Upgrade: install this version and keep Files, settings and apps
Drive 0 Partition 3 - LiberNT 7-amd64-dev 20261128-80F8bbe
```

No installer was applied. One accidental click launched setup and drove guest CPU to about 100%; the VM was powered off without changes. GUI input through the virtual console was unreliable enough that continuing would have increased risk.

This is where Windows MCP’s visual capabilities mattered. `Screenshot`, custom OCR helper scripts, and `Snapshot`/UI state checks were used to observe the guest instead of blindly sending keystrokes. `Process` checks helped confirm the guest state after the runaway setup process. But observation is not the same as a safe mutation channel, and the GUI route was abandoned.

---

## Step 4: the approval boundary

The user’s initial informal approval was treated as permission for reversible boot-path work and stale process cleanup only. It was **not** treated as approval to mutate a partition or filesystem.

A separate, explicit approval question was asked before the resize:

> Approve extending partition 3 and its NTFS filesystem to fill the 16 GiB disk, using an elevated diskpart run on a VHD copy of LiberNT.vdi (original VDI kept as rollback)?

Only after that approval did the mutating flow begin. This distinction matters because the read-only planner and guest-operation contract scripts encode it mechanically:

- Read-only steps have `approvalId: null`.
- Host/guest mutation steps require exact approval IDs such as `<plan-id>-h1` and `<plan-id>-g2`.
- Rollback uses a distinct `<approvalId>-rollback` token.
- `guest_operations.py execute` refuses anyway: the repository produces a **contract**, not an executor.
- Argument scanning rejects credential-like terms (`password`, `secret`, `token`, `credential`).

The live session demonstrated the refusal:

```text
REFUSED: execution layer is not implemented; use the contract only until a secure guest channel is selected
```

So the actual resize was performed outside that unimplemented executor, with human approval and Windows MCP as the actuator.

---

## Step 5: the offline VHD resize

The chosen path avoided in-guest GUI work entirely:

```mermaid
flowchart TD
    A[Original LiberNT.vdi] --> B[Backup copy]
    A --> C[clonehd to VHD]
    C --> D[Elevated diskpart attach]
    D --> E[select disk / select partition 3 / extend]
    E --> F[Verify partition + NTFS volume]
    F --> G[detach vdisk]
    G --> H[clonehd VHD to RAW for gdisk check]
    G --> I[clonehd VHD to new VDI]
    H --> J[Offline GPT verified]
    I --> K[Swap AHCI port 0 to resized VDI]
    K --> L[Boot installed LiberNT]
    L --> M[Desktop reached successfully]
```

### Backup and clone

```powershell
Copy-Item -LiteralPath $vdi -Destination $backup -Force
& $vb closevdi $vdi
& $vb clonehd $vdi $vhd --format VHD
```

Backup created:

```text
LiberNT.vdi.bak-20261130T131500
```

### Elevated diskpart run

The host shell was not administrator, so elevation was requested through a UAC prompt. The script wrote small diskpart command files and logged the result:

```text
select vdisk file="...\LiberNT-resize.vhd"
attach vdisk
exit
```

Then:

```text
select disk 1
select partition 3
extend
exit
```

Observed output:

```text
DiskPart successfully extended the volume.
partition=1 size=104857600
partition=2 size=16777216
partition=3 size=17057168896
volume= fs=NTFS size=17057167360
```

Finally:

```text
select vdisk file="...\LiberNT-resize.vhd"
detach vdisk
exit
```

### Offline verification before swapping

Before trusting the result, the VHD was cloned to RAW and checked with `gdisk`:

```text
Disk: 33554432 sectors, 16.0 GiB
P1: 2048     - 206847   100.0 MiB  EF00  EFI system partition
P2: 206848   - 239615   16.0 MiB   0C01  Microsoft reserved
P3: 239616   - 33554398 15.9 GiB   0700  Basic data partition
```

The VHD was also cloned back to VDI format:

```text
Clone medium created in format 'VDI'. UUID: 814238b1-...
LiberNT-resized.vdi
```

### Swap and restore

```powershell
& $vb storageattach LiberNT --storagectl AHCI --port 0 --device 0 --medium none
& $vb storageattach LiberNT --storagectl AHCI --port 0 --device 0 --type hdd --medium $new
& $vb storagectl LiberNT --name IDE --remove
& $vb modifyvm LiberNT --boot1 floppy --boot2 dvd --boot3 disk --boot4 none
```

Restored state:

```text
Boot Device 1: Floppy
Boot Device 2: DVD
Boot Device 3: HardDisk
Boot Device 4: Not Assigned
Firmware: EFI
Secure Boot: off
AHCI port 0: LiberNT-resized.vdi
Temporary IDE controller: removed
GUI/SuppressMessages: restored
```

The VM then booted to the LiberNT desktop. A later login-screen check showed the normal desktop with the build string `master.80f8bbe.amd64.clang.1520-281126`.

No guest credential was passed in a command line or process argument. The credential supplied during the session was not recorded in the evidence log and is not reproduced here.

---

## What each MCP actually contributed

### `awesome-virtualbox-mcp`

| Capability | Used for | What it did not do |
|---|---|---|
| `status` | Confirmed 11 servers, snapshot date, read-only mode, no `VBoxManage` | Did not inspect the VM |
| `assess_environment` | Required host/guest/workflow/storage facts before ranking | Did not infer missing facts |
| `recommend_for_client` | Produced gated, evidence-based candidate list | Did not install anything |
| `list_virtualbox_mcp_servers` | Provided the local landscape index | Did not fetch remote claims as truth |
| `compare_servers` / `get_blindspots` | Available for capability comparison and contribution gaps | Not needed for the mutation itself |
| Disk runbook + planner | Classified `expanded_vhd`, required approvals, warned about snapshots | Did not execute the resize |

### Windows MCP

| Capability | Used for |
|---|---|
| `PowerShell` | `VBoxManage` queries, clone operations, diskpart driver script, state checks |
| `FileSystem` | Writing scripts/logs, listing VM folder, cleanup verification |
| `Screenshot` / `Snapshot` | Observing boot path, WinPE screens, and post-resize desktop |
| `Process` | Checking stale or runaway guest/host processes |
| `ControlStatus` | Confirmed desktop ownership and released control back to the user at the end |
| OCR helper scripts | Turning screenshots into searchable text for evidence |
| `Click`, `Shortcut`, `Type`, `Move` | Tried for GUI interaction; deliberately abandoned when unreliable |

Windows MCP has no approval-token system like the awesome-vbox planner. Its safety model is different: control ownership, operator confirmation for destructive commands, and explicit release of desktop control. That contrast is worth remembering. A read-only MCP can enforce gates in code; a general host actuator relies on the operator and harness policy.

---

## Validation evidence

The session log recorded the final operation verbatim:

```text
2026-11-30T13:22Z LiberNT filesystem expansion (approved offline VHD resize)
  Original: GPT 16 GiB; P1 EFI 100 MiB; P2 MSR 16 MiB; P3 NTFS 1.9 GiB
  Operation: clonehd VDI -> VHD; elevated diskpart attach, select disk 1,
             select partition 3, extend, detach.
  Result: partition 3 size 17057168896 bytes; NTFS volume size 17057167360 bytes.
  Verified offline with gdisk on raw clone: P3 start 239616, end 33554398.
  VM booted successfully to desktop after swap.
```

Repository validation also passed independently:

```text
11 servers, snapshot 2026-11-30
13 Python tests
26 Node tests
0 broken links
0 Indonesian-word hits
13 JSON files parsed
verdict: pass, suggestions: 0, changesApplied: false
```

The 100-case steering simulation was deterministic:

```text
no_auto_from_incomplete PASS
no_assumptions_in_auto PASS
deterministic decisions: 100/100
```

---

## Cleanup and final state

After successful verification, the user explicitly asked to remove unnecessary artifacts:

- 82 temporary diagnostic files were deleted.
- Redundant `.vbox` and `.nvram` backups were deleted.
- The detached original `LiberNT.vdi` and its backup were deleted after a second explicit confirmation.
- The VM folder now contains only the active `LiberNT-resized.vdi`, current config, NVRAM, certificates, and logs.

This happened only after the resized disk had booted successfully. During the operation, rollback copies were kept. They were removed later because the user did not want rollback copies retained.

---

## Lessons worth keeping

1. **Classify the layer first.** Virtual disk capacity, partition table, and filesystem are three different facts.
2. **Do not let popularity substitute for evidence.** The recommended MCP was not installed or applied automatically.
3. **Unknown facts must block.** `Block until confirmed (Recommended)` is a feature, not a failure.
4. **Approval must be step-specific.** Boot experiments and filesystem mutation are not the same permission.
5. **Prefer offline, verifiable transformations.** Attaching, extending, verifying, detaching, then swapping gave a cleaner path than fighting WinPE input.
6. **A decision MCP and an execution MCP should not be conflated.** The read-only server stayed read-only; the Windows host server performed the actions.
7. **Never put credentials in process arguments.** This was enforced in the contract design and observed in the live work.

---

## What remains unresolved

The resize worked, but the path to get there exposed behavior that still deserves upstream attention:

- The bootable ISO did not boot while the installed VHD was attached, even after boot priority was changed.
- The system volume stayed at its original ~2 GB size after the VHD was enlarged to 16 GB.
- The usable fix required an offline host-side resize, not the bootable recovery flow that was intended.

That is the subject of the next article and [issue #1083](https://github.com/LiberNT/LiberNT/issues/1083): **the workaround was successful, but the bootable-media path still needs an answer from upstream**.

## References

- [`awesome-virtualbox-mcp`](https://github.com/sandikodev/awesome-virtualbox-mcp)
- [Disk expansion runbook](https://github.com/sandikodev/awesome-virtualbox-mcp/blob/main/docs/runbooks/disk-expansion.md)
- [Guest operations contract](https://github.com/sandikodev/awesome-virtualbox-mcp/blob/main/docs/guest-operations.md)
- [Environment steering](https://github.com/sandikodev/awesome-virtualbox-mcp/blob/main/docs/steering.md)
- [`chryaner/mcp-virtualbox`](https://github.com/chryaner/mcp-virtualbox)
