ifconfig

firewall-cmd --get-zones

firewall-cmd --zone=public --add=masquerade --permanent

firewall-cmd --zone=public --query-masquerade --permanent
