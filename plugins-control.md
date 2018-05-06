# Introduction

This page will document the control plugin.

The control plugin is responsible to act on the data delivered by the input plugin, and tell the output plugin how to act.

Inputs: 

* The file $tmp/temperature (normally a symlink to metrics from a sensor)
* The file $tmp/setpoint (normally set by the web gui)

Output:

* The file $tmp/heaterDuty (integer value 0 - 100, representing the percentage of a PWM window the output device should be on)

# Structure

* All available control scripts are located in bin/control-available.
* The enabled control script is a symlink, bin/control, to one of the scripts in bin/control-available

You change the control script by simply setting up a new symlink.

```
ln -sf bin/control-available/your-own-control-script bin/control
```

It is mandatory that an control script is able to perform the setup needed for the script to function when called with the "--setup" parameter. I.e if you use 1wire devices connected directly to the raspberry pi, you will need to enable the "dtoverylay=w1-gpio" in /boot/config.txt and reboot. It is also mandatory that an control script implement the "--info" command line parameter.

Required parameters:

* --setup => will set up the environment for the script, exiting with return code 0 if ok
* --info => one-liner, describing what the script is doing, exiting with return code 0
If you don't implement the "--info" parameter, the web gui might hang indefinitely in the /config page, since it will call all plugins with "--info".

# control-available

* hysteres.cooling - used for controlling a freezer that is used as a beer fridge
* pid - more or less obsolete PID script that is no longer maintained
* pid.enhanced - main PID script, often used to control a smoker
* pid.enhanced.dev - sad try to learn python programming

# References
