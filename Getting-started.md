## Getting Started

These instructions are written assuming you are (building the Unreal Engine from source)[https://www.unrealengine.com/ue4-on-github]. If you aren't, don't worry, the steps are almost the same so you can still use these instructions.

### Build the plugin

1. Enlist in this repo.
2. Go to your Unreal enlistment and navigate to \Engine\Plugins\Runtime\.
3. Create a folder called **Mixer**.
4. Go to your enlistment from step 1. Copy everything and paste it in the **Mixer** folder you created in the previous step.
5. Go to the root of your Unreal enlistment and run the script: GenerateProjectFiles.bat. This will add the Mixer plugin to the Unreal solution.
6. Open the UE4.sln and press F5 to build the Mixer plugin and run the Unreal Editor.

### Enable the plugin

1. In the Unreal Editor, go to **Edit** > **Project Settings...** to open the Project Settings window.
2. In the left pane, scroll down to the Plugins section and select **Mixer Interactivity**.

