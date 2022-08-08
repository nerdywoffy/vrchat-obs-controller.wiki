# How to Setup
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

## 2. Get VRC OBS Controller Unityasset
Get VRC OBS Controller Unity Asset from Gumroad [here](https://nerdywoffy.gumroad.com/l/vrchat-obs-controller), drag and drop them to your Unity Avatar Project

## 3. Add Menu to Avatar's Menu
On your avatar, scroll down to Expressions, find Menu of your avatar, double click it. and add another control with type "Sub Menu", drag VRCOBSMenu to the Sub-Menu.

## 4. Test
Build and test it, and don't forget to enable OSC from radial menu -> Options -> OSC -> Enable