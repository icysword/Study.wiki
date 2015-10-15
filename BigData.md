# [Hadoop](https://github.com/icysword/Study/wiki/BigData.Hadoop)

```
# cd /etc/sysconfig/network-scripts
# cp ifcfg-eth0 ifcfg-eth1
# vi ifcfg-eth1
```

- hadoop.master.ifcfg-eth0

```
DEVICE=eth0
HWADDR=08:00:27:06:20:B7
TYPE=Ethernet
UUID=ab63ac3f-ab4c-46a7-baaa-9b36295aa7dd
ONBOOT=no
NM_CONTROLLED=yes
BOOTPROTO=dhcp
```

- hadoop.master.ifcfg-eth1

```
DEVICE=eth1
HWADDR=08:00:27:1D:34:59
TYPE=Ethernet
IPADDR=192.168.100.2
NETWORK=192.168.100.0
GATEWAY=192.168.100.1
NETMASK=255.255.255.0
ONBOOT=yes
NM_CONTROLLED=yes
BOOTPROTO=no
```

- Network Restart

```
# /etc/init.d/network restart
```

- 위 과정과 같은 방법으로 다른 server 들도 설정합니다.
  - hadoop.slave.1 : `192.168.100.101`
  - hadoop.slave.2 : `192.168.100.102`
  - hadoop.slave.3 : `192.168.100.103`

- host 설정
  - 4대의 pc에 동일하게 다 설정

```
# vi /etc/hosts
```

```
192.168.100.2   hadoop.master
192.168.100.101 hadoop.slave.1
192.168.100.102 hadoop.slave.2
192.168.100.103 hadoop.slave.3
```