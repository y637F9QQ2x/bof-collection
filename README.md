# BOF Collection

Beacon Object Files (BOFs) for authorized red-team engagements.

| Name | Description | Source |
|------|-------------|--------|
| alpc-drop | Local file read/write via anonymous ALPC port section view mapping with zero IRP_MJ_READ/IRP_MJ_WRITE and zero ETW-TI events | [GitHub](https://github.com/y637F9QQ2x/alpc-drop) |
| alpc-exec | ALPC section view chain for local code execution with zero ETW-TI events via file-backed MEM_MAPPED execution | [GitHub](https://github.com/y637F9QQ2x/alpc-exec) |
| alpc-smuggle | ALPC handle attribute smuggling for cross-process data staging without WriteProcessMemory | [GitHub](https://github.com/y637F9QQ2x/alpc-smuggle) |
| awe-stash | AWE physical-page staging for local file transfer with data hidden in unmapped locked physical page frames invisible to virtual memory queries and minidump capture | [GitHub](https://github.com/y637F9QQ2x/awe-stash) |
| bno-cloak | TokenBnoIsolation prefix manipulation for namespace-cloaked object staging | [GitHub](https://github.com/y637F9QQ2x/bno-cloak) |
| bulk-stage | PssNtCaptureVaSpaceBulk memory capture without ReadProcessMemory ETW-TI events | [GitHub](https://github.com/y637F9QQ2x/bulk-stage) |
| cfg-inject | Shellcode injection via ComponentFilter-gated process creation with shared-section delivery and cross-process CFG target registration | [GitHub](https://github.com/y637F9QQ2x/cfg-inject) |
| clfs-stash | CLFS-based covert data staging where container disk I/O is attributed to clfs.sys kernel driver context | [GitHub](https://github.com/y637F9QQ2x/clfs-stash) |
| context-warp | Cross-process shellcode execution via APC CONTEXT.Rip redirect through NtQueueApcThreadEx2 / NtContinueEx | [GitHub](https://github.com/y637F9QQ2x/context-warp) |
| dbg-event-read | Debug event-based cross-process memory read without NtReadVirtualMemory | [GitHub](https://github.com/y637F9QQ2x/dbg-event-read) |
| dbg-handle-launder | Debug object handle laundering converting PROCESS_SUSPEND_RESUME to ALL_ACCESS bypassing ObRegisterCallbacks | [GitHub](https://github.com/y637F9QQ2x/dbg-handle-launder) |
| deferred-wake | Deferred wake via WNF and completion packet chain for callback-driven execution | [GitHub](https://github.com/y637F9QQ2x/deferred-wake) |
| eh-pivot | Cross-process EH Continuation Target registration for shellcode execution via CET exception-handler validation | [GitHub](https://github.com/y637F9QQ2x/eh-pivot) |
| factory-drain | Worker factory drain redirecting existing thread pool callbacks for code execution without thread creation | [GitHub](https://github.com/y637F9QQ2x/factory-drain) |
| freeze-inject | Shellcode injection via NtCreateProcessStateChange atomic freeze with shared-section W^X delivery and handle-close auto-resume | [GitHub](https://github.com/y637F9QQ2x/freeze-inject) |
| freeze-pool | ProcessStateChange atomic freeze with TP_WORK callback redirect for SetContext-free execution | [GitHub](https://github.com/y637F9QQ2x/freeze-pool) |
| ghost-delete | Multi-mode stealth file deletion exploiting divergent IRP generation across NT file disposition pathways | [GitHub](https://github.com/y637F9QQ2x/ghost-delete) |
| ghost-load | Thread pool deferred DLL execution with automatic post-callback unload via TpCallbackUnloadDllOnCompletion | [GitHub](https://github.com/y637F9QQ2x/ghost-load) |
| ghost-write | Section-backed file I/O exploiting the minifilter paging I/O blind spot for stealthy local file staging | [GitHub](https://github.com/y637F9QQ2x/ghost-write) |
| grow-pipe | Covert cross-process data transfer via SEC_RESERVE section commit propagation | [GitHub](https://github.com/y637F9QQ2x/grow-pipe) |
| hive-drop | Process-private application hive staging for local file transfer with System-attributed I/O via NtLoadKeyEx/NtFlushKey | [GitHub](https://github.com/y637F9QQ2x/hive-drop) |
| hotpatch-exec | Kernel-mediated hot-patch application for cross-process code modification without PAGE_EXECUTE_READWRITE | [GitHub](https://github.com/y637F9QQ2x/hotpatch-exec) |
| hotpatch-section-stage | Hot-patch section metadata as data staging surface exploiting kernel hot-patch infrastructure | [GitHub](https://github.com/y637F9QQ2x/hotpatch-section-stage) |
| ktm-prop | KTM transaction propagation buffer as covert data channel via NtPropagationComplete | [GitHub](https://github.com/y637F9QQ2x/ktm-prop) |
| ktm-vault | KTM transaction properties as volatile data vault via undocumented TransactionPropertiesInformation | [GitHub](https://github.com/y637F9QQ2x/ktm-vault) |
| layered-stash | Layered filter communication port for privileged data staging via minifilter message channel | [GitHub](https://github.com/y637F9QQ2x/layered-stash) |
| namespace-shuttle | Object Manager namespace bridging for cross-session data transfer via symbolic link and global section | [GitHub](https://github.com/y637F9QQ2x/namespace-shuttle) |
| nofilter-nfexec | WFP-based SYSTEM token acquisition and command execution | [GitHub](https://github.com/y637F9QQ2x/nofilter-nfexec) |
| partition-inject | Job-partition-bound allocation for partition-isolated code execution via undocumented JobObjectMemoryPartitionInformation | [GitHub](https://github.com/y637F9QQ2x/partition-inject) |
| partition-signal | Memory partition-based cross-process signaling channel via partition handle manipulation | [GitHub](https://github.com/y637F9QQ2x/partition-signal) |
| partition-stage | Memory partition allocation for physically isolated data staging invisible to partition-unaware scanners | [GitHub](https://github.com/y637F9QQ2x/partition-stage) |
| phantom-ea | NTFS Extended Attribute staging via NtCreateFile EaBuffer parameter bypassing IRP_MJ_SET_EA with optional USN journal forensic tagging | [GitHub](https://github.com/y637F9QQ2x/phantom-ea) |
| phantom-load | Architecture-mismatch SEC_IMAGE code execution running x64 shellcode from MEM_IMAGE memory without VirtualProtect | [GitHub](https://github.com/y637F9QQ2x/phantom-load) |
| phantom-reg | Transacted registry operations via undocumented RegistryTransaction kernel object for atomic isolated modifications invisible to non-transacted readers | [GitHub](https://github.com/y637F9QQ2x/phantom-reg) |
| phantom-rename | Stealth file rename via undocumented NTFS information classes (FileLinkInformationEx, FileDispositionInformationEx, FileShortNameInformation) | [GitHub](https://github.com/y637F9QQ2x/phantom-rename) |
| pool-forge | Cross-process worker factory creation via WorkerProcessHandle with shared-section delivery | [GitHub](https://github.com/y637F9QQ2x/pool-forge) |
| ring-scatter | IoRing V4 scatter-gather file write via IORING_OP_WRITE_GATHER kernel dispatch path with opaque handle registration | [GitHub](https://github.com/y637F9QQ2x/ring-scatter) |
| ring-vanish | IoRing registered buffer MDL persistence through VA protection change for invisible memory staging | [GitHub](https://github.com/y637F9QQ2x/ring-vanish) |
| section-forge | Section-backed file copy exploiting NtExtendSection (MmExtendSection kernel path) for local file transfer without NtWriteFile | [GitHub](https://github.com/y637F9QQ2x/section-forge) |
| session-signal | Cross-session signaling via named section objects for file-less data transfer | [GitHub](https://github.com/y637F9QQ2x/session-signal) |
| shadow-stage | Cross-session shadow directory and global section-based data staging without filesystem I/O | [GitHub](https://github.com/y637F9QQ2x/shadow-stage) |
| signstomp | Authenticode signature table modification for signed-binary manipulation | [GitHub](https://github.com/y637F9QQ2x/signstomp) |
| silo-stash | Application silo Object Manager namespace file staging via undocumented Server Silo job promotion and thread container attachment breaking EDR process correlation | [GitHub](https://github.com/y637F9QQ2x/silo-stash) |
| sk-stash | Registry security key (Sk) block steganographic data staging in hive security descriptor cells | [GitHub](https://github.com/y637F9QQ2x/sk-stash) |
| snap-exec | Code execution via PSS VA clone process displacing all ETW-TI events to ephemeral clone PID | [GitHub](https://github.com/y637F9QQ2x/snap-exec) |
| stasis-inject | Process state-change freeze + shared-section shellcode injection with thread context hijack exploiting PsFreezeProcess kernel path divergence to eliminate per-thread ETW-TI events | [GitHub](https://github.com/y637F9QQ2x/stasis-inject) |
| thread-state-warp | Per-thread ThreadStateChange freeze with context modification for execution without SetContextThread ETW-TI | [GitHub](https://github.com/y637F9QQ2x/thread-state-warp) |
| timer-ghost | Local shellcode execution via Timer2-to-IOCP ring-0 delivery with zero thread creation and minimal ETW-TI footprint | [GitHub](https://github.com/y637F9QQ2x/timer-ghost) |
| token-twist | Manipulate undocumented Windows 11 token information classes (TokenHasTamperProtection / TokenAgentId) for local privilege/attribute alteration via NtSetInformationToken | [GitHub](https://github.com/y637F9QQ2x/token-twist) |
| txf-stash | TxF (Transactional NTFS) based covert data staging with atomic write, zero-artifact ghost mode, and isolated read via KTM transactions | [GitHub](https://github.com/y637F9QQ2x/txf-stash) |
| vad-swap | Atomic VAD placeholder injection for remote shellcode execution via MEM_REPLACE_PLACEHOLDER | [GitHub](https://github.com/y637F9QQ2x/vad-swap) |
| vdl-stage | VDL extension POSIX deletion for invisible file materialization without direct IRP_MJ_WRITE | [GitHub](https://github.com/y637F9QQ2x/vdl-stage) |
| wnf-shuttle | Covert inter-process file transfer via WNF temporary state names in kernel paged pool with zero ETW events | [GitHub](https://github.com/y637F9QQ2x/wnf-shuttle) |
| ws-cloak | Working set cloaking for local shellcode execution via undocumented NtSetInformationVirtualMemory info classes with standby-list evasion and dirty-state tamper detection | [GitHub](https://github.com/y637F9QQ2x/ws-cloak) |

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

- **COFFLoader** - `COFFLoader64.exe go <bof>.x64.o [args]`
- **cli4bofs** - `cli4bofs exec <bof>.x64.o [args]`
- **Cobalt Strike** - `inline-execute <bof>.x64.o [args]`
- **Sliver** - `extensions load /path/to/extension`

See the BOF's README for arguments and examples.

## Disclaimer

This collection is provided for authorized red-team engagements and security research only. Unauthorized use against systems you do not own or have explicit written permission to test is prohibited. The author assumes no responsibility for misuse or damage caused by this software.

## License

All BOFs in this collection are released under the MIT License.

Copyright (c) 2026 Kazuma Matsumoto

See each repository's [LICENSE](https://github.com/y637F9QQ2x/ring-scatter/blob/main/LICENSE) file for the full text.
