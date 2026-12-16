# BOF Collection

Beacon Object Files (BOFs) for authorized red-team engagements.

| Name | Description | Source |
|------|-------------|--------|
| NOFILTER-NFEXEC | WFP-based SYSTEM token acquisition and command execution | [nofilter-nfexec](https://github.com/y637F9QQ2x/nofilter-nfexec) |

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
