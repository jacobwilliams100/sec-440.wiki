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

We do this by going back onto **AD01,** going back to **Applocker Executable Rules** and creating a new **Executable Rule**

On **Permissions** select **Deny**

![image](https://github.com/user-attachments/assets/1caf080c-9e19-494c-b03c-d69cf4513b38)

On **Conditions** select **Path**

![image](https://github.com/user-attachments/assets/c64cdb0d-9063-4d49-b39c-0aa267adf21f)

and on **Path** screen, enter ```C:\Users\jake\Downloads\```

![image](https://github.com/user-attachments/assets/378ed01c-2d35-4fec-b1a5-9d3187c78161)

And on **Exceptions** we will create one at ```C:\Users\jake\Documents\```

![image](https://github.com/user-attachments/assets/365eec69-8fca-45c2-9756-0bf6f0aef5c7)

and name it **Block Downloads** and hit **Create**

![image](https://github.com/user-attachments/assets/92b3c5c6-ef6b-4489-a696-a3de66c76aef)

