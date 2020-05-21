Connect board to Linux PC by USB.
Identify serial port used for connection (let's assume that we use ttyUSB0).
Run following on your PC:
```
sudo pip3 install aos-provisioning
sudo pip3 install v-bootstrap
v-bootstrap board --serial-port /dev/ttyUSB0
```
If you see some errors or something wrong, check logs:
```
tail -f ~/.v_bootstrap/log/bootstrap.log
```
If provisioning ran OK, you can login to [AOS cloud](https://aoscloud.io/oem/vehicles)