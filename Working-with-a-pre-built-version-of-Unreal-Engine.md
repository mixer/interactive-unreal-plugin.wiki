If you're not building UE4 from scratch but you'd like to build your own version of the Mixer Interactivity plugin then you can follow the instructions below.  This replaces the 'Build the Plugin' step from the [Getting Started (Blueprints)](https://github.com/mixer/interactive-unreal-plugin/wiki/Getting-started-using-Blueprints#build-the-plugin) or [Getting Started (C++)](https://github.com/mixer/interactive-unreal-plugin/wiki/Getting-started-using-C-Plus-Plus#build-the-plugin) pages:

### Build the plugin

1. Enlist in this repo.
2. Open a command prompt to the directory where UE4 is installed.
3. Execute the following command, replacing the variables in {} as appropriate for your environment:

    Build\BatchFiles\RunUAT.bat BuildPlugin -Plugin="{Path to your clone of this repository}\Mixer.uplugin" -Package="{Output directory of your choice}" -Rocket

4. Copy the contents of the output directory in step 3 to Engine\Plugins\Runtime\Mixer in your UE4 install directory.

Alternatively, for supported UE4 versions you can use pre-built plugin binaries from the [Releases page](https://github.com/mixer/interactive-unreal-plugin/releases).  After downloading a release, unzip it and copy the contents to Engine\Plugins\Runtime\Mixer in your UE4 install directory.