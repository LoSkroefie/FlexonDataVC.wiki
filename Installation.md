# Installation Guide

## Prerequisites

- .NET 6.0 SDK or later
- Git (for source installation)

## Installation Methods

### 1. Using .NET Tool

```bash
dotnet tool install --global FlexonDataVC
```

### 2. From Source

1. Clone the repository:
```bash
git clone https://github.com/LoSkroefie/FlexonDataVC.git
```

2. Build the project:
```bash
cd FlexonDataVC
dotnet build --configuration Release
```

3. Install locally:
```bash
dotnet tool install --global --add-source ./FlexonDataVC/bin/Release FlexonDataVC
```

## Verification

Verify the installation:
```bash
datagit --version
```

## System Requirements

- Operating System: Windows, Linux, or macOS
- Memory: 2GB RAM minimum
- Disk Space: 100MB for installation
- Additional space for datasets (varies by usage)

## Dependencies

All dependencies are managed through NuGet and will be installed automatically:
- System.Text.Json
- System.IO.Compression

## Upgrading

To upgrade to the latest version:
```bash
dotnet tool update --global FlexonDataVC
```

## Uninstallation

To remove FlexonDataVC:
```bash
dotnet tool uninstall --global FlexonDataVC
```
