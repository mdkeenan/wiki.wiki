### Add command for persistence.
sudo echo net.ipv4.ip_forward=1 >> /etc/sysctl.d/ip_forward.conf

### Set IP forwarding.
sudo sysctl -w net.ipv4.ip_forward=1

### Optional - Configure NAT so source IP addresses out interfaces in the public zone are changed to the interface IP.
firewall-cmd --zone=public query-masquerade --permanent