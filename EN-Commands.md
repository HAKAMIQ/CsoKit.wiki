# Commands and options

[العربية](AR-Commands) · Previous: [Quick Start](EN-Quick-Start) · Next: [Troubleshooting](EN-Troubleshooting)

You don't need any option to start. The defaults are the recommended ones. `.\csokit.exe --help` lists everything.

## Commands

| Command | What it does |
| --- | --- |
| `compress <file.iso>` | Compress ISO to CSO. |
| `compress <file.iso> --measure` | Estimate the CSO size without writing a file. |
| `decompress <file.cso|file.zso|file.dax>` | Turn CSO, ZSO, or DAX back into ISO. |\|file.zso>` | Turn CSO or ZSO back into ISO. |
| `verify <file>` | Check a CSO, ZSO, or DAX file. Add `--deep` to read every block. |
| `repair <file> -o <new.cso>` | Rebuild ISO, CSO, ZSO, or DAX into a clean CSO. It can't recreate missing data. |
| `detect <file>` | Show the file format. |
| `info <file.cso>` | Show the CSO header. |
| `analyze <file.iso> --psp` | Check a PSP ISO's structure without changing it. |
| `native-info` | Check that the fast compression engine is loaded. |

## Options

| Option | Use with | What it does |
| --- | --- | --- |
| `-o <path>` | compress, decompress, repair | Choose the output file. The name must have 2 to 10 characters. |
| `--force` | compress, decompress, repair | Allow overwriting an existing output file. |
| `--profile <name>` | compress, repair | Choose a compression profile (below). |
| `--deep` | verify | Read and decode every block. |
| `--sha256` | verify | Also print the SHA-256 of the original ISO data. |
| `--deep-verify` | compress, repair | Check the new file after writing it. |
| `--threads <n>` | compress | Number of CPU threads. |
| `--json` | all | Machine-readable output, for scripts. |
| `--quiet` | compress, decompress | Print less. |

## Compression profiles

| Profile | When to use it |
| --- | --- |
| `game-safe` | **Default.** Best choice for playing. |
| `compat` | For players or devices that are picky about CSO files. |
| `fast` | Faster, slightly bigger files. |
| `smallest` | Tries harder for smaller files; slower. |
| `archive-smallest` | Smallest files for storage; experimental. |

```powershell
.\csokit.exe compress "C:\PSP\game.iso" --profile fast
```

<details>
<summary>Exit codes (for scripts)</summary>

| Code | Meaning |
| ---: | --- |
| 0 | Success |
| 1 | General failure |
| 2 | Invalid command or argument |
| 10 | Input file not found |
| 11 | Invalid container header |
| 12 | Unsupported container |
| 13 | Corrupt index |
| 14 | Output already exists |
| 15 | Output cannot be written |
| 16 | Insufficient disk space |
| 20 | Decompression failed |
| 21 | Compression failed |
| 130 | Operation canceled |

</details>

---

Next: **[Troubleshooting →](EN-Troubleshooting)**
