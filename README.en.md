# InventarWorkerService

[Deutsche Einführung](README.md) · [First exercise in English](docs/lernweg.en.md)

The service collects information about hardware and software. Use a made-up processor count to see how a field is written to JSON, a text format for data exchange. You need no credentials, database or service installation.

## Inventory data and field names

1. Open a local copy of `InventarWorkerService` in a terminal.
2. Follow the [exercise and troubleshooting steps](docs/lernweg.en.md).
3. Compare your observation with the [source](https://github.com/hindermath/InventarWorkerService/blob/main/InventarWorkerCommonTest/InventarWorkerCommonModelsTest.cs).

Expect one passing test. In the test file, `ProcessorCount` is set to `4`. The test checks that the output uses a lowercase initial letter and contains `"processorCount":4`.

## Take the next step

A purchasing system expects this exact field name. What could happen with `ProcessorCount` instead of `processorCount`? A case-sensitive reader may miss the value. Record the agreed name and a sample.

- [From the model to the interface](./docs/erste-schritte.md)
- [Project reference and maintenance history (German and English)](README.md)
