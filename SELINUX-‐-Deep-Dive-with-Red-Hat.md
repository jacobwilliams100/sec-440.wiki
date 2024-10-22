# Guided Exercise: Change the SELinux Enforcement Mode

## Guided Lab #1: Change the SELinux Enforcement Mode

on workstation, run ```lab start selinux-opsmode``` to prep the environment

![image](https://github.com/user-attachments/assets/526f7b65-61bf-4767-84dd-755a9e8b88ab)

now long into servera and switch to root with the following commands:

```ssh student@servera```

```sudo -i```

(the password for student is student)

![image](https://github.com/user-attachments/assets/71c4b427-fca3-4a7b-a372-4188dcfc443e)

use ```getenforce``` the view the current SELinux mode on servera

![image](https://github.com/user-attachments/assets/bb6dcf53-8376-4ef7-990b-da01eec96346)

It is in enforcing mode

We will edit the configuration with ```nano /etc/selinux/config```

![image](https://github.com/user-attachments/assets/94711d27-fdae-4b03-b3ff-a7bdc089bd0a)

change from "enforcing" to "permissive" and save

We confirm the change with ```grep '^SELINUX' /etc/selinux/config```

![image](https://github.com/user-attachments/assets/8404377c-79a2-4d63-bceb-9e3e6e3ffed9)

Another way to change mode is with the ```setenforce``` command

```setenforce 0``` for permissive mode

and ```getenforce``` to check mode

![image](https://github.com/user-attachments/assets/41e13e08-c644-457a-9ea0-10d19a3eb359)

change back to enforcing with ```nano /etc/selinux/config```

![image](https://github.com/user-attachments/assets/7b686d48-e003-4ea8-b730-a97e306b81a5)

![image](https://github.com/user-attachments/assets/bcdf18cf-b7fe-499d-8e1d-0e9bb77bec0b)

now we run ```setenforce 1``` to change the current mode and check with ```getenforce```

![image](https://github.com/user-attachments/assets/85ffb07c-cd21-4815-8152-f8a7ee29c208)

To implement the persistent configuration, we must reboot servera with ```systemctl reboot```

![image](https://github.com/user-attachments/assets/cbb7e538-38b5-4d53-8a48-e7334a7445cd)

relog using the steps from the beginning

![image](https://github.com/user-attachments/assets/42151eac-5451-4a01-8245-e019ab161e12)

and check the SELinux mode with getenforce

![image](https://github.com/user-attachments/assets/0e82fa7f-2511-4f52-b7bb-418821da5b55)

and as expected, it is enforcing

return to the workstation as student by entering ```exit``` twice, and close the lab with ```lab finish selinux-opsmode```

![image](https://github.com/user-attachments/assets/0b960f7f-91b2-4147-82e7-720ee4c28add)

## Guided Lab #2: Control SELinux File Contexts

Still on student@workstation, start the lab with ```lab start selinux-filecontexts```

![image](https://github.com/user-attachments/assets/4c174999-f1f8-4fde-ad93-328d3b1a89bc)

as in the previous lab, SSH into servera and switch to root

![image](https://github.com/user-attachments/assets/2818200d-20bd-456e-b727-eafe726c73cf)

We will create a directory for apache with ```mkdir /custom```

![image](https://github.com/user-attachments/assets/c0edb0ab-b4e4-4046-b553-ce2937436a5a)

and create an ```index.html``` file in here with ```echo 'THIS is SERVERA.' > /custom/index.html```

![image](https://github.com/user-attachments/assets/65edf126-7934-48bf-8062-426640575346)

and configure apache to use /custom: ```nano /etc/httpd/conf/httpd.conf```

and edit these two lines to ```/custom```

![image](https://github.com/user-attachments/assets/b9373155-5b86-40ba-a04d-94cf7c55245b)

save and quit, now start apache with ```systemctl enable --now httpd```

![image](https://github.com/user-attachments/assets/c893d89c-cff2-48ff-bc51-d7eefd49bbb2)

check run state with ```systemctl status httpd```

![image](https://github.com/user-attachments/assets/bc69cc9c-7ca5-4c99-8318-c6516ee22023)

in the workstation GUI, open firefox and try connecting to ```http://servera/index.html```

![image](https://github.com/user-attachments/assets/ba36ebc2-40a6-4215-87af-adc789d004b1)

You should get this error.

to grant access, back on servera and enter this command: ```semanage fcontext -a -t httpd_sys_content_t '/custom(/.*)?'```

What this does is creates a SELinux rule that sets the context type to httpd_sys_content_t for /custom and its contents. We need to do this because /custom is a non-standard web root and SELinux is protecting it because this portion of the directory shouldn't be accessed for web use normally.

![image](https://github.com/user-attachments/assets/c719af46-26eb-4f10-bc27-beeff17b5afa)

correct the file contexts with ```restorecon -Rv /custom```

![image](https://github.com/user-attachments/assets/1a25ddaf-6693-4271-8dd7-21e2917dc64b)

Now try connecting in Firefox again

![image](https://github.com/user-attachments/assets/968af73b-841b-4a8d-94ad-0d3ccebba30c)

It should work!

once again, enter ```exit``` twice and close the lab with ```lab finish selinux-filecontexts```

![image](https://github.com/user-attachments/assets/0ee0618e-846e-4fa3-94eb-8a23510a9da8)

## Guided Lab #3: Adjust SELinux Policy with Booleans

Like the previous labs, start it up on student@workstation with ```lab start selinux-booleans``` and get into root@servera

![image](https://github.com/user-attachments/assets/abfc7ff6-2853-46f0-8604-7b7759a027e4)

![image](https://github.com/user-attachments/assets/94ee55b4-a90d-47ca-a3b7-98e0cb2e8ee8)

We will edit /etc/httpd/conf.d/userdir.conf to allow users to publish web content from their home directory. Do: ```nano /etc/httpd/conf.d/userdir.conf```

and comment out this line, and uncomment that one.

![image](https://github.com/user-attachments/assets/46cf2473-3773-4ef7-bf51-da5568e23e52)

start apache with ```systemctl enable --now httpd`

![image](https://github.com/user-attachments/assets/79ecf738-6165-4d61-8edb-9d307efb15b2)

In another terminal, ssh into student@servera but do NOT elevate to root

![image](https://github.com/user-attachments/assets/ec2a865f-ec3a-48ce-98ae-e7974fbf8e7f)

make a new directory with ```mkdir ~/public_html```

![image](https://github.com/user-attachments/assets/bea29edf-818e-4c49-b373-456eb6855b43)

and create an index file with ```echo 'This is student content on SERVERA.' > ~/public_html/index.html```

![image](https://github.com/user-attachments/assets/b5352e49-dcc4-4c28-9402-b5008dd349c2)

We must change the ```/home/student``` directory permissions to allow the Apache web service to access the ```public_html``` folder.

```chmod 711 ~```

```ls -ld ~```

![image](https://github.com/user-attachments/assets/e929cf60-00a8-4d75-aa3b-fdac1a527252)

Now open firefox and connect to ```http://servera/~student/index.html```

![image](https://github.com/user-attachments/assets/982db6e5-7360-4907-aedb-3e233b20c0ad)

as expected, we do not have access yet.

Back on the root@servera terminal, run ```getsebool -a | grep home```

This error line indicates that access to this directory is restricted for the httpd service

![image](https://github.com/user-attachments/assets/f117c00c-b59b-452d-a6f4-c9c7ceafe8d7)

to enable the permission, run ```setsebool -P httpd_enable_homedirs on```

![image](https://github.com/user-attachments/assets/614788b0-4462-4f1a-881d-650507831ac4)

Now try connecting to the server on firefox again

![image](https://github.com/user-attachments/assets/45544c6a-0de1-4b21-bccb-910f058a3293)

It works!

once again, ```exit``` twice and close the lab with ```lab finish selinux-booleans```

![image](https://github.com/user-attachments/assets/5ba7038c-3b77-49ce-9bec-1703705d599e)

## Guided Lab #4: Investigate and Resolve SELinux Issues

once again, start the lab with ```lab start selinux-issues```

![image](https://github.com/user-attachments/assets/5d28f493-904d-4eb7-8b64-8770946898ea)

and ssh into root@servera

![image](https://github.com/user-attachments/assets/77c3890f-11e7-43b6-b213-1da4fcc9bc13)

use ```less``` to view the contents of ```/var/log/messages```

```less /var/log/messages```

![image](https://github.com/user-attachments/assets/78e2f39f-acb2-46d1-b84a-cc5cb00f37f2)

this is the command we want. Run it.

![image](https://github.com/user-attachments/assets/e145410f-d86f-465d-a7f3-284efa69af41)

check the SELinux context for httpd by running ```ls -ldZ /var/www/html```

![image](https://github.com/user-attachments/assets/25bc63fa-2cd8-4da6-8dd9-8052118f8c3e)

From here, we can see the appropriate SELinux context is httpd_sys_content_t

We will use ausearch to search the audit log for the entries that caused the alert:

```ausearch -m AVC -ts today```

![image](https://github.com/user-attachments/assets/ff37944c-d306-4a4f-bf60-a987b36792e9)

We resolve the issue by applying the ```httpd_sys+content_t``` context:

```semanage fcontext -a -t httpd_sys_content_t '/custom(/.*)?'```

and

```restorecon -Rv /custom```

![image](https://github.com/user-attachments/assets/26c5f989-2feb-4acb-af57-3fd0a138d7eb)

Now try connecting to the webpage again.

![image](https://github.com/user-attachments/assets/33a17f19-6832-472a-a62a-b9a9f0708545)

It works!

once again, ```exit``` twice and close the lab with ```lab finish selinux-issues```

![image](https://github.com/user-attachments/assets/89ba34ba-1e15-4fb5-be34-1ef747fcd96c)

## Module Lab: Manage SELinux Security

start the lab on student@workstation with ```lab start selinux-review```

![image](https://github.com/user-attachments/assets/85c1d667-a685-4228-8991-acdfd7c49e34)

1. Log in to the serverb machine as the student user and switch to the root user.

![image](https://github.com/user-attachments/assets/748938a0-f59d-4d02-ae57-1c8af207c838)

2. From a web browser on the workstation machine, view the http://serverb/lab.html web page. You see the error message: You do not have permission to access this resource.

![image](https://github.com/user-attachments/assets/843711d3-474e-488e-8b79-5be382f6a250)

3. Research and identify the SELinux issue that prevents the Apache service from serving web content.

![image](https://github.com/user-attachments/assets/242f8c45-5a2c-4af0-a13b-69d9a1144a47)

![image](https://github.com/user-attachments/assets/332ab8d4-c708-41ec-be15-08b27c3a2ffa)

![image](https://github.com/user-attachments/assets/d00e37cb-230f-41ce-9621-ba89e7a63d20)

4. Display the SELinux context of the new HTTP document directory and the original HTTP document directory. Resolve the SELinux issue that prevents the Apache server from serving web content.

![image](https://github.com/user-attachments/assets/4e915abd-675a-40c4-8e6e-d2b45d167a51)

![image](https://github.com/user-attachments/assets/bc9d50b9-0428-4db9-91a7-6cb689f34dfc)

5. Verify that the Apache server can now serve web content.

![image](https://github.com/user-attachments/assets/1b5bcd90-e7f1-4316-9b3a-82ce3f3014df)

6. Return to the workstation machine as the student user

![image](https://github.com/user-attachments/assets/5e3cfd31-d296-416d-9033-e9aaaaebde96)

Now submit for grading with ```lab grade selinux-review```

![image](https://github.com/user-attachments/assets/ee65335b-5c89-43db-b61b-29933ffef012)

and finish with ```lab finish selinux-review```

![image](https://github.com/user-attachments/assets/33b9459c-009d-4ea5-b71a-f5e9b91bc24d)

don't forget to shut down your environment to avoid wasting VM hours!

# Reflection

I certainly appreciated getting the change to learn about the inner workings of SELinux. Up until now, I only had a vague understanding that SELinux was an in-built security function that I sometimes had to turn off because it would prevent certain things from running. From this lab, I learned why simply turning it off isn't ideal; it is necessary for any Linux system that needs to protect resources from access. Furthermore, I now feel equipped to troubleshoot SELinux permissions issues in a more mindful way than simply turning it off. I really enjoyed learning how to read the logs to find key information to solve issues. I still do not think its easy, but I feel that I have a working understanding of modes, contexts, and policies now. I want to explore options for managing SELinux from a graphical user interface because I found the logs to be a bit monotonous and difficult to parse from a terminal environment. I don't know if such a utility exists for Red Hat Linux, but on Fedora there is something called policycoreutils-gui that I will look into soon.