Initial Kali config

![{6A41E9E6-B13D-4622-8C80-873273F9AE18}](https://github.com/user-attachments/assets/3da6b2ff-6162-4026-911d-807dca0c6f62)

![{B1F05965-580C-4402-BB34-53D1A21DAB61}](https://github.com/user-attachments/assets/87a60ace-f0ac-4a2c-b23b-2a2010ab060c)

update with ```sudo apt update```

![{C71B984B-2E6D-4F77-8349-6EB22653DE90}](https://github.com/user-attachments/assets/50ff6c15-6dbe-4aae-ac9b-7e26805fbfdd)

Installing Silver C2 with ```sudo apt install sliver```

![{D651E001-69DC-4577-8932-82EEFCCA541B}](https://github.com/user-attachments/assets/bf5abf19-28f1-470f-bed6-b68759c09c0d)

It can take a while

![{49C9CCB9-1FD7-474E-B840-7856D10C7CD6}](https://github.com/user-attachments/assets/00b7afe8-53de-480e-afca-bfb5d8d350b2)

open a new tab, start sliver server with the command ```sliver-server```

![{40EF1275-03CD-420E-A707-C4AEF41BB226}](https://github.com/user-attachments/assets/06801dc9-239a-4a71-a26d-28c39fb30c93)

we enter multiplayer mode with ```multiplayer```

![{0411B93A-5108-49B4-BF36-F646709D874D}](https://github.com/user-attachments/assets/4e08bc48-17a3-43f3-aaed-5e51c1ddfd82)

and we run ```jobs``` to see if the server is ready

If it looks like this, it's ready to go!

![{E023DBC9-6450-4DA3-98EE-403D3617B9B2}](https://github.com/user-attachments/assets/f2fb4038-7282-4c9c-905a-0768ed6e3cb8)

## Deliverable #1.1 - What is the protocol and port number that the server is running on and can we change it to something different?

The server is running using tcp on port 31337. We can change it to another port by editing ```/home/champuser/.sliver/configs/server.json```

and change this value to the port that you want

![image](https://github.com/user-attachments/assets/f1af47e9-c30f-4e9e-af66-abf55868857b)

you will need to restart the service, but once you get back in it should be running on a new port.


