## Bring interface up/down. 
`nmcli con down "Wired connection 1"`<br>
`nmcli con up "Wired connection 1"`<br>

## Edit a route.

`[root@centos7 ~]# nmcli c show`<br>

`[root@centos7 ~]# nmcli con edit type ethernet con-name "Wired connection 1"`<br>
`nmcli> set ipv4.routes 10.0.0.0/8 10.0.0.1`<br>
`nmcli> save persistent`<br>
`nmcli> quit`<br>

## Edit an interface IP address and gateway.

`[root@centos7 ~]# nmcli con mod "Wired connection 2" connection.autoconnect no`<br>
`[root@centos7 ~]# nmcli con mod "Wired connection 2" ipv4.address 10.10.10.15/24`<br>
`[root@centos7 ~]# nmcli con mod "Wired connection 2" ipv4.gateway 10.10.10.1`<br>
`[root@centos7 ~]# nmcli con mod "Wired connection 2" ipv4.method manual`<br>
`[root@centos7 ~]# nmcli con up "Wired connection 2"`<br>