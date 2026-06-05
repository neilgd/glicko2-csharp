# 03-upgrade-tfm: Upgrade to .NET 9.0

Update the project's target framework from net48 to net9.0. Update any package references to versions compatible with .NET 9.0. Address any compilation errors arising from API changes between .NET Framework 4.8 and .NET 9.0.

According to the assessment, all 416 analyzed APIs are compatible with .NET 9.0, so no breaking API changes are expected. This should be a straightforward TFM change with potential package updates only.

**Done when**: Project targets net9.0, solution builds with zero errors and zero warnings, all package references compatible with .NET 9.0
