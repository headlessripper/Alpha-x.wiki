# Installation Instructions for Alpha-X
* System Requirements:
* Operating System: Windows 10 or 11 (64-bit)
* CPU: Intel i5 or higher
* RAM: 8 GB minimum (16 GB recommended)
* Storage: 500 MB of free space

***

### Step-by-Step Installation Guide:

## Download Alpha-X:

Download the latest version of Alpha-X from the official GitHub release page.
* [Download Alpha-X Setup](https://github.com/headlessripper/Alpha-x/releases/download/v4.0/Alpha-X.Setup.exe)

***

## Download Dependencies:

Alpha-X requires Mount_Utils to be installed. Download it from the following link:
* [Download Mount_Utils](https://github.com/headlessripper/Mount_Utils/releases/download/0.0.0.0.0/Mount_Utils.7z)

***

## Run the Setup:

After downloading the Alpha-X setup file (Alpha-X.Setup.exe), double-click to start the installation.
Follow the on-screen instructions to install the application on your system.

***

## Post-Installation Setup:

After the installation is complete, you may need to restart your computer to finalize the setup.
Launching Alpha-X:

Once installed, you can launch Alpha-X from the Start Menu or by using the voice assistant command if you’ve configured it.
You may need to grant certain permissions for voice recognition and system access depending on your system settings.

***
# Steps to Install Alpha-X via Command Line:
***

Download the Installer: Use curl or PowerShell to download the installer.

Using curl: Open the Command Prompt (CMD) or PowerShell, and run the following command:
`curl -L -o Alpha-X.Setup.exe https://github.com/headlessripper/Alpha-x/releases/download/v4.0/Alpha-X.Setup.exe
`

***

Using PowerShell (Alternative Method): If you prefer PowerShell, use the Invoke-WebRequest command to download the installer:
`Invoke-WebRequest -Uri "https://github.com/headlessripper/Alpha-x/releases/download/v4.0/Alpha-X.Setup.exe" -OutFile "Alpha-X.Setup.exe"
`

***
Run the Installer: Once the setup file is downloaded, you can run the installer silently with command-line arguments. In the same command prompt or PowerShell window, execute:

In Command Prompt:
`Alpha-X.Setup.exe /S
`

***
In PowerShell:
`Start-Process "Alpha-X.Setup.exe" -ArgumentList "/S" -Wait
`The /S flag tells the installer to run silently (no user interaction needed during installation).

***
Wait for the Installation to Complete: The installer will run in the background. Once the installation is complete, Alpha-X will be installed on your system.

***
Launch Alpha-X: You can launch Alpha-X either from the Start Menu or using the following command to open it via the command line:
`start Alpha-X
`

***
# Step-by-Step Installation Guide
Download Alpha-X
Download the latest release from the official GitHub repository:
* [Alpha-X Latest Release](https://github.com/headlessripper/Alpha-x/releases/download/v4.0/Alpha-X.Setup.exe)

Install Dependencies
Alpha-X requires certain dependencies to run smoothly:

* [Mount_Utils](https://github.com/headlessripper/Mount_Utils/releases/download/0.0.0.0.0/Mount_Utils.7z)
Download and install it following the provided instructions.

Run the Setup
Once the installation package is downloaded, run the Alpha-X.Setup.exe file and follow the on-screen instructions to complete the installation.

Post-Installation Setup
After installation, you may need to restart your computer to finalize certain configurations.