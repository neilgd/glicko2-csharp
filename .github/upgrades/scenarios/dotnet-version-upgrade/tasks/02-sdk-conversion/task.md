# 02-sdk-conversion: Convert project to SDK-style format

Convert Glicko2.csproj from legacy .NET Framework project format to modern SDK-style format while remaining on .NET Framework 4.8. This structural change simplifies the project file and is a prerequisite for upgrading to .NET 9.0.

The project currently uses the old-style csproj format with verbose file listings and MSBuild imports. SDK-style projects are more concise, automatically include files by convention, and support modern .NET target frameworks.

**Done when**: Glicko2.csproj is SDK-style format, project builds successfully on net48, all source files and dependencies preserved
