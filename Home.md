# WinRepairKit Wiki

Free, open-source Windows 10 / 11 repair toolkit written in Rust. English | [Română](Home-RO)

## Quick start
1. Download `WinRepairKit.exe` from the [latest release](https://github.com/RaulCapelaru/WinRepairKit/releases/latest).
2. Run it (it needs Administrator rights).
3. Pick an action, press **Run**, wait for 100%, restart if asked.

## Which action should I use?
| Situation | Action |
| --- | --- |
| Just checking, change nothing | Quick scan |
| Windows is unstable, crashes, corrupt files | Full repair |
| Full repair did not help, low disk space | Repair + cleanup |
| Windows Update fails or is stuck | Windows Update reset |
| No internet, DNS or connection errors | Network reset |

## FAQ
**Is it safe?** It only runs built-in Windows tools (DISM, SFC, CHKDSK, net, netsh). A restore point is created before repairs.

**Where are the logs?** `Desktop\WinRepairKit_Logs`.

**Windows SmartScreen warns me.** The app is unsigned. Click *More info*, then *Run anyway*. Check the file with `certutil -hashfile WinRepairKit.exe SHA256` and compare with `SHA256SUMS.txt` from the release.

**Progress looks stuck at 20% or 62%.** Normal for DISM, just wait.

**DISM error 0x800f081f.** Source files not found. Connect to the internet, or mount a Windows ISO and run `DISM /Online /Cleanup-Image /RestoreHealth /Source:WIM:D:\sources\install.wim:1 /LimitAccess`.

**SFC says it could not fix some files.** Run Full repair again, then read `SFC_details_*.txt` in the log folder.

**Restore point was skipped.** Windows allows one per 24 hours, the repair continues anyway.

## Links
- [Source code and README](https://github.com/RaulCapelaru/WinRepairKit)
- [Report a problem](https://github.com/RaulCapelaru/WinRepairKit/issues)
- [Support on Ko-fi](https://ko-fi.com/raulcapelaru)