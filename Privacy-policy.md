# SOC Master does not collect any kind of data from the user.

* It does not send user data to a central server or to any third party
* It does not have any user data analytics in its code
* Developer of this tool does not accept any form of financing or donations

The only "data" that will be sent to third party entities are texts used by SOC Master, this means the user has to manually highlight a text, right click > select "SOCMaster" context menu and selecting one of the options offered. The highlighted text data is sent through "fetch" javascript function as a url parameter or a url path, not different to a user manually browsing third party websites or APIs.

* Third party websites are GTFOBins.github.io, lolbas-project.github.io, ss64.com, man7.org, linux.die.net, learn.microsoft.com, raw.githubusercontent.com

This tool can also use third party APIs, registration with the vendor is required to obtain the API key to successfully query data. API key can be configured in the settings page of this extension.
* Third party APIs are currently https://api.abuseipdb.com, https://otx.alienvault.com/api, https://www.virustotal.com/api/v3