# WiFi keyboard application


## Clone sources 

```
cd ~/src
git clone https://github.com/hanzyd/wifi_kbd.git
```

## Configure the project

```
idf.py menuconfig
```

* Set serial port under Serial Flasher Options.

* Set WiFi SSID and WiFi Password and Maximum retry under Example Configuration Options.

## Build and Flash

Build the project and flash it to the board

```
idf.py build
idf.py flash -p /dev/...
```

See the Getting Started Guide for full steps to configure and use ESP-IDF to build projects.

## What this application do

When started for the first time it will try to connect to AP specified in configuration
If no AP is found it will start AP on its own with SSID "KBD-mac:address:of:the:device".
Password will be the same as the SSID name. Once connected to the AP you can confiture
new AP and password to be used on the reboot.

Find IP address of the device

```
arp espressif
```

```
wifi_kbd_ip="ip.address"
```

Device will host HTTP server with the following endpoints.

```
curl -X GET ${wifi_kbd_ip}/info
Version: 08ca69e, esp32s2 1 CPU(s), Flash: 2MB, WiFi

curl -X POST -d "SUSE Labs" ${wifi_kbd_ip}/ssid

curl -X POST -d "Welcome" ${wifi_kbd_ip}/password

curl -X POST -d "1" ${wifi_kbd_ip}/reset

socat -,echo=0,raw,escape=$escapekey TCP4:${wifi_kbd_ip}:8888,keepalive,keepidle=10,keepintvl=10,keepcnt=2

curl -X POST  ${wifi_kbd_ip}/kbd  --data-binary  $'\x4\1'
```
