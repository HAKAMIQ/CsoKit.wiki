# Troubleshooting

[العربية](AR-Troubleshooting) · Previous: [Commands and options](EN-Commands)

## Starting CsoKit

### Windows says "Windows protected your PC"

That's because CsoKit isn't code-signed. Check the file first ([Installation, step 2](EN-Installation)). If it matches, click **More info**, then **Run anyway**.

### "csokit.exe is not recognized"

PowerShell isn't open in the CsoKit folder. Open it from the folder's address bar ([Installation, step 4](EN-Installation)), and start the command with `.\csokit.exe`.

### "Warning: native backend unavailable"

`CsoKit.Native.dll` is missing or was blocked. CsoKit still works, but makes bigger files. Keep `CsoKit.Native.dll` in the same folder as `csokit.exe`. If your antivirus removed it, allow the CsoKit folder and unzip again.

## Output files

### `OutputFileNameTooShort` or `OutputFileNameTooLong`

The name you gave with `-o` must have 2 to 10 characters, not counting the extension. `game.cso` works; `x.cso` and `verylongname.cso` don't. Or leave out `-o` and CsoKit picks a name.

### `OutputAlreadyExists`

CsoKit never overwrites a file unless you ask. Delete or rename the old file, or add `--force`.

### `NotEnoughDiskSpace`

The target drive needs room for the whole new file. Free up space, or save to another drive with `-o`.

## Damaged or unsupported files

### `CorruptCompressedBlock` or "Re-dump required"

Part of the file can't be read. The file is damaged. Download or dump it again. `repair` can't recreate missing data.

### "Final CSO offset (or ZSO offset) does not match the input file size"

The file has extra data at the end, or it's cut short. It's damaged; get a fresh copy.

### `InvalidMagic`

The file isn't the format its name says, for example a renamed file. Check it with `.\csokit.exe detect "<file>"`.

### `UnsupportedContainer: Shallow verification does not support Zso`

ZSO and DAX need a full check. Add `--deep`.

## Still stuck?

[Open an issue](https://github.com/HAKAMIQ/CsoKit/issues) and include:

- the CsoKit version (`.\csokit.exe --version`) and your Windows version,
- the command you ran,
- the output of the same command with `--json` added.

Remove usernames and private paths first. **Never attach** games, BIOS files, disc images, or keys.
