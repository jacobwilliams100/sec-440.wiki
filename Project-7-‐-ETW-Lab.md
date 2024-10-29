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

## Deliverable #2: Finding Notepad and File Created using PrefView

Finding the notepad process was easy because there were not very many and I could simply find it from the relatively short list on the Processes / Files / Registry Stacks page and going to the "By Name" tag to sort them and it happened to be towards the top.

![image](https://github.com/user-attachments/assets/802fe310-5864-4cf5-8327-5d0533bd717e)

To find the save operations for ETWLab2.txt, I went to the Events window, and entered "notepad" as the process filter, the filename "ETWLAB2" as the text filter, and Windows Kernel/FileIO/Write as the Event Type filter to find these two actions which seem to correspond to the two times I saved text to ETWLab2.txt.

![image](https://github.com/user-attachments/assets/f292bcb5-5800-4cb2-a2e8-0432019680c6)

![image](https://github.com/user-attachments/assets/ee8adb85-bed3-4031-a019-1ee7a288b6c4)

# Part #3 – Tracing Windows Events using Logman

(no installation needed, comes with Windows)

Starting admin command prompt

![image](https://github.com/user-attachments/assets/b80371ef-cf33-4ed0-bdfb-20ebb84ce9b4)

Create a list of log providers with ```logman query providers```

The resulting list is too long to make effective use of

![image](https://github.com/user-attachments/assets/d0d4f302-ee29-46af-bf50-7d6fe885ae28)

Let's query only the Microsoft-Windows-Kernel-Process using ```logman query providers Microsoft-Windows-Kernel-Process```

![image](https://github.com/user-attachments/assets/c024fc44-5a61-46c8-9bb7-e6cd58525d9c)

This GUID is the one we are looking for...

We can get this provider via the GUID as well

```logman query providers "{22FB2CD6-0E7B-422B-A0C7-2FAD1FD0E716}"```

![image](https://github.com/user-attachments/assets/78e0b92f-d4ea-4eb9-ac7e-a3d782d7b368)

Let's find the powershell provider with ```logman query providers | Select-String Powershell``` (need to switch to admin powershell for this)

![image](https://github.com/user-attachments/assets/2464237c-3be2-4b83-8d76-e292fded21d7)

Back in admin command prompt, we will query this GUID with ```logman query providers "{A0C1853B-5C40-4B15-8766-3CF1C58F985A}"```

## Deliverable #3 - Submit a screenshot of the PowerShell provider output you found.

![image](https://github.com/user-attachments/assets/6180d0c4-8841-41b6-be0a-fafff1d71744)

# Part #4 – Creating Your Own Trace Session

We create a trace session with ```logman create trace mytrace1 -ets```

![image](https://github.com/user-attachments/assets/3b820b14-79a8-44e6-8313-c18ac3519e5e)

This created the new trace ```mytrace1``` in the current directory.

To validate this, we will query it with ```logman query mytrace1 -ets```

## Deliverable #4: provide a screenshot of your query mytrace1 output.

![image](https://github.com/user-attachments/assets/2c71c735-b3de-4ca5-a2d2-687140753273)

We want to add a provider to mytrace1, namely Microsoft-Windows-Kernel-Process. More specifically, we want to add WINEVENT_KEYWORD_PROCESS and WINEVENT_KEYWORD_IMAGE, which, if we look at the GUID output from earlier, have values of 0x0000000000000010 and 0x0000000000000040 respectively. We can combine these by adding them which gives us 0x0000000000000050 (which we can shorten to 0x50).

We update mytrace1 with this value with ```logman update mytrace1 -p Microsoft-Windows-Kernel-Process 0x50 -ets```

![image](https://github.com/user-attachments/assets/af8a18ce-33dc-47a4-a907-40b88c8367d5)

And we update the trace to add Microsoft-Windows-Kernel-File provider values with ```logman update mytrace1 -p Microsoft-Windows-Kernel-File 0x1100 -ets``` (the value 1100 represents the combination of the file values we want)

![image](https://github.com/user-attachments/assets/ca112ac2-bd65-4f28-936f-eaccb234c325)

Now we check our trace with ```logman query mytrace1 -ets```

## Deliverable #5: provide a screenshot of your query mytrace1 output showing the provider being added to this trace.

![image](https://github.com/user-attachments/assets/03e5c80a-4a7e-48ad-9621-4c64a6a6cabb)

## Deliverable #6: You are required to do the following (PLEASE READ CAREFULLY)

 1. Create a new trace named “mytrace2”

![image](https://github.com/user-attachments/assets/4ee89332-c7a6-439b-80c7-d90342d208cb)

2. Use the same approach to update the trace with the PowerShell provider. You need to focus only on the “Pipeline of Commands” and the “-------/Operational” values, so make sure you find the correct summation for those two values.

The "Pipeline of Commands" Keyword has the value ```0x0000000000000002```

“-------/Operational” Keyword has the value of ```0x8000000000000000```

If we add these, we get ```0x8000000000000002```

so we assign this to mytrace2 with ```logman update mytrace2 -p  Microsoft-Windows-Powershell 0x8000000000000002 -ets```

![image](https://github.com/user-attachments/assets/60317667-faa2-4c5a-9249-a348dfbbca79)
 
3. Provide explanations and screenshots for all of your steps. (I have already been doing this)

Running mytrace2 with  ```logman query mytrace2 -ets```

![image](https://github.com/user-attachments/assets/905da90b-ebf3-4b4e-9961-1d184afdcdce)

# Part #5 – Generating Some Events

Creating ETWLAB3.txt (replaces ETWLAB2.txt in the lab because I already made ETWLAB2 while troubleshooting an earlier part)

![image](https://github.com/user-attachments/assets/639edbe1-590f-420d-93c8-af191efef301)

pinging google.com

![image](https://github.com/user-attachments/assets/98c2bbea-cc8e-4149-9a61-9c945fdc89e2)

Creating paint drawing ETWLAB3.png

![image](https://github.com/user-attachments/assets/24179c6f-f08e-426f-a74a-6c44771cfe28)

Running offensive powershell activity ```powershell.exe -WindowStyle Hidden -ExecutionPolicy Bypass -Command "Get-Process" > processes.txt```

![image](https://github.com/user-attachments/assets/42797f89-b90e-472a-99d6-40d7061b17ed)

We will also do ```Get-ComputerInfo | Out-File system_info.txt``` to get computer info and save it to system_info.txt (perhaps without permission?)

![image](https://github.com/user-attachments/assets/e80fc96d-b973-433e-a825-53460bb531e5)

# Part #6 – Stopping Your Trace Session

using ```logman query -ets``` we can see that both traces are running!

## Deliverable #7: provide a screenshot of your query showing that both mytrace1 and mytrace2 are running.

![image](https://github.com/user-attachments/assets/8afd4374-ffc3-4f8e-9b25-413171a0e08d)

Now we stop these traces with ```logman stop mytrace1 -ets``` & ```logman stop mytrace2 -ets```

![image](https://github.com/user-attachments/assets/2822cf46-08ac-44b1-9cd2-653685932bdd)

We run ```logman query -ets``` again to make sure they stopped

![image](https://github.com/user-attachments/assets/9b7a06c8-24f3-4463-8831-63f14cd0e0fc)

## Deliverable #8: provide a screenshot of your query showing that both mytrace1 and mytrace2 are no longer running and have been successfully stopped, similar to the output of 1.4.

mytrace1 and mytrace2 are nowhere to be found!

# Part #7 – Analyzing Your Trace Session using PerfView

We open PerfView and find mytrace1&2

![image](https://github.com/user-attachments/assets/5ef4769f-3c53-4e88-b9aa-e0d0a268af35)

Open Both Files

![image](https://github.com/user-attachments/assets/0652a393-e7d6-4111-abb6-6ee7d61a5d67)

## Deliverable #9: You are required to find traces of usage in the mytrace1.etl for all of the following:

1. Notepad.exe and the file named ETWLab2.txt that you saved.

![image](https://github.com/user-attachments/assets/16733d96-a8af-4b54-9064-9c89731990c1)

We do this by opening events, searching "notepad" in the text filter, and looking under File/CreateNewFile sidebar

![image](https://github.com/user-attachments/assets/b1ffb5e1-c8ea-4636-8c9d-ee674ecedc5d)

We do this by opening events, searching "ETWLAB3" in the text filter, and looking under File/CreateNewFile sidebar

2. Cmd.exe and the ping command to google.com that you performed.

I found this by entering "ping" in the text filter and searching the event types until I found events that seemed like they matched the ping I made earlier.

![image](https://github.com/user-attachments/assets/c0fe7abf-966e-43a8-9d5b-20ee8d830a37)

3. Mspaint.exe and the file named ETWLab2.png that you saved.

I find the process for paint by entering "paint.exe" in the text filter bar and browsing the categories until I find the event that I believe corresponds to using paint.

![image](https://github.com/user-attachments/assets/f4121ab2-acc1-47e3-8d9a-192cc8bd85b8)

Essentially, I repeated this process of entering "ETWLAB3" in the Text Filter bar and looked under CreateNew File for the event that seemed to match the ETWLAB3.png file I created earlier. 

![image](https://github.com/user-attachments/assets/578e37ac-aa94-4836-ae7f-2917e7f0efc7)

## Deliverable #10: You are required to find PowerShell CmdLet traces of usage in the mytrace2.etl for all of the following:

1. Get-Process cmdlet

In the event viewer for mytrace2, once again we use the text filter, this time to look for events containing "Get-Process" and browse the categories until we find it

![image](https://github.com/user-attachments/assets/0e2c4201-b4bb-4612-b732-f55a6dee2421)

2. Hidden PowerShell

This same event happens to contain the text for hiding the powershell window as well.

![image](https://github.com/user-attachments/assets/b82a03c3-138c-4ea4-9e0e-c26a70ee6abd)

# Part #8 – Investigating Suspicious Executable

Downloading trace1.7z

![image](https://github.com/user-attachments/assets/22e0d927-45a1-4328-8ffc-6a367b8944f4)

extracting zip

![image](https://github.com/user-attachments/assets/da8a2e85-7f38-42cb-bcc0-1147452d6a96)

Opening trace1.etl

![image](https://github.com/user-attachments/assets/187de9f3-8d6b-40d3-8d4f-5a399d0c776f)

I start reading line by line because I don't really know what I am looking for yet and find this line, findme.dll, which I am pretty sure is it.

![image](https://github.com/user-attachments/assets/ea0e2406-8262-4260-8e0d-aad695f865ea)

## Deliverable #11: Use the methods and techniques that you have learned so far to analyze this file and find the following:

1. What was the name of the process that loaded the suspicious DLL?

We only have the process number (4656) for this event and we are not given the name. 

![image](https://github.com/user-attachments/assets/182383f6-5b31-438f-8a1c-3f8a94c81eed)

2. What was the name of the DLL?

findme.dll

![image](https://github.com/user-attachments/assets/1a4bb5e8-6216-4e6f-bc43-9b9bf14c2bc4)

3. Where is this Td from (file location)?

\Device\HarddiskVolume1\Users\Public\Downloads

![image](https://github.com/user-attachments/assets/5db737bd-df59-4cf5-a84f-6e2501dc4187)

# Part #9 – Reflection

This lab was certainly an interesting change of pace from the previous ones in that it focused on gathering and parsing data about past events in an operating system rather than building and configuring infrastructure. It made me realize just how much is going on under the hood of a normal Windows installation. In just a minute of operation, a Windows system will generate hundreds of events from the various processes running in the foreground and background. One action, like opening a file or writing data to it, will generate multiple events and I want to learn more about the sequence of events that make up a simple action like saving a notepad file. I felt very overwhelmed when looking through events in WPA and PerfView, and it took some time to gain enough familiarity to find the events I was looking for. Despite some tedium and frustration, I gained a new respect for event tracing, and I see why it would be useful in a security setting for catching intruders and doing damage control on a compromized system. I am definitely interested in learning more about effective and efficient Event Tracing on Windows. I would also like to know what utilities can be used to trace events on Linux-based systems.