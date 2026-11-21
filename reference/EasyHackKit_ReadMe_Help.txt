-= EasyHackKit Help =-

EasyHackKit is a tool for hacking Nokia Symbian devices to fix certificate errors & bypass limitations.
It provide an easy, graphical and almost universal way for hacking Nokia Symbian devices.

## Pre-start notes ##

* Set the phone date to 2019.
* If there is a SIM card in the phone, remove it. You can insert SIM card after hacking.
* You need to know the Symbian platform/version of your phone.
* Only Nokia phones are supported currently.
* Install all hacking files in C (Phone Memory).
* In some phones (specially E series devices) you need to open App Manager which can be found in the Installations or Tools folder or from Settings and change these settings:
	> Software installation= All
	> Online certificate check= off

## Instructions ##

EasyHackKit provides a wizard that contains these main steps: SafeManager, Phone selection and ROMPatcher.
After Installation of EasyHackKit, you can find and open it from the phone main menu.
Open EasyHackKit & continue EasyHackKit wizard until the installation of SafeManager.

** Step 1-2 (SafeManager) **

- Install Safemanager, it will open automatically. When SafeManager opens, press "No" for all prompts.
- In SafeManager's main page select "Other" and then select "FileMgr"
- Copy 'updatedswicertstore.dat' from c:\data\updatedswicertstore.dat'
- Paste it in 'c:\resource\swicertstore\dat' (replace if needed)
- Return to EasyHackKit and continue the wizard for phone selection 

** Step 3 (Phone Selection) **

- Selcet the Symbian platform of your phone from the following options:
	> S60v3 FP1
	> Belle FP2 
	> Other platforms (it includes S60v3 FP2, S60v5, S^3, Anna, Belle, Belle Refresh, Belle FP1)
- Next step is ROMPatcher

** Step 4 (ROMPatcher)**

If S60v3 FP1 selcted:

- Install ROMPatcher. If SafeManager prompted "Deny auto-start of RomPatcher" press "No".
- Open the RomPatcher from the phone menu, enable all patches & add them to auto (Optons > Add to Auto). 
- After enabling the patches, if the 'Install Server RP+.rmp' patch shows red cross:
	> Open SafeManager & copy c:\data\installserver.exe to c:\sys\bin
	> After copying installserver.exe to c:\sys\bin, you can ignore the red cross of the 'Install Server RP+' in Rompatcher.
- Return to EasyHackKit and continue the wizard for final step

If Belle FP2 or Other platforms selected (NOT s60v3 FP1):

- Install ROMPatcher. If SafeManager prompted "Deny auto-start of RomPatcher" press "No".
- Open the RomPatcher from the phone menu, enable all patches & add them to auto (Optons > Add to Auto). 
- Return to EasyHackKit and continue the wizard for final step

** Step 5 (optoinal) **

- The main part of the hacking process is done by now.
- To check if your phone has been successfully hacked, you can run the HackTest.
- It will try installing a sample file & if it installs without any errors, your phone has been successfully hacked. Otherwise, your phone is not hacked.

Finally, after hacking, you can uninstall the EasyHackKit and SafeManager (uninstall the SafeManager first). But don't remove the ROMPatcher, it's necessary for the hack.

Alireza Elahi - 2025