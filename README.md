# class-focus-releases

Public download repository for **Class Focus**. Binaries only; the source
repository is private.

## Latest release

Grab the newest build from the
[releases page](https://github.com/nhi4417/class-focus-releases/releases/latest)
— Windows 10/11 (64-bit).

| Asset | Purpose |
|---|---|
| `ClassFocus.exe` | Portable single-file build |
| `ClassFocus-<version>.zip` | `Class Focus.exe` + `README.txt` |
| `ClassFocusSetup-<version>.exe` | Per-user installer, no administrator rights |
| `sha256.txt` | SHA-256 of `ClassFocus.exe` |

The installer:

- installs under `%LOCALAPPDATA%\Programs\Class Focus`;
- requires Windows 10/11 x64 and refuses older Windows;
- if the Microsoft WebView2 Runtime is missing, downloads Microsoft's official
  bootstrapper (about 2 MB) and installs it silently — this needs internet;
- can be run silently with `/VERYSILENT /SUPPRESSMSGBOXES /NORESTART`.

The portable build needs the WebView2 Runtime to be present already.

## Updates

Once installed, the app fetches:

```
https://nhi4417.github.io/class-focus-rules/latest.json
```

It verifies the Ed25519 signature over the exact bytes, downloads
`ClassFocus.exe`, verifies its SHA-256, replaces the file, and restarts.
Updates are also available from the three-dot menu.

## Verify a download

```powershell
Get-FileHash .\ClassFocus.exe -Algorithm SHA256
Get-Content .\sha256.txt
```

The two hashes must match.

## Notes

- SmartScreen warns on first run because the build is not code-signed.
  Use **More info → Run anyway**, and only download from this repository.
- No recording, no media storage, and no student data is uploaded.
- Camera and microphone are used only for Google Meet/Classroom in the app.
