# Deliverable 1: Screenshot of running Windows Sandbox

![{CD49B63E-CB55-4296-8986-F038C4DFFCFE}](https://github.com/user-attachments/assets/6dec92f5-e923-4aff-9690-6e3e67a71361)

# Deliverable 2

## Configuration File

![{D31F1F09-24E4-452E-A9E4-2F749DC74EB3}](https://github.com/user-attachments/assets/1ba6b20b-dcc7-4167-847a-4a5fb7c0f81e)

## Ping to google.com (not working)

![{C2972769-7AB6-46F3-B8F5-A946DBF8D3FF}](https://github.com/user-attachments/assets/7555fc94-5271-470e-97dd-5aedd9a77ac2)

## Shared Directory with Host

![{63D50575-606E-41FF-BACD-97D5C1BFFC83}](https://github.com/user-attachments/assets/e309f0cd-52de-438b-bcb7-901ac399704f)

![image](https://github.com/user-attachments/assets/0e5ff9e4-d3e7-435e-b9d2-6e6590910d7c)

# Deliverable 3: Proof of my working Run-in-Sandbox

![image](https://github.com/user-attachments/assets/6bf00eb2-55a2-4345-bb87-03906be2e962)

# Deliverable 4: Proof of Powershell repo being utilized by my system

![image](https://github.com/user-attachments/assets/1f2e6bb0-f049-4163-b7f7-18b637e9aa7c)

![image](https://github.com/user-attachments/assets/54eeaf6c-80c8-43e8-bd14-313208fc75d8)

# Proof of Malware Running in Sandbox

Luckily, the script fails because we are not connected to the internet. If we were, it might be able to send data to an adversary on the internet.

![image](https://github.com/user-attachments/assets/465081dd-ac0c-4470-ba3e-68a86cd09bcc)

![image](https://github.com/user-attachments/assets/14b6114f-224a-4960-bb7d-d8566f32bd45)

# Reflection

I encountered some frustrations with this lab. In particular, the BanterBox Windows-Sandbox utility was challenging to get working. It was hard to get the malware to run in Sandbox because it always got caught by the built-in, un-modifiable Windows Defender. It turns out it needed to be disabled in the configuration file. That said, I enjoyed getting to learn how to use Windows Sandbox. If I was testing malware, I think it would use a conventional VM such as a Windows installation in a VMWare VM, but this is an option that I didn't know about and will probably use in the future.