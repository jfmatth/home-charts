# Building an IIS WebFarm on Hyper-V on my laptop

Following the MS Learn article here  
https://learn.microsoft.com/en-us/iis/web-hosting/scenario-build-a-web-farm-with-iis-servers/overview-build-a-web-farm-with-iis-servers

Reference the "Configure a Web Farm with IIS Servers" section, part "6"

The article uses the Shared network content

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

- Update all sources and Powershell
    ```
    winget update --all --source winget
    winget install --id Microsoft.PowerShell --source winget

    ```


    References:  

    https://learn.microsoft.com/en-us/iis/web-hosting/configuring-servers-in-the-windows-web-platform/shared-configuration_211

#### IIS-ARR
- Rename computer
    ```
    Rename-Computer -NewName "ARR01"    
    ```

- Install ARR
This will auto install IIS and other necessary items
    ```
    winget install microsoft.iis.applicationrequestrouting --source winget
    ```

#### IIS-Web01/02
- Rename computer
    ```
    Rename-Computer -NewName "IIS01"    
    ```

- Install IIS and management tools
    ```
    Install-WindowsFeature `
        -Name Web-Server `
        -IncludeManagementTools
    ```

- Install common IIS features for ASP.NET applications
    ```
    $Features = @(
        "Web-Default-Doc",
        "Web-Static-Content",
        "Web-Http-Errors",
        "Web-Http-Logging",
        "Web-Request-Monitor",
        "Web-Stat-Compression",
        "Web-Filtering",
        "Web-Windows-Auth",
        "Web-Net-Ext45",
        "Web-Asp-Net45",
        "Web-ISAPI-Ext",
        "Web-ISAPI-Filter",
        "Web-Mgmt-Console"
    )
    Install-WindowsFeature -Name $Features

    ```
#### FS-01
- Rename computer
    ```
    Rename-Computer -NewName "FS01"
    ```

- Install File Server
    ```
    Install-WindowsFeature -Name FS-FileServer -IncludeManagementTools
    ```

- Install tools for asp.net builds
    ```
    winget install Microsoft.DotNet.SDK.10
    ```