<!-- intake-authoring:begin -->
# Lastenheft: Terminal.Gui Migration 1.19.x → 2.x — InventarViewerApp

**Dokument-Status:** Entwurf
**Erstellt:** 2026-03-31
**Betrifft:** `InventarViewerApp/`
**Empfohlener PR:** PR B (nach PR A — Elmish-Entscheidung in CtrlWorkerServiceApp)
**Voraussetzung:** `dotnet test InventarWorkerService.sln` vollständig grün

> Dieses Lastenheft ist Teil einer dreiteiligen Lastenheft-Serie für die
> Terminal.Gui-Migration in InventarWorkerService. Überblick:
> [`Lastenheft_TerminalGui_Migration.md`](specs/intake-authoring-archive/series/inventar-worker-service/legacy-completed/Lastenheft_TerminalGui_Migration.md)

---

## Ausgangslage

`InventarViewerApp` ist die **komplexeste TUI-Komponente** im Solution: 6 Dateien
mit Terminal.Gui-Code, darunter eine kritische thread-sichere UI-Update-Stelle
(`Application.MainLoop.Invoke`), die in Terminal.Gui 2.x entfernt wurde.

| Datei | Stellen | Hinweis |
|-------|---------|---------|
| `TuiApp.cs` | `Application.Init()`, `Application.Run()`, `Application.Shutdown()` | Standardzyklus |
| `UI/MainWindow.cs` | `Application.Run(dialog)` ×2, `Application.RequestStop()`, `Application.MainLoop.Invoke()` ×5, `Application.Top` | **Kritisch** |
| `UI/SettingsDialog.cs` | `Application.RequestStop()` ×2 | — |
| `UI/HardwareView.cs` | Terminal.Gui-Typen (keine `Application.*`-Aufrufe) | Typen-Aktualisierung |
| `UI/SoftwareView.cs` | Terminal.Gui-Typen (keine `Application.*`-Aufrufe) | Typen-Aktualisierung |
| `UI/StatusView.cs` | Terminal.Gui-Typen (keine `Application.*`-Aufrufe) | Typen-Aktualisierung |

**Gesamt:** 6 Dateien, ~13 relevante Stellen

---

## Kritischer Befund: `Application.MainLoop.Invoke()`

`MainWindow.cs` nutzt fünfmal das Muster:

```csharp
// v1.x — entfernt in v2:
Application.MainLoop.Invoke(() =>
{
    // UI-Update aus Hintergrundthread
});
```

`Application.MainLoop` existiert in Terminal.Gui 2.x **nicht mehr**.
Dies ist die einzige echte Breaking-Change-Stelle in InventarViewerApp.

---

## API-Mapping-Tabelle

| v1.19.x | v2.x | Datei |
|---------|------|-------|
| `Application.MainLoop.Invoke(action)` | `Application.Invoke(action)` | `MainWindow.cs` (5×) |
| `Application.Top` | Explizite `Toplevel`-Instanz | `MainWindow.cs`, `TuiApp.cs` |
| `Key.CtrlMask \| Key.ShiftMask \| Key.Q` | `Key.Ctrl + Key.Shift + Key.Q` | `MainWindow.cs` |
| `Key.CtrlMask \| Key.B` | `Key.Ctrl + Key.B` | `MainWindow.cs` |
| `Key.CtrlMask \| Key.ShiftMask \| Key.W` | `Key.Ctrl + Key.Shift + Key.W` | `MainWindow.cs` |
| `new StatusItem(Key.CtrlMask \| Key.B, ...)` | v2-`StatusItem`-Konstruktor prüfen | `MainWindow.cs` |

---

## Anforderungen

### R-TG-IVA-01: Terminal.Gui in InventarViewerApp auf 2.0.0 anheben

```xml
<!-- InventarViewerApp/InventarViewerApp.csproj -->
<PackageReference Include="Terminal.Gui" Version="2.0.0" />
```

### R-TG-IVA-02: `Application.MainLoop.Invoke()` ersetzen

Alle 5 Vorkommen in `UI/MainWindow.cs`:

```csharp
// Vorher:
Application.MainLoop.Invoke(() => { /* UI-Update */ });

// Nachher:
Application.Invoke(() => { /* UI-Update */ });
```

