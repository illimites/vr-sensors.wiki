# Raspbian configuration

## 2016-06-05
### Hardware

- [Raspberry Pi RPI Raspbian JESSIE SDHC 16 GB (class 10)](https://kamami.pl/karty-pamieci-raspberry-pi-2-z-oprogramowaniem/561095-raspberry-pi-rpi-raspbian-sdhc-16-gb-class-10.html)
- [Raspberry Pi 3 Model B](https://www.cooking-hacks.com/raspberry-pi-3-model-b)
- [e-Health Sensor Shield V2.0 for Arduino, Raspberry Pi and Intel Galileo](https://www.cooking-hacks.com/ehealth-sensor-shield-biometric-medical-arduino-raspberry-pi)
- [e-Health Sensor Platform Complete Kit V2.0 for Arduino, Raspberry Pi and Intel Galileo](https://www.cooking-hacks.com/ehealth-sensors-complete-kit-biometric-medical-arduino-raspberry-pi)

### raspi-config

The initial configuration was done with `raspi-config`:

``` bash
sudo raspi-config
```

The following settings were changed
- Timezone: `Europe/Warsaw`
- Locale: enabled `pl_PL.UTF-8` but left `en_GB.UTF-8` as default
- Keyboard layout:
    - `Generic 105-key (Intl) PC` (default)
    - English -> Polish
    - Use Ctrl+Alt+Backspace to terminate the X server: yes
- WiFi country: `PL`
    - To enable the use of extra channels (12 and 13) available in EU
- Advanced options
    - A2 Hostname: `troponina`
        - This required changing the hard-coded `raspberrypi` to `troponina` in `/etc/hosts` manually. `raspi-config` did not do that.
    - A4 SSH: enable sshd


### Time synchronization
``` bash
sudo timedatectl set-ntp true
```
- Time won't actually be synchronized until the device connects to the network
- You can check synchronization status with `timedatectl status`

### User account
```
sudo useradd -m -g users -s /bin/bash cameel
sudo passwd cameel
```
- Add `cameel` to `/etc/sudoers`


### WiFi
System was very unstable with WiFi enabled. It often crashed spewing out a lot of text on the console, ending with `fixing recursive fault but reboot is needed`.

Unloading the `brcmfmac` module (which disabled the WiFi unfortunately) alleviates the problem.

``` bash
sudo modprobe -r brcmfmac
```

I made this permanent by creating `/etc/modprobe.d/fix-broadcom-wifi-crash.conf` with the following content:

```
install brcmfmac /bin/false
```

### System upgrade
``` bash
sudo apt-get update
sudo apt-get upgrade -V
sudo apt-get autoremove
```
- Some packages were listed as "kept back" after the upgrade, including `libraspberry-bin` which contains `dtconfig` required by `raspi-config`. They had to be installed explicitly after the upgrade.


A few extra utilities:
``` bash
sudo apt-get vim tree htop ncdu
```

### Configuring I2C and SPI for the e-Health Sensor Shield
In `/boot/config.txt` the following options [should be enabled](https://www.cooking-hacks.com/documentation/tutorials/raspberry-pi-to-arduino-shields-connection-bridge#step3):

```
dtoverlay=pi3-miniuart-bt
enable_uart=1
dtparam=spi=on
dtparam=i2c_arm=on
```

Reboot is required (or reloading kernel modules).

Some of this can be done with `raspi-config` (Enable SPI and Enable I2C in Advanced Options).