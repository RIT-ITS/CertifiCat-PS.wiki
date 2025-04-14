The following requirements relate to the use of the CertifiCat-PS module. For more information on the main Posh-ACME module, its capabilities and requirements, please see [https://poshac.me/docs/v4/](https://poshac.me/docs/v4/).


## :lock: Administrative Requirements
Many of the functions that can be performed with both the main Posh-ACME module, as well as CertifiCat-PS, require local administrative rights.

As such, the CertifiCat-PS module will perform a check for local administrative rights at the start of each function, and return an error if the shell in which the function is running does not have access.

An important point of note is that the main Posh-ACME module discusses the use of a `netsh` command (see [Invoke-HttpChallengeListener](https://poshac.me/docs/v4/Functions/Invoke-HttpChallengeListener/) and [WebSelfHost Windows Prerequisites](https://poshac.me/docs/v4/Plugins/WebSelfHost/#windows-only-prerequisites)) as a means of allowing the module to start an internal web server to respond to ACME challenges. 

It is worth noting that this command is typically only necessary in cases where the web server (i.e. PowerShell terminal) is running from a non-administrative session. Because the CertifiCat-PS module checks for administrative access (which would be required to run the `netsh` command anyway), the netsh command does not need to be run.

Beyond the internal web server to respond to challenges, local administrator access would be required to perform various additional functions, including:

- Importing certificates into the LocalMachine store
- Interacting with IIS (e.g. to get and update site binding configuration)


## :computer: PowerShell Requirements
In general, CertifiCat-PS is not dependent upon a particular version of PowerShell. 

The notable exception is in cases where the module interacts with IIS. In these cases, modern versions of PowerShell (those being version 7 or newer) **are not** supported. Instead, a version of 6 or older must be used (version 5.1 is included in all modern versions of Windows Server).

At a high level, the limitation is due to the API calls that are needed in order to interact with IIS. While these calls are available in the .NET *Framework*, they have not yet been migrated to *.NET*. Versions of PowerShell 6 and prior are based upon the *.NET Framework*, while PowerShell 7 is based on *.NET*. 

For more information, see [this issue on GitHub](https://github.com/PowerShell/PowerShellModuleCoverage/issues/14).

All of the functions that are documented in this wiki will explicitly call out the when PowerShell 6 (or older) is required, either entirely or in part (e.g. a specific switch or parameter value).

In cases where CertifiCat-PS will not update IIS Bindings, or use an IIS binding to check the certificate expiration date, this will not present an issue.

If CertifiCat-PS interacts with an IIS component, and it detects that the session is running in a PowerShell 7 console, an exception will be thrown. All of the functions in this module return an object, which includes a property called `PS5Command`. The contents of this property can be used (either manually or as part of an upstream automation script) to run the function again, with the same arguments, in a PowerShell 5 console.

For example:

```pwsh
 C:\ITS\Scripts> $newCertificate = Initialize-NewACMECertificate -UpdateBindings -DomainList myserver.example.com
=========================================
     [Initialize-NewACMECertificate]
   Attempting to renew TLS Certificate
=========================================
-> Confirming that we are in an admin session...ok
-> Validating incoming parameters...fail!
        Detected this function running from a modern PowerShell console. This combination of parameters REQUIRES the use of PowerShell 6 or later. Check the 'PS5Command' property of the return object for a complete command to run instead.
=========================================
     [Initialize-NewACMECertificate]
        Completed unsuccessfully!
=========================================

C:\ITS\Scripts> $newCertificate
FunctionName           : Initialize-NewACMECertificate
RunningPSVersion       : 7.3.1
PS5Command             : powershell.exe {import-module CertifiCat-PS -Force;
                         Initialize-NewACMECertificate -UpdateBindings -DomainList "myserver.example.com" }
FunctionArguments      : -UpdateBindings -DomainList "myserver.example.com"
FunctionSuccess        : False
Errors                 : {Function/parameters require PowerShell 6 or earlier, but running from a modern console. See
                         the PS5Command property for a PowerShell 5 equivalent to run.}
Certificate            : {}
Bindings               : {}
CertificateImported    : False
BindingsUpdated        : False
StoreLocation          : LocalMachine
StoreName              : WebHosting
PFXPath                :
ReadyForRenewal        : True
CertificateCentralized : False
CentralDirectory       : c:\programdata\certificat-ps\posh-acme\myserver.example.com\05-27-2024-01-41-54
```


## :fire: Firewall Requirements
In order to validate the domains included on the certificate request, CertifiCat uses the HTTP-01 challenge method. This involves the CertifiCat server querying each of the domains in the certificate for a custom "token file" which is then verified to confirm ownership of the domain. For more information on the challenge verification process, see [Let's Encrypt](https://letsencrypt.org/docs/challenge-types/#http-01-challenge).

While CertifiCat allows for a limited number of HTTP redirects as part of the challenge process, the initial request is made on port 80. Therefore, a server's firewall must be opened to an organization's CertifiCat server in order to allow the verification process to complete.


## :point_right: Certificates for Multiple Servers / Server Farms
When renewing certificates for a pool of servers, a single certificate is requested from a primary server, containing SANs for each of the remaining servers in the pool / cluster. This request is made from a single "primary" server, and, using the [`Initialize-ExistingACMECertificate`](../Functions/initializeExistingACMECertificate) function, the secondary servers can be updated. For more information, see [../Getting-Started/Usage-Examples].

The following considerations need to be made both when making the initial request for a SAN certificate, and in making the updates on the remaining servers:

### Remote Server / WinRM Access
In order to remotely copy the new certificate to the secondary nodes, and execute the [`Initialize-ExistingACMECertificate`](../Functions/initializeExistingACMECertificate) function, the primary node will need to be able to access the other servers via WinRM.

In addition to having firewall access, the biggest consideration to make is which user will be executing the functions. When run interactively, this is the user logged into the main server. However, when a script is scheduled to run via the Task Scheduler, you must consider the run-as user.

While *SYSTEM* could be used to run an automation script on a standalone server (providing the necessary administrative rights), it cannot be used in cases where you are remotely updating multiple nodes in a pool. Therefore, a service account, or ideally, a Group Managed Service Account (gMSA), which has administrative access on all of the servers, will need to be used.

>>>
:warning: **Warning:*** When granting a service account / gMSA administrative access to run scheduled tasks such as automating ACME renewals, the account should be dedicated and special purpose (e.g. limited to running scheduled tasks, or a more limited set of operations). It **should not** be an account used, for example, to run IIS application pools, as this poses a significant security risk.
>>>

### ACME Challenge Forwarding
When a certificate is requested, the Posh-ACME module will start up a temporary web server to respond to the HTTP challenge (as described above). While this works for standalone servers, there are additional considerations for certificates being used with multiple servers.

Notably, after the CertifiCat server validates the primary domain, it will move on to each secondary domain in the SAN list. In cases where the domain is not a CNAME to the primary server, these subsequent servers will not be running the Posh-ACME server, and will not respond with the necessary challenge files. This will cause the domain validation process to fail, and the certificate order will fail.

There are multiple methods that _could_ be used to address this:

- Use the official Posh-ACME module to generate the necessary challenge validation files, and copy them to the secondary servers, hosting them on the server as appropriate. This requires additional work to generate the files, configure IIS, copy the files, and then send a separate request to the ACME server that the environment is "ready" for validation. For more information on this technique, see the [Posh-ACME Custom Challenge Validation](https://poshac.me/docs/v4/Guides/Custom-Challenge-Validation/) instructions.
- Proxy or forward the requests from the secondary nodes to the primary node, which will respond with the correct challenge file

While either option can be used, the CertifiCat-PS module provides a function, [`Initialize-ACMEProxyRedirect`](../Functions/initializeACMEProxyRedirect), which can be used in cases where the secondary servers are running IIS, to proxy these requests. 

Consider the following example for an overview of the challenge authorization process in an environment with multiple servers:
``` mermaid
flowchart
  A(1. Start: Primary Server
  Submits Order);

  B[2. ACME Server Queries 
  Main Domain for
  Challenge Token];

  C[3. Primary Server Responds
  With Challenge Token];

  D{4. ACME Server 
  Validates Response};

  E([Authorization and 
  Order Fail]);
  
  G[5. ACME Server Queries 
  Next Domain in List
  for Challenge Token];

  H[6. Secondary Server Forwards 
  Request to Primary Server];

  I[7. Primary Server Responds 
  With Challenge Token];

  J{8. ACME Server 
  Validates Response};

  K{9. More Domains 
  To Validate?};

  L([10. Authorization Succeeds - 
  Order Continues]);

  A --> B;
  B --> C;
  C --> D;
  D --> |Invalid Response| E;
  D --> |Valid Response| G;
  G --> H;
  H --> I;
  I --> J;
  J --> |Invalid Response| E;
  J --> |Valid Response| K;
  K --> |Yes| G;
  K --> |No| L

  style E stroke:#fb380f,stroke-width:4px
  style L stroke:#2f8d35,stroke-width:4px
```

The ACME server will follow a limited number of redirects, which will allow the secondary servers to forward validation requests to the primary server.

Note that in cases where a proxy or redirect is configured manually, the following should be kept in mind:

- The initial query from the ACME server will **always** be on port 80
- The ACME challenge URLs take the form `http://server/.well-known/acme-challenge/<randomly generated filename here>`
- The redirects from a secondary server to the primary server should be scoped specifically to the `acme-challenge` sub-directory, as this will ensure that there aren't conflicts with [other .well-known URIs](https://www.iana.org/assignments/well-known-uris/well-known-uris.xhtml) where the secondary server should be the responding node. For example:
    - A request to `http://secondaryServer/.well-known/acme-challenge/1234` should redirect to `http://primaryServer/.well-known/acme-challenge/1234`, but
    - A request to `http://secondaryServer/.well-known/caldav/abcd` should *not* redirect to the primary server, instead be served from the secondary server