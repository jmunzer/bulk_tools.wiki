### Download and install XAMPP

## 1. Get your credentials
The tool needs to know which tenancy to update, and who is updating it.

Open a support case with Talis, explaining that you want to use the Bulk Tool, what you want to do with it, and ask for your credentials. (This also gives Talis an opportunity to stop you if the Bulk Tool isn’t going to work for you!)

Talis will give you your:
* Tenant Short Code
* Client ID
* Client Secret

You also need your **Talis GUID** – export the All User Profiles report from Talis Aspire, and make a note of your personal **Talis Global User ID**

## 2. Download and install XAMPP
XAMPP provides a PHP environment that allows the Bulk Tools script to run.
You need administrative rights on your computer to install XAMPP, so you may have to ask your IT department to install it on your work computer, or use a personal computer.

Download and run the latest version of XAMPP for your operating system, from: [https://www.apachefriends.org/](https://www.apachefriends.org/)

The installer will prompt you to 'Select Components'. Untick everything except for **Apache and PHP**.

Choose this install Location (if on Windows):
> **C:\xampp**

Depending on your Windows security settings, you may receive a Windows Security Alert from Windows Defender Firewall asking for Apache HTTP Server to communicate on certain networks. If you do, ensure that the following network is ticked:
> Private networks, such as my home or work network

## 3. Download the Bulk Tools script
_Note: The Bulk Tools' code changes as features are added or refined, so you may need to delete and re-download the script (i.e. repeat steps 3 and 4) to ensure you are using the most up-to-date version._

Download the script from: [https://github.com/jmunzer/bulk_tools/archive/master.zip](https://github.com/jmunzer/bulk_tools/archive/master.zip)

Extract the downloaded ZIP file to this destination (or wherever you stored XAMPP):
> **C:\xampp\htdocs**

## 4. Put your credentials into the script’s user.config file
In File Explorer, navigate to the script's bulk_tools_master folder, usually:
> C:\xampp\htdocs\bulk_tools-master

Make sure you can see the file extensions so you can tell what type of files are there (File Explorer > View > tick ‘File Name Extensions’)

You should see a PHP file called **template.user.config.php** – make a copy of this in the same place, and call it:
> user.config.php

Open **user.config.php** in Notepad

Enter your Shortcode, Client ID, Client Secret and talis_guid between the ' ' marks:
> $shortCode = 'exampleshortcode';

Save the file

