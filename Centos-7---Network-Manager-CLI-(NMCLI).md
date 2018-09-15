# Edit a route.

`[root@centos7 ~]# nmcli c show`<br>

`[root@centos7 ~]# nmcli con edit type ethernet con-name "Wired connection 1"`<br>
`nmcli> set ipv4.routes 10.0.0.0/8 10.0.0.1`<br>
`nmcli> save persistent`<br>
`nmcli> quit`<br>