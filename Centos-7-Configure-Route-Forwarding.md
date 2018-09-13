### Add command for persistence.
sudo echo net.ipv4.ip_forward=1 >> /etc/sysctl.d/ip_forward.conf

### Set IP Forwarding.
sudo sysctl -w net.ipv4.ip_forward=1