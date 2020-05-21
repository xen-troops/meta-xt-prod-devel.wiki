It's quite simple. Login into dom0 and run two commands
```
xl network-attach Domain-0 backend=DomD
ifconfig eth0 192.168.0.7
```