# Configuring VyOS

Plugging in interfaces
![image](https://github.com/user-attachments/assets/b7bf5693-29a1-4223-b1be-bb00bdb885d5)

Configuring hostname and IP addresses
![image](https://github.com/user-attachments/assets/8eefdcdd-d26e-450a-8e19-26c635105926)

![image](https://github.com/user-attachments/assets/0bc920eb-d55c-4362-b1fb-9be80000b4da)

Repeat for vyos02

![image](https://github.com/user-attachments/assets/df47879b-9efa-4302-9358-3e392fed61a5)

# Configuring web01 (CentOS)

![image](https://github.com/user-attachments/assets/2a7a5e63-d80f-43e5-920d-da921620458b)

![image](https://github.com/user-attachments/assets/8f7f6f14-cf99-4863-98d8-b519f5fe10cf)

# Configuring xubuntu-wan (xubuntu)

![image](https://github.com/user-attachments/assets/ca97442d-02cb-4af2-bd7d-18e44d69f631)

# Configuring xubuntu-lan (xubuntu)

![image](https://github.com/user-attachments/assets/1f371679-6111-4d2a-85c6-deabdce5948f)

![image](https://github.com/user-attachments/assets/aac09990-a566-47ef-b8d9-a81db24650a3)

# Setting up port forwarding on VyOS

## Between LAN and WAN

### inbound rule

```set nat source rule 10 description "lan to wan"```

```set nat source rule 10 outbound-interface eth0```

```set nat source rule 10 address 10.0.5.0/24```

```set nat source rule 10 translation address masquerade```

### outbound rule

```set nat destination rule 20 description "wan to lan"```

```set nat destination rule 20 inbound-interface eth0```

```set nat destination rule 20 destination address

## Between OPT and WAN

### inbound rule

### outbound rule
