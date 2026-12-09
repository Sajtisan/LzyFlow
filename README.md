# LzyFlow

**LzyFlow** is a local-first Linux file organizer that routes downloads into
appropriate destinations and adapts the folder structure as related files
accumulate.

> **Status:** specification complete — implementation is beginning against
> the [milestone calendar](docs/adr/ADR-0001-thesis-slice-and-milestones.md).

## Documentation

The repository currently emphasizes its specification: every load-bearing
decision is recorded, dated, and cross-referenced. Start with the
[project hub](docs/README.md) — status, reading paths, and the full
decision landscape.

## Development

Targets the .NET 10 SDK on Linux:

```bash
dotnet restore LzyFlow.slnx
dotnet build LzyFlow.slnx
dotnet test LzyFlow.slnx
dotnet format LzyFlow.slnx --verify-no-changes   # before pull requests
```

## License

Licensed under the [Apache License 2.0](LICENSE).
