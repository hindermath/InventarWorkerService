# InventarWorkerService – Inventory data and field names

[Deutsch](lernweg.md) · [Project overview](../README.en.md)

The service collects information about hardware and software. Use a made-up processor count to see how a field is written to JSON, a text format for data exchange. You need no credentials, database or service installation.

## Where to start

Open your local copy of `InventarWorkerService`. Run `git rev-parse --show-toplevel` and open the
printed directory in your terminal. It contains `InventarWorkerCommonTest/InventarWorkerCommonModelsTest.cs`.

Use `dotnet --version` to check for the .NET development kit (SDK) 11. The first run may download packages and create local build files.

## Try it

PowerShell 7 and Bash use the same commands here.

```powershell
dotnet test InventarWorkerCommonTest/InventarWorkerCommonTest.csproj --filter FullyQualifiedName~SystemTextJsonContractTests
```

## Check the result

Expect one passing test. In the test file, `ProcessorCount` is set to `4`. The test checks that the output uses a lowercase initial letter and contains `"processorCount":4`.

If no test is found, check the filter and the project name. A run with zero matching tests leaves the question open.

## Explain your observation

A purchasing system expects this exact field name. What could happen with `ProcessorCount` instead of `processorCount`? A case-sensitive reader may miss the value. Record the agreed name and a sample.

[Read the source for this exercise](https://github.com/hindermath/InventarWorkerService/blob/main/InventarWorkerCommonTest/InventarWorkerCommonModelsTest.cs) · [From the model to the interface](../docs/erste-schritte.md)