**Wichtig:** `Application.Invoke()` in v2 verhält sich semantisch identisch —
es stellt sicher, dass der Delegate im UI-Thread ausgeführt wird.

### R-TG-IVA-03: `Application.Top` ablösen

`Application.Top` (statische Eigenschaft, v1.x-Stil) wird in `MainWindow.cs`
und `TuiApp.cs` genutzt. Empfohlenes v2-Muster:

```csharp
// v2-Empfehlung (TuiApp.cs):
Application.Init();
var top = new Toplevel();
Application.Run(top);
Application.Shutdown();
```

### R-TG-IVA-04: Key-Binding-Syntax auf v2 umstellen

Alle `Key.CtrlMask`-Ausdrücke in `MainWindow.cs` gemäß Mapping-Tabelle ersetzen.
`StatusItem`-Konstruktor-Signatur in v2 verifizieren.

### R-TG-IVA-05: Alle bestehenden Tests müssen grün bleiben

```bash
dotnet test InventarWorkerService.sln --collect:"XPlat Code Coverage" \
  --results-directory ./TestResults
```

Coverage-Ziel: ≥ 70% (Minimum), ≥ 80% (Ziel).

### R-TG-IVA-06: FakeDriver-Tests einführen (Folge-PR)

Terminal.Gui 2.x bietet `FakeDriver` für Headless-Tests. Aktuell gibt es
**keine** TUI-Tests in InventarViewerApp. Nach der Migration sollen
FakeDriver-basierte Tests für die kritischsten UI-Pfade ergänzt werden:
mindestens CSV-Import-Dialog, Settings-Dialog und Quit-Shortcut.

Dies ist **kein Pflichtziel dieses Migrations-PRs**, sondern ein eigener Folge-PR.

---

## Abnahmekriterien

| ID | Kriterium |
|----|-----------|
| AK-TG-IVA-01 | `InventarViewerApp.csproj` referenziert Terminal.Gui ≥ 2.0.0 |
| AK-TG-IVA-02 | `Application.MainLoop.Invoke()` vollständig durch `Application.Invoke()` ersetzt (5 Stellen) |
| AK-TG-IVA-03 | `Application.Top` durch explizite `Toplevel`-Instanz ersetzt |
| AK-TG-IVA-04 | Alle `Key.CtrlMask`-Ausdrücke durch v2-Syntax ersetzt |
| AK-TG-IVA-05 | `dotnet test InventarWorkerService.sln` vollständig grün; Coverage ≥ 70% |
| AK-TG-IVA-06 | TUI startet und beendet sich sauber (manueller Smoke-Test) |

---

## Nicht im Scope dieses PRs

- `CtrlWorkerServiceApp` und `CtrlWorkerServiceCmdlet` (eigene Lastenhefte)
- FakeDriver-Tests (Folge-PR, R-TG-IVA-06)
- Neue Features oder Änderungen an der Datenbankschicht

---

## Hinweis für Lernende

**Deutsch:** Das `Application.MainLoop.Invoke()`-Muster zeigt ein klassisches
Problem in UI-Frameworks: **Hintergrundthreads dürfen UI-Elemente nicht direkt
ändern** — die Änderung muss in den UI-Thread „geposted" werden.
Terminal.Gui 2.x hat diesen Mechanismus vereinfacht: `Application.Invoke()`
ersetzt direkt das umständlichere `Application.MainLoop.Invoke()`.
Dasselbe Konzept findet sich in WPF (`Dispatcher.Invoke`), WinForms
(`Control.Invoke`) und Avalonia (`Dispatcher.UIThread.Post`).

**English:** The `Application.MainLoop.Invoke()` pattern illustrates a classic
UI-framework problem: **background threads must not directly modify UI elements**
— changes must be „posted" to the UI thread.
Terminal.Gui 2.x simplified this: `Application.Invoke()` directly replaces the
more cumbersome `Application.MainLoop.Invoke()`.
The same concept appears in WPF (`Dispatcher.Invoke`), WinForms
(`Control.Invoke`), and Avalonia (`Dispatcher.UIThread.Post`).

---

## Spec-Kit-Intake-Reife / Spec Kit Intake Readiness

Dieses Lastenheft ist als Eingabedatei fuer einen spaeteren `/speckit-specify`-Lauf vorgesehen. Vor dem Start muss der aktuelle Repository-Stand geprueft werden, damit bereits erledigte oder ueberholte Punkte nicht erneut umgesetzt werden.

