## **DCSFlightpanel**

* Delete the old configuration files for previous DCSFlightpanels versions (instructions can be found in settings)

  _Delete all Folders in `drive:\Users\YOURNAME\AppData\Local\DCSFlightpanels`_
* Disable Windows USB Power Management : [Options] => [Disable USB Power Management]  (You need run DCSFP as admin)
* Make sure that the path in the Settings, points to your Json folder of BIOS in you choosen DCS version _(stable/beta)_
* A new plane appears in the list but with having no available commands. Use the master branch of Flightpanel DCS-BIOS fork
* Some readouts don't match the in-game gauges. You might need to use formulas to modify the dcs-bios output => see * [Formulas](https://github.com/DCSFlightpanels/DCSFlightpanels/wiki/Formulas)