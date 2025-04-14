---
title: Copy-CertificatSamples
---


## Synopsis
Copies the sample implementation scripts from the CertifiCat-PS module installation directory, to a directory of the user's choosing.

## Syntax

``` pwsh
Copy-CertifiCatSamples  [-outputDirectory <String>] [-Force]
    [-debugEnabled] [-debugLogDirectory <string>] [-debugMode <string>]
```

## Description
This function is primarily provided as a convenience, and allows a user to quickly copy the stock sample implementation script that ship with CertifiCat-PS to a directory. This eliminates the need to find, and browse to the module's installation directory.


    
## Examples

### Example 1: Copy scripts to a sample directory

``` pwsh
Copy-CertifiCatSamples -outputDirectory c:\scripts\certificat-ps\samples
```
This command will copy any sample implementation script to the c:\scripts\certificat-ps\samples directory that does not already exist.

### Example 2: Copy and overwrite scripts to a sample directory

``` pwsh
Copy-CertifiCatSamples -outputDirectory c:\scripts\certificat-ps\samples -Force
```
This command will copy any sample implementation script to the c:\scripts\certificat-ps\samples directory, overwriting any scripts that may already exist with the same name.


## Parameters

### -outputDirectory 
The directory into which the sample files will be copied.

```
Type: String
Position: 1 / Named
Default Value:  False
Required: True
```

### -Force
When provided, any sample scripts that exist in the output directory will be overwritten with the versions from the module's installation directory.

```
Type: Switch
Position: Named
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
| OutputDirectory | The directory into which the sample scripts were copied. |
| debugEnabled | Boolean indicating whether debug logging was enabled | 
| debugLogDirectory | String indicating the location of the debug log file, if file logging mode is enabled |
| debugMode | String indicating the logging mode (i.e. EVT, File, or Both) |