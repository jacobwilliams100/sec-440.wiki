# Project Plan

### vyos1&2
* DNS for opt network
* New nat rule (opt to wan)
* Adjust inbound wan http rule to point towards opt


### ha1/ha2
* Set network adapter in vcenter
* Network setup (need to do manually with netplan)
* haproxy
  * Install, start, enable
  * Configure
* keepalived
  * Install, start, enable
  * Configure

### web01
* Create index.html for apache

### web02
* Set network adapter in vcenter
* Network setup (nmtui)
* Install, start, enable apache
* Create firewall rule
* Create index.html for apache

# VyOS adjustments

### Inbound Rule (opt to wan)

```set nat source rule 40 description "opt to wan"```

```set nat source rule 40 outbound-interface eth0```

```set nat source rule 40 source address 10.0.6.0/24```

```set nat source rule 40 translation address masquerade```

This will allow ha1+2 to get online.

### Changing nat rule to point towards vrrp

```set nat destination rule 20 destination address 10.0.17.107```

```set nat destination rule 20 translation address 10.0.6.10```

# Setup of ha1 and ha2

![image](https://github.com/user-attachments/assets/abe63349-48fe-40e0-b627-2971b4c16026)

## Network Setup

no nmtui, so we must do this manually.

```sudo nano /etc/netplan/00-installer-config.yaml```

![image](https://github.com/user-attachments/assets/16e38d7b-755e-412b-b318-603da79acf84)

```sudo netplan apply``` to activate configuration

## HAProxy on ha1 and ha2

https://www.haproxy.com/documentation/haproxy-configuration-tutorials/core-concepts/frontends/

We use HAProxy to balance load between web01 and web02. Normally it will distribute requests evenly between the two. But if one fails, 100% of requests will go to the other, to retain service.

You will need to update first

```sudo apt update```

```sudo apt install haproxy```

Now we must configure it

```sudo nano /etc/haproxy/haproxy.cfg```

and add the lines shown here to the bottom of the file

![image](https://github.com/user-attachments/assets/cd283d1c-a74a-4f3f-9062-15487bc68554)

(same on ha1 and ha2)

Then we must turn it on.

```sudo nano /etc/default/haproxy```

and add the line ```ENABLED=1``` at the bottom, save and quit

![image](https://github.com/user-attachments/assets/d34efe12-ec7e-462e-9c2f-485d084ffe43)

Once you do this, start and enable the HAProxy service with 

```systemctl start haproxy```

```systemctl enable haproxy```

```systemctl restart haproxy```


## KeepAlived on ha1 and ha2

We use KeepAlived to implement high availability for the proxies themselves. If one fails, the other will resume service (seamlessly!)

https://tecadmin.net/setup-ip-failover-on-ubuntu-with-keepalived/

```sudo apt-get install keepalived```

```sudo nano /etc/keepalived/keepalived.conf```

Configuration on ha1
![image](https://github.com/user-attachments/assets/d4d8fdc3-0dc7-4cc5-ae98-18654384e6e0)

Configuration on ha2
![image](https://github.com/user-attachments/assets/cc8d2cc6-45be-4603-ab7c-58a3efcbb82c)

start and enable haproxy with

```sudo systemctl start keepalived```

```sudo systemctl enable keepalived```

# Setup of web02 + adjustment to web01

Luckily we can use ```nmtui``` to config IP

![image](https://github.com/user-attachments/assets/e11feef9-4797-4142-957e-cd568cb10990)

### Setting up simple web server

```yum install httpd```

```systemctl start httpd```

```systemctl enable httpd```

```firewall-cmd --zone=public --add-port=80/tcp```

### Creating index page (do this on web01 too!)

```nano /var/www/html/index.html```

index.html on web01...
![image](https://github.com/user-attachments/assets/c4811f1b-4aa6-413a-9363-5e7ece928ead)

on web02...
![image](https://github.com/user-attachments/assets/13ffa870-93f4-46d9-aef6-a7274e4c23e1)

# Reflection

This lab went significantly smoother than the last one. I am gaining proficiency with VyOS, so the adjustments to DNS and NAT were easy. HAProxy was pretty straightforward to configure. KeepAlived was a little more involved. I was familiar with both types of service on a conceptual level because I have worked with high availability and fault tolerance on AWS, but it was certainly interesting to see how they work on a less abstract level. The issue I ran into both was that I forgot to turn them on with systemctl. It's somethign to remember for the future any time I install a new program on Linux. The initial config for the new machines was no issue, I've done that enough times.

