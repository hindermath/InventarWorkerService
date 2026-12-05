<!-- intake-authoring:begin -->
# Lastenheft: Sandbox-gestuetzte Secure-Development-Haertung

**Dokumenttyp:** Spec-Kit Intake / Lastenheft  
**Status:** Vorbereitung fuer spaeteren Spec-Kit-Lauf, kein gestarteter Lauf  
**Projekt:** InventarWorkerService  
**Zielgruppe:** Fachinformatiker*innen in Ausbildung, Entwickler*innen, Reviewer und KI-Agenten

## Lesehilfe / Reading guide

Grundkenntnisse in C# und im Umgang mit Dateien und dem Terminal genügen.
Spec Kit, Container und Sicherheitsstandards musst du noch nicht kennen.
Ein Intake ist ein vorbereitendes Lastenheft. Eine Sandbox begrenzt, was
Programme sehen und ändern dürfen. Ein Mount macht einen ausgewählten Ordner
in der Sandbox verfügbar. Ein Build übersetzt den Quellcode. Sein Nachweis
ist ein Protokoll mit dem geprüften Quellstand und Ergebnis. Ein Smoke-Check
prüft kurz, ob die wichtigsten Funktionen starten. Ein Hash ist ein
Fingerabdruck einer Datei. CI führt Prüfungen automatisch aus. A11Y steht
für Barrierefreiheit. CEFR B2 beschreibt ein verständliches Sprachniveau;
WCAG 2.2 AA ist der Maßstab für veröffentlichte barrierefreie Dokumentation.

Beginne mit Ziel, Eingaben und Nicht-Zielen. `Specify` bereitet nur die
Spezifikation vor. `Autonomous` braucht einen eigenen Auftrag.
`LocalImplementation` erlaubt lokale Arbeit, aber keine Veröffentlichung.
Der Serienstatus `Eligible` ist keine Startfreigabe. Die fachliche
Voraussetzung ist der dokumentierte Feature-002-Abschluss.

*Basic C#, file and terminal skills are enough. No prior knowledge of Spec
Kit, containers or security standards is needed. An intake is an initial
requirements document. A sandbox limits what programs can see or change.
A mount makes a selected folder available inside it. A build compiles source;
its log records the revision and result. A smoke check checks that key
functions start. A hash is a content fingerprint. CI runs checks
automatically. A11Y means accessibility. CEFR B2 is a readability level;
WCAG 2.2 AA is the target for published accessible documentation.*

*Start with the goal, inputs and non-goals. Specify prepares only the
specification. Autonomous needs a separate request. LocalImplementation
allows local work, not publication. Eligible does not grant permission to
start. The documented Feature 002 completion remains the prerequisite.*

## Ziel / Goal

Dieses Lastenheft beschreibt einen spaeteren Spec-Kit-Lauf, der prueft, wie dieses Level-2-Repository sicher, nachvollziehbar und ausbildungsgeeignet in oder mit der `absdd-image-sandbox` bearbeitet werden kann. Der Lauf soll die sichere Entwicklung vorbereiten und dokumentieren, aber in diesem Intake noch keine technische Haertung ausfuehren.

*This intake describes a later Spec Kit run that checks how this level-2 repository can be worked on securely, traceably, and in a training-friendly way in or with `absdd-image-sandbox`. The run should prepare and document secure development, but this intake does not execute technical hardening yet.*

## Projektkontext / Project Context

| Feld / Field | Wert / Value |
|---|---|
| Runtime / Language | .NET 11 (`net11.0`, SDK `11.0.100`) / C# 15 als Umsetzungsbasis: Worker/API, Harvester, Terminal-UI, gemeinsame Bibliotheken, SQLite/MongoDB/PostgreSQL |
| Build & Test Baseline | dotnet restore/build/test on InventarWorkerService.sln; MSTest unit/integration tests; Playwright setup when required |
| Docs / A11Y Baseline | DocFX output and learner-facing docs require text-oriented A11Y review; generated api/ and _site/ remain build artefacts |
| Statistics Baseline | Manual conservative 80; repo-specific Thorsten-Solo 100 lines/workday unless all agent files change it |
| Agent Surfaces | AGENTS.md, CLAUDE.md, GEMINI.md, .github/copilot-instructions.md, Spec-Kit surfaces |

