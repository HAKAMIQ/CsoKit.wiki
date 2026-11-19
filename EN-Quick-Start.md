# Quick Start

[العربية](AR-Quick-Start) · Previous: [Installation](EN-Installation) · Next: [Commands and options](EN-Commands)

All commands run in PowerShell, opened in the CsoKit folder ([Installation, step 4](EN-Installation)). Put the file path in quotes.

## Which command do I need?

| You have | You want | Command |
| --- | --- | --- |
| `.iso` | a smaller `.cso` | `compress` |
| `.cso` or `.zso` | the original `.iso` back | `decompress` |
| `.cso`, `.zso`, or `.dax` | to check it isn't damaged | `verify --deep` |
| an odd or damaged `.cso`, `.zso`, or `.dax` | a clean, standard `.cso` | `repair` |

## Compress ISO to CSO

```powershell
.\csokit.exe compress "D:\PSP\game.iso"
```

The CSO is saved next to the ISO. When it says `Status: OK`, you're done. The ISO is never changed.

## Decompress CSO or ZSO to ISO

```powershell
.\csokit.exe decompress "D:\PSP\game.cso"
.\csokit.exe decompress "D:\PSP\game.zso"
```

The ISO is saved next to the original file.

## Check a file

```powershell
.\csokit.exe verify "D:\PSP\game.cso" --deep
```

`Status: OK` means the file is fine. `--deep` reads every block; without it, only the header and index of CSO files are checked.

> Tip: keep your original file until you've checked the new one with `verify --deep`.

## Output names

Without `-o`, CsoKit names the new file after the original and never overwrites anything. Names are cut to their first 10 characters: `Street Cricket Champions Europe.iso` becomes `Street Cri.cso`.

To pick the name yourself, use `-o`. The name must have 2 to 10 characters, not counting the extension:

```powershell
.\csokit.exe compress "D:\PSP\game.iso" -o "D:\PSP\cricket.cso"
```

## Stop

Press **Ctrl+C**. CsoKit stops and removes the unfinished file.

---

Next: **[Commands and options →](EN-Commands)**
