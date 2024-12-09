I am competing this lab on **ubuntu-lan**

# Part #1 - Installing and Using Apache-rootkit

Start by updating the system and installing apache with:

```sudo apt update``` 

and

```sudo apt install apache2 apache2-dev apache2-utils ncat```

![{8C7722E1-7F27-4405-A599-F65D080F7041}](https://github.com/user-attachments/assets/fa5d6cd4-af6b-477e-9ecb-bde73ee7ef54)

and navigate to the /tmp directory with ```cd /tmp```

![{684C3062-EBF7-460C-B980-9B74264D79E7}](https://github.com/user-attachments/assets/5d30267d-72d3-4113-95fb-7dd2bb433231)

Now download the Apache-rootkit code manually by using firefox to visit https://github.com/vxunderground/MalwareSourceCode/blob/main/Linux/Rootkits/Rootkit.Linux.Apache-rootkit.7z and downloading it

![image](https://github.com/user-attachments/assets/ace61ee3-c6ce-4e15-820e-00b3e608289a)

Move it to /tmp/

and extract the rootkit using 7z:

```sudo 7z e Rootkit.Linux.Apache-rootkit.7z```

(install 7 with ```sudo apt install p7zip-full``` if you don't have it already)

![image](https://github.com/user-attachments/assets/2de0a15b-801c-4f65-a58a-2f90de849b6e)

Switch to root with ```sudo -i``` then change to the ```Apache-rootkit``` with ```cd /tmp/Apache-rootkit```

![image](https://github.com/user-attachments/assets/23134475-5133-438c-90b8-c0bd7af865c0)

Then edit ```/etc/apache2/apache.conf``` and add these lines:

![image](https://github.com/user-attachments/assets/85d1047f-4f38-431e-b863-f876ce610346)

save and quit, restart apache