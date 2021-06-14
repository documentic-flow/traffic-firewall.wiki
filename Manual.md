## Format SD card and install Ubuntu server using Raspberry imager

* Add micro sd card to raspberry pi
* Connect monitor, connect keyboard.
* plug in ethernet cable to j45 socket
* Turn on raspberry pi

[https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi#2-prepare-the-sd-card](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi#2-prepare-the-sd-card)


* Wait untill screen will freeze (It will happened due cloud-init) and press enter to see 'ubuntu login:'
* Type in username ubuntu and password ubuntu

be carefull to using numbers on your keyboard as if it will not numbers turned on it will be specials symbols. For example number 8 is ^[[A under arrow up, number 2 is ^[[B under arrow down and so on. Is that the case and for example your pasword would be hello8 actually that would be hello^[[A instead.

* Disable cloud-init, as not using cloud technology

```touch /etc/cloud/cloud-init.disabled```

