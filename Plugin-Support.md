# Overview
DCSFP supports plugins. DCSFP sends any panel events together with any keyboard key configs user has associated with the switch/knob.

## Gettings Started
There is a sample project located in the DCSFP repo named *SamplePanelEventHandlerPlugin*.
*PanelEventHandler1.cs* and *PanelEventHandler1.cs* are sample plugins which shows how the plugin should be made. Remember to reference the MEF project in your plugin.

https://github.com/DCSFlightpanels/DCSFlightpanels/blob/master/Source/SamplePanelEventHandlerPlugin/PanelEventHandler1.cs

https://github.com/DCSFlightpanels/DCSFlightpanels/blob/master/Source/SamplePanelEventHandlerPlugin/PanelEventHandler2.cs
***
## Settings
Plugin support must be activated via Options => Settings.

![Plugin settings](https://github.com/DCSFlightpanels/DCSFlightpanels/blob/master/Documentation/wiki/plugin_settings.png)

First option enables plugins.

Second option enabled/disables key presses being sent to the Windows API. If the plugin should handle those, click disable here.
***
DCSFP main UI will show all plugins found under the menu `Plugins`.

![Plugin Menu](https://github.com/DCSFlightpanels/DCSFlightpanels/blob/master/Documentation/wiki/pluginmenu.png)

Clicking on the plugin menu will open settings for the plugin (if there are any).

DCSFP shows information about found plugins in the bottom right edge of the UI

![Plugin information](https://github.com/DCSFlightpanels/DCSFlightpanels/blob/master/Documentation/wiki/plugininfo.png)

***

## Extensions Folder
Just drop the MEF.dll and your plugin *.dll file into this folder and DCSFP will load it upon startup.