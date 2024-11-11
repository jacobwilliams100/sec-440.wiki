In this continuation of (Sliver C2 - Lab 1) we will be simulating lateral movement, execution, exfiltration, and impact tactics often seen in real-world scenarios.

# Task #0 - Install and Configure Sysmon

On wks1...

![image](https://github.com/user-attachments/assets/18d00a68-7cfd-4c56-9730-aaa51f4e1305)

![image](https://github.com/user-attachments/assets/7959f752-cbd6-4b82-bebe-28aea4e67cea)

There is now a Sysmon event in Event Viewer

![image](https://github.com/user-attachments/assets/8f36974d-6a3a-44d2-9af0-68d94667f81e)

## Deliverable #1 - Show proof of Sysmon running on your system and the log files are accessible through Windows Event Viewer.

![image](https://github.com/user-attachments/assets/a51d8cd8-0022-47ca-8336-b74b1b147e02)

# Task #1 – Lateral Movement

### 1.1 RDP Brute Force

Creating two simple text files containing usernames and passwords. Make sure that the user names that you use contain one of the users you have created in your domain. Also, make sure that they are using a simple password, such as “Passw0rd!” and make sure it is included in your passwords file

We start by creating two text files with usernames and passwords. Not all of them have to be real, but at least one should.

![image](https://github.com/user-attachments/assets/b85ccf8b-7191-472b-949f-43316d743ebc)

Now we install **crowbar** with ```sudo apt install crowbar```

![image](https://github.com/user-attachments/assets/50361436-1081-4772-b96d-2a12d2806f8b)

Now we will use it to brute-force the target Windows system. This command will run through the credentials in ```users.txt``` and ```passwords.txt``` until it finds a match that works. Make sure you enter your target machine's IP address.

```crowbar -b rdp -s <ip-address> -U users.txt -C passwords.txt```

## Deliverable #2 - Submit proof of your crowbar results

![image](https://github.com/user-attachments/assets/9f93e58f-27ca-49a4-a993-15f2e7e94688)

As we can see, we it found access to the ```Administrator``` account using the ```@dm1nistrator``` password.

Now we will do this with **Hydra** instead. Run ```hydra -L users.txt -P passwords.txt <ip-address> rdp```