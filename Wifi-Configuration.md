Wifi Module Used: http://www.amazon.com/Wifi-Antenna-Raspberry-Pi-Instructions/dp/B00H95C0A2/

Files that had to be modified:

```
pi@raspberrypi ~ $ sudo cat /etc/wpa_supplicant/wpa_supplicant.conf 
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
        ssid="Winternet_is_Coming"
        psk="dontstealmywifi"
}  
```

```
pi@raspberrypi ~ $ cat /etc/network/interfaces
# Please note that this file is written to be used with dhcpcd.
# For static IP, consult /etc/dhcpcd.conf and 'man dhcpcd.conf'.

auto lo
iface lo inet loopback

auto eth0
allow-hotplug eth0
iface eth0 inet manual

auto wlan0
allow-hotplug wlan0
iface wlan0 inet static
address 10.0.0.13
netmask 255.255.255.0
gateway 10.0.0.1
wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf


iface default inet dhcp
pi@raspberrypi ~ $ 
```