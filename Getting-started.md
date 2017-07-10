## Getting Started

These instructions are written assuming you are (building the Unreal Engine from source)[https://www.unrealengine.com/ue4-on-github]. If you aren't, don't worry, the steps are almost the same so you can still use these instructions.

### Build the plugin

1. Enlist in this repo.
2. Go to your Unreal enlistment and navigate to \Engine\Plugins\Runtime\.
3. Create a folder called **Mixer**.
4. Go to your enlistment from step 1. Copy everything and paste it in the **Mixer** folder you created in the previous step.
5. Go to the root of your Unreal enlistment and run the script: GenerateProjectFiles.bat. This will add the Mixer plugin to the Unreal solution.
6. Open the UE4.sln and press F5 to build the Mixer plugin and run the Unreal Editor.

### Linking your Unreal game to Mixer

1. In the Unreal Editor, go to **Edit** > **Plugins** to open the Project Settings window.
2. In the left pane, go to **Installed** > **Misc** and select **Mixer**. Check the **Enabled** checkbox and restart the Unreal editor.
3. Open a web browser and go to [Mixer's Interactive Studio](https://mixer.com/lab/oauth) to create an OAuth client.
4. Click the **Create new client** button to create a new OAuth client.
5. Fill out the form with these values:
* Name: MyOAuthClient
* Website: http://mixer.com
* Hosts: *.mixer.com
6. Press **Create** to create the client.
7. Go back to the Unreal editor and go to **Edit** > **Project Settings...** to open the Project Settings window.
8. In the left pane, scroll down to the Plugins section and select **Mixer Interactivity**.
9. Copy the **Client ID** of the OAuth client we just created and paste it in the **Client ID** field.
10. Copy the value for **Hosts** for the OAuth client and paste it in the **Redirect Uri** field.
10. 