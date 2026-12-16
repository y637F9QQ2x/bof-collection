# BOF Collection

Beacon Object Files (BOFs) for authorized red-team engagements.

| Name | Description | Source |
|------|-------------|--------|
| cfg-inject | Shellcode injection via ComponentFilter-gated process creation with shared-section delivery and cross-process CFG target registration | [GitHub](https://github.com/y637F9QQ2x/cfg-inject) |
| nofilter-nfexec | WFP-based SYSTEM token acquisition and command execution | [GitHub](https://github.com/y637F9QQ2x/nofilter-nfexec) |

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
