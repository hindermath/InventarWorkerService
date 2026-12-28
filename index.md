---
_layout: landing
---

# InventarWorkerService Dokumentation / Documentation

> GitHub Pages: <https://hindermath.github.io/InventarWorkerService/>

## Schnellzugriff / Quick Access

- [Einleitung / Introduction](docs/einleitung.md)
- [Erste Schritte / First Steps](docs/erste-schritte.md)
- [README im Repository / Repository README](README.md)
- [Datenmodell für Hardware / Hardware data model](xref:InventarWorkerCommon.Models.Hardware)
- [Dienststeuerung / Service control](xref:CtrlWorkerCommon.Controller)
- [PowerShell-Befehle / PowerShell commands](xref:CtrlWorkerServiceCmdlet)

## API-Umfang / API Scope

- Enthalten sind die wiederverwendbaren oder von aussen relevanten Projekte `InventarWorkerCommon`, `CtrlWorkerCommon` und `CtrlWorkerServiceCmdlet`.
- Included are the reusable or externally relevant projects `InventarWorkerCommon`, `CtrlWorkerCommon`, and `CtrlWorkerServiceCmdlet`.
- Nicht Teil der API-Referenz sind Testprojekte, Worker-Executables, TUI-Implementierung und Hilfs-Apps.
- Test projects, worker executables, the TUI implementation, and helper apps are not part of the API reference.

## Fuer Nutzende und Azubis / For Users and Apprentices

- Die GitHub-Pages-Site ist die empfohlene Einstiegsseite fuer veroeffentlichte Dokumentation und API-Referenz.
- The GitHub Pages site is the recommended entry point for published documentation and API reference.
- Lokale Builds mit `docfx docfx.json` erzeugen dieselbe Struktur in `_site/`, ohne `api/` oder `_site/` in Git zu versionieren.
- Local builds with `docfx docfx.json` generate the same structure in `_site/` without versioning `api/` or `_site/` in Git.
