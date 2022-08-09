# VRChat
## 1. Add required VRChat Parameter
In order to use VRChat OBS Controller, you need to setup a new parameter as follows

```
OBSReplayBufferToggle    - bool
OBSReplayBufferCapture   - bool
OBSReplayBufferStatus    - bool
OBSRecordToggle          - bool
OBSRecordStatus          - bool
OBSStreamToggle          - bool
OBSStreamStatus          - bool
OBSSceneSwitchSelector   - Int
```

## 2. Get VRC OBS Controller Unity Asset
Get VRC OBS Controller Unity Asset from Gumroad [here](https://nerdywoffy.gumroad.com/l/vrchat-obs-controller), drag and drop them to your Unity Avatar Project (it should be available under `NerdyWoffy/VRCOBS` folder)

## 3. Add Menu to Avatar's Menu
On your avatar, scroll down to Expressions, find Menu of your avatar, double click it. and add another control with type "Sub Menu", drag VRCOBSMenu to the newly created Sub-Menu.

# OBS
In order to use this asset, you need to install OBS Websocket for your OBS Studio. You can get `obs-websocket` installer [here](https://github.com/obsproject/obs-websocket/releases)

**Please note that this feature only works on OBS Websocket v4 for now**

# Configuration
Please refer to Configuration section of this wiki

# Testing
Once it's already installed, Test and Build your avatar to VRChat, and turn on OSC menu from VRChat Radial Menu -> Options -> OSC -> Enable.