This Section contains a simple example for how to integrate ForceTubeVR to work with the plugin.

## Grab the Plugin
Grab any version of [ForceTubeVR Unreal Engine Plugin](https://github.com/ProTubeVR/ForceTubeVR-Unreal-Engine-Plugin) that works with your project and activate the plugin in the editor.

## ForceTube Implementation
Create a new Blueprint that inherits from TVRGunHapticsComponent.

[[https://github.com/Tomura/TacticalVRCorePlugin/wiki/img/forcetube1.jpg]]

Implement the functionality. Make sure that some operations are only executed for the owner. 
For example during Begin Play, we only want to activate force tube VR if the controller is the local controller.
Most of the other events actually have a Client Only wrapper when calling them, which ensures that the function is executed on the owning client, to allow to to keep your implementation simple.

[[https://github.com/Tomura/TacticalVRCorePlugin/wiki/img/forcetube_bp.jpg]]

Add this new component to your Player Controller. TVRPlayerController has a function **GetGunHapticsComponent** that automatically looks for this component. But you can override it, in blueprint to make it directly access the component instead of searching for it, which can save some performance.

## Activate Haptics on Weapon
Select the Gun Fire component of you gun. Ideally you do this in a base class/blueprint, that other guns inherit from to make maintanability easier.

[[https://github.com/Tomura/TacticalVRCorePlugin/wiki/img/forcetube_activategun1.jpg]]

Activate the flag **Use Gun Haptics Buttstock**.

[[https://github.com/Tomura/TacticalVRCorePlugin/wiki/img/forcetube_activategun2.jpg]]
