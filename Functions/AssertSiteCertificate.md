---
title: Assert-SiteCertificate
---

:star2: **Note:** This function was added in version **24.9.19.1** of the RIT-ACME module.

## Synopsis
Performs a TCP connection to a target host on a specific port to obtain the TLS certificate being used to secure the connection. This allows an administrator to programmatically verify that a new certificate was installed as expected.

## Syntax

``` pwsh
Assert-SiteCertificate [-hostToTest <String>] [-portToTest <String>] 
    [-debugEnabled] [-debugLogDirectory <string>] [-debugMode <string>]
```

## Description
Using a TCP client object, this function queries a server on a particular port via an SSL connection. If a valid connection can be made, the resulting server certificate is returned, including details such as the certificate's thumbprint, issue and expiration dates, and serial number.

This function can be used, for example, to verify that a new certificate, installed via the `Initialize-NewACMECertificate` function, was done correctly.

:ballot_box_with_check: **Note:** A common method of testing SSL connections is to create a .NET ServicePointManager object, make the connection, and inspect the results. ServicePointManager is not available in .NET, i.e. PowerShell 7, so this function makes a connection using a technique supported by both PowerShell 5 and 7.

## Examples

### Example 1: Connect to a web server on port 443
```
Assert-SiteCertificate -hostToTest web.example.com -portToTest 443
```
This command will query web.example.com on port 443 to return its certificate.


## Parameters

### -hostToTest
Specifies the host to connect to.

**Note:** This should be the hostname of the server itself, not in URL format (e.g. web.example.com, not https://web.example.com)

```
Type: String
Position: Named
Default Value: None
Required: True
```

### -portToTest
Specifies the port on which to connect.

```
Type: String
Position: Named
Default Value: None
Required: True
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
| CertificateIssueDate | The issue date of the certificate returned from the connection |
| CertificateExpirationDate | The expiration date of the certificate returned from the connection |
| CertificateThumbprint | The thumbprint of the certificate returned from the connection |
| CertificateSerialNumber | The serial number of the certificate returned from the connection |
| CertificatePublicKeyType | The signing algorithm of the certificate's public key (e.g. RSA) | 
| CertificatePublicKeyBits | The bit length of the certificate's public key (e.g. 2048 |
| Certificate | The certificate itself returned from the connection. This is represented as an object of type `System.Security.Cryptography.X509Certificates.X509Certificate2`, and includes all of the 'Certificate' properties listed above.  |
| HostTested | The host that was specified in the -hostToTest parameter |
| PortTested | The port number that was specified in the -portToTest parameter |
| debugEnabled | Boolean indicating whether debug logging was enabled | 
| debugLogDirectory | String indicating the location of the debug log file, if file logging mode is enabled |
| debugMode | String indicating the logging mode (i.e. EVT, File, or Both) |

## Related Links
 - [Technique Used to Test Connections](https://stackoverflow.com/questions/22233702/how-to-download-the-ssl-certificate-from-a-website-using-powershell)