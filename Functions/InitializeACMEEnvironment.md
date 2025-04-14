---
title: Initialize-ACMEEnvironment
---
## Synopsis
Installs and configures Posh-ACME on the current server, and prepares the environment for use to request certificates.

## Syntax

``` pwsh
Initialize-ACMEEnvironment  [-ACMEServer <String>] 
    [-PAUserID <String>] [-PAUserKey <String>] [-debugEnabled] 
    [-debugLogDirectory <string>] [-debugMode <string>]
    [-paHome <string>]
```

## Description
This function prepares the current server for use with Posh-ACME, by taking the following steps:

 - Initializes an environment variable (and creates a directory) used by Posh-ACME to house the local ACME account and working directory
 - Validates (and installs, if needed) the NuGet PackageProvider
 - Validates (and installs, if needed) the Posh-ACME module
 - Configured the current working set to connect to the server specified in the `ACMEServer` parameter
 - Locates a Posh-ACME account with the contact email address specified in the `Contact` parameter (or, if one is not found, attempts to create one)

## Examples

### Example 1: Install Posh-ACME and Configure a New Account
```
Initialize-ACMEEnvironment
```
This command will create the Posh-ACME working directory at the default location, install Posh-ACME, and then prompt the user for the ACME account key and ID.

### Example 2: Install Posh-ACME, Configure a New Account with Pre-Defined Parameters, on the Stage Server
```
Initialize-ACMEEnvironment -ACMEServer https://acmestage.example.com/directory -PAUserID 1234 -PAUserKey abcd1234
```
This command will install Posh-ACME, connect to the staging server, and then create a new account using the provided ID and Key.

## Parameters

### -ACMEServer
Specifies the server which Posh-ACME will connect to and interact with.

```
Type: String
Position: Named
Default Value: https://acme.rit.edu/directory
Required: False
```

### -PAUserID
The account ID that will be used to configure the new account on the ACME server, if one is not found.

If this parameter is not specified, and existing account is not found, the function will prompt for this value.

```
Type: String
Position: Named
Default Value: False
Required: False
```

### -PAUserKey
The account key that will be used to configure the new account on the ACME server, if one is not found.

If this parameter is not specified, and existing account is not found, the function will prompt for this value.

```
Type: String
Position: Named
Default Value: False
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


### -paHome
The location of the Posh-ACME central directory (containing the ACME account and corresponding orders)

```
Type: String
Position: Named
Required: False
Default Value: %PROGRAMDATA%\CertifiCat-PS\posh-acme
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
| EnvironmentSetupSuccessfully | True/False indicating whether the environment was set up successfully. |
| PoshACMEAccount | The actual Posh-ACME account object that was set up (or found) on the server. See [`New-PAAccount`](https://poshac.me/docs/v4/Functions/New-PAAccount/) |
| ACMEServerURL | A string containing the URL that was used as the Posh-ACME server |
| debugEnabled | Boolean indicating whether debug logging was enabled | 
| debugLogDirectory | String indicating the location of the debug log file, if file logging mode is enabled |
| debugMode | String indicating the logging mode (i.e. EVT, File, or Both) |
| PAHome | The location of the Posh-ACME working directory |
| PAHomeUpdated | Boolean indicating if the Posh-ACME home directory variable was just updated or not | 
| PAHomeCreated | Boolean indicating if the Posh-ACME home directory variable was just created or not | 


## Related Links
 - [Posh-ACME: New-PAAccount](https://poshac.me/docs/v4/Functions/New-PAAccount/)
 - [Posh-ACME: Set-PAServer](https://poshac.me/docs/v4/Functions/Set-PAServer/)
 - [Details on External Account Binding for the ACME Account](https://smallstep.com/blog/acme-eab-overview/)