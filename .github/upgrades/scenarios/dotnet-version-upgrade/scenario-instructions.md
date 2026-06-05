# .NET Version Upgrade to .NET 9.0

## Preferences
- **Flow Mode**: Automatic
- **Target Framework**: .NET 9.0 (STS - Standard Term Support)

## Source Control
- **Source Branch**: master
- **Working Branch**: dotnet-version-upgrade
- **Commit Strategy**: Single Commit at End

## Upgrade Options
**Source**: .github/upgrades/scenarios/dotnet-version-upgrade/upgrade-options.md

### Strategy
- Upgrade Strategy: All-at-Once

## Strategy
**Selected**: All-at-Once
**Rationale**: Single project with no dependency graph to manage.

### Execution Constraints
- Single atomic upgrade — all projects updated together
- Validate full solution build after upgrade
- SDK-style conversion must complete before TFM upgrade
- Fix all compilation errors and warnings in single bounded pass
