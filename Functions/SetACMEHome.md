---
title: Set-ACMEHome
---
## Synopsis
Verifies (or updates / creates) the POSHACME_HOME System Environment variable, used in cases where the Posh-ACME working directory should be in a directory other than the user's local appdata directory.

## Syntax

``` pwsh
Set-ACMEHome [-paHome <String>] 
    [-debugEnabled] [-debugLogDirectory <string>] [-debugMode <string>]
```

## Description
This function checks for the value of the POSHACME_HOME system / machine environment variable, creating it and/or updating it if needed.

This is primarily used in the following use cases:

 - Where multiple administrators will use the same account on the ACME server to request/renew server certificates
 - Where the certificate renewal process is being performed both automatically and manually (e.g. scheduled via a service account and manually via an interactive prompt)
 - Where the renewal process is scheduled to run automatically via a gMSA (as the setup process via a gMSA is more difficult - but not impossible)

## Examples

### Example 1: Configure the Posh-ACME home using the CertifiCat-PS default
```
Set-ACMEHome
```
This command will set the POSHACME_HOME environment variable to %PROGRAMDATA%\CertifiCat-PS\posh-acme, and create the directory if it does not exist.

### Example 2: Configure a dedicated Posh-ACME Home
```
Set-ACMEHome -paHome c:\its\posh-acme
```
This command will set the POSHACME_HOME environment variable to c:\its\posh-acme, and create the directory if it does not exist.


## Parameters

### -paHome
Specifies the location to use as the Posh-ACME home / working directory

```
Type: String
Position: Named / 1
Default Value: %PROGRAMDATA%\CertifiCat-PS\posh-acme
Required: False
```

### -debugEnabled
This switch must be present to cause the function in question to output the contents of the object to a file or event log

```
Type: Switch
Position: Named
Required: False
```

### -debugLogDirectory
Specifies where the CertifiCat-PS debug logs are written, when the debugMode option is EVT or Both.

```
Type: String
Position: Named
Required: False
```

### -debugMode
Controls where the CertifiCat-PS debug informaiton is written: EVT (the windows event log), File (a text file on disk), or Both (a text file on disk and the Windows Event Log)

```
Type: String
Position: Named
Required: False
Default Value: EVT
ValidateSet: EVT, File, Both
```

## Outputs
Returns a custom PowerShell object with properties about the function and the account that was set up. The object has the following properties:

| Property | Details |
| -------- | ------- |
| FunctionName | Name of the function that was run |
| RunningPSVersion | The version of the PowerShell console used to run the function|
| PS5Command | A full string containing the commands needed to run the same command in PowerShell 5 |
| FunctionArguments | A list of the arguments passed to the function |
| FunctionSuccess | True/False indivcating if the function succeeded. When false, this typically indicates a larger issue (e.g. no admin rights, etc) |
| Errors | A string containing details about any errors that were encountered |
| PAHome | A string containing the Posh-ACME home directory |
| PAHomeUpdated | A boolean indicating whether or not the POSHACME_HOME environment variable was updated or not | 
| PAHomeCreated | A boolean indicating whether or not the POSHACME_HOME environment variable was newly created or not | 
| debugEnabled | Boolean indicating whether debug logging was enabled | 
| debugLogDirectory | String indicating the location of the debug log file, if file logging mode is enabled |
| debugMode | String indicating the logging mode (i.e. EVT, File, or Both) |


## Related Links
 - [Posh-ACME: Using an Alternate Configuration Location](https://poshac.me/docs/v4/Guides/Using-an-Alternate-Config-Location/)