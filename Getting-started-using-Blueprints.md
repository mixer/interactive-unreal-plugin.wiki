These instructions are written assuming you are [building the Unreal Engine from source](https://www.unrealengine.com/ue4-on-github). If you aren't, don't worry, start with the steps at [[Working with a pre-built version of Unreal Engine]] and then pick up these instructions at [[Create an interactive project|getting-started-using-blueprints#create-an-interactive-project]].

### Build the plugin

1. Enlist in this repo.
2. Go to your enlistment copy the root folder (interactive-unreal-plugin) into \Engine\Plugins\Runtime\.
3. Go to the root of your Unreal enlistment and run the script: GenerateProjectFiles.bat. This will add the Mixer plugin to the Unreal solution.
4. Open the UE4.sln and press F5 to build the Mixer plugin and run the Unreal Editor.

### Create an interactive project

1. Go to Interactive Studio (https://mixer.com/i/studio).
2. Create a new project and name it "HelloWorld". Then click **Save**.

![](https://github.com/mixer/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-create-new-project.png)

3. Click the **Build** tab at the top of the **Interactive Studio Editor** as shown in the screenshot below:

![](https://github.com/mixer/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-click-build-tab.png)

4. Add a new control. Make sure the control type is set to button (this is the default). Name the button "giveHealth". This is the string is referenced in your Unreal Blueprints or game code.
5. Enter "Give Health" as the text property for the button.

![](https://github.com/mixer/interactive-unity-plugin/raw/master/documentation/media/images/unreal-studio-givehealth.PNG)

6. Drop the button on the grid.
7. Click **Save**.

### Linking your interactive project to Unreal

1. In the Unreal Editor, go to **Edit** > **Plugins** to open the Project Settings window.
2. In the left pane, go to **Installed** > **Misc** and select **Mixer**. 
3. Check the **Enabled** checkbox, then click the **Restart now** button to restart the Unreal editor.

![](https://github.com/mixer/interactive-unity-plugin/raw/master/documentation/media/images/unreal-enable-plugin.PNG)

4. Open a web browser and go to [Mixer's Interactive Studio](https://mixer.com/lab/oauth) to create an OAuth client.
5. Click the **Create new client** button to create a new OAuth client.

![](https://github.com/mixer/interactive-unity-plugin/raw/master/documentation/media/images/unreal-studio-new-oauth.PNG)

6. Fill out the form with these values:
* Name: MyOAuthClient
* Website: http://www.mixer.com
* Hosts: *.mixer.com
7. Press **Create** to create the client.

![](https://github.com/mixer/interactive-unity-plugin/raw/master/documentation/media/images/unreal-studio-new-oauth-2.PNG)

8. Go back to the Unreal editor and go to **Edit** > **Project Settings...** to open the Project Settings window.
9. In the left pane, scroll down to the Plugins section and select **Mixer Interactivity**.
10. Copy the **Client ID** of the OAuth client we just created and paste it in the **Client ID** field.
11. Type **http://www.mixer.com** in **Redirect Uri** field.

![](https://github.com/mixer/interactive-unity-plugin/raw/master/documentation/media/images/unreal-studio-link-to-unreal.PNG)

11. Click the **Login** button.
12. Follow the instructions in the log in dialog to log in to Mixer.
13. Select your interactive project from the Game Name dropdown.
14. Select your Game Version Id from the dropdown.
15. Press the **Save local...** button. This will make Unreal's Blueprint system aware of the controls in your interactive project.

![](https://github.com/mixer/interactive-unity-plugin/raw/master/documentation/media/images/unreal-save-local.PNG)

### Logging in to Mixer

1. Create a new Blueprint. Select Actor as the type and name it "MixerBlueprint".
2. In the EventGraph, right-click and place a LoginSilently node from the Mixer category.
3. Connect the event trigger from the BeginPlay event to the input for Login Silently.
4. Right click on the canvas and add a Get Player Controller object. Connect the return value from the Get Player Controller object to the Player Controller property of the Login Silently object. This identifies the credentials that will be used to authenticate to Beam. This will be the player's Xbox Live token on platforms that support Xbox Live and the OAuth token for the Unreal Editor when using the Editor.
4. Connect the output of LoginSilently to a StartInteractivity node from the Mixer category.

![](https://github.com/mixer/interactive-unity-plugin/raw/master/documentation/media/images/unreal-login-blueprint.PNG)

5. Right click and search for the string "giveHealth". You will see the button you created in Interactive Studio.
6. Right click and search for the string "Print Text". Add a Print Text node to the canvas. Change the In Text property to "Health++".
7. Connect the Pressed output to the Print Text input.

![](https://github.com/mixer/interactive-unity-plugin/raw/master/documentation/media/images/unreal-give-health-blueprint.PNG)

8. Save and close the Blueprint editor.
9. Drag your Blueprint on to the scene.
10. Save and press Play in the Editor to test this out.
11. Press Shift + F1 to show the mouse cursor. Go to the browser and go to mixer.com/<your channel name> and you will see a "Give Health" button.
12. When you click the button, the text "Health++" print to the screen. 

## Additional common next steps
If you are shipping an Xbox One game, we encourage you to take the following steps.

### Share Codes
If you want to share a build of your game with others. For example, you want to give a demo of your Mixer integration to a publisher, we recommend using share codes. Learn how to use share codes [here](https://github.com/mixer/interactive-unreal-plugin/wiki/Using-Share-Codes)    

### Test streams
If you are shipping your game on Xbox One and want to test your Mixer integration without others seeing your game, you can use the test streams feature. To get access to Test Streams, send an email with to mixerdevinfo@microsoft.com with the following information:
* Your Xbox Live sandbox
* The mixer channel names of the accounts you will be broadcasting from

Once you have access, you can read more about the feature [here](https://watchbeam.zendesk.com/hc/en-us/articles/115005120666).

### Mixer and Xbox One
If you are shipping a game for Xbox One and doing Mixer, we strongly encourage you to read the [Mixer and Xbox Live](https://github.com/mixer/interactive-unreal-plugin/wiki/Mixer-and-Xbox-Live) article. It covers common questions developers run into when trying to develop Mixer integration for an Xbox One game.
