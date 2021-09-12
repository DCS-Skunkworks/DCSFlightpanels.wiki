# Stream Deck Support
The Stream Deck docs are currently a work in progress

## DCSFP and Stream Deck official software
If you have multiple Stream Deck enabled applications open at once they will fight for control of the button displays and all of the Stream Deck enabled applications will respond to button presses at the same time.

This results in multiple actions taking place for a single button press depending on what is configured on that button in each application.

To avoid this make sure only one Stream Deck enabled app is running at once. This is likely to just be DCSFP and the Stream Deck's official software but will also count for other 3rd party applications that have implemented Steam Deck support.

If you want to run DCSFP but have another app manage your Stream Deck(s) see [below](#how-to-turn-off-stream-deck-support-in-dcsfp).

Note that it is not possible to manage multiple individual Stream Decks on one computer with different applications. They all must talk to the same application.

### How to turn off Stream Deck support in DCSFP
Some users want to use the official or other 3rd party Stream Deck software. To have DCSFP **not load the any Stream Deck(s)** add the parameter _-NoStreamDeck_ to the start command.

e.g. `C:\apps\dcsflightpanels\dcsfp.exe -NoStreamDeck`

## Programming Stream Deck Profiles
![Stream Deck Programming Interface](https://github.com/DCSFlightpanels/DCSFlightpanels/blob/master/Documentation/wiki/streamdeck_main_window.jpg)
### Profile Assets
Assets used in DCSFP Stream Deck profiles must be uniquely named.
#### Images
* Use images of format `.png`, `.jpg` or `.jpeg`.
* Optimal resolution is 144x144
* Optimal aspect ratio is 1:1 other aspects will be stretched to fit.

Tip: Elgato's keycreator web app can help you make some icons to get started with https://www.elgato.com/en/keycreator.

This repo is highly recommended for DCS specific icons: https://github.com/Togg-streamdeck/dcs.

#### Sounds
* Use sound files of format `.mp3` or `.wav`
***
### Actions
Actions are what are triggered when interacting with a Stream Deck button. For most action types you can program two actions for each button, one for when the button is pressed and one for when it is released.

Each action can have a series of commands assigned to it and these can be configured to launch as a one shot macro or sequentially on each action state trigger.

This gives you extremely configurable behaviour compared to having a single action per button at the cost of some extra work during programming in some situations. The trade off is worth it however because it allows you to manipulate almost any type of virtual control with Stream Deck's momentary buttons.

#### Action Types
Action types are mutually exclusive per button, you cannot have one action type on press and another on release but you can have multiple action types on different buttons on one profile.

There are 4 main action types:
* Key Press - Simulates keyboard inputs
* DCS-BIOS - Sends API commands directly to DCS to control switches as though you had controlled them in game with your mouse.
* OS Command - Run a command line script or launch an application e.g. a batch file or powershell script.
* Layer Navigation - Switch to a specified layer. See [Layers](#layers) below.

Additionally there is one meta-action which can be applied alongside the main actions.
* Play Sound - allows sound files to be triggered when the button is pressed. The volume of the sound file playback can also be adjusted.
***
### Button displays
Each button's display can be set to one of the following:
* Static Text - Display custom text in the colour, font and background colour of your choice.
* DCS-BIOS Decoder - Use DCS-BIOS output data to dynamically set the image and text displayed.
* Image - Displays a chosen static image.

#### DCS-BIOS Decoder
Here you can make the button image reflect what is actually happening in game in DCS and even display real time text from cockpit displays.

For more details, go to the [DCS-BIOS Decoder](https://github.com/DCSFlightpanels/DCSFlightpanels/wiki/DCS-BIOS-Decoder) wiki page.
***
### Layers
Layers allow you to add additional pages of actions to your profile. In this way the number of actions in a profile can vastly exceed the number of physical buttons your Stream Deck has.

#### Managing layers
When you start a new profile you begin with one layer called Home. You cannot delete the Home layer.

You can add and delete additional layers and clear all the buttons on a layer.

When you load a DCSFP profile the home layer will be active. Keep this in mind when designing your Stream Deck profile button layout.

Layers do not have a specific order or any intrinsic relation to each other but you can use the layer navigation button action to switch between layers. You can even switch layers on a remote stream deck at the same time.

#### Switching layers

In order to switch between any additional layers you have created you will need to assign the _Layer Navigation_ action to one of the buttons on your profile.

As mentioned above, only one action type can be used per button so navigation buttons are dedicate to navigation only.

All that is required is to choose the layer you want to switch to when the button is pressed.

Tips:
* Remember to assign buttons on your additional layers that allow a way to navigate home. If you switch to a layer with no navigation button you'll be stuck on that layer!
* From a user experience point of view try to keep the navigation buttons in the same place on your layers. For example it helps when correcting an accidental layer switch when the button to go back is the button you just pressed accidentally.