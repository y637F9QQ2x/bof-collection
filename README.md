# BOF Collection

Beacon Object Files (BOFs) for authorized red-team engagements.

| Name | Description | Source |
|------|-------------|--------|
| alpc-drop | Local file read/write via anonymous ALPC port section view mapping with zero IRP_MJ_READ/IRP_MJ_WRITE and zero ETW-TI events | [GitHub](https://github.com/y637F9QQ2x/alpc-drop) |
| awe-stash | AWE physical-page staging for local file transfer with data hidden in unmapped locked physical page frames invisible to virtual memory queries and minidump capture | [GitHub](https://github.com/y637F9QQ2x/awe-stash) |
| cfg-inject | Shellcode injection via ComponentFilter-gated process creation with shared-section delivery and cross-process CFG target registration | [GitHub](https://github.com/y637F9QQ2x/cfg-inject) |
| clfs-stash | CLFS-based covert data staging where container disk I/O is attributed to clfs.sys kernel driver context | [GitHub](https://github.com/y637F9QQ2x/clfs-stash) |
| context-warp | Cross-process shellcode execution via APC CONTEXT.Rip redirect through NtQueueApcThreadEx2 / NtContinueEx | [GitHub](https://github.com/y637F9QQ2x/context-warp) |
| eh-pivot | Cross-process EH Continuation Target registration for shellcode execution via CET exception-handler validation | [GitHub](https://github.com/y637F9QQ2x/eh-pivot) |
| freeze-inject | Shellcode injection via NtCreateProcessStateChange atomic freeze with shared-section W^X delivery and handle-close auto-resume | [GitHub](https://github.com/y637F9QQ2x/freeze-inject) |
| ghost-delete | Multi-mode stealth file deletion exploiting divergent IRP generation across NT file disposition pathways | [GitHub](https://github.com/y637F9QQ2x/ghost-delete) |
| ghost-load | Thread pool deferred DLL execution with automatic post-callback unload via TpCallbackUnloadDllOnCompletion | [GitHub](https://github.com/y637F9QQ2x/ghost-load) |
| ghost-write | Section-backed file I/O exploiting the minifilter paging I/O blind spot for stealthy local file staging | [GitHub](https://github.com/y637F9QQ2x/ghost-write) |
| grow-pipe | Covert cross-process data transfer via SEC_RESERVE section commit propagation | [GitHub](https://github.com/y637F9QQ2x/grow-pipe) |
| hive-drop | Process-private application hive staging for local file transfer with System-attributed I/O via NtLoadKeyEx/NtFlushKey | [GitHub](https://github.com/y637F9QQ2x/hive-drop) |
| nofilter-nfexec | WFP-based SYSTEM token acquisition and command execution | [GitHub](https://github.com/y637F9QQ2x/nofilter-nfexec) |
| phantom-ea | NTFS Extended Attribute staging via NtCreateFile EaBuffer parameter bypassing IRP_MJ_SET_EA with optional USN journal forensic tagging | [GitHub](https://github.com/y637F9QQ2x/phantom-ea) |
| phantom-load | Architecture-mismatch SEC_IMAGE code execution running x64 shellcode from MEM_IMAGE memory without VirtualProtect | [GitHub](https://github.com/y637F9QQ2x/phantom-load) |
| phantom-reg | Transacted registry operations via undocumented RegistryTransaction kernel object for atomic isolated modifications invisible to non-transacted readers | [GitHub](https://github.com/y637F9QQ2x/phantom-reg) |
| phantom-rename | Stealth file rename via undocumented NTFS information classes (FileLinkInformationEx, FileDispositionInformationEx, FileShortNameInformation) | [GitHub](https://github.com/y637F9QQ2x/phantom-rename) |
| ring-scatter | IoRing V4 scatter-gather file write via IORING_OP_WRITE_GATHER kernel dispatch path with opaque handle registration | [GitHub](https://github.com/y637F9QQ2x/ring-scatter) |
| section-forge | Section-backed file copy exploiting NtExtendSection (MmExtendSection kernel path) for local file transfer without NtWriteFile | [GitHub](https://github.com/y637F9QQ2x/section-forge) |
| silo-stash | Application silo Object Manager namespace file staging via undocumented Server Silo job promotion and thread container attachment breaking EDR process correlation | [GitHub](https://github.com/y637F9QQ2x/silo-stash) |
| stasis-inject | Process state-change freeze + shared-section shellcode injection with thread context hijack exploiting PsFreezeProcess kernel path divergence to eliminate per-thread ETW-TI events | [GitHub](https://github.com/y637F9QQ2x/stasis-inject) |
| timer-ghost | Local shellcode execution via Timer2-to-IOCP ring-0 delivery with zero thread creation and minimal ETW-TI footprint | [GitHub](https://github.com/y637F9QQ2x/timer-ghost) |
| token-twist | Manipulate undocumented Windows 11 token information classes (TokenHasTamperProtection / TokenAgentId) for local privilege/attribute alteration via NtSetInformationToken | [GitHub](https://github.com/y637F9QQ2x/token-twist) |
| txf-stash | TxF (Transactional NTFS) based covert data staging with atomic write, zero-artifact ghost mode, and isolated read via KTM transactions | [GitHub](https://github.com/y637F9QQ2x/txf-stash) |
| vad-swap | Atomic VAD placeholder injection for remote shellcode execution via MEM_REPLACE_PLACEHOLDER | [GitHub](https://github.com/y637F9QQ2x/vad-swap) |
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

- **COFFLoader** — `COFFLoader64.exe go <bof>.x64.o [args]`
- **cli4bofs** — `cli4bofs exec <bof>.x64.o [args]`
- **Cobalt Strike** — `inline-execute <bof>.x64.o [args]`
- **Sliver** — `extensions load /path/to/extension`

See the BOF's README for arguments and examples.

## License

MIT
