# **If you have Problems with Flightpanels / BIOS here some steps:**

* lastest BIOS / Flightpanel versions ?

***
## **export.lua**

_some programms causes problems with BIOS her is an example of an export.lua with some programs and the **ORDER it have to be loaded**:_

    local dcsHl=require('lfs');dofile(dcsHl.writedir()..'Scripts\\Helios\\HeliosExport.lua')

    local dcsRg=require('lfs');dofile(dcsRg.writedir()..[[Scripts\DCS-raygun.lua]])

    dofile(lfs.writedir()..[[Scripts\DCS-BIOS\BIOS.lua]])`

    local vaicomlfs=require('lfs');dofile(vaicomlfs.writedir()..[[Scripts\VAICOMPRO\VAICOMPRO.export.lua]])

    local Tacviewlfs=require('lfs');dofile(Tacviewlfs.writedir()..'Scripts/TacviewGameExport.lua')

    pcall(function() local dcsSr=require('lfs');dofile(dcsSr.writedir()..[[Mods\Services\DCS-SRS\Scripts\DCS-SimpleRadioStandalone.lua]]); end,nil);

***
## **BIOS Side**

* If you Use the BuddyFox A-10C UFC make sure in the export.lua the entry for raygun is above the BIOS entry _(see above)_ and use the **modified**
Raygun.lua by [BenqEnobe](https://github.com/matt-cahill/DCS_config/blob/master/Scripts/DCS-raygun.lua)

* To check Bios is working: delete the files in the Json Folder. _(usually: ....\Saved Games\DCS\Scripts\DCS-BIOS\doc\json)_
 after you start an flight and take control of the airplane, all files should rewrite and all files are back again

* Also test with the refpage/ live preview that BIOS is working and you can "play" with some switches. 
 [Setting up the Page](https://github.com/DCSFlightpanels/dcs-bios/blob/master/README.adoc#for-setting-up-the-control-reference-page)

* If the master branch not working correct, try to regenerate the Json Files. 
  Start an flight and take control of any Plane

***
## **Flightpanel Side**

* Delete the old Userfiles from previous Flightpanel Versions (instruction can find in settings)
* Make the USB Power Management fix
* Make sure that the path in the Settings, points to your Json folder of BIOS in you choosen DCS version _(stable/beta)_

***
## **BuddyFox A-10C UFC**
* If you using it, plug it direct into an USB Port on the PC and not in an HUB. Else the Master Caution Light wont work.