## Build-Nachweise wiederverwenden / Reuse build evidence

Der [native macOS-ARM64-Build in PR #123](https://github.com/hindermath/InventarWorkerService/pull/123)
und der ABS-DD-Release-Build vom 5. Dezember 2026 sind getrennte Nachweise.
In ABS-DD bestand `InventarWorkerService.sln` für Commit `b5ef3253473d9017847618ca343a13bc6211166b`
unter Linux/ARM64 mit SDK `11.0.100`, Image-ID `9faa59f0483e`
(Exitcode 0, 1 Build-Warnungen; Protokoll-SHA-256 `0f21b1455f9c27632fe3829c6377772d2d58ab2375f67afc5ecdc67b6d6552dd`).
Der ABS-DD-Build belegt den damaligen `net11.0`-/C#-14-Stand, nicht die Umstellung auf C# 15. Ältere .NET-10-Belege gelten nur für ihren jeweiligen Quellcommit.
Einen gebundenen Build nicht wiederholen. Tests, Smoke-Checks und
Projektfreigabe bleiben getrennt nachzuweisen.

*Reuse the native build and the separately recorded ABS-DD build only for
their matching revision, platform and purpose. The ABS-DD build covers the previous `net11.0`/C# 14 revision, not the change to C# 15. Tests, smoke checks and
project approval need separate evidence.*

## Eingaben / Inputs

- Zentrale Richtlinie `docs/secure-development/Richtlinie_Sichere-Entwicklung.md`.
- `docs/secure-development/checklisten/CL_12_Agentische-KI-Sandbox.md`.
- `docs/secure-development/mitgeltende-dokumente/Leitlinie_Sichere-Entwicklungs-Sandbox.md`.
- [Archivierter Feature-002-Intake](specs/intake-authoring-archive/series/inventar-worker-service/002-secure-development-hardening/Lastenheft_Secure-Development-Hardening.md) als bindender fachlicher Vorgänger (`HardCompletionGate`).
- Die acht Governance-Presets: `security-governance`, `architecture-governance`, `isaqb-architecture-governance`, `a11y-governance`, `cross-platform-governance`, `agent-parity-governance`, `autonomous-run-governance`, `parallel-autonomous-run-governance`.
- Sandbox-Kontext `container-images/absdd-image-sandbox`.

## Scope

- Pruefen, welche Projektpfade in die Sandbox gemountet werden duerfen.
- Pruefen, welche Schreibgrenzen fuer KI-Agenten gelten muessen.
- Pruefen, ob Build, Test, Dokumentation und relevante Smoke-Checks in der Sandbox sinnvoll laufen koennen.
- Pruefen, welche Secrets, Tokens, Nutzerprofile, Caches oder lokalen Tooldaten ausserhalb des Repositories bleiben muessen.
- Pruefen, welche SBOM-, Dependency-, Scan- und Review-Nachweise fuer spaetere Haertung erforderlich sind.
- Pruefen, welche `docs/security/`-Nachweise im spaeteren Lauf neu erstellt oder aktualisiert werden muessen.

## Nicht-Ziele / Non-Goals

- Kein Start eines Spec-Kit-Laufs durch dieses Dokument.
- Keine direkte Codeaenderung.
- Keine automatische technische Haertung.
- Kein automatisches Fuellen von `docs/security/`.
- Keine Aenderung am `absdd-image-sandbox`-Image.
- Keine Behauptung, dass alle MSL-Toolchains in der Sandbox bereits vollstaendig vorhanden sind.

## Anforderungen / Requirements

1. Der spaetere Spec-Kit-Lauf dokumentiert `Applicable`, `N/A` oder `Open` fuer alle einschlaegigen Sandbox- und Secure-Development-Pruefpunkte.
2. Der Lauf nennt konkrete Evidenzpfade fuer Mounts, Schreibrechte, Agenten-Konfiguration, Build/Test, SBOM/Dependency-Audit und Review.
3. Der Lauf beschreibt, welche Arbeiten sinnvoll in der Sandbox stattfinden und welche lokal oder in CI bleiben muessen.
4. Der Lauf prueft, ob die Sandbox ausreichend sicher ist, ohne die Arbeitsfaehigkeit fuer Auszubildende und Entwickler*innen unnoetig einzuschraenken.
5. Der Lauf nutzt DE/EN, CEFR B2 und WCAG 2.2 AA fuer nutzerseitige Dokumentation.
6. Offene Punkte werden als Folgeaufgaben dokumentiert, nicht stillschweigend ausgelassen.

## Akzeptanzkriterien / Acceptance Criteria

- `spec.md`, `plan.md` und `tasks.md` eines spaeteren Spec-Kit-Laufs nennen die Sandbox-Anwendbarkeit und Evidenzpfade.
- Der archivierte Feature-002-Intake bleibt der bindende fachliche Vorgänger. Eine dokumentierte Berechtigung zum Start ist weiterhin erforderlich.
- Keine projektspezifischen Secrets oder privaten Host-Pfade werden in versionierte Dateien uebernommen.
- Der Lauf entscheidet nachvollziehbar, ob und wie `absdd-image-sandbox` fuer dieses Projekt genutzt werden kann.
- Falls ein Pruefpunkt nicht greift, steht `N/A` mit kurzer Begruendung im jeweiligen Artefakt.

## Optimaler Spec-Kit Specify Prompt

```text
Ersetzter Alt-Prompt: speckit-specify Nutze Lastenheft_Sandbox-gestuetzte-Secure-Development-Haertung.md als verbindliche Eingabedatei. Erstelle die Feature-Spezifikation fuer einen Sandbox-gestuetzten Secure-Development-Haertungslauf im Repository InventarWorkerService.

Ziel: Pruefe, wie InventarWorkerService sicher, nachvollziehbar und ausbildungsgeeignet in oder mit der absdd-image-sandbox bearbeitet werden kann. Starte keine Implementierung und fuehre keine technische Haertung aus.

Beruecksichtige:
- Richtlinie Sichere Entwicklung.
- CL_12 Agentische KI in Sandbox-Umgebungen.
- Leitlinie_Sichere-Entwicklungs-Sandbox.md.
- specs/intake-authoring-archive/series/inventar-worker-service/002-secure-development-hardening/Lastenheft_Secure-Development-Hardening.md (abgeschlossener, bindender Vorgänger).
- Alle acht Governance-Presets mit auditfaehigen Applicable/N/A/Open-Entscheidungen.
- Projektkontext: .NET 11 (`net11.0`, SDK `11.0.100`) / C# 15 als Umsetzungsbasis: Worker/API, Harvester, Terminal-UI, gemeinsame Bibliotheken, SQLite/MongoDB/PostgreSQL.
- Build/Test-Baseline: dotnet restore/build/test on InventarWorkerService.sln; MSTest unit/integration tests; Playwright setup when required.
- Dokumentations- und A11Y-Basis: DocFX output and learner-facing docs require text-oriented A11Y review; generated api/ and _site/ remain build artefacts.
- Keine Secrets, privaten Host-Pfade oder lokalen Nutzerprofile in versionierte Dateien uebernehmen.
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
$speckit-specify Use Lastenheft_Sandbox-gestuetzte-Secure-Development-Haertung.md as the binding intake. Preserve its scope, non-goals, ordering, governance, evidence, and acceptance criteria. Create or update only the matching feature specification. Do not implement, commit, push, create a pull request, merge, or start another feature.
```

### Autonomous

<!-- spec-kit-command-id: speckit.autonomous -->
```text
$speckit-autonomous Execute one complete autonomous Spec Kit run using Lastenheft_Sandbox-gestuetzte-Secure-Development-Haertung.md as the binding intake. Delivery mode: LocalImplementation. Preserve all scope, ordering, security, accessibility, evidence, and acceptance boundaries. Do not push, create or merge a pull request, use bypass authority, expose secrets, or start a follow-up feature.
```
<!-- intake-authoring:end -->