*This requirements document is intended as input for a later `/speckit-specify` run. Before starting, check the current repository state so already completed or superseded items are not implemented again.*

Der spaetere Lauf muss mindestens klassifizieren:

- `Applicable`: gilt fuer diesen Lauf und braucht Umsetzung oder Evidenz.
- `AlreadySatisfied`: ist im aktuellen Stand bereits nachweisbar erledigt.
- `N/A`: gilt fuer diesen Lauf nicht und braucht eine kurze Begruendung.
- `Open`: gilt, ist aber noch nicht ausreichend geklaert oder belegt.
- `FollowUp`: fachlich relevant, aber nicht Teil dieses Laufs.

## Kopierbarer `/speckit-specify`-Prompt / Copyable `/speckit-specify` Prompt

```text
Ersetzter Alt-Prompt: speckit-specify Nutze Lastenheft_TG_Migration_InventarViewerApp.md als verbindliche Eingabedatei. Erstelle die Feature-Spezifikation fuer einen Terminal.Gui-Migrations- und Kompatibilitaetslauf im Repository InventarWorkerService.

Ziel: Pruefe das Lastenheft gegen den aktuellen Repository-Stand und erstelle eine belastbare Spec-Kit-Spezifikation, die fuer Auszubildende, Entwickler*innen, Reviewer und KI-Agenten nachvollziehbar ist.

Pflichtpunkte:
- Lies dieses Lastenheft vollstaendig und uebernehme vorhandene Anforderungen, Scope-Grenzen, Reihenfolgehinweise und Akzeptanzkriterien.
- Pruefe, welche Punkte bereits umgesetzt, ueberholt oder noch offen sind.
- Klassifiziere Anforderungen als `Applicable`, `AlreadySatisfied`, `N/A`, `Open` oder `FollowUp`.
- Plane nur `Applicable`-Punkte fuer diesen Lauf.
- Dokumentiere fuer `N/A` und `FollowUp` jeweils eine kurze Begruendung.
- Beachte `constitution.md`, `.specify/memory/constitution.md`, AGENTS/CLAUDE/GEMINI/Copilot-Guidance, installierte Spec-Kit-Presets, Secure-Development-Basis, A11Y-Regeln, CEFR-B2-Verstaendlichkeit und didaktische Kommentar-Governance.
- Starte keinen weiteren Lastenheft-Lauf und kombiniere mehrere Lastenhefte nur, wenn die Kopplung fachlich begruendet und dokumentiert ist.

Erzeuge eine Spezifikation mit Scope, Nicht-Zielen, Anforderungen, Abhaengigkeiten, Akzeptanzkriterien, Risiken, Teststrategie, Evidenzpfaden und offenen Folgepunkten.
```
<!-- intake-authoring:prompts -->
## Kopierbare Spec-Kit-Prompts / Copy-Ready Spec Kit Prompts

Die folgenden Alternativen starten keinen Lauf automatisch. Der autonome
Prompt ist auf `LocalImplementation` begrenzt und erteilt keine Remote-,
PR-, Merge-, Bypass-, Secret- oder Provider-Berechtigung.

*The alternatives below do not start a run automatically. The autonomous
prompt is limited to `LocalImplementation` and grants no remote,
pull-request, merge, bypass, secret, or provider authority.*

### Specify

<!-- spec-kit-command-id: speckit.specify -->
```text
$speckit-specify Use Lastenheft_TG_Migration_InventarViewerApp.md as the binding intake. Preserve its scope, non-goals, ordering, governance, evidence, and acceptance criteria. Create or update only the matching feature specification. Do not implement, commit, push, create a pull request, merge, or start another feature.
```

### Autonomous

<!-- spec-kit-command-id: speckit.autonomous -->
```text
$speckit-autonomous Execute one complete autonomous Spec Kit run using Lastenheft_TG_Migration_InventarViewerApp.md as the binding intake. Delivery mode: LocalImplementation. Preserve all scope, ordering, security, accessibility, evidence, and acceptance boundaries. Do not push, create or merge a pull request, use bypass authority, expose secrets, or start a follow-up feature.
```
<!-- intake-authoring:end -->
