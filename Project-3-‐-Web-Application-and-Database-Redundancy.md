# u1-3 Setup

Connect adapter to LAN Network
![{0C6C9104-A931-40DD-A17A-EFC382DD59BD}](https://github.com/user-attachments/assets/14b1ea61-8f85-4316-b6eb-3dddac9e95f9)

Edit configuration manually with ```sudo nano /etc/netplan/00-installer-config.yaml```

![{59EE83BF-F041-4350-966A-25250C429D58}](https://github.com/user-attachments/assets/0a270c53-e85e-4553-badd-ddcdc811941b)

and apply with ```sudo netplan apply```

Install MariaDB with ```sudo apt update``` and ```sudo apt install mariadb-server```

and Configure as Galera cluster 

https://www.digitalocean.com/community/tutorials/how-to-configure-a-galera-cluster-with-mariadb-on-centos-7-servers



repeat for u2 and u3.
