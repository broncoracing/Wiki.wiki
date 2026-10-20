# Installing Software Requirements
This installation guide was created on 10/20/2026. The dependencies and/or installation process may look different. This guide hopes to provide a rough understanding on how to install the software requirements on Windows 11.
 
## Installing STM32CubeMX
* Go to the [STM32CubeMX website](https://www.st.com/en/development-tools/stm32cubemx.html)
* Click on "Get Software"
* Click "Download" on the latest "STM32CubeMX" software (Version 6.18.1 at time of writing)
* A license agreement will pop-up. You will have to read and accept its terms.
* Click on download as a guest.
* Enter your school email to recieve the download link. First and Last names are not required to get the download link.
* A pop-up saying "Your request has been successfully submitted!" will show up. You will have to check your email for the download link from STM.
* Click on "Download now"
* The link will take you to the STM32Cube homepage and the download will begin shortly. This will download a zip folder.
* Once downloaded, unzip the folder
* Run the setup executable (Should look something like: "SetupSTM32CubeMX-x.x.x.exe").
* You can either install for only one user or for all users. This is personal preference and doesn't affect the rest of the guide.
* Click "Next".
* Read and accept the licence terms and then click "Next".
* Read and accept the ST terms of use and then click "Next".
* Set your installation path. If you don't have a custom location to install it to leave it as default. Click "Next".
* A pop-up will show up click on "OK" to confirm.
* Leave everything as default and click on "Next".
* STM32CubeMX will now be installed.
* Click "Next" or "Done" and you have successfully installed STM32CubeMX!

## Installing VSCode

* Go to the [Visual Studio Code website](https://code.visualstudio.com/).
* Click on "Download for Windows". This will download a VSCode setup executable.
* Open the setup executable.
* TBC

## Installing STM32 Extension
* Open VSCode
* Look for the "Extensions" options on the toolbar on the left-hand side of the screen and left-click it or use the shortcut (CTRL + SHIFT + X).
* Use the Extensions toolbar to search for "stm32-for-vscode" (by Bureau Moeilijke Dingen) and then left-click on it. A new tab will pop up.
* In that new tab click on "Install."

### Required dependencies
In order for the stm32-for-vscode extension to work, you will need to install 4 additional programs outside of vscode and STM32CubeMX. Those dependencies are:
* Cortex-Debug (found in extensions tab)
* [STM32CubeMX](https://www.st.com/en/development-tools/stm32cubemx.html) (View guide above)
* [GNU Arm Embedded Toolchain](https://gitlab.arm.com/tooling/gnu-toolchains-for-arm)
* [Make for Windows](https://gnuwin32.sourceforge.net/packages/make.htm)
* [OpenOCD](https://gnutoolchains.com/arm-eabi/openocd/)

The extension does allow to automatically install the dependencies but I haven't been able to get it to work. If it works for you, then you can ignore "Required dependencies" and "Configuring STM32 Extension" subsections.

#### Installing Cortex-Debug extension
* Open VSCode
* Look for the "Extensions" options on the toolbar on the left-hand side of the screen and left-click it or use the shortcut (CTRL + SHIFT + X).
* Use the Extensions toolbar to search for "Cortex-Debug" (by marcus25) and then left-click on it. A new tab will pop up.
* In that new tab click on "Install."

#### Installing GNU Arm Embedded Toolchain
* Go to the [GNU ARM Toolchain gitlab](https://gitlab.arm.com/tooling/gnu-toolchains-for-arm).
* Look for the newest version in readme.md (15.3.rel2 at time of writing) and click it.
* Look for the "Windows hosted cross toolchains" section
* Open the "Windows (mingw-w64-x86_64) hosted cross toolchains" dropdown menu and then click on the link that ends with "**-mingw-w64-x86_64-arm-none-eabi.zip**" this will download a zip file.
* Extract the downloaded file and place the extracted folder somewhere permanent. (**Do not place in a OneDrive synced folder**).

#### Installing Make for Windows
* Go to the [Make for Windows website](https://gnuwin32.sourceforge.net/packages/make.htm).
* Look for the "Download" section.
* Click the link that says "Setup" and has the description "Complete package, except sources". This redirect you to SourceForge and automatically start a download of the make.exe.
* Open the make executable file
* A prompt will pop-up asking to allow the program to make changes to your device. Click Yes.
* When the Make Setup Wizard pops up, click "Next".
* Read and accept the agreement and then click "Next".
* Set your installation path. If you don't have a custom location to install it to leave it as default. Click "Next".
* Leave everything as default, click "Next".
* Leave everything as default, click "Next".
* Toggle off "Download Sources", click "Next".
* On the Ready to Install screen, click "Install" and you have successfully installed Make for Windows!

#### Installing OpenOCD
* Go to the [OpenOCD download page](https://gnutoolchains.com/arm-eabi/openocd/).
* Click the download link for the most recent version (20260302 at time of writing). This will download a 7zip file.
* Extract the downloaded file and place the extracted folder somewhere permanent. (Preferably in the same place as the GNU toolchain. **Do not place in a OneDrive synced folder**).

### Configuring STM32 Extension
* Open VSCode.
* Look for "Manage" at the bottom of the toolbar on the left-hand side of the screen and click it then select "Settings" or use the shortcut (CTRL + ,).
* Under the "User" tab, expand the "Extensions" dropdown menu and look for "STM32 for VSCode configuration" and click it. (Do not close VSCode or any of its windows/tabs.)
* Follow sections below.
* **Repeat for the "Workspace" tab** failure to do so may result in the STM32 extension not working.
* Often, VSCode will delete your configuration. If the extension ever prompts that it can't find the tools, double check your configuration. 
#### Arm Toolchain Path

Copy your Arm Toolchain path into the section:

* Open File Explorer
* Find where you placed your extracted folder from the end of **Installing GNU Arm Embedded Toolchain** subsection.
* Open the extracted folder and look for the "bin" folder and enter it.
* Hover over the path bar and click on it. Then copy the path.
* Go back to VSCode and delete the "false" from the field in the Arm Toolchain Path section.
* Paste in your copied path from file explorer into the blank field.

#### Make Concurrent Jobs
* Delete the "false" from the field.
* Enter "1" into the blank field.

#### Make Path

Copy your Make for Windows path into the section:

* Delete the "false" from the field.
* If you left the Make Path from the **Installing Make for Windows** subsection set to default: enter "C:\Program Files (x86)\GnuWin32\bin\make.exe" into the blank field.

#### Open OCD Path

Copy your OpenOCD path into the section:

* Open File Explorer
* Find where you placed your extracted folder from the end of **Installing OpenOCD** subsection.
* Open the extracted folder and look for the "bin" folder and enter it.
* Look for the executable named "openocd" and right-click it.
* Click "Properties" then navigate to the security tab.
* Where it says "Object name:" copy the following path. It should look similar to "C:\\...\openocd\bin\openocd.exe"
* Go back to VSCode and delete the "false" from the field in the Open OCD Path section.
* Paste in your copied path from file explorer into the blank field.

### Additional Setup to Flash Code with the STM32 Extension

* TBC