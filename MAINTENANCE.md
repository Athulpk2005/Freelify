# Freelify Maintenance Guide

Operational runbook for maintaining **Freelify** (`Athulpk2005/Freelify`) and **Freelify-Web** (`Athulpk2005/Freelify-Web`).

---

## 1. Updating Freelify for a New Spotify Release

1. **Check the latest Spotify version** in `LoaderSpot/table/versions.json`:
   ```powershell
   $m = Invoke-RestMethod 'https://raw.githubusercontent.com/LoaderSpot/table/refs/heads/main/table/versions.json'
   $m.PSObject.Properties | Select-Object -First 3 | ForEach-Object { "$($_.Name) -> $($_.Value.fullversion)" }
   ```
2. **Update `$latest_full`** at the top of [`run.ps1`](run.ps1) if a newer version is available.
3. **Ensure `run.ps1` has NO UTF-8 BOM**:
   - Windows PowerShell 5.1 fails with `???[CmdletBinding()]` inside `iex "& { $(iwr ...) }"` if `run.ps1` starts with a UTF-8 BOM (`EF BB BF`).
   - Verify first byte is `0x5B` (`[`):
     ```powershell
     ([System.IO.File]::ReadAllBytes('run.ps1')[0]).ToString('X2') # must be 5B
     ```
4. **Validate PowerShell & JSON locally** before pushing:
   ```powershell
   $errs = $null
   [System.Management.Automation.Language.Parser]::ParseFile('run.ps1', [ref]$null, [ref]$errs)
   $errs
   Get-Content -Raw 'patches/patches.json' | ConvertFrom-Json | Out-Null
   ```
5. **Run CI verification on GitHub**:
   - Push to `main` (triggers **Lint PowerShell and JSON** in `.github/workflows/lint.yml`).
   - Manually run **Actions → Check Freelify for the latest Spotify** (`check_freelify.yml`) to test `x86`, `x64`, and `arm64` installers.
   - If a Spotify update breaks a patch, inspect `Apps\xpui.spa` / `Spotify.dll` and update version ranges (`fr` / `to`) in `patches/patches.json` or binary locators in `run.ps1`.
6. **Release & CDN Cache Purge**:
   - Update `VERSION`, commit, and tag:
     ```powershell
     git tag -a v1.0.x -m "Freelify v1.0.x"
     git push origin main
     git push origin v1.0.x
     ```
   - To clear jsDelivr cache immediately after pushing `run.ps1` or `.bat` files, open:
     `https://purge.jsdelivr.net/gh/Athulpk2005/Freelify@main/run.ps1`

---

## 2. Adding Spotify Builds to Freelify-Web (`/versions`)

- **Via CLI:**
  ```powershell
  cd Freelify-Web
  python scripts/add_version.py --url "https://upgrade.scdn.co/upgrade/client/win32-x86_64/spotify_installer-<fullversion>-x64.exe"
  python scripts/add_version.py --validate
  ```
- **Via GitHub Actions:** Run **Actions → Add Spotify Version** (`add-version.yml`) with the installer URL.

---

## 3. Updating & Deploying Freelify-Web (Firebase Hosting)

> [!NOTE]
> Stop `npm run dev` (`Ctrl+C`) before running `npm run build` so `.next/` is not overwritten while the dev server is watching it.

```powershell
cd Freelify-Web
.\node_modules\.bin\tsc.cmd -p .\tsconfig.json --noEmit
npm run build
firebase deploy --only hosting --project freelify-music
git add -A && git commit -m "Update Freelify-Web" && git push origin main
```

Live URL: https://freelify-music.web.app
