# VM Cleanup

To save on computing resources, we will be shutting down some of the unneeded VMs from previous labs and designating them. Shut down and add an "old." prefix to:

* ha1
* ha2
* u1
* u2
* u3
* vyos2
* web01
* web02

## Deliverable 1: Screenshot showing Powered off systems that have been renamed

(as stated, I do not have permissions to rename systems at this time. However, the obsolete systems are powered off and marked in this journal)

![image](https://github.com/user-attachments/assets/c1562ad1-911f-42dc-a6f9-5ba037b16234)

# VyOS1 Reconfiguration

We will be restoring VyOS1 to a non-redundant state.

Change the interfaces to mono with

```set interfaces eth1 address 10.0.5.1/24```

```delete interfaces eth1 address 10.0.5.2/24```

```set interfaces eth1 address 10.0.6.1/24```

```delete interfaces eth1 address 10.0.6.2/24```

![image](https://github.com/user-attachments/assets/9708a030-4cd7-4606-8048-92a38ac68a34)

Now we will delete the unneeded DNS listening addresses:

```delete service dns forwarding listen-address 10.0.5.2```

```delete service dns forwarding listen-address 10.0.5.3```

```delete service dns forwarding listen-address 10.0.6.2```

```delete service dns forwarding listen-address 10.0.6.3```

![image](https://github.com/user-attachments/assets/825e1b29-abaa-45c5-95bb-e87eb039aa41)

remove the obsolete NAT rules with 

```delete nat destination rule 20```

```delete nat destination rule 30```

![image](https://github.com/user-attachments/assets/eec634fe-fa01-4556-8a50-9c667b3979dc)

Remove the obsolete VRRP rules with

```delete high-availability vrrp group lan```

```delete high-availability vrrp group opt```

```delete high-availability vrrp group wan```

![image](https://github.com/user-attachments/assets/b5fe3c15-6451-44b1-ae43-d2d0e0d58715)

Because vyos1 inherited the vyos1&2 shared address (10.0.5.1), the other machines should continue to function as normal

![image](https://github.com/user-attachments/assets/aa3d8049-046b-4413-b612-e0fd4ae3e760)

## Deliverable 2: Browse from xubuntu-lan to champlain.edu

![image](https://github.com/user-attachments/assets/d588a276-a61c-44ee-988a-e65d066a6a1f)
