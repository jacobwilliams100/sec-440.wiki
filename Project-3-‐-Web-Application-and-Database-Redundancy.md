# u1-3 Setup

Connect adapter to LAN Network
![{0C6C9104-A931-40DD-A17A-EFC382DD59BD}](https://github.com/user-attachments/assets/14b1ea61-8f85-4316-b6eb-3dddac9e95f9)

Edit configuration manually with ```sudo nano /etc/netplan/00-installer-config.yaml```

![{59EE83BF-F041-4350-966A-25250C429D58}](https://github.com/user-attachments/assets/0a270c53-e85e-4553-badd-ddcdc811941b)

and apply with ```sudo netplan apply```

Install MariaDB with ```sudo apt update``` and ```sudo apt install mariadb-server```

Now shut it down while we configure it, do ```sudo systemctl stop mariadb```

and Configure as Galera cluster 

https://www.linuxbabe.com/mariadb/galera-cluster-ubuntu

```sudo nano /etc/mysql/mariadb.conf.d/60-galera.cnf```

We will edit the file in some major ways for the setup we want to accomplish.

![image](https://github.com/user-attachments/assets/1ef76dc3-bd02-4fcc-aa9b-21322d5daad5)

![image](https://github.com/user-attachments/assets/72ab8691-b195-41cc-8809-2262ed0adbe9)

We must modify one more file: ```sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf```

and set bind-address to 0.0.0.0

![image](https://github.com/user-attachments/assets/199857ca-de7a-41dc-a3e2-385023dc1a05)


Open necessary ufw ports with ```sudo ufw allow 3306,4444,4567,4568/tcp```

```sudo ufw allow 4567/udp```

```sudo ufw enable```

Start up the galera cluster with

```sudo galera_new_cluster```

and now you may enable mariadb again with ```sudo sytemctl start mariadb```

Repeat  config for u2 and u3. Make sure to adjust the IP values for each box.


