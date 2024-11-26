Prerequisites:

* AD01 is running Active Directory and DNS

* WKS01 is domain-joined

On my setup, these were done from a previous lab.

# Part 1 - Installation

On **ad01** log in as **Administrator** and go to **Serve Manager**->**Group Policy Management**

Under your domain in the left panel, create a **new Organizational Unit** called **AppLocker**

![image](https://github.com/user-attachments/assets/3a68c90a-a285-4ca2-919b-65f7836fa090)

![image](https://github.com/user-attachments/assets/734e7e3b-8597-4e36-997e-b9139c1a22ae)

Now switch to **Active Directory Users and Computers** and move your normal domain user (jake in my case) and the **WKS01** computer in the AppLocker OU

![image](https://github.com/user-attachments/assets/8f49179e-8ad7-476f-a41e-1d91f99a5590)

Back in **Group Policy Management** we want to create a new GPO

![image](https://github.com/user-attachments/assets/ea07eeb5-4876-4ab8-85f3-bff884db7de3)

We will call it **Applocker**

![image](https://github.com/user-attachments/assets/d704fcc2-e616-4c48-a474-204ba321dcdd)

Rclick AppLocker GPO -> Edit

![image](https://github.com/user-attachments/assets/f1df9ef6-3b2f-4f80-b295-ecdf48e824ab)
Then go to **Computer Configuration->Policies->Windows Settings->Security Settings->Application Control Policies->AppLocker->Executable Rules->Rclick->Create Default Rules**

![image](https://github.com/user-attachments/assets/874fe166-dce5-491c-9c81-9f1d0a4c867b)

Now **Rclick->Create New Rule**

![image](https://github.com/user-attachments/assets/659cea71-2666-43bb-9010-1fe4b8843d77)

On the second page, select **Deny**

![image](https://github.com/user-attachments/assets/350fcf46-6db2-446a-9163-3c2196bd9186)

Leave the Conditions page as-is, on **Publisher**

![image](https://github.com/user-attachments/assets/9c501850-93c7-4795-b8f4-c862424a8db6)

On the **Publisher** page, set **Putty.exe** in the **Downloads** folder as the Reference.

If you don't have it, download it from chiark.greenend.org.uk/~sgtatham/putty/latest.html

![image](https://github.com/user-attachments/assets/506ab2f4-9d80-45dd-90d0-2decb1410d3e)

![image](https://github.com/user-attachments/assets/7caf4d07-7c7f-4ef4-aebc-b56665547b6e)

We need to designate an **exception** as well. We will use **Internet Explorer** (published by Microsoft).

![image](https://github.com/user-attachments/assets/6abd7895-939c-45d7-89c4-97da3af2a67a)

Name it "Block EXEs" and click Create

![image](https://github.com/user-attachments/assets/3fd7e8eb-f10f-47c3-aa6d-eda1411488fc)

## Deliverable #1: Submit a screenshot showing your default rules and the deny .EXE rule added, as seen in the screenshot below:

![image](https://github.com/user-attachments/assets/beaa13c9-75ee-461e-aeff-8b3ee7de0edb)

Now, in the left panel, click "AppLocker" and then "Configure rule enforcement"

![image](https://github.com/user-attachments/assets/ddb4d9d9-434e-4977-bf38-9517efa3fc86)

Check the box for "Configured" at the top, and click "OK"

![image](https://github.com/user-attachments/assets/256f6518-ab19-44e5-919d-f0e775a1cacf)

Lastly, make sure to Enforce the new GPO

![image](https://github.com/user-attachments/assets/2784312a-04f8-4a32-9fe9-e9e9ad50a69a)

Last thing before you leave **Group Policy Management Editor** - Go to **Computer Configuration->Policies->Windows Settings->Security Settings->System Services,** right click **Application Identity**, **Properties** and select **Automatic** and **Apply**

![image](https://github.com/user-attachments/assets/36f1f7f6-766c-47be-9b55-c6866603476b)

![image](https://github.com/user-attachments/assets/a111e530-339b-40e0-a27f-a4cb21562c77)

You can now exit Group Policy Editor

# Part #2 - Enable Application Identity Service

Still in Server Manager, go to **Tools->Services**

and start the **Application Identity** Service

![image](https://github.com/user-attachments/assets/6af98554-ee36-4810-8ab6-ce96b588c05f)

It should be working now. Switch over to **wks01** and log in as your named domain user (jake)

open a command prompt and run ```gpupdate /force```

![image](https://github.com/user-attachments/assets/b7e58622-5fcd-4c6e-9d35-6e83bd0cf706)

Try downloading from https://notepad-plus-plus.org/downloads/v7.8.8/

![image](https://github.com/user-attachments/assets/b77b8cc8-d6cf-4e7d-8d71-3ab894dd363b)

Then try running the installer

## Deliverable #2: Submit a screenshot showing your test of installing Notepad++ being blocked on your Windows client.

![image](https://github.com/user-attachments/assets/f52d7413-ca92-4a45-8159-e4e3927b133a)

At this point I encountered some unusual issues with GPO blocking normal actions on wks1 like using the start menu, and blocking the execution of any program no matter the location, even after I disabled the rules. So I ended up rolling back to snapshot and doing most of the lab again.

## Deliverable #3: Create a rule that will block all applications running from a certain path (e.g. C:\Users\<user>\Downloads\). Provide the screenshots for the work done and tested on your Windows client.

This took me a long time to figure out.

Go back to **Group Policy Management Editor->...->Applocker->Executable Rules**

Since Applocker applies an implicite **Deny All**, we must first create an **Allow All** rule to make sure the rule doesn't affect executables outside downloads.

![image](https://github.com/user-attachments/assets/b72a0abe-2072-4a44-99e8-9eefe0a6885d)

![image](https://github.com/user-attachments/assets/63cbbc14-8188-4a5d-a59a-cedbb3cf4437)

THEN we can create a **Deny** Rule for the path ```%OSDRIVE%\Users\*\Downloads\*```

The ```*``` represents **wildcard** meaning anything can be in that space. Therefore, we are blocking execution from the Downloads folder for **all users**.

![image](https://github.com/user-attachments/assets/ca90d466-a641-48f3-88e5-3990afc973ac)

Then we must make some other tweaks to keep the rest of the system working properly.

Go to each of the other applocker Folders (Windows Installer Rules, Packaged app Rules, etc) and **Create Default Rules** for those too.

![image](https://github.com/user-attachments/assets/d1da7b4d-30c2-4184-b820-7b069988b30b)

Then go back to **AppLocker** and **Configure Role enforcement**. Enable the Enforcement of all types of rules

![image](https://github.com/user-attachments/assets/d58337ed-8f67-471a-8be1-b5b335cdd9ab)

Make sure Application identity services is running on both **AD01** and **WKS1**

![image](https://github.com/user-attachments/assets/8e99aa10-656d-4e9e-a3bf-cb466cf7825b)

Then on **WKS1** use an **Administrator Command Prompt** to run ```gpupdate /force``` again

![image](https://github.com/user-attachments/assets/5657ea31-ec84-4996-8a11-9a9a97a3f333)

Now it should be working. Running an exe from **Downloads** will result in this screen:

![image](https://github.com/user-attachments/assets/f97685ea-b6d7-45a2-961b-b990e3602d37)

However, running it from a different directory such as Documents should be allowed (but possibly require elevation depending on your settings)

![image](https://github.com/user-attachments/assets/cb4f44d5-376f-494a-a69e-8d0e735e3d6f)

## Deliverable #4: Create a rule that will block an application from running based on its hash value. Provide the screenshots for the work done and tested on your Windows client.

Let's say that due to company policy, we do not want users to run version **4.6** of **Rufus** (a utility for creating bootable USB drives)

On **AD01** we will go back into **Group Policy Management Editor** and we will create a **New Execution Rule** based on **Hash** and select **rufus-4.6p.exe**

![image](https://github.com/user-attachments/assets/8545f28d-a9d2-4da9-85b1-5adacdc3fcdc)

![image](https://github.com/user-attachments/assets/2c63baaf-794b-476a-ad1b-9d7dacbf006a)

Now, back on **WKS1**, force a group policy update again

![image](https://github.com/user-attachments/assets/b2cd4c64-c5e2-4546-bcf9-38b983d5c7f7)

Now, if we try to run **Rufus-4.6p** it will outright deny it

![image](https://github.com/user-attachments/assets/476d1aab-45dc-4272-857c-edf603552f18)

However, if we try to run a different version such as **Rufus-4.5p** it will allow it (but may require elevation depending on settings)

![image](https://github.com/user-attachments/assets/8039587f-3b42-4bba-be2c-b051af98b035)

![image](https://github.com/user-attachments/assets/4b4add0d-ab41-4097-b1a0-3df4acd0e58b)

# Part #3 – Reflection

This lab was much more challenging than I thought it would be. The initial setup seemed to work as expected, however, starting in deliverbale 2, I began encountering unexpected issues, such as Applocker blocking executables in almost my entire system. I could not even open the start menu on **WKS01**. It took me a long time to realize that AppLocker would apply a **"Deny All"** rule by default, and if I only wanted to block a few things, then I needed to create an "Allow all" rule first, as the default rules only cover a few directories. I wish that it had been easier to find documentation on effective AppLocker policy and best practices, maybe it is something I will write about in the future. Through troubleshooting and figuring out how to configure AppLocker, I certainly learned a lot about Windows Group Policy, which I have not worked with as much as I would like. Despite all of the difficulties, I definitely enjoyed the challenge.