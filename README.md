# BOF Collection

A collection of Beacon Object Files (BOFs) for authorized red-team engagements. Each BOF exploits undocumented Windows internals to demonstrate offensive techniques against hardened targets.

| Name | Description | Repo |
|------|-------------|------|
| NOFILTER-NFEXEC | Havoc C2 BOF — WFP kernel-space SYSTEM escalation + command execution with indirect syscalls, patchless AMSI/ETW bypass, and return address spoofing | [GitHub](https://github.com/y637F9QQ2x/NOFILTER-NFEXEC) |
| cfginject | BOF: CFG-aware cross-process shellcode injector via undocumented NtSetInformationVirtualMemory | [GitHub](https://github.com/y637F9QQ2x/cfginject) |
| shadowread | BOF: Read remote process memory via the undocumented NtReadVirtualMemoryEx syscall | [GitHub](https://github.com/y637F9QQ2x/shadowread) |
| sectionexec | BOF: Fileless shellcode executor via NtMapViewOfSectionEx hidden kernel flags | [GitHub](https://github.com/y637F9QQ2x/sectionexec) |
| ioringdrop | BOF: Drop files to disk via the Windows IoRing subsystem, bypassing NtWriteFile | [GitHub](https://github.com/y637F9QQ2x/ioringdrop) |

## Build

All BOFs use MinGW-w64. Clone the individual repo and run:

```
make all
```

## Usage

Each BOF can be loaded via:

- **COFFLoader** — `COFFLoader64.exe <bof>.o [args]`
- **cli4bofs** — `cli4bofs <bof>.o [args]`
- **Cobalt Strike** — `inline-execute <bof>.o [args]`
- **Sliver** — `extensions load /path/to/extension`
- **Havoc** — native integration (NOFILTER-NFEXEC)

See each repo's README for BOF-specific arguments and examples.

## License

MIT
