# LzyFlow

**LzyFlow** is a local-first Linux file organizer that routes downloads into
appropriate destinations and adapts the folder structure as related files
accumulate. This is a specification-first BSc thesis project: the
documentation in this repository is the authoritative record of everything
decided so far.

> **Status:** specification complete; implementation beginning against the
> [milestone calendar](docs/adr/ADR-0001-thesis-slice-and-milestones.md).

- **Documentation:** the [project hub](docs/README.md) — status, navigation,
  and every decision record; start there
- **Development:**

```bash
dotnet restore LzyFlow.slnx
dotnet build LzyFlow.slnx
dotnet test LzyFlow.slnx
dotnet format LzyFlow.slnx --verify-no-changes   # before pull requests
```

- **License:** [Apache License 2.0](LICENSE)
