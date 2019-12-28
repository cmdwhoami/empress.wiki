Welcome to the empress wiki!

Disable TriggerHappy:
```
sudo -s
mv /usr/sbin/thd /usr/sbin/.thd           # Minutely speeds up /etc/init.d/raspi-config.service
systemctl disable triggerhappy.service
systemctl disable triggerhappy.socket
reboot
```

Install Python3:
```
apt-get install python3-picamera
apt install python3-pip
apt-get install python3-dev python3-rpi.gpio
```


