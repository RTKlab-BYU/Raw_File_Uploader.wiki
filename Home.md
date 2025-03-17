# Introduction
Welcome to the Raw File Uploader wiki!

User manual can also be downloaded as a PDF from the following link.
[MSconnect_UserManual_Lav_1213_clear.pdf](https://github.com/user-attachments/files/18134289/MSconnect_UserManual_Lav_1213_clear.pdf)

## Support & Setup Assistance
If you require any help with installation, configuration, or general usage, our dedicated support team is here to assist you.  
Please contact us at [msconnectservice@gmail.com](mailto:msconnectservice@gmail.com).


# Raw file uploader
Raw file uploader is an upload tool to be used with [Proteomics Data Manager](https://github.com/xiaofengxie128/Proteomic-Data-Manager) for uploading raw files to the database with metadata about the analysis. The program is built on C# with .net 4.5.1 (same framework as Thermo Orbitrap Tribride) for the Windows platform.
![page_1_filled](https://user-images.githubusercontent.com/77813931/200660484-fcdb4bf7-0971-40b3-94f3-20a6513c8b5e.PNG)

# Download
You can download the .zip file containing the Raw File Uploader from [GitHub](https://github.com/RTKlab-BYU/Raw_File_Uploader/releases) or click [Download](https://github.com/RTKlab-BYU/Raw_File_Uploader/releases/download/1.7.1/Raw_File_Uploader_1.7.5.zip) for it to download directly from your browser.
With the .zip folder, follow these steps
- open the .zip
- click and run the setup application
- if you are restricted by security, click more info then "Run Anyways"
- Once complete the Raw File Uploader is installed

If you are stuck or struggling the steps are laid out with pictures [Here](https://github.com/RTKlab-BYU/Raw_File_Uploader/wiki/Downloading-Raw_File_uploader-Pictures)

# How to use
Before you can upload files to MS Connect you need to set up a pathway for the Raw file uploader to reach MS Connect. For this, you'll need the server IP address for MS Connect and your Username and Password.
![image](https://github.com/RTKlab-BYU/Raw_File_Uploader/assets/94769317/55a75417-a4c7-489f-8943-1576093f7678)


If MS Connect is running on your current device then you can use one of these Addresses
```
http://127.0.0.1/files/api/ or http://localhoast/files/api/
```
If MS Connect is running on a different device replace "IP_Address_Here" with the MS Connect IP Address
```
http://IP_Address_Here/files/api/
```
Next, insert your Username and Password and click "Verify Account". 
Now you should be able to upload files to MS Connect.

## Configure Settings
Before you upload it is good practice to record important information for your colleagues and your future self. These settings also tell the Uploader and MS Connect how to process this information.

![image](https://github.com/RTKlab-BYU/Raw_File_Uploader/assets/94769317/1024e28f-01e4-4fd2-a29c-5f0c660f98a2)

**Project name**
This is where you write the name of the project that you are working on

**Batch Name**
This is a subclass of the project, naming a Batch helps identify What is being tested. It is good practice to write the date or some other type of identifier to help you distinguish batches.

**Enable batch name**
Checking this box will create a separate folder to store this batch in

**Assign to other user**
After selecting "Pull user List" this will allow you to assign the file uploaded to a specific user

**Description**
Use this to write important information about your batch such as, the description of the project, the specifics of the batch, and the date on which these things were performed. *The more information you record the easier it is for others to understand your data*

**Temporary Data**
Enabling this will preset your data to delete after 3 months

**File Type Configuration**
This is a setting that tells the uploader what type of data you are uploading.

**Upload Delay(Sec)**
This setting provides buffer time between uploads.

## Single file/folder
First, browse or type a filename (or files separated by '.'), then click 'manual upload files/folder'
![image](https://user-images.githubusercontent.com/26573132/201094212-13ffc6b9-5af3-4c19-98ba-586b950cd67c.png)

## Multiple files
First, browse or type a folder location (or add folders separated by '.'), then click 'manual upload files/folder'
![image](https://user-images.githubusercontent.com/26573132/201094511-4285c49b-877b-49c0-be1a-6a74b157f177.png)

## Whole folder (or subfolders if MS data is stored in folders)
First, browse or type a folder location (or files separated by '.'), then click 'manual upload files/folder'.
![image](https://user-images.githubusercontent.com/26573132/201094698-36bc802b-68e2-4b56-a4e5-e1a19822c9b5.png)

# Other Help
- [Youtube tutorial: How to upload MS files to MS Connect](https://www.youtube.com/watch?v=QtjuPzsPuKY)
