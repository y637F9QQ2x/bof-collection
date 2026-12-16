# BOF Collection

Beacon Object Files (BOFs) for authorized red-team engagements.

| Name | Description | Repo |
|------|-------------|------|
| NOFILTER-NFEXEC | WFP kernel-space SYSTEM escalation + command execution | [GitHub](https://github.com/y637F9QQ2x/NOFILTER-NFEXEC) |
| ioringdrop | Drop files to disk via the Windows IoRing subsystem, bypassing NtWriteFile | [GitHub](https://github.com/y637F9QQ2x/ioringdrop) |

## Build

All BOFs use MinGW-w64. Clone the individual repo and run:

```
make all
```

## Usage

- **COFFLoader** — `COFFLoader64.exe go <bof>.x64.o [args]`
- **cli4bofs** — `cli4bofs exec <bof>.x64.o [args]`
- **Cobalt Strike** — `inline-execute <bof>.x64.o [args]`
- **Sliver** — `extensions load /path/to/extension`

See each repo's README for arguments and examples.

## License

MIT
