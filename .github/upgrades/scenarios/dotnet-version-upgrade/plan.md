# .NET 9.0 Upgrade Plan

## Overview

**Target**: Glicko2.csproj (single class library)
**Scope**: .NET Framework 4.8 → .NET 9.0, 1 project (~750 LOC)

### Selected Strategy
**All-At-Once** — All projects upgraded simultaneously in a single operation.
**Rationale**: Single project with no dependency graph to manage, straightforward upgrade path.

## Tasks

### 01-prerequisites: Validate upgrade prerequisites

Verify the development environment is ready for .NET 9.0 upgrade. Confirm .NET 9.0 SDK is installed and accessible. Check for any global.json files that might constrain the SDK version and ensure they're compatible with .NET 9.0.

**Done when**: .NET 9.0 SDK verified installed, no global.json constraints blocking the upgrade

---

### 02-sdk-conversion: Convert project to SDK-style format

Convert Glicko2.csproj from legacy .NET Framework project format to modern SDK-style format while remaining on .NET Framework 4.8. This structural change simplifies the project file and is a prerequisite for upgrading to .NET 9.0.

The project currently uses the old-style csproj format with verbose file listings and MSBuild imports. SDK-style projects are more concise, automatically include files by convention, and support modern .NET target frameworks.

**Done when**: Glicko2.csproj is SDK-style format, project builds successfully on net48, all source files and dependencies preserved

---

### 03-upgrade-tfm: Upgrade to .NET 9.0

Update the project's target framework from net48 to net9.0. Update any package references to versions compatible with .NET 9.0. Address any compilation errors arising from API changes between .NET Framework 4.8 and .NET 9.0.

According to the assessment, all 416 analyzed APIs are compatible with .NET 9.0, so no breaking API changes are expected. This should be a straightforward TFM change with potential package updates only.

**Done when**: Project targets net9.0, solution builds with zero errors and zero warnings, all package references compatible with .NET 9.0

---

### 04-final-validation: Validate upgrade completion

Perform final verification of the upgrade. Build the entire solution, run all tests (if present), and document the upgrade results. Confirm all project metadata is correct and no deprecated patterns remain.

**Done when**: Solution builds successfully, all tests pass (if tests exist), upgrade documented
