# Run a laptop as my DataCenter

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

- Update netplan
    ```
    jfmatth@ubuntu-laptop:~$ sudo cat /etc/netplan/00-installer-config.yaml
    [sudo: authenticate] Password:

    # This is the network config written by 'subiquity'
    network:
    ethernets:
        enp0s31f6:
        dhcp4: false
        dhcp6: false
        addresses:
            - 192.168.100.50/24
            - 192.168.100.140/24
        routes:
            - to: default
            via: 192.168.100.254
        nameservers:
            addresses:
            - 192.168.100.254
        match:
            macaddress: 10:98:19:f5:fe:f3
        set-name: enp0s31f6
    wifis: {}
    ```




### JuiceFS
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


### Datadog install
- See Datadog folder
- Turn on logging
- Turn on container logging

Special config for disks in K3s ``sudo nano /etc/datadog-agent/conf.d/disk.d/conf.yaml``

```
init_config:

instances:
  - use_mount: false
    file_system_exclude:
      - tmpfs$
      - rootfs$
      - autofs$
    mount_point_exclude:
      - ^/var/lib/kubelet/.*
      - ^/run/k3s/.*
```

### Laptop firmware updates (just in case)
- Updates
    ```
    sudo fwupdmgr refresh --force
    sudo fwupdmgr get-updates
    sudo fwupdmgr update
    ```

## K3s et al
- Create a config.yaml file for install
    ```
    sudo mkdir -p /etc/rancher/k3s
    sudo nano /etc/rancher/k3s/config.yaml
    ```
    ```
    disable:
    - local-storage
    - metrics-server
    - traefik

    write-kubeconfig-mode: "0644"
    write-kubeconfig: "/home/jfmatth/.kube/config"

    tls-san:
    - "k8s.3756home.org"
    ```

- Install
    ```
    curl -sfL https://get.k3s.io | sh -
    ```

- Grab kubeconfig file from ``~/.kube/config``


###  Traefik Gateway API (by k3s standards)
https://docs.k3s.io/networking/networking-services#gateway-api

- Gateway CRDs  
    These should have been installed by K3s and will conflict with the normal install

- Traefik helm chart
    ```
    helm repo add traefik https://traefik.github.io/charts
    helm repo update

    kubectl apply -f traefik-namespace.yaml
    helm install traefik traefik/traefik -f traefik-values.yaml -n traefik
    ```
The Traefik gateway file is now managed by KRO, see the KRO folder for information.  Treafik install is still needed, but the gateway.yaml is managed differently now.



### Datadog for K8s
- Update helm cache first
```
helm repo update
```

- Datadog Operator
https://us5.datadoghq.com/fleet/install-agent/latest?platform=kubernetes


### NFS Storage Class
```
helm repo add nfs-subdir-external-provisioner https://kubernetes-sigs.github.io/nfs-subdir-external-provisioner/
helm repo update
helm install nfs-storage nfs-subdir-external-provisioner/nfs-subdir-external-provisioner --namespace kube-system -f nfs.yaml
```

### CloudnativePG
- See Folder
- Run some tests