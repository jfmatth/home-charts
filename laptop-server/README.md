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

## Laptop firmware updates (just in case)
- Updates
    ```
    sudo fwupdmgr refresh --force
    sudo fwupdmgr get-updates
    sudo fwupdmgr update
    ```
