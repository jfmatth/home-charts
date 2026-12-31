# IIS HelloWorld from scratch

## Install requirements
- A new templated Windows server, see ``templating.md``
- Tools (SDK, IIS, VSCode, Webdeploy)
    ```
    winget install Microsoft.DotNet.SDK.10
    Install-WindowsFeature `
        -Name Web-Server `
        -IncludeManagementTools
    winget install vscode
    winget install --id Microsoft.DotNet.HostingBundle.10 --silent --accept-source-agreements --accept-package-agreements
    winget install -e --id Microsoft.WebDeploy --override "/qn ADDLOCAL=ALL"

    ```

## Create HelloWorld
- Create sample app
    ```
    mkdir helloworld
    dotnet new web
    ```

- Run it
    ```
    dotnet run
    ```
    Validate by visiting the ``localhost`` link

- Publish to the IIS box
    ```
    dotnet publish -c Release -o C:\inetpub\wwwroot\HelloWorld
    ```

- Setup application pool on IIS
    ```
    # 1. Create the Application Pool
    & $env:windir\system32\inetsrv\appcmd.exe add apppool /name:"HelloWorldPool" /managedRuntimeVersion:""

    # 2. Create the Website and bind it to port 8080
    & $env:windir\system32\inetsrv\appcmd.exe add site /name:"HelloWorld" /bindings:http/*:8080: /physicalPath:"C:\inetpub\wwwroot\HelloWorld"

    # 3. Assign the Application Pool to the Website's root application
    & $env:windir\system32\inetsrv\appcmd.exe set app "HelloWorld/" /applicationPool:"HelloWorldPool"
    ```

- Verify 
    ```
    & $env:windir\system32\inetsrv\appcmd.exe list site "HelloWorld"
    ```