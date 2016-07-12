## Fedora and RHEL

### Install and enable firewalld

If the iptables, ip6tables, ebtables and ipset services are in use:

    systemctl disable --now iptables.service
    systemctl disable --now ip6tables.service
    systemctl disable --now etables.service
    systemctl disable --now ipset.service
    dnf install firewalld firewall-config firewall-applet
    systemctl unmask --now firewalld.service
    systemctl enable --now firewalld.service

### Install and enable iptables, ip6tables, ebtables and ipset services

If firewalld is enabled and you want to enable the iptables, ip6tables, ebtables and ipset services:

    dnf install iptables-services ebtables ipset-service
    systemctl mask --now firewalld.service
    systemctl enable --now iptables.service
    systemctl enable --now ip6tables.service
    systemctl enable --now etables.service
    systemctl enable --now ipset.service

