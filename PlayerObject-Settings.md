# 👾 PlayerObject Settings

This page describes the basic settings for **PlayerObject**: camera parameters and control configuration.

![Scrrenshot Player Object](https://github.com/user-attachments/assets/59a046bd-480f-4ad2-82fc-b8dda1233868)

> The screenshot below shows the Player Settings window with examples of Player Camera and Player Controller settings.

***

## 🎥 Camera Settings

The player camera is "attached" to the PlayerObject via a virtual shoulder (**stick**). Here are its main parameters:

- **StickPitch** — controls camera tilt (pitch), i.e., the up/down angle relative to the player.  
- **StickYaw** — controls camera rotation (yaw) around the player horizontally.  
- **StickLength** — length of the "shoulder," defining the distance from camera to PlayerObject.  

Additionally, you can offset the camera from its center using **Camera Offset** (X, Y, Z) parameters for precise framing around the player.

<img width="768" height="512" alt="Player camera settings wiki" src="https://github.com/user-attachments/assets/68853c28-5a02-4c10-b011-79afdbb517b6" />

> A schematic diagram illustrating camera positioning relative to PlayerObject and the effect of StickLength, Pitch, and Yaw parameters.

***

## 🎮 Controller Settings

You can attach a **Lua script** to PlayerObject that contains control logic functions.

- In the **Lua Script** field, select the Lua file containing input handling and player behavior functions.  
- In the **KeyBindings** table, assign specific keys to functions from the attached Lua script.  
- In the **Mouse Actions** section, specify the function that handles mouse movement (e.g., camera rotation or look-around).

A single control Lua script can simultaneously:
- contain functions bound to keys (movement, jump, actions);  
- handle mouse movements for camera control or view direction.

For more details on Lua controller setup for PlayerObject, see: [Lua PlayerObject Controller](https://github.com/ravilkooo/SunshineEngine/wiki/Lua-PlayerObject-Controller)
