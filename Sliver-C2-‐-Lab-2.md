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

Now we will use it to brute-force the target Windows system. This command will run through the credentials in ```users.txt``` and ```passwords.txt``` until it finds a match that works. Make sure you enter your target machine's IP address. (and don't forget the subnet mask!)

```crowbar -b rdp -s <ip-address> -U users.txt -C passwords.txt```

## Deliverable #2 - Submit proof of your crowbar results

![image](https://github.com/user-attachments/assets/e4f4da29-9b57-4fef-9db9-3bd99d80a2c8)8)

As we can see, we it found access to the ```Administrator``` account using the ```@dm1nistrator``` password, as well as the ```jake``` account with the ```f1$h3000``` password

Now we will do this with **Hydra** instead. It will do basically the same thing. Run ```hydra -L users.txt -P passwords.txt <ip-address> rdp```

## Deliverable #3 - Submit proof of your hydra results.

![image](https://github.com/user-attachments/assets/c674cd9c-6b8e-483e-96ac-4ada551cf8c3)

I added user **jake** as a RDP user in wks1 just so I could get more than one result to appear.

### 1.2. Simulating an Administrator RDP Login

We will be using Remote Desktop protocol to go into the domain and find the Administrator's password hashes.

We will be using the ```jake``` user credentials to do this:
* username: jake
* password: f1$h3000

**xfreerdp** will help us do this. 

Let's use it to remote into **AD01** with ```xfreerdp /u:jake /p:'f1$h3000' /w:1024 /h:768 /v:10.0.5.5:3389``` (10.0.5.5. is the ip address)

NOTE: if you are having issues, try putting '' around the password, it appears that sometimes freerdp cannot read special characters properly without this.

NOTE: you may need to manually activate RDP on AD01 with Settings by going to Server Manager->Local Server->Remote Desktop, and jake must be a domain admin.

![image](https://github.com/user-attachments/assets/93c8cf6c-3512-4c0c-bf91-a69bd510be32)

On login, you should see something like this:

![image](https://github.com/user-attachments/assets/0ad38875-70a3-4bf7-b084-6f4277e00618)

enter Y and it should open the remote desktop window

![image](https://github.com/user-attachments/assets/8851f172-6318-4bef-b05e-8a08139f14c9)

## Deliverable #4 - Submit proof of RDP access to your domain controller.

![image](https://github.com/user-attachments/assets/53d0e110-c1cf-47e2-99b3-e20b63e8bd8c)

### 1.3 Basic Enumeration

From the **sliver** shell, we will run some commands to perform some basic enumeration and see who has admin privileges

run ```execute -o hostname``` to display the hostname

run ```execute -o Net localgroup administrators```to see who has admin privileges

![image](https://github.com/user-attachments/assets/71dc804d-c8d0-42f2-9efe-33a2ca65ba44)

We can also see the status of Windows Defender with ```execute -o powershell Get-MpComputerStatus```

![image](https://github.com/user-attachments/assets/069a8faa-4277-4773-a4b8-1146e6b896cc)

Notice, **RealTimeProtectionEnabled** is **false** because I turned it off earlier.

![image](https://github.com/user-attachments/assets/828ed5e7-2fde-4a7f-8072-39fa879be3a5)

## Deliverable #5 - Submit proof of your enumeration results.

Shown in the last 3 screenshots.

### 1.4. PsExec

