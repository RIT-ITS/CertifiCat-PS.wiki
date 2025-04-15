
## Synopsis
Requests a new certificate (if needed), and then performs additional optional downstream steps with IIS and the Windows Certificate store.

## Syntax

``` pwsh
Initialize-NewACMECertificate [-DomainList <String []>] [-FriendlyName <String>] 
    [-UpdateBindings <Switch>] [-BindingPorts <String[]>] [-SkipImport <Switch>] 
    [-StoreName <String>] [-StoreLocation <String>] [-SkipCentralize <Switch>]
    [-CentralDirectory <String>] [-SkipRenewalCheck <Switch>] 
    [-RenewalMethod <String>] [-RenewalDirectory <String>] 
    [-SkipDomainValidation <Switch>] [-RenewalThreshold <int>]
    [-debugEnabled] [-debugLogDirectory <string>] [-debugMode <string>]
    [-jitter <int>] [-CertKeyLength <string>] [@otherArguments]

```

## Description
Fundamentally, this function mirrors the Posh-ACME [`New-PACertificate`](https://poshac.me/docs/v4/Functions/New-PACertificate/) and [`Install-PACertificate`](https://poshac.me/docs/v4/Functions/Install-PACertificate/) functions, which are used to request (and import into the certificate store) new certificates.

However, this function augments the Posh-ACME functions with additional functionality not available in the module, including:

 - Verifying the expiration of a certificate using multiple methods beyond just getting the active certificate from the Posh-ACME cache including: verifying the certificate on one or more IIS Site bindings and finding `.cer` certificate files in a specified directory.
 - Copying the new certificate from the Posh-ACME working directory (by default, in the user's users AppData directory) to a more convenient, central directory
 - Updating existing IIS HTTPS site bindings with the new certificate

Unless the `-SkipRenewalCheck` switch is applied to the function, certificates will not be renewed until they are less than 14 days from expiration.

>>>
:warning: **Warning:** Certain parameter combinations cannot be run on versions of PowerShell above 6 at this time. For more information, see the [PowerShell Requirements](system-Requirements#computer-powershell-requirements) section in the System Requirements page.

If the function detects that it is being used in a PowerShell 7+ console, it will suspend, and output a command that can be run in a legacy PowerShell console instead. See the Parameters list below for affected parameters and parameter values (generically, this applies to anything related to IIS or bindings).
>>>

## Examples

### Example 1: Request a Certificate with No SANs and Update IIS Bindings

``` pwsh
Initialize-NewACMECertificate -DomainList app1.example.com -UpdateBindings
```
This command will create verify that the existing certificate in the Posh-ACME working directory is eligible for renewal, requests a new certificate with `app1.example.com` as the subject, imports it into the LocalMachine\WebHosting store, copies it to a central location, and then updates all IIS HTTPs Site Bindings with the new certificate.

### Example 2: Request a Certificate with SANs, Skip Copying to a Central Directory, and Update the IIS Binding only on Port 443

``` pwsh
Initialize-NewACMECertificate -DomainList app1.example.com, app2.example.com -UpdateBindings -BindingPorts 443 -SkipCentralize
```
This command will create verify that the existing certificate in the Posh-ACME working directory is eligible for renewal, requests a new certificate with `app1.example.com` as the subject (and `app2.example.com` as a SAN), imports it into the LocalMachine\WebHosting store, and then updates only the IIS binding for port 443.


### Example 3: Request a Certificate with No SANs, Update IIS Binding on Port 443, Use Binding as Renewal Check

``` pwsh
Initialize-NewACMECertificate -DomainList app1.example.com -UpdateBindings -BindingPorts 443 -RenewalMethod IIS
```
This command performs the same steps as Example 1, except that it looks at the certificate assigned to the binding on port 443. (With the idea being that the certificate may have been changed from the previous Posh-ACME-issued certificate)

### Example 4: Force Certificate Renewal, Do Not Updatd IIS Bindings, Copy to Central Directory and Import to Cert Store

``` pwsh
Initialize-NewACMECertificate -DomainList app1.example.com -SkipRenewalCheck
```
This command ignores any existing certificates and requests a new certificate with `app1.example.com` as the subject, imports it into the LocalMachine\WebHosting store, and copies it to a central location.


## Parameters

### -DomainList
A list of domain names to associate with the certificate. The first domain in the list becomes the "Main" domain and subject of the certificate, and the others will be added as SANs.

```
Type: String[]
Position: Named
Default Value:  False
Required: True
```

### -FriendlyName
The friendly name to assign to the PFX certificate file that will optionally be imported into the Windows certificate store.

```
Type: String
Position: Named
Default Value:  <Hostname portion of main domain> (Posh-ACME <MM-dd-YYYY>)
Required: False
```

### -UpdateBindings
When applied, the function will update the relevant HTTPS IIS bindings with the new certificate.

```
Type: Switch
Position: Named
Default Value:  ACME Challenge Proxy
Required: False
```
>>>
:warning: **Warning:** The switch cannot be run on versions of PowerShell above 6 at this time. For more information, see the [PowerShell Requirements](system-Requirements#computer-powershell-requirements) section in the System Requirements page.

If the function detects this parameter value being used in a PowerShell 7+ console, it will suspend, and output a command that can be run in a legacy PowerShell console instead.
>>>

### -BindingPorts
A comma separates list of ports that are used in conjuntion with the -UpdateBindings parameter, as well as the -RenewalMethod parameter.

When this parameter is added, only the ports provided are updated (and analyzed for renewal). When omitted, all HTTPS ports/bindings are considered for update and renewal.

```
Type: String[]
Position: Named
Default Value:  False
Required: False
```

>>>
:warning: **Warning:** The parameter cannot be run on versions of PowerShell above 6 at this time. For more information, see the [PowerShell Requirements](system-Requirements#computer-powershell-requirements) section in the System Requirements page.

If the function detects this parameter value being used in a PowerShell 7+ console, it will suspend, and output a command that can be run in a legacy PowerShell console instead.
>>>

### -SkipImport
When applied, the resulting certificate file will not be imported into the Windows Certifiate Store
```
Type: Switch
Position: Named
Default Value:  False
Required: False
```

### -StoreName
The name of the Windows Certificate Store into which the resulting certificate is imported.
```
Type: String
Position: Named
ValidateSet: WebHosting, My, Root
Default Value:  WebHosting
Required: False
```

### -StoreLocation
The name of the Windows Certificate location into which the resulting certificate is imported.
```
Type: String
Position: Named
ValidateSet: LocalMachine, My
Default Value:  LocalMachine
Required: False
```

### -SkipCentralize
When applied, the resulting certificate files will not be copied from the Posh-ACME working directory to a central location.
```
Type: Switch
Position: Named
Default Value:  False
Required: False
```

### -CentralDirectory
When the `-SkipCentralize` parameter is omitted, this directory specifies where the new certificate files will be copies.
```
Type: String
Position: Named
Default Value:  %PROGRAMDATA%\certificat-ps\certificates\<main domain>\<date as: MM-dd-yyyy-HH-mm-ss>
Required: False
```

### -SkipRenewalCheck
When applied, the function will not analyze any existing certificates for expiration, instead forcing the request of a new certificate.
```
Type: Switch
Position: Named
Default Value:  False
Required: False
```

### -RenewalMethod
Specifies how the function will determine whether a certificate is ready for renewal using:

- *PA*: The Posh-ACME working directory (via Get-PACertificate)
- *IIS*: Using the certificates associated with either all HTTPS bindings, or the binding(s) as specified by the -BindingPorts parameter
- *Directory*: Recursively uses a directory, as specified by the `-RenewalDirectory` parameter below, to find any `.cer` files issued by "InCommon" contaiing the main domain in the subject.

```
Type: String
Position: Named
Default Value:  PA
Required: False
```

>>>
:warning: **Warning:** The "IIS" RenewalMethod cannot be run on versions of PowerShell above 6 at this time. For more information, see the [PowerShell Requirements](system-Requirements#computer-powershell-requirements) section in the System Requirements page.

If the function detects this parameter value being used in a PowerShell 7+ console, it will suspend, and output a command that can be run in a legacy PowerShell console instead.
>>>

### -RenewalDirectory
Used in conjunction with the "Directory" RenewalMethod above, specifies the directory in which the function will recursively look for existing certificate files issued by InCommon and containing the main domain in the subject.

```
Type: String
Position: Named
Default Value:  c:\its\certs\posh-acme
Required: False
```

### -SkipDomainValidation
By default, the function will review all of the domains specified in the `-DomainList` and throw an exception if any do not match a known domain pattern (by default, this being `(.)*.rit.edu`). This switch allows this check to be bypassed. Users can also change the domain validation pattern using the [Set-CertifiCatDomainValidation](SetCertificatDomainValidation) function.

```
Type: String
Position: Named
Default Value:  False
Required: False
```

### -RenewalThreshold
Specifies the number of days prior to the expiration of the current certificate that this function will trigger a request for a new certificate.

```
Type: String
Position: Named
Default Value:  14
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

### -jitter
Specifies a maximum number of seconds that the function will randomly wait for (between 1 and the provided value) before making a call to Posh-ACME to request a new certificate. This is useful when this function is being scheduled across multiple servers in an environment and there is a desire to randomly stagger the calls for a new certificate. When this value is 0 (or the parameter is omitted), jitter is not introduced.

```
Type: Int
Position: Named
Default Value:  0
Required: False
```


### -CertKeyLength
Specifies the key size and type of the newly generated certificate. The CertifiCat-PS module provides a different default value (4096) as compared to the Posh-ACME default (2048, as of April 2025).

```
Type: String
Position: Named
Default Value:  4096
Required: False
ValidateScript: Must be either 'ec-256,' 'ec-384', or an integer value from 2048 to 4096 which is also divisible by 128.
```

### @otherArguments
The `Initialize-NewACMECertificate` function aims to provide parameters for a variety of options available when requesting a new certificate via Posh-ACME. However, there may be options that are necessary, or desired, that aren't directly exposed via this function.

Additional parameters can be specified in this function that are directly passed to the Posh-ACME [New-PACertificate](https://poshac.me/docs/v4/Functions/New-PACertificate/) function.



## Outputs
Returns a custom PowerShell object with properties about the function and the account that was set up. The object has the following properties:

| Property | Details |
| -------- | ------- |
| FunctionName | Name of the function that was run |
| RunningPSVersion | The version of the PowerShell console used to run the function|
| PS5Command | A full string containing the commands needed to run the same command in PowerShell 5 |
| FunctionArguments | A list of the arguments passed to the function |
| FunctionSuccess | True/False indicating if the function succeeded. When false, this typically indicates a larger issue (e.g. no admin rights, etc) |
| Errors | A string containing details about any errors that were encountered |
| Certificate| An array of certificate object that either were found to be ineligible for renewal, or the certificate that was issued new by Posh-ACME |
| Bindings | An array of IIS binding objects that were found (either all HTTPs bindings, or only those as specified by the -BindingPorts parameter) |
| CertificateImported | True/False indicating whether or not the certificate was successfully imported into the Windows certificate store |
| BindingsUpdated | True/False indicating whether or not the corresponding IIS site bindings were succesfully updated or not  |
| StoreLocation | The Windows Certificate Store location into which the new certificate was imported |
| StoreName | he Windows Certificate Store location into which the new certificate was imported |
| PFXPath | The full path to the PFX file that was issued by Posh-ACME. This will either be based on the centralized directory, or the Posh-ACME working directory.  |
| ReadyForRenewal | True/False indicating whether or not the certificate(s) found were ready for renewal  |
| CertificateCentralized | True/False indicating whether or not the new certificate was copied to the Central directory, below.  |
| CentralDirectory | The location of the central directory into which the new certificate files were copied.  |
| CertificateFriendlyName | The FriendlyName of the new certificate (either that was passed in via the -FriendlyName parameter, or calculated by the function)  |
| RenewalThreshold | The value provided as the minimum number of days required before expiration for a new certificate to be issued |
| debugEnabled | Boolean indicating whether debug logging was enabled | 
| debugLogDirectory | String indicating the location of the debug log file, if file logging mode is enabled |
| debugMode | String indicating the logging mode (i.e. EVT, File, or Both) |
| CertificateKeyLength | The key length / type that was requestd for the new certificate | 
| MaxJitter | The value that was specified via the -jitter parameter as the maximum number of seconds to wait | 
| ActualJitter | The value that was used by the function as the number of seconds to pause before requesting a new certificate |


## Related Links
 - [Initialize-NewACMECertificate](initializeNewAcmeCertificate)
 - [Posh-ACME: Get-PACertificate](https://poshac.me/docs/v4/Functions/Get-PACertificate/)
 - [Background on IIS in PowerShell 7](https://github.com/PowerShell/PowerShellModuleCoverage/issues/14)
 - [Get-WebBinding](https://learn.microsoft.com/en-us/powershell/module/webadministration/get-webbinding?view=windowsserver2022-ps)