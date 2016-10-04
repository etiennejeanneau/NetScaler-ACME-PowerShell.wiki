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

1. Sync the script and its dependencies to your Windows box.
2. Setup your Netscaler appliance basic settings (NSIP,etc...)
3. On your NetScaler, create a responder HTML page. Name it as you like and select "Import From Text".
![](https://github.com/etiennejeanneau/NetScaler-ACME-PowerShell/blob/master/screenshots/2016-10-04%2015_36_34-Citrix%20NetScaler%20VPX%20-%20Configuration.png)
4. Fill any text, this will get updated later on by the script.
![](https://github.com/etiennejeanneau/NetScaler-ACME-PowerShell/blob/master/screenshots/2016-10-04%2015_37_04-Citrix%20NetScaler%20VPX%20-%20Configuration.png)
5. Create a responder action and name it as you like. The type is "Respond with HTML page, response code status is "200" and the page is the one you just created.
![](https://github.com/etiennejeanneau/NetScaler-ACME-PowerShell/blob/master/screenshots/2016-10-04%2015_54_19-Citrix%20NetScaler%20VPX%20-%20Configuration.png)
6. Create a responder policy and name it as you like. Select the action you just created and fill the expression field ith the following: `HTTP.REQ.URL.CONTAINS("well-known/acme-challenge/")`
![](https://github.com/etiennejeanneau/NetScaler-ACME-PowerShell/blob/master/screenshots/2016-10-04%2019_24_59-Citrix%20NetScaler%20VPX%20-%20Configuration.png)
**These responder page, action and policy will be used to reply to the HTTP challenge requested by Let's Encrypt ACME API.**
7. 