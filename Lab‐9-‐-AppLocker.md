Prerequisites:

* AD01 is running Active Directory and DNS

* WKS01 is domain-joined

On my setup, these were done from a previous lab.

# Part 1 - Installation

On **ad01** log in as **Administrator** and go to **Serve Manager**->**Group Policy Management**

Under your domain in the left panel, create a **new Organizational Unit** called **AppLocker**

![image](https://github.com/user-attachments/assets/3a68c90a-a285-4ca2-919b-65f7836fa090)

![image](https://github.com/user-attachments/assets/734e7e3b-8597-4e36-997e-b9139c1a22ae)

Now switch to **Active Directory Users and Computers** and move your normal domain user (jake.williams in my case) and the **WKS01** computer in the AppLocker OU

![image](https://github.com/user-attachments/assets/8f49179e-8ad7-476f-a41e-1d91f99a5590)

Back in **Group Policy Management** we want to create a new GPO

![image](https://github.com/user-attachments/assets/ea07eeb5-4876-4ab8-85f3-bff884db7de3)

We will call it **Applocker**

![image](https://github.com/user-attachments/assets/d704fcc2-e616-4c48-a474-204ba321dcdd)

Rclick AppLocker GPO -> Edit

![image](https://github.com/user-attachments/assets/f1df9ef6-3b2f-4f80-b295-ecdf48e824ab)

