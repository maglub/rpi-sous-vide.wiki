# Introduction

Device aliases are just a simple mapping between the device paths and easy to remember names.

* Example

```
pi@smoker-r001wue:~/rpi-sous-vide $ cat conf/aliases.conf 
/sys/bus/w1/devices/28-0000054dd803;smoker-temp
/sys/bus/w1/devices/28-0000054e25dd;air-temp
/sys/bus/w1/devices/28-0000054e64c2;smoke-generator-temp
```

The script that generates these aliases looks in /sys/bus/w1/devices for devices that start with "28", indicating that they are DS18b20 thermometers. It is not possible to put this alias generation in the setup.sh script, since we are changing the configuration in a way that requires a reboot of the raspberry pi before we can see any one wire devices.

Note that if you create an alias file, it should contain values and not be empty.

* Creating the alias file in the GUI by clicking the "Generate alias file" button in the "Config" section.
* Creating the alias file on the command line

```
pi@smoker-r001wue:~/rpi-sous-vide $ ./bin/genAliases | tee conf/aliases.conf
```
