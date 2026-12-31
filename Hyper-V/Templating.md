# Build VM templates in Hyper-V
Use Hyper-V on laptops or servers to build VM labs

- Template for Windows 2025 server
- "cloning" to make copies and use as lab VMs

## Requirements
- [Windows 2025](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2025)
    - VHD is the easiest option, put in C:\Users\Public\ and use from there

## Building a template VM VHDX hard disk
- Create a new VM for Windows 2025
    - CPU / Memory / Default Switch
    - New Hard disk
    - Attach VHD to VM

- Boot / Patch / Syspret
    - Desktop (not Core, yet)
    - Fully Patch the box
    - Shutdown 
    - Checkpoint for patches
    - Sysprep  
        ``C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /shutdown``
    - Close the Window for the VM, VM should shutdown after ~10m
    - Checkpoint for OOBE

## New VM from differenced VHDX
- Clone disk and create new machine
    - New -> Hard Disk
        - Source disk from above
        - Differencing
    - New Virtual Machine
        - Use the HD from above as the disk, **do you do new**
    - Boot new VM, should come up in sysprep'd mode, i.e. new server
    - Update all sources and Powershell
        ```
        winget update --all --source winget
        winget install --id Microsoft.PowerShell --source winget

        ```        
    - Done - Maybe checkpoint after install?

## Issues with NIC names
If you change the switch the VM is connected to for the new VM, it may create a new NIC name i.e. ethernet 2 vs ethernet

- Fix the NIC name so other scripts work
```
Get-NetAdapter | Where-Object {$_.Status -eq "Up"} | Rename-NetAdapter -NewName "Ethernet"
```
