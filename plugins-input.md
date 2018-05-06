# Introduction

There can be only one input plugin active at the moment. Multiple input plugins might be interesting in the future if you are using different types of sensors, i.e K-type thermocouple for one sensor, and one-wire ds18b20 for another sensor.

The input plugin is responsible for collecting metrics from any kind of sensor you have connected to the raspberry pi.

* The input plugin is responsible for putting the temperatures in files in the $tmp directory (/dev/shm on most systems, so that you don't write too much to the sd card).
* The input plugin also periodically logs the metrics through the logging system by calling the function "logData"
* The control plugins expect to find the necessary data it needs in the $tmp directory

```
pi@smoker-r001wue:~/rpi-sous-vide/bin/input-available $ ls -la /dev/shm
total 20
drwxrwxrwt  2 root root  220 May  4 22:35 .
drwxr-xr-x 14 root root 3240 May  4 17:17 ..
-rw-r--r--  1 pi   pi      2 May  6 11:12 heaterDuty
-rw-r--r--  1 pi   pi      2 May  4 22:35 setpoint
lrwxrwxrwx  1 pi   pi     36 May  4 22:35 temperature -> /dev/shm/temperature.28-0000054dd803
-rw-r--r--  1 pi   pi      5 May  6 11:17 temperature.28-0000054dd803
-rw-r--r--  1 pi   pi      6 May  6 11:17 temperature.28-0000054e25dd
-rw-r--r--  1 pi   pi      6 May  6 11:17 temperature.28-0000054e64c2
lrwxrwxrwx  1 pi   pi     36 May  4 22:35 temperature.air-temp -> /dev/shm/temperature.28-0000054e25dd
lrwxrwxrwx  1 pi   pi     36 May  4 22:35 temperature.smoke-generator-temp -> /dev/shm/temperature.28-0000054e64c2
lrwxrwxrwx  1 pi   pi     36 May  4 22:35 temperature.smoker-temp -> /dev/shm/temperature.28-0000054dd803
```

# Structure

* All available input scripts are located in bin/input-available.
* The enabled input script is a symlink, bin/input, to one of the scripts in bin/input-available

```
pi@smoker-r001wue:~/rpi-sous-vide $ ls -la bin/input
lrwxrwxrwx 1 pi pi 27 Jul  8  2017 bin/input -> input-available/input-18b20
```
You change the input script by simply setting up a new symlink.

```
ln -sf bin/input-available/your-own-input-script bin/input
```

It is mandatory that an input script is able to perform the setup needed for the script to function when called with the "--setup" parameter. I.e if you use 1wire devices connected directly to the raspberry pi, you will need to enable the "dtoverylay=w1-gpio" in /boot/config.txt and reboot. It is also mandatory that an input script implement the "--info" command line parameter.

Required parameters:

* --setup => will set up the environment for the script, exiting with return code 0 if ok
* --info => one-liner, describing what the script is doing, exiting with return code 0

If you don't implement the "--info" parameter, the web gui might hang indefinitely in the /config page, since it will call all plugins with "--info".

# input-available

## input-18b20

The input-18b20 script is the basic script, collecting tempratures from all 1wire thermometers found in /sys/bus/w1/devices, storing the data in $tmp/temperature.DEVICEID. If there is an alias for the DEVICEID, a symlink will be created.

```
lrwxrwxrwx  1 pi   pi     36 May  4 22:35 temperature -> /dev/shm/temperature.28-0000054dd803
-rw-r--r--  1 pi   pi      5 May  6 11:17 temperature.28-0000054dd803
lrwxrwxrwx  1 pi   pi     36 May  4 22:35 temperature.smoker-temp -> /dev/shm/temperature.28-0000054dd803
```

# References
