# Installation

[العربية](AR-Installation) · Next: [Quick Start](EN-Quick-Start)

**You need:** Windows 10 or 11 (64-bit). Nothing else: .NET is included.

## 1. Download

Go to the [latest release](https://github.com/HAKAMIQ/CsoKit/releases/latest) and download `csokit-X.Y.Z-win-x64.zip`.

## 2. Check the file (recommended)

The release page shows a SHA-256 code for the ZIP. Open PowerShell in your Downloads folder and run (change the name to the file you downloaded):

```powershell
Get-FileHash .\csokit-0.6.5-win-x64.zip -Algorithm SHA256
```

If the result matches the code on the release page, you're good. If it doesn't, delete the file and download it again.

## 3. Unzip

Unzip the folder to a normal place, for example `C:\Apps\CsoKit`. Keep all the files together, especially:

- `csokit.exe`
- `CsoKit.Native.dll` — the fast compression engine. Without it, CsoKit still works but makes bigger files, and warns you.

Don't run it from inside the ZIP, or from a protected folder like `C:\Program Files`.

## 4. First check

Open PowerShell in the CsoKit folder: click the folder's address bar, type `powershell`, and press Enter. Then run:

```powershell
.\csokit.exe native-info
```

You should see `Native available: True`:

![CsoKit native-info](https://raw.githubusercontent.com/wiki/HAKAMIQ/CsoKit/img-01-native-info.png)

- If Windows shows a blue "Windows protected your PC" box: CsoKit isn't code-signed, so this is expected. If the file check in step 2 matched, click **More info**, then **Run anyway**.

That's it: no installer.

<details>
<summary>Does CsoKit save settings anywhere? How do I remove it?</summary>

CsoKit saves no settings and writes nothing outside the files you ask it to create. To remove it, delete its folder.

</details>

---

Next: **[Quick Start →](EN-Quick-Start)**
