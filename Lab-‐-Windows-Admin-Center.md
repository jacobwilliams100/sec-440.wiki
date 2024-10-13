# Pre-Configuration

## AD01

First, put it on the LAN network

![{E57714F9-8A76-49F0-A496-BE8DCCF9E4BC}](https://github.com/user-attachments/assets/065085b1-e366-4799-83d6-f21d2a27e950)

use ```sconfig``` to set updates to manual

![{A61E12AF-B31B-49F9-9B6C-C12849879829}](https://github.com/user-attachments/assets/95d235e1-43c1-418d-960d-21f3a538cd1a)

Setting timezone to EST

![{5D312950-CC15-4937-A26D-78C8BB6B8112}](https://github.com/user-attachments/assets/c9a9d917-db47-4f6c-8ad2-9f52d58385e2)

Setting hostname to ```AD01```

![{A84813A2-7C34-4901-BA76-0AAAAEB79FDC}](https://github.com/user-attachments/assets/6601b715-c4de-4b64-bf32-f104c9dd8f38)

### IP Configuration

IPv4 Address: ```10.0.5.5```

Netmask: ```255.255.255.0```

IGW: ```10.0.5.1```

DNS: ```10.0.5.1```

![{58D1ABBF-3AA6-4B2E-BD30-E290800FB29F}](https://github.com/user-attachments/assets/40bc9d55-c732-41ee-8d61-c9a33886ef92)

Test ping to gateway, internal host, and external host

![{BBE979BE-80F1-473A-8DE2-A9F5C57CDFF2}](https://github.com/user-attachments/assets/738345be-dd8d-44a0-a890-76292b72a09c)

Now install active directory with ```Install-WindowsFeature AD-Domain-Services -IncludeManagementTools```

Set up the forest with ```Install-ADDSForest -DomainName jake.local```

![{9EC72A31-AADD-49E6-A8EA-55AA12C928F1}](https://github.com/user-attachments/assets/87960fde-2b83-4c9e-8c44-c1de2924824c)

Install **DHCP Server Tools** with server manager

![{C0290CA9-A989-4190-90E0-863D642DCAB5}](https://github.com/user-attachments/assets/e5a45051-0fa1-49a7-9ebe-dc6f549f18df)

![{C11B7AB0-63F7-456B-A5D3-83E794A4D63C}](https://github.com/user-attachments/assets/761f13a8-acf3-491e-bd46-757c51bbcc13)

Create a named **Domain Admin** and **Domain User** using **Active Directory Users and Computers** within **Server Manager**

![{CB422176-F8B6-4A47-B466-19AB11A06026}](https://github.com/user-attachments/assets/27600caa-68df-4efb-9efe-0319e66c5c15)

![{67808478-E398-42DF-B3B7-A1883338B971}](https://github.com/user-attachments/assets/d112bb83-70a7-4638-9d34-95a4be46bd3c)

![{57211F33-A698-4C83-BC96-141F0851496E}](https://github.com/user-attachments/assets/9c43049e-535c-4208-8f08-0e4771c2cb33)

# FS01

Put it on **LAN Network**

![{078C6553-F6C6-421B-9F39-601E4D564888}](https://github.com/user-attachments/assets/0cc5e0ab-a26b-4eb0-ad20-48e663231d8a)

start it back up, use **sconfig** to set updates to **manual**

![{13DE19FF-742C-4332-B5A9-2FC888FB20F6}](https://github.com/user-attachments/assets/c4e5a99d-b70a-4991-be18-f0eb26a9ac8f)

Set system time to EST

![{713ED346-D532-4ECA-A1B6-C6C762FB0D01}](https://github.com/user-attachments/assets/f2e3421c-6b94-4876-87bd-2ffe3ce11075)'

Set hostname to FS01 (will need to restart)

![{7AD42949-6DFA-4944-B32E-78E0D17C9E1D}](https://github.com/user-attachments/assets/4f5481e3-0996-438f-b97b-859ae90a2b4d)

### IP Configuration

IPv4 Address: ```10.0.5.7```

Netmask: ```255.255.255.0```

IGW: ```10.0.5.1```

DNS: ```10.0.5.5``` (AD01)

![{C5F58428-7EAE-4E51-8703-E59A098B36B0}](https://github.com/user-attachments/assets/d7a82a8f-fd7b-4f31-9eb5-424d5b4fc517)

Test ping

![{4A7CAA66-1C76-4997-9270-377E04EEC3A8}](https://github.com/user-attachments/assets/77fded4b-ea92-46a0-96aa-8e5285aa0f1c)

### Joining to jake.local domain

use sconfig

![{AFD18623-78E4-47FE-AF51-98840F66692D}](https://github.com/user-attachments/assets/9ae0e7e6-a2e9-4136-8bdf-ba3b6dbf2e57)

You will need to restart.

## WKS1

Put it on LAN network

![{A122367D-7239-45DE-8CA8-01C0929CBA02}](https://github.com/user-attachments/assets/fd5bc26e-e78b-4ab8-9765-b1fe8f8b3abe)

IP Settings

IPv4 Address: ```10.0.5.8```

Netmask: ```255.255.255.0```

IGW: ```10.0.5.1```

DNS: ```10.0.5.5``` (AD01)

![image](https://github.com/user-attachments/assets/0d9fcb88-b493-4028-8d2f-f4b801fdedcb)

Testing Connection

![image](https://github.com/user-attachments/assets/074e0bab-4fdb-409a-927a-c2d7c1f3535a)

Joining to domain

![image](https://github.com/user-attachments/assets/191a4dcf-64ce-41fa-85f7-1b137cc5c937)

![image](https://github.com/user-attachments/assets/6009e3fb-ed3f-48b8-b4b3-516539d80043)

After doing this, restart

# Task 1: Windows Admin Center on FS01

download with ```Invoke-WebRequest -Uri "https://aka.ms/WACDownload" -OutFile WindowsAdminCenter.msi```

install with `.\WindowsAdminCenter.msi`

![image](https://github.com/user-attachments/assets/4007b2d4-bedd-4b8f-a66b-ced83ca5f6fa)

Default settings are fine

![image](https://github.com/user-attachments/assets/7ec16f83-b804-426f-a4b1-22b3faa48a29)

back on WKS01, connect to this URL, and use your domain admin credentials to enter the site.

You will need to manually add all hosts using the GUI

![image](https://github.com/user-attachments/assets/02cca2a7-fdaf-4391-b26a-6862a6e5077f)

## Deliverable 1: Screenshot showing three of your windows systems.

![image](https://github.com/user-attachments/assets/3b9c5e69-d202-435a-bf15-bb4ecb25d817)

# Task 2: Windows Admin Center “Extensions” for Active Directory and DNS management

After this, go to the settings wheel->Extensions

![image](https://github.com/user-attachments/assets/0d9c8e17-2b5c-4da8-b0be-cd86896af402)

from the list, install the "Active Directory" and "DNS" Extensions, hit install for each

![image](https://github.com/user-attachments/assets/ba686a70-3530-48b7-ab63-a9d0d5bfbfee)

Back on the landing page, right click AD01 (log in with named domain admin created earlier)

We can configure ADDS and DNS (using the Extensions we installed earlier) with these icons on the sidebar

![image](https://github.com/user-attachments/assets/ae312275-4fb8-4444-a1b4-ee460f2d409f)

## Deliverable 2. Figure out how to add functionality to WAC that will allow us to manage AD and DNS Provide screenshots

![image](https://github.com/user-attachments/assets/27c632b3-a02e-4017-90f4-9df26293732f)

![image](https://github.com/user-attachments/assets/464c8020-c2ce-4e6b-9f43-06693f580385)

# Task 3: While accessing WAC on FS01 from a browser on WKS1, use the remote powershell tool to access a powershell terminal on AD01

It's as simple as scrolling down and clicking "Powershell" on the sidebar and logging in as domain admin.

## Deliverable 3. Figure out how to invoke a remote powershell session with AD01

![image](https://github.com/user-attachments/assets/374cdc52-0569-44b5-b1bd-798047498d58)

# Task 4: Use WAC to remote into WKS1

Simply trying to connect will throw this error

![image](https://github.com/user-attachments/assets/6936b9f0-b41d-4455-880a-940adbc38f3a)

To make this work, we need to enable and configure WinRM, and set up the firewall to allow remote desktop connections. There are many ways to do this, so we will

### Enabling WinRM

open admin powershell and run the command ```winrm quickcondig```

![image](https://github.com/user-attachments/assets/957ce027-1659-48cc-915a-095da2af5c15)

Open Windows Defender Firewall with Advanced Security and Enable this rule:

![image](https://github.com/user-attachments/assets/6971b601-d257-47c7-b7d5-0213528bfa72)

You should now be able to access the machine with the YOURNAME\yourname-adm domain account

Go to Remote Desktop on the sidebar, and log in once again

![image](https://github.com/user-attachments/assets/3253851f-3629-408e-8f9e-96d5b3306635)

It may tell you that you need to enable Remote Desktop, follow the link and Enable it.

![image](https://github.com/user-attachments/assets/7c4aa1c6-9291-4623-a80d-8b524e3fe020)

Try again, and you should be able to connect now!

## Deliverable 4: Figure out how to deal with this error for wks1 and demonstrate your success by using the Remote Desktop Feature within WAC.

![image](https://github.com/user-attachments/assets/82671ee1-725d-4542-af2b-624ffb0c2685)


![image](https://github.com/user-attachments/assets/dce571fb-ecdd-42f3-ae71-dee12927072d)

