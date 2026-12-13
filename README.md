# class-focus-releases

Public download repository for [Class Focus](https://github.com/nhi4417/class-focus).

This repository holds **binaries only**, because the source repository is
private and its Releases inherit that visibility.

## Assets per release

| File | Purpose |
|---|---|
| `class-focus.exe` | Single-file Windows build |
| `sha256.txt` | `sha256  class-focus.exe` for manual verification |

## Verify a download

```powershell
Get-FileHash .\class-focus.exe -Algorithm SHA256
Get-Content .\sha256.txt
```

The two hashes must match.

## Notes

- Windows SmartScreen will warn on first run because the build is unsigned.
  Tell students to use "More info" → "Run anyway", and only download from this
  repository.
- The app needs the WebView2 Runtime. It is preinstalled on Windows 11 and most
  Windows 10.
- No installer. No background service. No auto-update.
