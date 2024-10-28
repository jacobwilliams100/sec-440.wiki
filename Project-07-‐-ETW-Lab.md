# Part #1 – Record & Analyze ETW Sessions using WPR and WPA

Installing Windows Assessment and Deployment Kit (includes WPR and WPA)

![image](https://github.com/user-attachments/assets/3b2bd751-6f96-4461-a940-6711c8a1c4a1)

We will leave most settings default

![image](https://github.com/user-attachments/assets/739b94ce-f863-435d-bb3e-833378ac12ec)

You should now be able to open WPR from the start menu

![image](https://github.com/user-attachments/assets/2b0b6e3a-7e6b-4c21-93ec-0a4371580190)

If you get this error message, click OK and proceed.

![image](https://github.com/user-attachments/assets/9debb65f-0905-4a3a-8070-82a2d9488caf)

In this page, we must enable ```File I/O Activity``` because that is the kind of action we want to track

![image](https://github.com/user-attachments/assets/6822e7b3-fd23-441e-abdd-981a6df8bc23)

Then press Start.

We then open notepad and enter some text...

![image](https://github.com/user-attachments/assets/077c3845-3fac-4db3-93ab-2b3f7446e612)

and save it in the ETW folder on Desktop

![image](https://github.com/user-attachments/assets/2bd91a49-e493-47df-82a4-d56238f65016)

We add some more text and save

![image](https://github.com/user-attachments/assets/da3ac561-443b-4cd5-ad4d-4acbcb69182d)

and close notepad.

Back on the recorder, we click Save.

![image](https://github.com/user-attachments/assets/5af873a2-041b-4660-96e6-3bee52bd95a4)

we will put the ETL tile in the same location for now.

![image](https://github.com/user-attachments/assets/3bd34e47-3430-4a1b-928a-d564f77f1a76)

It will take a moment to save. when it does, "Open in WPA"

![image](https://github.com/user-attachments/assets/ac95daf6-4010-4d77-835a-9fd33666667f)

From here, we can begin analyzing the recording.

![image](https://github.com/user-attachments/assets/829750bb-edc7-4853-a99a-22e9f646f0ed)

## Deliverable #1: Finding Notepad and File Created using WPA

To find the action where I saved ETWLAB.txt, I first went to the file I/O section (count by process) and ran a search for the full directory path of ETWLAB.txt and then started looking at the ones under the notepad.exe tab. Under the "write" event type, I found two events that I believe match the create and write processes that correspond to our actions with the ETWLAB.txt file.

![image](https://github.com/user-attachments/assets/51f07069-2468-4988-83b1-25b86995c27f)

# Part #2 – Analyzing Traces using PrefView

Downloading PrefView

![image](https://github.com/user-attachments/assets/b2ca3e94-d112-46b9-b06a-b81a13124799)

Running PrefView

![image](https://github.com/user-attachments/assets/1cc346df-2996-4abe-aedd-78a5ee0b1172)

We open the .etl file (I created a new capture because I was having trouble with the previous one)

![image](https://github.com/user-attachments/assets/6b7b57f3-e907-4e38-ac7c-6068a89b74a4)

If we go to Processes / Files / Registry Stacks, and go to the Name tab, we can find notepad.exe

![image](https://github.com/user-attachments/assets/802fe310-5864-4cf5-8327-5d0533bd717e)

## Deliverable #2: Finding Notepad and File Created using PrefView

Finding the notepad process was easy,

To find the save operations for ETWLab2.txt, I went to the Events window, and entered "notepad" as the process filter, the filename "ETWLAB2" as the text filter, and Windows Kernel/FileIO/Write as the Event Type filter to find these two actions which seem to correspond to the two times I saved text to ETWLab2.txt.

![image](https://github.com/user-attachments/assets/f292bcb5-5800-4cb2-a2e8-0432019680c6)

![image](https://github.com/user-attachments/assets/ee8adb85-bed3-4031-a019-1ee7a288b6c4)

## Deliverable #2: Finding Notepad and File Created using PrefView

