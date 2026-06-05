# 03-upgrade-tfm: Upgrade to .NET 9.0

Update the project's target framework from net48 to net9.0. Update any package references to versions compatible with .NET 9.0. Address any compilation errors arising from API changes between .NET Framework 4.8 and .NET 9.0.

According to the assessment, all 416 analyzed APIs are compatible with .NET 9.0, so no breaking API changes are expected. This should be a straightforward TFM change with potential package updates only.

## Research Findings

**Current State**:
- **Project**: Glicko2.csproj (SDK-style format after task 02)
- **Current TFM**: net48 (single-targeted)
- **Target TFM**: net9.0
- **Packages**: None (no PackageReference entries)
- **Framework References**: System.Data.DataSetExtensions, Microsoft.CSharp

**Assessment Data**:
- **API Compatibility**: 416 APIs analyzed, all compatible with .NET 9.0
- **Package Issues**: None
- **Expected Challenges**: None identified

**Upgrade Actions**:
1. Replace `<TargetFramework>net48</TargetFramework>` with `<TargetFramework>net9.0</TargetFramework>`
2. Remove explicit framework references (System.Data.DataSetExtensions, Microsoft.CSharp) — .NET 9.0 includes these by default
3. Restore packages
4. Build and fix any warnings

**Done when**: Project targets net9.0, solution builds with zero errors and zero warnings, all package references compatible with .NET 9.0
