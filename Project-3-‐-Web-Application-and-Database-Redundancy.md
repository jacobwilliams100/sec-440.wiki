# Part 1: Database Redundancy

## u1-3 Setup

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


Repeat  config for u2 and u3. Make sure to adjust the IP values for each box.

### Turning on the cluster and Testing

on u1 ONLY:

run ```sudo galera_new_cluster```

and turn MariaDB back on with ```sudo systemctl start MariaDB```

Wait a minute, and turn MariaDB on on u2&3.

It should be working now. Test the cluster on u1 with ```sudo mysql -u root -p```

and enter the query ```SHOW STATUS LIKE 'wsrep_cluster_size';```

and ```SHOW STATUS LIKE 'wsrep_cluster_status';'''

The results should look like this on the primary (u1 for now)

![image](https://github.com/user-attachments/assets/68909893-2c63-4d43-a832-28ee97eb74bd)

If it doesn't work, start by rebooting every machine and restarting the cluster

## secure-installation

Now we can do ```sudo mariadb-secure-installation``` (u1 only) to set up security for the database

![image](https://github.com/user-attachments/assets/2b129398-48bb-4c27-84fd-c3339643c35d)

## haproxy for MariaDB

Perform these steps on ha1+ha2

```sudo nano /etc/haproxy/haproxy.cfg```

and add these lines:

![image](https://github.com/user-attachments/assets/466d714a-eafc-41ef-8225-35d00dd9b234)

then ```systemctl restart haproxy``` on both

### Testing from lan

![image](https://github.com/user-attachments/assets/af5cb3c5-1f85-402e-901d-39e40162cc1d)

# Part 2: Tiered Web Application

## web1&2

Update SELinux policy with

```setsebool -P httpd_can_network_connect_db on```

![image](https://github.com/user-attachments/assets/aba1000c-7531-4fb5-97bb-0b627285d831)

Installing PHP

```sudo yum install php``` 

```sudo yum install php-mysqlnd```

```sudo systemctl restart httpd.service```

Installing MariaDB Client

```sudo yum install mariadb```

web01/02 should now be able to log into the galera cluster using the opt VRRP and the remote user we created previously.

![image](https://github.com/user-attachments/assets/0c111afe-7735-49a3-9b29-729dd0533c12)

## Bookstack implementation

I will be implementing Bookstack, a wiki platform.

Creating bookstack database and granting permissions on u1

![image](https://github.com/user-attachments/assets/c3c4125a-c433-4521-a5ee-1fc70fd73a12)

Installing updated version of PHP on web01+web02 (Bookstack requires PHP 7.3 or higher)



Installing PHP