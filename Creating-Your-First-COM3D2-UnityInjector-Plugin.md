## Foreword
* This tutorial will be shown using Microsoft Visual Studio Community 2019 as the IDE
* The plugin is written for COM3D2 1.32.1 + Sybaris 2.1
* It is assumed that you have already set up your game to load plugins

## Creating the Plugin
### Prepping Visual Studio

1. In Visual Studio create a new project

2. Filter templates by C#

3. Select **Class Library (.Net Framework)** as the project template  
    ![Select "Class library in Visual Studio 2019"](https://i.imgur.com/Q2yGBin.png)

4. Choose a project name.  I recommend following naming conventions of other plugins: (`COM3D2.<Plugin_Name>.Plugin`)  
    For purpose of this tutorial I will be naming my plugin `COM3D2.GitHubTutorial.Plugin`.  
    **IMPORTANT:** Make sure you set Framework version to .NET Framework 3.5.

5. Navigate to the solution explorer and rename the `Class1.cs` file to `<Plugin Name>.cs`
    ![Rename Class1.cs to a more descriptive name](https://i.imgur.com/cd2C3ww.png)

6. Add COM3D2 related references to your project.  I recommend creating a `lib` folder in your project directory for an easy place to store them.  
    Grab the following `.dll`s from inside your COM3D2 folder and add them to your project.  
    ![Get at least Assembly-CSharp.dll, UnityEngine.dll and UnityInjector.dll. You can add more DLLs as needed later.](https://i.imgur.com/S8TRkFA.png)  
    Most DLLs you want can be found in `COM3D2x64_Data\Managed` or `Sybaris` folders.

7. Your Visual Studio should now be ready for you to start coding.

### Writing the Plugin

Replace the contents of your `.cs` files with the following template:

```csharp
using UnityEngine;
using UnityInjector;
using UnityInjector.Attributes;

// Namespace of your plugin. You can change it to match the name of your DLL.
namespace COM3D2.MyPluginName.Plugin 
{
    // Attributes allow you to specify the metadata of the plugin like name and version
    [PluginName("My Plugin Name")]
    [PluginVersion("1.0.0.0")]
    // The main plugin class where your code goes.
    public class MyPluginName : PluginBase
    {
    }
}
```

Notes about the code:

* UnityInjector plugins are classes that inherit from `PluginBase`. All plugin classes are automatically loaded by UnityInjector.
* `PluginBase` is Unity's `MonoBehaviour`, [which allows you to write Unity scripts](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html).
* `PluginName` and `PluginVersion` are added to the class which allow you specify display name and version of the plugin.
* You can also add `PluginFilter` attribute to prevent the plugin from running in other games other than COM3D2. In the attribute, specify the name of the game's EXE where you want to run the code on. **This is optional.**

For this tutorial, I will write a simple script that adds 1,000,000 funds whenever a key is pressed.

1. To listen for the key the Update() method from Unity will be used.  This method runs every frame so it will be perfect to add a key listener inside of it.  

```C#
private void Update()
{

}
```

2. Add the key listener. I will be using the <kbd>M</kbd> key to add money. You are free to pick whatever you want.  

```C#
private void Update()
{
    if (Input.GetKeyDown(KeyCode.M))
    {
    }
}
```

3. Finally, add the line which will give the player money.  

```C#
private void Update()
{
    if (Input.GetKeyDown(KeyCode.M))
    {
        GameMain.Instance.CharacterMgr.status.money = GameMain.Instance.CharacterMgr.status.money + 1000000;
    }
}
```

4. To ensure the script is working, I will add a debug line.  This way, the plugin will write to the console whenever money is added.

```C#
private void Update()
{
    if (Input.GetKeyDown(KeyCode.M))
    {
        GameMain.Instance.CharacterMgr.status.money = GameMain.Instance.CharacterMgr.status.money + 1000000;
        Debug.Log("Key pressed, adding money");
    }
}
```

5. Your script should look similar to the following:  
    ![Everything in previous steps combined into one](https://i.imgur.com/5KSC63Q.png)

### Building the Plugin

1. When you are satisfied with your script you will need to build it.

2. Set the solution configuration from Debug to **Release**  
    ![Build set to Release.](https://i.imgur.com/pFriMul.png)

3. Select **Build** then **Build Solution**  
    ![Build -> Build Solution in Visual Studio](https://i.imgur.com/7A179Rd.png)

4. If there are no errors you should be able to find your plugin in `LocationOfProject\bin\release`  
    There will be multiple `.dll` files make sure to grab the one named after your project.  In my case 
    `COM3D2.GitHubTutorial.Plugin.dll`

### Testing the Plugin

1. Take your plugin DLL and move it to the `COM3D2\Sybaris\UnityInjector` folder

2. Launch the game and take a look at the console towards the top of the console I can see my script has loaded  
    ![The plugin reported as loaded in UnityInjector console](https://i.imgur.com/fv2fTZJ.png)

4. I will now load a save and make note of my money.  
    ![Currently the game shows about 13M CR](https://i.imgur.com/eECuYQi.png)

5. Pressing <kbd>M</kbd> displays the debug in the console, yet the money has not updated.  
    ![Currently the game STILL shows about 13M CR](https://i.imgur.com/eECuYQi.png)

6. However, if I travel into the maid screen then back out to the office, the UI has a chance to update my CR balance  
    ![The money is updated once the main view is reloaded. Now shows about 14M CR.](https://i.imgur.com/9TnGpRl.png)

7. I now have an additional 1,000,000 CR.  The script has worked!  

## Closing

* The script written above is very simple yet it should help you ease your way into plugin writing for COM3D2
* It is highly recommended to examine other CM3D2/COM3D2 plugins to see what's possible
* You can use dnSpy to examine the game's assemblies (eg. Assembly-CSharp.dll) to examine what is going on under the hood with COM3D2's code.
* For more advanced information on writing UnityInjector plugins, check out the [guide on UmaiUmeUnion webpage](http://umaiumeunion.github.io/guides_unityinjector/03_writing_plugins).