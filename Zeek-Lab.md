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

update with ```sudo apt update``` and install with ```sudo apt install zeek-6.0```