# livingroom-moodhub
A small learn project to explore different processes and technics.  
Is aim is to develop a control hub for the living room to create different moods for different situations.

<br/>


# Customer Wishlist / Requirements
We have a list of like-to-have features for the mood hub:
+ Support of various ways/channels to set the mood. This includes/covers but limited to:
  + Light
  + Sound
  + Wind
  + Home automation
  + Tea serving drone
  + Temperature
  + Smell
  + etc.
+ Support of multiple channels for every mood.
  + Different light areas/modules
  + Ambient background sound
  + Event triggered sound effects
  + Ceiling fan control
  + Control of the air conditioning
  + Window shades
  + Multiple variants of tea
  + etc.
+ Easy to integrate/access
  + The usual communication options:
    + WLAN/Wi-Fi
    + LAN
    + Bluetooth
  + Small footprint of the actual device to increase the WAF
  + Option to link multiple moodhubs together (I'm certain their is a valid reason to do this)
+ Easy to operate
  + Basic functionality is accessible to guest without any prerequisites (light switch at the front door).
  + Full functionality by webserver (or similar) which is accessible on every smartphone without the need to install/develop a dedicated app.

<br/>


# Requirements

## Note
We use TRLC to define/declare the requirements for this project. More information can be found at the [**T**reat **R**equirements **L**ike **C**ode](https://github.com/bmw-software-engineering/trlc/tree/main) project page.  
If you are using VSCode the use of the [TRLC VSCode Extension](https://github.com/bmw-software-engineering/trlc-vscode-extension/blob/main/README.md) is recommended.

## System Requirements
The formalized customer wish list as also the derived system requirements (both in TRLC notation) can be found [here](./requirements/system.trlc).


(Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned) ; (& d:\Projekte\Prjs\livingroom-moodhub\.venv\Scripts\Activate.ps1)
