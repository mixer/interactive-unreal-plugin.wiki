Mixer is Microsoft's low-latency game video streaming platform focused on blurring the lines between playing games and watching them. Mixer's industry leading sub second latency unlocks new interactive scenarios that turn viewers into participants, engaging new and returning users to your game.

Imagine allowing your audience to easily control a secondary character within your game or help the player with a well timed power up. Or, perhaps pit members of the audience against each other to help or hinder the player. The best part, is this plugin supports Blueprints allowing you to add Mixer interactivity your game without even writing code!

**Getting started**   
A tutorial to teach you the basics of getting your game integrated with Mixer.   
[Getting started (Blueprints)](https://github.com/mixer/interactive-unreal-plugin/wiki/Getting-started-using-Blueprints)    
[Getting started (C++)](https://github.com/mixer/interactive-unreal-plugin/wiki/Getting-started-using-C-Plus-Plus)

**Troubleshooting guide**   
A useful guide for common errors and how to fix them.   
[Troubleshooting guide](https://github.com/mixer/interactive-unreal-plugin/wiki/Troubleshooting-guide)

**Known issues**   
A list of known issues with the SDK and Interactive Studio.   
[Troubleshooting guide](https://github.com/mixer/interactive-unreal-plugin/wiki/Known-Issues)

**API Reference**   
* [IMixerInteractivityModule](https://github.com/mixer/interactive-unreal-plugin/wiki/IMixerInteractivityModule) - The primary class you will be interacting with. It has methods for connecting to the service and receiving input from the audience.
* [EMixerInteractivityState](https://github.com/mixer/interactive-unreal-plugin/wiki/EMixerInteractivityState) - An enumeration for the logged in state of the player.
* [EMixerLoginState](https://github.com/mixer/interactive-unreal-plugin/wiki/EMixerLoginState) - An enumeration for the logged in state of the player.
* [FMixerButtonDescription](https://github.com/mixer/interactive-unreal-plugin/wiki/FMixerButtonDescription) - Represents the Studio-configured properties of a button that are immutable during an interactive session.
* [FMixerButtonEventDetails](https://github.com/mixer/interactive-unreal-plugin/wiki/FMixerButtonEventDetails) - Additional information about a button event.
* [FMixerButtonState](https://github.com/mixer/interactive-unreal-plugin/wiki/FMixerButtonState) - Represents the properties of a button that may change during an interactive session in response to remote user and/or title interaction.
* [FMixerLocalUser](https://github.com/mixer/interactive-unreal-plugin/wiki/FMixerLocalUser) - Represents a user on the local device who is logged in to Mixer and potentially operating an interactive session.
* [FMixerRemoteUser](https://github.com/mixer/interactive-unreal-plugin/wiki/FMixerRemoteUser) - Represents a remote user participating in a Mixer interactive session.
* [FMixerStickDescription](https://github.com/mixer/interactive-unreal-plugin/wiki/FMixerStickDescription) - Represents the Studio-configured properties of a joystick that are immutable during an interactive session.
* [FMixerStickState](https://github.com/mixer/interactive-unreal-plugin/wiki/FMixerStickState) - Represents the properties of a joystick that may change during an interactive session in response to remote user and/or title interaction.
* [FMixerUser](https://github.com/mixer/interactive-unreal-plugin/wiki/FMixerUser) - Base type for all Mixer users.
