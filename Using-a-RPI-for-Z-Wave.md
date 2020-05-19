## RPI Prepare SD CARD

**I used [Raspberry Pi Imager](https://www.raspberrypi.org/downloads/) to flash raspbian-lite on the sdcard**

**Enable ssh**
```bash
# cd /sdcard/boot
touch ssh
```

**Configure WiFi** - *optional method 1*
```bash
# cd /sdcard/boot
nano wpa_supplicant.conf
```

- In this file, add something like the following
```
country=US
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev 
update_config=1
network={
    ssid="YourNetworkSSID"
    psk="Your Network's Passphrase"
    key_mgmt=WPA-PSK
}
```

---

## RPI first boot

connect to the rpi using ssh
- default password is `raspberry`
```bash
ssh pi@raspberrypi.local
```

**Configure the RPI**
```bash
sudo raspi-config
```
8 - Update - *optioanl, this only updates raspi-config*

1 - Change password for user `pi`

2 - Network options
-  N1 - change the hostname
-  N2 - setup wifi - *optional method 2*

4 - Localisation options
-  I1 - Set Locale
-  I2 - Set Time Zone
-  I4 - WiFi Country - *optional, if not using wifi*


**Install system updates and reboot**
```bash
sudo apt update && sudo apt dist-upgrade && sudo apt autoremove
sudo reboot
```

---

## RPI second boot

connect to pi using ssh - *Did you change the hostname?*
```bash
ssh pi@raspberrypi.local
```

**Install Docker**
```bash
wget -O get-docker.sh https://get.docker.com
sh ./get-docker.sh
```

**Add user to the docker group**
```bash
sudo usermod -aG docker pi
```

**You need to log out, then log back in to apply these user permissions**

---

## Check docker version
- Simple test to be sure your user can run docker
- You'll see an error if docker needs to be run as root
```bash
docker version
```

**That's it! Your RPI should now be ready to starting running docker containers.**

For example, to run the [qt-openzwave](https://github.com/OpenZWave/qt-openzwave#qt-openzwave) docker container:
```
docker run -it --security-opt seccomp=unconfined --device=/dev/ttyUSB0 -v /tmp/ozw/config:/opt/ozw -e MQTT_SERVER="10.100.200.102" -e USB_PATH=/dev/ttyUSB0 openzwave/ozwdaemon:latest
```

---

## Using Docker Compose

If you're comfortable using the command line, it may be preferred to manage your docker containers using [Docker Compose.](https://docs.docker.com/compose/)

**Install Docker Compose**
```bash
sudo apt install docker-compose
```

**Create a compose file**

Example for [qt-openzwave](https://github.com/OpenZWave/qt-openzwave#qt-openzwave)

```
nano docker-compose.yml
```

- In this file, add something like the following:

```
version: '3'
services:

  # Z-Wave
  zwave:
    image: openzwave/ozwdaemon
    container_name: "qt-openzwave"
    restart: unless-stopped
    security_opt:
      - seccomp:unconfined
    devices:
      - "/dev/ttyACM0:/dev/ttyACM0"
    volumes:
      - zwave:/opt/ozw/config
    environment:
      MQTT_SERVER: "192.168.10.100"
      #MQTT_USERNAME: "ozw"
      #MQTT_PASSWORD: "SuPeR!sEcret"
      USB_PATH: "/dev/ttyACM0"
      OZW_NETWORK_KEY: "0x01,0x02,0x03,0x04,0x05,0x06,0x07,0x08,0x09,0x10,0x11,0x12,0x13,0x14,0x15,0x16"
      #QT_LOGGING_RULES: "*.debug=false;ozw.library.debug=true"

volumes:
  zwave:
```

**Running the qt-openzwave service**
```
docker-compose -f docker-compose.yml up -d
```

If you started Compose with `docker-compose up -d`, you can stop your services with:
```bash
docker-compose stop
```

- See also: https://docs.docker.com/compose/gettingstarted/#step-8-experiment-with-some-other-commands

**Remove docker-compose**
```bash
sudo apt purge docker-compose && sudo apt autoremove
```

---

## Using Portainer

Seems most folks have "love it" or "hate it" feels for this one. I've decided for better or worse, I'm going to use Portainer for managing the docker containers on the RPI. If nothing else, I like having the convenience of a web-ui, *that can be added to Home Assistant Core,* by using an [iframe panel](https://www.home-assistant.io/integrations/panel_iframe/).

- See also: https://portainer.readthedocs.io/en/stable/deployment.html#quick-start

**create a volume for portainer data**
```
docker volume create portainer
```

**docker run portainer**
```
docker run -d -p 9000:9000 -p 8000:8000 --name portainer --restart always -v /var/run/docker.sock:/var/run/docker.sock -v portainer:/data portainer/portainer
```

Now from a web browser, you should be able to reach portainer at `http://docker_host_address:9000`


Portainer stacks are deployed using the equivalent of docker-compose. Only Compose file format version 2 is supported at the moment.

Example for [qt-openzwave](https://github.com/OpenZWave/qt-openzwave#qt-openzwave)
```
version: '2'
services:

  # Z-Wave
  qt-openzwave:
    network_mode: host
    image: openzwave/ozwdaemon:latest
    container_name: "qt-openzwave"
    restart: unless-stopped
    security_opt:
      - seccomp:unconfined
    devices:
      - "/dev/ttyACM0:/dev/ttyACM0"
    volumes:
      - /home/pi/zwave:/opt/ozw/config
    environment:
      MQTT_SERVER: "192.168.10.100"
      #MQTT_USERNAME: "ozw"
      #MQTT_PASSWORD: "SuPeR!sEcret"
      USB_PATH: "/dev/ttyACM0"
      OZW_NETWORK_KEY: "0x01,0x02,0x03,0x04,0x05,0x06,0x07,0x08,0x09,0x10,0x11,0x12,0x13,0x14,0x15,0x16"
      #QT_LOGGING_RULES: "*.debug=false;ozw.library.debug=true"
```
