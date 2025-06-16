[Check if your OS and CPU architecture is supported](https://github.com/Wolfyxon/lover/#lover-tool).
If it's not and you're willing to test it, [open an issue](https://github.com/Wolfyxon/lover/issues).

## Linux (any)

### Manual
[Download 'lover' from the latest release](https://github.com/Wolfyxon/lover/releases/latest) or build Lover from source.

Give the `lover` binary execution permissions:
```
chmod +x path/to/lover
```
Move it to `/usr/bin` (or any other directory in your `PATH`)
```
sudo mv path/to/lover /usr/bin/lover
```
Now you can use the `lover` command system-wide!

## Windows
> [!IMPORTANT]
> Some antivirus software (including Windows Defender) may flag Lover as malicious.
> 
> If you are not sure about the safety, consider compiling it yourself.

### Manual
[Download 'lover.exe' from the latest release](https://github.com/Wolfyxon/lover/releases/latest) or build Lover from source.

Put `lover.exe` in a folder, **best if empty, or containing other programs you use in the command line**.

If that folder has already been added to your `PATH`, you're good to go, but that's most likely not the case.

In your **start menu** search for *environment variables* and open any of those 2 apps.

![Search result: "Edit the system environment variables" and "Edit environment variables for your account" ](https://github.com/user-attachments/assets/a571848a-097b-4b8e-831f-ae1459750661)


If you've opened *Edit the system environment variables*, click on the **Environment Variables...** button.  
![System properties window](https://github.com/user-attachments/assets/bfc933a6-7240-41ed-95cd-f2f4f71f8ea1)

Find **Path** and click **Edit...**
> [!NOTE]
> If you'd like Lover to be installed for everyone, use **System variables** instead.

![Environment variables window](https://github.com/user-attachments/assets/5ae3ef22-80d7-4713-9767-4a71a6facdd6)

Click **New** and type the location of the **folder** where you put `lover.exe`

![Path variable window](https://github.com/user-attachments/assets/c7364bd3-497e-4d90-af6e-62bbf0d99f39)

Open the **Command Prompt** (cmd) or **PowerShell** and type `lover` to see if it works.

![cmd](https://github.com/user-attachments/assets/5d6fec9b-50a6-42bc-8a9f-71539c538e48)

And you should be good to go!