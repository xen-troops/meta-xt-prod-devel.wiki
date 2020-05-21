We have following back ends:
```
'Normal' name      Service    Binary
sound back end     sndbe      snd_be
display back end   displbe    displ_be
camera back end    camerabe   camera_be
```
Back ends run in domD. So all command mentioned below can be executed only in domD.

**How to check that back end is running?**
```
systemctl status <service_name>
```
Or just grep in list of processes. Like this
```
ps ax | grep snd
```

**How to stop back end?**
```
systemctl stop <service_name>
```
Pay attention that in old builds of prod-devel sndbe was running as user service, not system. So you need to use `--user` option:
```
systemctl --user stop sndbe
```

**How to turn on debug logs?**

Option 1. Directly in command line
```
systemctl stop <service_name>
<binary_name> -v:*.debug
```
Pay attention that you stop service but start binary. As example for sound back end:
```
systemctl stop sndbe
snd_be -v:*.debug
```
Option 2. Change service config

Add `-v:*.debug` to parameters in service config.

Second option is better because stop/start of back end may create some unexpected errors in other subsystems.

If you enable debugging for service, you can check logs using `dmesg`.

Also pay attention that some back ends expect some command line parameters. For example for display back end you need to see https://github.com/xen-troops/displ_be#how-to-run