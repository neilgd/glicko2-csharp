# 02-sdk-conversion: Convert project to SDK-style format

Convert Glicko2.csproj from legacy .NET Framework project format to modern SDK-style format while remaining on .NET Framework 4.8. This structural change simplifies the project file and is a prerequisite for upgrading to .NET 9.0.

The project currently uses the old-style csproj format with verbose file listings and MSBuild imports. SDK-style projects are more concise, automatically include files by convention, and support modern .NET target frameworks.

## Research Findings

**Current Project Structure:**
- **Project File**: D:\Code\glicko2-csharp\Glicko2.csproj
- **Format**: Legacy .NET Framework (ToolsVersion="12.0")
- **Current TFM**: .NET Framework 4.8 (v4.8)
- **Project Type**: Class library
- **Source Files**: 5 C# files (manually listed in project file)
  - Properties\AssemblyInfo.cs
  - src\Rating.cs
  - src\RatingCalculator.cs
  - src\RatingPeriodResults.cs
  - src\Result.cs
- **Dependencies**: Standard .NET Framework references (System, System.Core, System.Xml.Linq, etc.)
- **Package Management**: No packages.config detected, no NuGet packages

**Conversion Actions:**
1. Use `convert_project_to_sdk_style` tool for automated conversion
2. Verify TFM remains net48 (no upgrade during conversion)
3. Build project to verify successful conversion
4. Ensure all 5 source files remain included

**Done when**: Glicko2.csproj is SDK-style format, project builds successfully on net48, all source files and dependencies preserved
