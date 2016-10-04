# Welcome to the NetScaler-ACME-PowerShell wiki!

## Introduction
THIS SCRIPT HAS NOT BEEN TESTED ON A PRODUCTION ENVIRONMENT, USE IT AT YOUR OWN RISKS!

This script helps automate Let's Encrypt certificate requests and renewal for Citrix NetScaler deployments.

It will not set it all up for you. Head over to the setup section to get the instructions to get it all working.

It relies on the following libraries:
- ACMESharp to talk over the ACME API provided by Let's Encrypt. Project page: [https://github.com/ebekker/ACMESharp](https://github.com/ebekker/ACMESharp)
- Netscaler-configuration to talk to NetScaler over the REST API. Project page: [https://github.com/santiagocardenas/netscaler-configuration](https://github.com/santiagocardenas/netscaler-configuration)
- Write-Log to write useful logs (hopefully!). Source: [https://gallery.technet.microsoft.com/scriptcenter/Write-Log-PowerShell-999c32d0](https://gallery.technet.microsoft.com/scriptcenter/Write-Log-PowerShell-999c32d0)

Feel free to contribute!

## Setup (How-To)
