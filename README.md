# UnzipApplicationPackage

This repository contains a PowerShell script that:

- Finds the downloaded application ZIP in a source folder
- Extracts it and locates the nested package ZIP
- Normalizes the package name to `ApplicationPackage.zip`
- Extracts the final package folder
- Removes unneeded folders/files

## Script

- `UnzipApplicationPackage.ps1`

## Required Environment Variables

The script reads these environment variables:

- `SOURCE_DIR`: Folder where the downloaded ZIP exists
- `DESTINATION_DIR`: Folder where output should be created

## Local Usage

PowerShell example:

```powershell
$env:SOURCE_DIR = "C:\\agent\\_work\\1\\s\\input"
$env:DESTINATION_DIR = "C:\\agent\\_work\\1\\s\\output"

./UnzipApplicationPackage.ps1
```

## Azure DevOps Pipeline Usage

You can run this script in a pipeline with a PowerShell task and pass the required environment variables.

### Minimal YAML Example

```yaml
trigger:
- main

pool:
  vmImage: windows-latest

steps:
- checkout: self

- task: PowerShell@2
  displayName: "Run UnzipApplicationPackage script"
  inputs:
    targetType: filePath
    filePath: "$(Build.SourcesDirectory)/UnzipApplicationPackage.ps1"
    pwsh: false
  env:
    SOURCE_DIR: "$(Build.SourcesDirectory)/input"
    DESTINATION_DIR: "$(Build.ArtifactStagingDirectory)/output"
```

## Typical Pipeline Flow

1. Download or copy your installer ZIP into `$(Build.SourcesDirectory)/input`.
2. Run `UnzipApplicationPackage.ps1` with `SOURCE_DIR` and `DESTINATION_DIR`.
3. Publish `$(Build.ArtifactStagingDirectory)/output` as a pipeline artifact.

### Optional Publish Step

```yaml
- task: PublishBuildArtifacts@1
  displayName: "Publish processed package"
  inputs:
    pathToPublish: "$(Build.ArtifactStagingDirectory)/output"
    artifactName: "ApplicationPackage"
```

## Notes

- The script expects ZIP names and folders matching `ApplicationPackage` patterns.
- It clears and recreates a working directory inside `DESTINATION_DIR`.
- Run on a Windows agent because the script uses Windows PowerShell cmdlets and paths.
