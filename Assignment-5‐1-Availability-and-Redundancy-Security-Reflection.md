# Problem 1: MariaDB Remote User Wildcard

Web01 and Web02 both use the MariaDB user 'remote'@'%' to access the MediaWiki database. The '%' indicates wildcard host, meaning it can connect from any host, meaning that if someone on a host outside the LAN subnet can open a MariaDB client connection to u1, 2, or 3, and could obtain the password (either by social engineering or brute forcing it, MariaDB does not support lockout after failed attempts) then they could use 'remote'@'%' to steal, change or delete Wiki data.

## Solution 1: Dedicated Users for web01 and web02

Instead of web01 and web01 sharing the 'remote'@'%' MariaDB account to access the MediaWiki database, Create two new MariaDB users, 'remote1'@'10.0.5.100' and 'remote2'@'10.0.5.101' for web01 and web02 to use respectively, and delete the 'remote'@'%' user. You can change web01/02's MediaWiki database credentials by editing /var/www/html/mediawiki/LocalSettings.php. This change would make the remote accounts only permitted to connect from 10.0.5.100/101 (web01 and web02) limiting database access to the legitimate clients.

https://virtual-dba.com/blog/mysql-user-wildcard-and-localhost-hosts/

# Problem 2: Vulnerability to VIP Spoofing

An adversary on the WAN network could configure a device to claim the same address as the WAN VRRP virtual IP in order to intercept traffic intended for the legitimate VRRP virtual IP. Not only would this disrupt legitimate VIP traffic, but the adversary could also analyze the traffic to gain sensitive information such as MediaWiki passwords.

## Solution 2: Enforcing SSL/TLS to secure traffic

Using a self-signed certificate, you could enforce the point-to-point encryption of web traffic between WAN users and the web01 and web02 webservers. The underlying Apache configurations would need to be modified to enforce HTTPS traffic only, the firewall rule would need to allow port 443 too. The VYOS WAN-to-LAN NAT rules would need to be changed from port 80 (HTTP) to port 443 (HTTPS). And lastly, the HAProxy configuration would need to bind to port 443 instead of port 80. However, once set up, it would require all clients to connect using SSL/TLS encryption, preventing VIP spoofers from intercepting sensitive information such as passwords.

# Problem 3: