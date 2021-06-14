### Format SD card and install Ubuntu server using Raspberry imager

* Add micro sd card to raspberry pi
* Connect monitor, connect keyboard.
* plug in ethernet cable to j45 socket
* Turn on raspberry pi

[https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi#2-prepare-the-sd-card](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi#2-prepare-the-sd-card)


* Wait untill screen will freeze (It will happened due cloud-init) and press enter to see 'ubuntu login:'
* Type in username ubuntu and password ubuntu

be carefull to using numbers on your keyboard as if it will not numbers turned on it will be specials symbols. For example number 8 is ^[[A under arrow up, number 2 is ^[[B under arrow down and so on. Is that the case and for example your pasword would be hello8 actually that would be hello^[[A instead.

* Disable cloud-init, as not using cloud technology

`touch /etc/cloud/cloud-init.disabled`

[https://www.networkreverse.com/2020/06/how-to-remove-cloud-init-from-ubuntu.html](https://www.networkreverse.com/2020/06/how-to-remove-cloud-init-from-ubuntu.html)

`sudo reboot`

`sudo apt-get update`

If you encounter cannot update due to lock file issue, reboot raspbery pi. You could remove lock file, but it could break your machine as it states.

`sudo apt-get upgrade -y`

it will take for a while


### Install Dnsmasq

`sudo apt-get install dnsmasq -y`

After installation this will fail start service due 53 port conflict. Very likely system-resolv program.

To see what program using that port use netstat program which very likely need to install.

`sudo apt-get install net-tools`

[https://www.tecmint.com/install-netstat-in-linux/](https://www.tecmint.com/install-netstat-in-linux/)

`sudo netstat -tulpn`


`Disable systemd-resolved service`

`sudo systemctl stop systemd-resolved.service`

`sudo systemctl disable systemd-resolved.service`

if you run now:

`sudo true`

You will get error: **_unable to resolve host ubuntu: Temporary failure in name resolution_**

Enable dnsmasq:

`sudo systemctl unmask hostapd`

`sudo systemctl enable hostapd`

`sudo systemctl start hostapd`


Add hostname

`sudo vim /etc/hosts`

```
127.0.0.1 localhost localhost.localdomain ubuntu
```

`sudo systemctl restart dnsmasq.service`

Restart Raspberry PI

`sudo reboot`

The resolv.conf symlink is broken now

`ls -la /etc`

Remove and create new one

`cd /etc`

`sudo rm resolv.conf`

`sudo touch resolv.conf`

`sudo vim resolv.conf`

```
nameserver 8.8.8.8
```

Restart dnsmasq

`sudo systemctl restart dnsmasq.service`

Test does connection works

`ping google.com`


### Netplan configuration

Remove or backup netplan configuration file

`mv 50-cloud-init.yaml 50-cloud-init.yaml.bak`

Create new config

`sudo touch 10-network.yaml`

```
network:
	version: 2
	ethernets:
		eth0:
			dhcp4: true
			optional: true
		eth1:
			dhcp4: false
			optional: true
			addresses: [192.168.100.1/24]
```

Apply changes:

`sudo netplan apply`


### Setup dnsmasq

`cd /etc/default`

`sudo vim dnsmasq`

uncomment:

```
IGNORE_RESOLVCONF=yes
```


`sudo vim /etc/dnsmasq.conf`

```
interface=eth1

dhcp-range=192.168.100.100,192.168.100.120,255.255.255.0,24h

server=8.8.8.8

server=8.8.4.4
```

Restart dnsmasq

`sudo systemctl restart dnsmasq.service`


### Setup SSH

test from local machine can you login

`ssh ubuntu@192.168.50.244`

type in password

`vim ~/.ssh/authorized_keys`

paste in your machine public key

`sudo vim /etc/ssh/sshd_config`

```
port 2442

PasswordAuthentication no
```

Restart sshd service

`sudo systemctl restart sshd.service`

`exit`

On your local machine update ssh config file

`vim ~/.ssh/config`

```
Host ubuntu
	User ubuntu
	Hostname 192.168.50.244
	port 2442
```

You should be able to connect now

`ssh ubuntu`

### Network connection

shutdown raspberry

`shutdown now`

plugin laptop to eth1 network cable

turn on raspberry

should be able to see both ips

Create ip forwarding

[https://github.com/garyexplains/examples/blob/master/raspberry_pi_router.md](https://github.com/garyexplains/examples/blob/master/raspberry_pi_router.md)

Create rc.local

[https://vpsfix.com/community/server-administration/no-etc-rc-local-file-on-ubuntu-18-04-heres-what-to-do/](https://vpsfix.com/community/server-administration/no-etc-rc-local-file-on-ubuntu-18-04-heres-what-to-do/)

### Dnsmasq

`sudo vim /etc/dnsmasq.conf`

uncomment lines:

```
log-queries

conf-dir=/etc/dnsmasq.d/,*.conf
```

`sudo systemctl restart dnsmasq.service `


### Setup RSyslog

`sudo vim rsyslog.conf`

comment out

```
#$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat
```

`cd /etc/rsyslog.d`

`sudo touch 10-dnsmasq.conf`

`sudo vim 10-dnsmasq.conf`

```
if $programname == 'dnsmasq' then /var/log/dnsmasq/dnsmasq.log

if $programname == 'dnsmasq' and $msg contains 'query' then /var/log/dnsmasq/query.log

if $programname == 'dnsmasq' and $msg contains 'reply' then /var/log/dnsmasq/reply.log
```

`sudo systemctl restart rsyslog.service`

