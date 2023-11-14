# Overview
DCSFP supports plugins. DCSFP sends any panel events together with any keyboard key configs user has associated with the switch/knob.

## Gettings Started
There is a sample project located in the DCSFP repo named *SamplePanelEventHandlerPlugin*.
*PanelEventHandler1.cs* and *PanelEventHandler1.cs* are sample plugins which shows how the plugin should be made. Remember to reference the MEF project in your plugin.

https://github.com/DCS-Skunkworks/DCSFlightpanels/blob/main/Source/SamplePanelEventHandlerPlugin/PanelEventHandler1.cs
https://github.com/DCS-Skunkworks/DCSFlightpanels/blob/main/Source/SamplePanelEventPlugin1/PanelEventHandler1.cs
https://github.com/DCS-Skunkworks/DCSFlightpanels/blob/main/Source/SamplePanelEventPlugin2/PanelEventHandler2.cs
https://github.com/DCS-Skunkworks/DCSFlightpanels/blob/main/Source/SamplePanelEventHandlerPlugin/PanelEventHandler2.cs
***
## Settings
Plugin support must be activated via Options => Settings.

![plugin_settings](https://github.com/DCS-Skunkworks/DCSFlightpanels/assets/10453261/21eebcbd-b47a-4882-8cbf-e9105f9bf81e)

First option enables plugins.

Second option enabled/disables key presses being sent to the Windows API. If the plugin should handle those, click disable here.
***
DCSFP main UI will show all plugins found under the menu `Plugins`.

![pluginmenu](https://github.com/DCS-Skunkworks/DCSFlightpanels/assets/10453261/80354de5-be4a-4876-a1ea-6c049862d7b5)

Clicking on the plugin menu will open settings for the plugin (if there are any).

DCSFP shows information about found plugins in the bottom right edge of the UI

![plugininfo](https://github.com/DCS-Skunkworks/DCSFlightpanels/assets/10453261/1c5c9a7b-0fed-4980-943c-449660e95b5c)

***

## Extensions Folder
Just drop the MEF.dll and your plugin *.dll file into this folder and DCSFP will load it upon startup.