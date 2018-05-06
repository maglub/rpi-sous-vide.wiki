# Introduction

This page will document the control plugin.

The control plugin is responsible to act on the data delivered by the input plugin, and tell the output plugin how to act.

Inputs: 

* The file $tmp/temperature (normally a symlink to metrics from a sensor)
* The file $tmp/setpoint (normally set by the web gui)

Output:

* The file $tmp/heaterDuty (integer value 0 - 100, representing the percentage of a PWM window the output device should be on)


# References
