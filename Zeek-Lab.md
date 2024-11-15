In this lab, I will be exploring **Zeek,** a free and open source network analysis utility.

For this lab, we will use the VMs:

* kali01 (Kali Linux)
* xubuntu-lan (Xubuntu Linux)

# Part #1 - Installing Zeek

Start by SSH'ing from kali01 to xubuntu-lan with ```ssh username@Linux-ip-address```

![image](https://github.com/user-attachments/assets/50377e7f-3259-4ffd-852a-d0a4b60517bc)

From here, add the source for Zeek to your repositories with ```echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_22.04/ /' | sudo tee /etc/apt/sources.list.d/security:zeek.list```

![image](https://github.com/user-attachments/assets/49580f94-525b-4605-9f17-5ee748c56ce9)

Then download Zeek with ```curl -fsSL https://download.opensuse.org/repositories/security:zeek/xUbuntu_22.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/security_zeek.gpg > /dev/null```

![image](https://github.com/user-attachments/assets/6e11fa1f-8804-4fee-a23d-98f4b060e74b)

update with ```sudo apt update``` and install with ```sudo apt install zeek-6.0```

![image](https://github.com/user-attachments/assets/3d63dfd5-525c-44d6-96b5-432db0dedae8)

![image](https://github.com/user-attachments/assets/e1c31496-ff14-4849-99e9-c67ea0ad7935)

We need to create a new directory ```/traffic``` with ```mkdir ~/traffic```

![image](https://github.com/user-attachments/assets/2a6b5025-bb5c-4c7d-8f18-37fdfdfee916)

Now we need to edit the .bashrc config file with ```nano ~/.bashrc```

Then add these lines to the bottom of the file:

```
PATH=$PATH:/opt/zeek/bin
export PATH
```

![image](https://github.com/user-attachments/assets/d3517cd8-5cd3-4fe3-9229-6e575437f122)

Then save and exit

Then reload .bashrc with ```source ~/.bashrc```

Then, check the installed version of zeek with ```zeek --version

## Deliverable #1.1 – Show the version number of Zeek after installing it on your Linux system

![image](https://github.com/user-attachments/assets/ac2ff350-7afb-4684-b2e9-028a83029631)

Zeek 6.0.8 is installed

# Part #2 – Capturing and Analyzing Network Traffic

Let's start a capture with ```sudo /opt/zeek/bin/zeek -i <interface> –C -w traffic.pcap```

![image](https://github.com/user-attachments/assets/14209214-caad-4d43-87e8-fc27d595850d)

HINT: if you don't know what your interface is called, you can find it with ```ifconfig```

While the capture is running, open another SSH session in another terminal and ```ping google.com```

Then end the c