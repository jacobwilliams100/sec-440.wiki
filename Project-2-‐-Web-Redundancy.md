# Initial setup of ha1 and ha2

![image](https://github.com/user-attachments/assets/abe63349-48fe-40e0-b627-2971b4c16026)

### Network Setup

no nmtui, so we must do this manually.

```sudo nano /etc/netplan/00-installer-config.yaml```

![image](https://github.com/user-attachments/assets/ca840227-2ae3-4a7f-b8bd-f7a50d01e1db)

# Initial setup of web02

# Adding vyos config for OPT network

### Inbound Rule (opt to wan)

```set nat source rule 40 description "opt to wan"```

```set nat source rule 40 outbound-interface eth0```

```set nat source rule 40 source address 10.0.6.0/24```

```set nat source rule 40 translation address masquerade```

This will allow ha1+2 to get online.



