# Introduction

This page will document the logging plugins.

The logging plugins are responsible to act on the data delivered by any of the plugins, storing the data in a more or less persistent way in any form of data store. The data stores can be flat files, databases, IOT endpoints. For example, the Grafana integration relies on the logging plugins to store data in a local influx db. 

Example log destinations:

* remote influxdb
* local influxdb
* data files

Inputs: 

* any script that is running the function _logData_

Output:

* Anything you like

# Structure

* All available log scripts are located in bin/logging-available.
* The enabled logging plugins are symlinks in bin/logging-enabled, to one of the scripts in bin/logging-available. You can enable as many logging plugins as you like. Each script symlinked in bin/logging-enabled will be called.

You change the output script by simply setting up a new symlink.

```
ln -sf ../logging-available/your-own-logging-script bin/logging-enabled
```

It is mandatory that an output script is able to perform the setup needed for the script to function when called with the "--setup" parameter. I.e if you use 1wire devices connected directly to the raspberry pi, you will need to enable the "dtoverylay=w1-gpio" in /boot/config.txt and reboot. It is also mandatory that an output script implement the "--info" command line parameter.

Required parameters:

* --setup => will set up the environment for the script, exiting with return code 0 if ok
* --info => one-liner, describing what the script is doing, exiting with return code 0
If you don't implement the "--info" parameter, the web gui might hang indefinitely in the /config page, since it will call all plugins with "--info".

# output-available

## heaterOutput

* heaterOutput - a simple "sliding window" script, with a default control window of 10 seconds


# References
