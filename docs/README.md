# SystemRekonstruktion

Version: 1.0.0

Dieses Repository enthaelt Skripte zur vollautomatischen Sicherung und Rekonstruktion
von Windows-Systemen in Multi-Boot-Umgebungen.

## Komponenten

- Paketlisten-Export (WinGet, Chocolatey, pip)
- Settings-Backup (AppData, ProgramData, Registry)
- Automatischer Rebuild nach Clean-Install
- Logging
- Multi-Boot-Pfadlogik
- Runtime-Skripte unter D:\cmd

## Phasen

### Sicherung
- 01_Export_Paketquellen.ps1
- 02_Backup_Settings.ps1

### Wiederherstellung / Rebuild
- 03_Restore_Settings.ps1
- 04_Rebuild_System.ps1

### Setup
- 90_Setup_Runtime.ps1

Alle Skripte unterstuetzen das Flag `-h` fuer Hilfe.
