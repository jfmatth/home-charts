# Run a laptop as my DC

## Ubuntu 26.04
- Disable services I don't need
    ```
    sudo systemctl disable ModemManager.service multipathd.service wpa_supplicant.service --now
    ```
- Turn off ipV6
    ```
    sudo nano /etc/sysctl.d/00-noip6.conf
    ```
    ```
    net.ipv6.conf.all.disable_ipv6 = 1
    net.ipv6.conf.default.disable_ipv6 = 1
    net.ipv6.conf.lo.disable_ipv6 = 1
    ```
    ```
    sudo sysctl --system
    ```
- Disable laptop features
    ```
    sudo nano /etc/systemd/logind.conf
    ```
    ```
    HandleLidSwitch=ignore
    HandleLidSwitchExternalPower=ignore
    HandleLidSwitchDocked=ignore
    ```
    ```
    sudo systemctl restart systemd-logind
    ```
- Disable screen after boot
    ```
    sudo nano /etc/default/grub
    ```
    ```
    GRUB_CMDLINE_LINUX_DEFAULT="consoleblank=60"
    ```
    ```
    sudo update-grub
    ```
- Disable sleep
    ```
    sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
    ```
- Turn off snapd
    ```
    sudo apt purge -y snapd
    rm -rf ~/snap
    sudo rm -rf /snap /var/snap /var/lib/snapd
    ```

- Configure unattended-upgrades
    ```
    Unattended-Upgrade::Allowed-Origins {
        "${distro_id}:${distro_codename}";
        "${distro_id}:${distro_codename}-security";
        // Extended Security Maintenance; doesn't necessarily exist for
        // every release and this system may not have it installed, but if
        // available, the policy for updates is such that unattended-upgrades
        // should also install from here by default.
        "${distro_id}ESMApps:${distro_codename}-apps-security";
        "${distro_id}ESM:${distro_codename}-infra-security";
        "${distro_id}:${distro_codename}-updates";
    //      "${distro_id}:${distro_codename}-proposed";
    //      "${distro_id}:${distro_codename}-backports";
    };

    // Automatically reboot *WITHOUT CONFIRMATION* if
    //  the file /var/run/reboot-required is found after the upgrade
    Unattended-Upgrade::Automatic-Reboot "true";

    // Automatically reboot even if there are users currently logged in
    // when Unattended-Upgrade::Automatic-Reboot is set to true
    Unattended-Upgrade::Automatic-Reboot-WithUsers "true";

    // If automatic reboot is enabled and needed, reboot at the specific
    // time instead of immediately
    //  Default: "now"
    Unattended-Upgrade::Automatic-Reboot-Time "02:00";

    // Verbose logging
    Unattended-Upgrade::Verbose "true";
    ```
    ```
    sudo nano /etc/apt/apt.conf.d/20auto-upgrades 
    ```
    ```
    APT::Periodic::Update-Package-Lists "1";
    APT::Periodic::Download-Upgradeable-Packages "1";
    APT::Periodic::AutocleanInterval "7";
    APT::Periodic::Unattended-Upgrade "1";
    ```
    Test
    ```
    sudo unattended-upgrades --dry-run --debug
    ```

## JuiceFS
- Install  
    https://juicefs.com/docs/community/getting-started/installation/
    ```
    sudo curl -sSL https://d.juicefs.com/install | sh -
    ```
- Create mount points and DB location
    ```
    sudo mkdir /mnt/juicefs
    sudo mkdir /opt/juicefs
    ```
- See JuiceFS folder for format and S3 configuration
- Use juicefs fstab option instead of systemd stuff


## Datadog install
- See Datadog folder
- Turn on logging
- Turn on container logging


## Laptop firmware updates (just in case)
- Updates
    ```
    sudo fwupdmgr refresh --force
    sudo fwupdmgr get-updates
    sudo fwupdmgr update
    ```
