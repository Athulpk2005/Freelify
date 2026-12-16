<p align="center">
  <a href="https://github.com/Athulpk2005/Freelify">
    <img src="Freelify/Freelify%20Neon%20Green%20Logo.png" alt="Freelify Logo" width="420" />
  </a>
</p>

<h2 align="center">
  <b>Ad-Free Patcher for Spotify Desktop Client on Windows — v1.0.0</b>
</h2>

<p align="center">
  • <a href="#requirements">Requirements</a>
  • <a href="#features">Features</a>
  • <a href="#installation--update">Installation</a>
  • <a href="#uninstall">Uninstall</a>
  • <a href="#faq">FAQ</a>
  • <a href="#disclaimer">Disclaimer</a>
</p>

---

<h1 id="requirements">Requirements</h1>

- **OS:** Windows 7–11 (x86, x64, and ARM64)
- **Spotify:** [Official desktop version](https://loadspot.vercel.app/) (Microsoft Store version is not supported and can be automatically uninstalled during setup)
- **PowerShell:** 5.1 and above

---

<h1 id="features">Features</h1>

- **Blocks all banner, video, and audio ads** across both the Chromium/React UI (`xpui.spa`) and native binaries (`Spotify.dll` / `Spotify.exe`)
- **Hides podcasts, episodes, audiobooks, ad-like sections, and canvas** from the homepage (optional)
- **Blocks Spotify automatic updates** so patches persist across launches (optional)
- **Static lyrics color themes** (`-lyrics_stat`) and **UI / experimental feature toggles**
- **Disables Sentry & analytics telemetry**
- **34-language interactive installer** with automatic `.bak` backups for clean uninstallation

---

<h1 id="installation--update">Installation / Update</h1>

<h3>Choose installation type:</h3>

<details>
<summary><b>Usual installation (New theme)</b></summary>
<br>

- New theme activated (updated right and left sidebar, cover styling)
- Experimental features enabled
- Interactive prompts during installation

#### Download and run [Install_New_theme.bat](https://raw.githubusercontent.com/Athulpk2005/Freelify/main/Install_New_theme.bat)

or run in **PowerShell**:

```ps1
iex "& { $(iwr -useb 'https://raw.githubusercontent.com/Athulpk2005/Freelify/refs/heads/main/run.ps1') } -new_theme"
```

Mirror:

```ps1
iex "& { $(iwr -useb 'https://cdn.jsdelivr.net/gh/Athulpk2005/Freelify@main/run.ps1') } -m -new_theme"
```

</details>

<details>
<summary><b>Usual installation (Old theme)</b></summary>
<br>

- Forced installation of Spotify `1.2.13.661.ga588f749` (last build with the classic theme)
- Old theme activated + automatic Spotify update blocking
- Experimental features enabled

#### Download and run [Install_Old_theme.bat](https://raw.githubusercontent.com/Athulpk2005/Freelify/main/Install_Old_theme.bat)

or run in **PowerShell**:

```ps1
iex "& { $(iwr -useb 'https://raw.githubusercontent.com/Athulpk2005/Freelify/refs/heads/main/run.ps1') } -v 1.2.13.661.ga588f749 -confirm_spoti_recomended_over -block_update_on"
```

Mirror:

```ps1
iex "& { $(iwr -useb 'https://cdn.jsdelivr.net/gh/Athulpk2005/Freelify@main/run.ps1') } -m -v 1.2.13.661.ga588f749 -confirm_spoti_recomended_over -block_update_on"
```

</details>

<details>
<summary><b>Full unattended installation</b></summary>
<br>

- New theme activated
- Hides podcasts, episodes, audiobooks, and ad-like sections from the homepage
- Activates static <kbd>spotify</kbd> lyrics theme
- Removes Microsoft Store Spotify if detected, installs recommended desktop version, blocks updates, and launches Spotify when done

#### Download and run [Install_Auto.bat](https://raw.githubusercontent.com/Athulpk2005/Freelify/main/scripts/Install_Auto.bat)

or run in **PowerShell**:

```ps1
iex "& { $(iwr -useb 'https://raw.githubusercontent.com/Athulpk2005/Freelify/refs/heads/main/run.ps1') } -confirm_uninstall_ms_spoti -confirm_spoti_recomended_over -podcasts_off -block_update_on -start_spoti -new_theme -adsections_off -lyrics_stat spotify"
```

</details>

<details>
<summary><b>Installation for Premium accounts</b></summary>
<br>

- Skips ad-blocking patches while keeping the new theme, podcast audio-ad disabling, and experimental features

#### Download and run [Install_Prem.bat](https://raw.githubusercontent.com/Athulpk2005/Freelify/main/scripts/Install_Prem.bat)

or run in **PowerShell**:

```ps1
iex "& { $(iwr -useb 'https://raw.githubusercontent.com/Athulpk2005/Freelify/refs/heads/main/run.ps1') } -premium -new_theme"
```

</details>

<details>
<summary><b>Custom parameters</b></summary>
<br>

All CLI switches (`-podcasts_off`, `-adsections_off`, `-canvashome_off`, `-block_update_on`, `-lyrics_stat`, `-devtools`, `-cache_limit`, `-SpotifyPath`, etc.) are documented in the `param(...)` block at the top of [`run.ps1`](run.ps1).

</details>

---

<h1 id="uninstall">Uninstall</h1>

- Download and run [Uninstall.bat](https://raw.githubusercontent.com/Athulpk2005/Freelify/main/Uninstall.bat) to restore the original `.bak` files (`chrome_elf.dll`, `Spotify.dll`, `Spotify.exe`, `Apps\xpui.spa`) and clean temporary folders.
- Or reinstall the official Spotify desktop client.

---

<h1 id="faq">FAQ</h1>

- **Spicetify:** If you use Spicetify, install Freelify first and apply Spicetify afterward.
- **Support & Bug Reports:** Open an issue in [Issues](https://github.com/Athulpk2005/Freelify/issues).

---

<h1 id="disclaimer">Disclaimer</h1>

Freelify is a tool that modifies the official Spotify desktop client, provided as an evaluation version — use it at your own risk.
