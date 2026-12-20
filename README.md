# Autoruns 14.3 Download for Windows (x64)

![version](https://img.shields.io/badge/version-14.3-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4) ![installer](https://img.shields.io/badge/installer-3.04_MB-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## Overview

Autoruns lists every program, service, driver and task that starts with Windows or at sign-in, and lets you disable an entry without hunting through the registry by hand.

<p align="center">
  <a href="https://github.com/autcisel/Autoruns/releases/tag/14.3" rel="nofollow">
    <img src="https://img.shields.io/badge/DOWNLOAD-Autoruns_14.3_%C2%B7_3.04_MB-00C853?style=for-the-badge&logo=windows&logoColor=white" alt="Download Autoruns">
  </a>
</p>

| Version | OS | License | Size | SHA-256 |
|---|---|---|---|---|
| 14.3 | Windows 10 / 11, Server 2016+ (x64) | Free (Microsoft Sysinternals) | 3.04 MB | Published in the release assets (`SHA256SUMS.txt`) |

## Key Features

Autoruns reads the places Windows uses to launch code and presents them in one table: entry name, description, publisher, image path, timestamp and launch status. The default view hides Microsoft-signed entries so that third-party autostarts stand out. A checkbox disables an entry; the change is written to the same registry key or folder the entry came from, so it survives a reboot.

The coverage goes well beyond the Run keys that Task Manager shows:

| Category | Examples |
|---|---|
| Logon | Run, RunOnce, startup folders, Winlogon shell |
| Services and drivers | Kernel drivers, auto-start services |
| Scheduled tasks | Task Scheduler jobs |
| Explorer | Shell extensions, context menu handlers, browser helper objects |
| Image hijacks | Debugger and ifeo entries |
| WMI | Event subscription consumers |
| Known DLLs | Redirected system libraries |
| Office and browsers | Add-ins, extensions, plugins |

Two features make it a diagnostic tool rather than a list:

- **Code signing check.** Each entry shows whether the binary is signed and by whom; unsigned entries in a system folder are worth a second look.
- **VirusTotal lookup.** With a configured API key, hashes are checked against the service and the result appears in a column.

The command-line twin, `autorunsc.exe`, produces the same data as text, CSV or XML. It is the part most useful for scripts and incident reports.

Three jobs come up again and again. Triage: a machine runs slowly and the logon list has twenty entries nobody recognises. Cleanup: a decommissioned tool left a service and a scheduled task behind. Audit: a spreadsheet needs every autostart on a fleet, with publisher and hash. The graphical build covers the first two; the console build covers the third, and it is the one to script.

## Works with

| | |
|---|---|
| OS | Windows 10, Windows 11, Windows Server 2016 and newer |
| Architecture | x64 (x86 build included for 32-bit systems) |
| RAM | 512 MB free |
| Disk | ~10 MB for the unpacked tools |
| Network | Optional; needed for VirusTotal lookups |
| Rights | Administrator for the full list, including services and drivers |
| Install | None; the archive is portable |

## Install

1. Download `Autoruns.zip` and extract it to a folder such as `C:\Tools\Autoruns`.
2. Run `Autoruns64.exe` as administrator.
3. Accept the licence prompt on first launch.
4. Wait for the scan to finish; the status bar shows progress across all categories.
5. Use **Options → Hide Microsoft entries** to focus on third-party autostarts, and **Options → Verify code signatures** to check publishers.

Nothing is written to Program Files and no service is installed. To remove the tool, delete the folder.

## Silent install

There is no installer, so there is no silent switch. For a fleet, copy the unpacked folder and run the console build:

```cmd
Autorunsc64.exe -accepteula -a * -s -h -o csv > "%COMPUTERNAME%-autoruns.csv"
```

Flags worth knowing:

| Flag | Meaning |
|---|---|
| `-a *` | All autorun categories |
| `-s` | Verify signatures |
| `-h` | Include hidden entries |
| `-o csv` | Output format |
| `-z` | Scan an offline Windows installation |
| `-vt` | Submit hashes to VirusTotal |

The `-accepteula` flag is required on a fresh machine, otherwise the tool waits for a dialogue.

## Verify the download

```powershell
Get-FileHash .\Autoruns.zip -Algorithm SHA256
```

Compare the result with `SHA256SUMS.txt` in the release assets. Because the archive is not signed as a package, the hash is the main integrity check; individual executables inside are signed by Microsoft and can be verified from the file properties.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| List is nearly empty | Not running elevated | Restart `Autoruns64.exe` as administrator |
| VirusTotal column stays blank | No API key or no network | Enter the key under Options → VirusTotal |
| Some entries show “Access denied” | Protected process or driver | Run as SYSTEM with PsExec for those entries |
| SmartScreen blocks the ZIP | Fresh, low-reputation archive | Check the hash, then allow the file |
| `autorunsc` prints nothing | Missing `-accepteula` | Add the flag before the output switch |
| Offline scan finds nothing | Wrong drive letter or hive path | Point `-z` at the Windows folder on the mounted disk |

## FAQ

**Is Autoruns free?**
Yes. It is published by Microsoft Sysinternals and free to use, including in commercial environments.

**Does it remove malware?**
No. It shows and disables autostart entries. Removing the underlying file is a separate step, and disabling an entry does not delete it.

**Can it scan a disk that is not running?**
Yes, with `-z` on the command line, pointed at the offline Windows folder. This is the usual path for analyzing a disk pulled from an infected machine.

**Why do I not see Microsoft entries?**
The default filter hides signed Microsoft entries. Clear **Options → Hide Microsoft entries** to show everything.

Extract the archive, run the 64-bit build as administrator, and read the first unsigned entry in the logon list.
