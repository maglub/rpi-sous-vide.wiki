# Introduction

# Installation

You can re-run the installation script at any time if you are unsure that the influxdb installation works properly.

* Setting up the repo key for repos.influxdata.com
* Installing necessary apt packages
* Enabling influxdb startup at boot
* Creating the database "smoker"
* Adding some dummy data to the series
  * smoker-setpoint
  * smoker-temp
  * smoker-output-pwm
  * air-temp

# Troubleshooting

* Check that there is any data in the influx database. If the installation worked, and the dummy data has been inserted, you should see the following when checking in "influx"

```
pi@raspberrypi:~/rpi-sous-vide $ influx
> show databases;
name: databases
name
----
smoker
_internal
> use smoker;
> show series;
key
---
sensor_data,sensor=air-temp
sensor_data,sensor=smoker-output-pwm
sensor_data,sensor=smoker-setpoint
sensor_data,sensor=smoker-temp
```
