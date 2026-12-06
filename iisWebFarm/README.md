# Building an IIS WebFarm on Hyper-V on my laptop

Following the MS Learn article here  
https://learn.microsoft.com/en-us/iis/web-hosting/scenario-build-a-web-farm-with-iis-servers/overview-build-a-web-farm-with-iis-servers

The article uses the Shared network content
/
## 5 x Windows 2025 IIS servers
- 1 x Application Request Routing (ARR) server for load balancing. This server requires a default installation of IIS web server. For more information about ARR, see Step 3: Plan IIS Web Farm Load Balancing.
- 2 x web servers. These servers require you to install IIS web server and the IIS modules required to support your website.
- 1 x file server for content and configuration sharing. Set up this server with shared folders for configuration file and website content.
- 1 x file server for the SSL central certificate store. For more information about central certificate store, see Step 4: Plan SSL Central Certificate Store.

### Building 5 IIS servers
- Follow the ``Templating.md`` file in the Hyper-V folder to build 5 servers from a base image
- Name the servers as follows:
    - IIS-ARR
    - IIS-Web
    - IIS-FS
    - IIS-CA

#### IIS-ARR
https://learn.microsoft.com/en-us/iis/web-hosting/scenario-build-a-web-farm-with-iis-servers/planning-step-3-plan-iis-web-farm-load-balancing  

- Administrator / password
- Rename computer
    ```
    Rename-Computer -NewName "IIS-ARR" -Restart
    ```
- Update all winget apps
    ```
    winget upgrade --all --accept-package-agreements --accept-source-agreements --allow-reboot
    ```
- Reboot
- Continue winget until no more.
- Windows Update
    ```
    Install-Module PSWindowsUpdate -Force
    Import-Module PSWindowsUpdate

    Install-WindowsUpdate -MicrosoftUpdate -AcceptAll -AutoReboot
    ```
- Reboot if necessary
- Install IIS per page https://learn.microsoft.com/en-us/iis/web-hosting/scenario-build-a-web-farm-with-iis-servers/configuring-step-1-install-iis-web-farm-infrastructure
    ```
    Install-WindowsFeature `
        -Name Web-Server,Web-WebServer,Web-Security,Web-CertProvider `
        -IncludeManagementTools
    ```
- Validate by browser
    ```
    http://localhost
    ```
- Install ARR
    https://go.microsoft.com/fwlink/?LinkID=615136


#### IIS-WEB01
- Administrator / password
- Rename computer
    ```
    Rename-Computer -NewName "IIS-WEB01" -Restart
    ```
- Update all winget apps
    ```
    winget upgrade --all
    ```
- Reboot
- Windows Update
    ```
    Install-Module PSWindowsUpdate -Force
    Import-Module PSWindowsUpdate

    Install-WindowsUpdate -MicrosoftUpdate -AcceptAll -AutoReboot
    ```
- Reboot if necessary
- Install IIS
    ```
    Install-WindowsFeature Web-Server -IncludeManagementTools
    ```