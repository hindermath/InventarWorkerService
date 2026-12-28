# InventarWorkerService – Inventardaten und Feldnamen

[English](lernweg.en.md) · [Projektübersicht](../README.md)

Der Dienst sammelt Angaben zu Geräten und Software. Prüfe an einer erfundenen Prozessorzahl, wie ein Datenfeld in das Textformat JSON gelangt. Dafür brauchst du keine Zugangsdaten, Datenbank oder Dienstinstallation.

## Wo fange ich an?

Öffne deine lokale Kopie von `InventarWorkerService`. Gib `git rev-parse --show-toplevel` ein.
Öffne den angezeigten Ordner im Terminal. Er enthält `InventarWorkerCommonTest/InventarWorkerCommonModelsTest.cs`.

Prüfe mit `dotnet --version`, ob das .NET-Entwicklungspaket (SDK) 11 verfügbar ist. Der erste Lauf kann Pakete aus dem Internet laden und lokale Build-Dateien erzeugen.

## Ausprobieren

PowerShell 7 und Bash verwenden hier denselben Befehlssatz.

```powershell
dotnet test InventarWorkerCommonTest/InventarWorkerCommonTest.csproj --filter FullyQualifiedName~SystemTextJsonContractTests
```

## Ergebnis prüfen

Erwarte einen bestandenen Test. In der Testdatei erhält `ProcessorCount` den Wert `4`. Der Test prüft im erzeugten Text den Feldnamen mit kleinem Anfangsbuchstaben und den Wert `"processorCount":4`.

Bei null gefundenen Tests prüfe den Filter und den Projektnamen. Ein Lauf ohne passenden Test beantwortet die Frage nicht.

## Beobachtung erklären

Ein Einkaufssystem erwartet genau diesen Feldnamen. Was passiert bei `ProcessorCount` statt `processorCount`? Ein Programm, das die Schreibweise genau prüft, kann den Wert übersehen. Halte den vereinbarten Namen und ein Beispiel fest.

[Quelle der Übung lesen](https://github.com/hindermath/InventarWorkerService/blob/main/InventarWorkerCommonTest/InventarWorkerCommonModelsTest.cs) · [Vom Modell zur Schnittstelle](../docs/erste-schritte.md)
