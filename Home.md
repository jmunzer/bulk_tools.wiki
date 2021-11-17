Welcome to the bulk_tools wiki! This guide should explain the end-to-end process of running the bulk tools.

The bulk tools provide the ability to bulk-update bookmarks and lists within your tenancy in certain specific ways:

Change web address
Remove web address
Add web address
Change 'view online' button to use OpenURL
Change importance


# Set up XAMPP and the bulk tool

## 1. Get your credentials
## 2. Download and install XAMPP (link to readme 'Installer' section'?)
## 3. Download the Bulk Tools script (link to readme 'Putting the tool in the right place'?)
## 4. Put your credentials into the script’s user.config file (link to readme 'Running the tool'?)

# Create your CSV file

## 5. Download your All Items report
## 6. Extract Item IDs
## 7. Create new URLs (if applicable)
## 8. Create your CSV file (and preview in notepad)

# Run the tool

## 9. Run Apache via XAMPP
## 10. Go to the Bulk Tools webform
## 11. Upload your CSV file to the right tool
## 12. Run the tool and check the results



### 1. Get your credentials
The tool needs to know which tenancy to update, and who is updating it.<br>
<br/>
Open a support case with Talis, explaining that you want to use the Bulk Tool, what you want to do with it, and ask for your credentials. (This also gives Talis an opportunity to stop you if the Bulk Tool isn’t going to work for you!)<br/>
<br/>
Talis will give you your:<br/>
* Tenant Short Code<br/>
* Client ID<br/>
* Client Secret<br/>
<br/>
You also need your Talis GUID – export the All User Profiles report from Talis Aspire, and make a note of your personal Talis Global User ID

### 2. Download and install XAMPP
<br/>
XAMPP provides a PHP environment that allows the Bulk Tools script to run.<br/>
<br>
You need administrative rights on your computer to install XAMPP, so you may have to ask your IT team to install it on your work computer, or use a personal computer.<br/>
<br/>
Download and run the latest version of XAMPP for your operating system, from [https://www.apachefriends.org/](https://www.apachefriends.org/)<br/>
<br/>
The installer will prompt you to 'Select Components'. Untick everything except for **Apache** and **PHP**.<br/>
<br/>
Choose this install Location: **C:\xampp** (if on Windows).<br/>
<br/>
Depending on your Windows security settings, you may receive a Windows Security Alert from Windows Defender Firewall asking for Apache HTTP Server to communicate on certain networks. If you do, ensure that the following network is ticked:<br/>
<br/>
> # Private networks, such as my home or work network
