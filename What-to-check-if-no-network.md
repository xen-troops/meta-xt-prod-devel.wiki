# This page is very draft and early version of document

## domD
* ping google.com
* ping google by IP (get address on your PC)
If you can ping by IP but can't by name - you have DNS related issue. 

In some cases you may check something of following
```
journalctl -u systemd-networkd.service --no-pager
journalctl -u systemd-resolved.service --no-pager
cat /lib/systemd/network/81-br0.network
systemctl status dnsmasq
systemctl status systemd-resolved
cat /etc/resolv.conf
```

## domA
If you see exclamation sign near clock in the top line - you have no network.

Connect by adb (usually you can do this if network works in domD), or just by serial console to domA. And do following:
* ping google.com
* ping google by IP (get address on your PC)
If you can ping by IP but can't by name - you have DNS related issue and in most cases you need to fix this in domD.

In some cases you may check info regarding android's subsystems (use `adb shell` or minicom)
```
dumpsys netd
dumpsys network_management  ## dump DHCP communications
```