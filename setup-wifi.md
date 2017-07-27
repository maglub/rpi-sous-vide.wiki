# Introduction

Here I will describe a few ways to configure wifi on your raspberry pi.

* Easy - keyboard and screen connected - DHCP
* Decently easy - keyboard and screen connected - fixed IP
* Not very easy - headless setup - DHCP
* Not very easy - keyboard and screen connected - wpa config with wpa-roam

Pick one of these ways.

# Easy - Keyboard and screen connected - DHCP

A very quick and easy way to get the Wifi to work, is to edit the file /etc/wpa_supplicant/wpa_supplicant.conf and make sure your wifi ssid and password is configured properly:

```
country=GB
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
  ssid="YOUR_SSID"
  psk="YOUR_WIFI_PASSWORD"
  id_str="HOME"
  priority=15
}
```

Once you have rebooted, you will see the IP address to your raspberry pi on the screen when it is ready for login.

# Decently easy - keyboard and screen connected - fixed IP

Edit your /etc/network/interfaces file and configure the wifi statically in the wlan0 config. If you for example want to set up 192.168.1.66 as your fixed IP, you most likely only have to change the "wpa-ssid" and "wpa-psk" lines. With this configuration you don't have to touch /etc/wpa_supplicant/wpa_supplicant.conf

```
# Include files from /etc/network/interfaces.d:
source-directory /etc/network/interfaces.d

auto lo
iface lo inet loopback

iface eth0 inet manual

allow-hotplug wlan0
iface wlan0 inet static
  wpa-ssid "YOUR_SSID"
  wpa-psk "YOUR_WIFI_PASSWORD"
  address 192.168.1.66
  netmask 255.255.255.0
  gateway 192.168.1.1
  broadcast 192.168.1.255
  dns-nameservers 192.168.1.1

allow-hotplug wlan1
iface wlan1 inet manual
    wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
```
After a reboot, you will be able to reach your raspberry pi on 192.168.1.66.

# Not very easy - Headless setup - DHCP

If you don't want to connect a keyboard and a computer screen to you raspberry pi, you can edit a file on the SD card by taking it out of the Raspberry Pi, connecting it to an SD card reader on your computer. Following these steps, you will have to figure out your IP address by connecting to your home router and look in the list of devices connected to your network.

* Create a file, /boot/wpa_supplicant.conf

```
country=GB
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
  ssid="YOUR_SSID"
  psk="YOUR_WIFI_PASSWORD"
  id_str="HOME"
  priority=15
}
```

Once your raspberry pi has booted, it will have copied this file into /etc/wpa_supplicant/wpa_supplicant.conf, and deleted it from /boot. If you spelled your ssid correctly and remembered your password, you will now be able to figure out the IP address by looking in your home router's device list for your raspberry pi.

You can do this over and over again, if you bring the raspberry pi to a place with a different wifi configuration.

# Not very easy - wpa config with roaming

Sometimes you have your raspberry pi in a place where it sometimes lose its wifi connection. Or that you would like to move your raspberry pi around between different SSIDs. The normal way of configuring wifi (using wpa_supplicant.conf) will sometimes require you to reboot the raspberry pi if it loses the wifi connection, even if it only loses it briefly.

The solution is to reference the wpa_supplicant.conf with the "wpa-roam" option in /etc/network/interfaces. One benefit of using "wpa-roam" is that the network service will try and rescan for new wifi SSIDs if it lose the connection.

* READ FIVE TIMES!!! /etc/network/interfaces will be referencing wpa_supplicant.conf through "wpa-roam" instead of "wpa-conf". This is usually the pitfall when troubleshooting.
* /etc/network/interfaces can have a list of named networks with different configuration
* The wifi ssid and passwords are configured in /etc/wpa_supplicant/wpa_supplicant.conf

Let's start with /etc/wpa_supplicant/wpa_supplicant.conf

```
country=GB
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
  ssid="MY_SSID"
  psk="SECRET_PASSWORD"
  id_str="HOME"
  priority=15
}
```

With this config, I have named the one and only configuration in wpa_supplicant.conf "HOME". I can reference this in my /etc/network/interfaces, and perhaps even have more than just "HOME" configured.

```
# Include files from /etc/network/interfaces.d:
source-directory /etc/network/interfaces.d

auto lo
iface lo inet loopback

auto eth0
iface eth0 inet dhcp

allow-hotplug wlan0
iface wlan0 inet manual
    wpa-roam /etc/wpa_supplicant/wpa_supplicant.conf


iface HOME inet static
  address 192.168.1.66
  netmask 255.255.255.0
  gateway 192.168.1.1
  broadcast 192.168.1.255
  dns-nameservers 192.168.1.1

iface AWAY inet static
  address 192.168.2.66
  netmask 255.255.255.0
  gateway 192.168.2.1
  broadcast 192.168.2.255
  dns-nameservers 192.168.2.1

iface default inet dhcp
```
