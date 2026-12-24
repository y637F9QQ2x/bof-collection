# BOF Collection

35 Beacon Object Files (BOFs) for authorized red-team engagements, covering file transfer, program execution, and lateral movement.

| Name | Description | Source |
|------|-------------|--------|
| awe-stash | AWE physical-page staging with data hidden in unmapped locked physical page frames | [GitHub](https://github.com/y637F9QQ2x/awe-stash) |
| bulk-stage | PssNtCaptureVaSpaceBulk memory capture without ReadProcessMemory | [GitHub](https://github.com/y637F9QQ2x/bulk-stage) |
| cfg-inject | ComponentFilter-gated process creation with shared-section delivery and cross-process CFG target registration | [GitHub](https://github.com/y637F9QQ2x/cfg-inject) |
| clfs-stash | CLFS-based covert data staging where disk I/O is attributed to clfs.sys kernel driver context | [GitHub](https://github.com/y637F9QQ2x/clfs-stash) |
| context-warp | Cross-process execution via APC CONTEXT.Rip redirect through NtQueueApcThreadEx2 | [GitHub](https://github.com/y637F9QQ2x/context-warp) |
| dbg-event-read | Debug event-based cross-process memory read without NtReadVirtualMemory | [GitHub](https://github.com/y637F9QQ2x/dbg-event-read) |
| dbg-handle-launder | Debug object handle laundering for access mask escalation | [GitHub](https://github.com/y637F9QQ2x/dbg-handle-launder) |
| deferred-wake | Worker Factory thread creation chain for local code execution with zero ETW-TI events | [GitHub](https://github.com/y637F9QQ2x/deferred-wake) |
| eh-pivot | Cross-process EH Continuation Target registration for CET-compatible code execution | [GitHub](https://github.com/y637F9QQ2x/eh-pivot) |
| freeze-inject | NtCreateProcessStateChange atomic freeze with shared-section W^X delivery and handle-close auto-resume | [GitHub](https://github.com/y637F9QQ2x/freeze-inject) |
| ghost-delete | Multi-mode file deletion via divergent IRP generation across NT file disposition pathways | [GitHub](https://github.com/y637F9QQ2x/ghost-delete) |
| ghost-load | Thread pool deferred DLL execution with automatic post-callback unload | [GitHub](https://github.com/y637F9QQ2x/ghost-load) |
| ghost-write | Section-backed file I/O via paging I/O for local file staging with zero minifilter IRP_MJ_WRITE events | [GitHub](https://github.com/y637F9QQ2x/ghost-write) |
| grow-pipe | Cross-process data transfer via shared pagefile-backed section view mapping | [GitHub](https://github.com/y637F9QQ2x/grow-pipe) |
| hive-drop | Process-private application hive staging with Registry-process-attributed flush via NtLoadKeyEx | [GitHub](https://github.com/y637F9QQ2x/hive-drop) |
| hotpatch-exec | Kernel-mediated hot-patch application for cross-process code modification | [GitHub](https://github.com/y637F9QQ2x/hotpatch-exec) |
| hotpatch-section-stage | Hot-patch section metadata as data staging surface | [GitHub](https://github.com/y637F9QQ2x/hotpatch-section-stage) |
| ktm-vault | KTM transaction properties as volatile data vault | [GitHub](https://github.com/y637F9QQ2x/ktm-vault) |
| namespace-shuttle | Object Manager namespace bridging for cross-session data transfer | [GitHub](https://github.com/y637F9QQ2x/namespace-shuttle) |
| nofilter-nfexec | WFP-based SYSTEM token acquisition and command execution | [GitHub](https://github.com/y637F9QQ2x/nofilter-nfexec) |
| phantom-ea | NTFS Extended Attribute staging via NtCreateFile EaBuffer with USN journal tagging | [GitHub](https://github.com/y637F9QQ2x/phantom-ea) |
| phantom-load | Architecture-mismatch SEC_IMAGE code execution running x64 shellcode from MEM_IMAGE memory | [GitHub](https://github.com/y637F9QQ2x/phantom-load) |
| phantom-reg | Transacted registry operations via undocumented RegistryTransaction kernel object | [GitHub](https://github.com/y637F9QQ2x/phantom-reg) |
| phantom-rename | File rename via undocumented NTFS information classes that avoid FileRenameInformation IRPs | [GitHub](https://github.com/y637F9QQ2x/phantom-rename) |
| ring-scatter | IoRing V4 scatter-gather file write via IORING_OP_WRITE_GATHER kernel dispatch path | [GitHub](https://github.com/y637F9QQ2x/ring-scatter) |
| section-forge | Section-backed file copy exploiting NtExtendSection for transfer without NtWriteFile | [GitHub](https://github.com/y637F9QQ2x/section-forge) |
| shadow-stage | Cross-session shadow directory section-based data staging without filesystem I/O | [GitHub](https://github.com/y637F9QQ2x/shadow-stage) |
| signstomp | Signing-level-guided module stomping for remote shellcode placement | [GitHub](https://github.com/y637F9QQ2x/signstomp) |
| stasis-inject | Process state-change freeze with shared-section delivery exploiting PsFreezeProcess kernel path | [GitHub](https://github.com/y637F9QQ2x/stasis-inject) |
| thread-state-warp | Per-thread ThreadStateChange freeze with context modification | [GitHub](https://github.com/y637F9QQ2x/thread-state-warp) |
| timer-ghost | Local execution via Timer2-to-IOCP ring-0 delivery with zero thread creation | [GitHub](https://github.com/y637F9QQ2x/timer-ghost) |
| txf-stash | TxF-based data staging with atomic write and isolated read via KTM transactions | [GitHub](https://github.com/y637F9QQ2x/txf-stash) |
| vad-swap | Atomic VAD placeholder remote execution via MEM_REPLACE_PLACEHOLDER | [GitHub](https://github.com/y637F9QQ2x/vad-swap) |
| wnf-shuttle | Inter-process file transfer via WNF temporary state names with zero ETW-TI events | [GitHub](https://github.com/y637F9QQ2x/wnf-shuttle) |
| ws-cloak | Working set cloaking for local execution via undocumented NtSetInformationVirtualMemory info classes | [GitHub](https://github.com/y637F9QQ2x/ws-cloak) |

## Sliver Armory

Each BOF includes a Sliver-compatible `extension.json` under `extensions/<name>/extension.json`.

To load a BOF as a Sliver extension:

```
extensions install /path/to/extensions/<name>
```

Or install directly from each BOF's GitHub repository.

## Build

All BOFs use MinGW-w64:

```
make all
```

## Usage

| Loader | Command |
|--------|---------|
| COFFLoader | `COFFLoader64.exe go <bof>.x64.o [args]` |
| cli4bofs | `cli4bofs exec <bof>.x64.o [args]` |
| Cobalt Strike | `inline-execute <bof>.x64.o [args]` |
| Sliver | `extensions load /path/to/extension` |

See the BOF's README for arguments and examples.

## Disclaimer

This collection is provided for authorized red-team engagements and security research only. Unauthorized use against systems you do not own or have explicit written permission to test is prohibited. The author assumes no responsibility for misuse or damage caused by this software.

## License

All BOFs in this collection are released under the MIT License.

Copyright (c) 2026 Kazuma Matsumoto

See each repository's [LICENSE](https://github.com/y637F9QQ2x/ring-scatter/blob/main/LICENSE) file for the full text.
