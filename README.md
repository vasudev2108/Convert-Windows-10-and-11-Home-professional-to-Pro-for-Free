# Convert-Windows-10-and-11-Home-professional-to-Pro-for-Free
If you're looking to convert Windows 10 or 11 Home to Pro for free, here’s a clear and honest explanation of what’s possible

Getting Started

What you first need to do is open CMD (Command Prompt) as Administrator by pressing WIN + R.

And now type in cmd.exe in the box

Now press the 3 keys Ctrl + Shift + Enter.

The Commands
Now, type the following command: 
--> slmgr.vbs /upk
Note: this will remove your current activation key!

Now it will give an message, click on OK

And now this command: 
--> slmgr.vbs /cpky

It will give an message once again, and click on OK again

And now type this command: 
--> slmgr.vbs /ckms

Once again click on OK when you get a message

Running Windows Pro installer
Now, copy and paste this complete command:
--> sc config LicenseManager start= auto & net start LicenseManager

--> sc config wuauserv start= auto & net start wuauserv

--> changepk.exe /productkey VK7JG-NPHTM-C97JM-9MPGT-3V66T

exit

It will run an installer and you will see an message: % complete

Now wait until it's 100% and then you get an error (This is normal, this needs to happen)

When you get the error, just click Exit and then reboot your pc

You will now see a message that he is running updates and is installing features, just wait until its done and check info in settings, You will see that Windows 10/11 Pro is installed! (May show Windows Enterprise, but will be Windows Pro!!)

But we are not done yet, You will see that it isn't activated and that you can't change some settings, now we are going to fix that!

Activating Windows Pro

Open Command prompt as administrator

--> slmgr /ipk W269N-WFGWX-YVC9B-4J6C9-T83GX
--> slmgr /skms kms8.msguides.com
--> slmgr /ato

Note: This does not always work. When running slmgr /ato it does not always work, but keep trying. If it was successful, you now have Windows 10/11 Pro and it is activated! You can check settings to see it.
