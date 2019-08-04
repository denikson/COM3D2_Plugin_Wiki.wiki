what even is formatting

## Foreword
* This tutorial will be shown using Microsoft Visual Studio Community 2019 as the IDE
* The plugin is written for COM3D2 1.32.1 + Sybaris 2.1
* It is assumed that you have already set up your game to load plugins
## Creating the Plugin
### Prepping Visual Studio
1. In Visual Studio create a new project
2. Filter templates by C#
3. Select **Class Library (.Net Framework)** as the project template
<p align="center">
  <img src="https://i.imgur.com/Q2yGBin.png">
</p>
4. Choose a project name.  I recommend following naming conventions of other plugins: (COM3D2._script name_.Plugin)<br/>For purpose of this tutorial I will be naming my plugin _COM3D2.GitHubTutorial.Plugin_
5. Navigate to the solution explorer and rename the .cs file to _Name of your project_.Plugin
<p align="center">
  <img src="https://i.imgur.com/cd2C3ww.png">
</p>
6. Add COM3D2 related references to your project.  I recommend creating a _References_ folder in your project directory for an easy place to store them.<br/>Grab the following .dlls from inside your COM3D2 folder and add them to your project.<br/>
<p align="center">
  <img width="500" src="https://i.imgur.com/S8TRkFA.png">
</p>
7. Your Visual Studio should now be ready for you to start coding.
### Writing the Plugin
1. I will start by adding references to COM3D2.  For the purpose of this tutorial the following references will be enough: <br/>
<p align="center">
  <img width="500" src="https://i.imgur.com/z2ex6Gc.png">
</p>
2. Add some information to the script, like the name and version number <br/>
<p align="center">
  <img width="500" src="https://i.imgur.com/jQClngz.png">
</p>
3. This step is black magic that I don't understand, yet it is important (gonna need some clarification here) <br/>
<p align="center">
  <img width="500" src="https://i.imgur.com/mP3BWg2.png">
</p>
4. For this tutorial, I will write a simple script that adds 1,000,000 funds whenever a key is pressed
5. To listen for the key the Update() method from Unity will be used.  This method runs every frame so it will be perfect to add a key listener inside of it.<br/>
```C#
private void Update()
{

}
```
6. Add the key listener. I will be using the **M** key to add money. You are free to pick whatever you want.
```C#
private void Update()
{
    if (Input.GetKeyDown(KeyCode.M))
    {
    }
}
```
7. Finally, add the line which will give the player money.
```C#
private void Update()
{
    if (Input.GetKeyDown(KeyCode.M))
    {
        GameMain.Instance.CharacterMgr.status.money = GameMain.Instance.CharacterMgr.status.money + 1000000;
    }
}
```
8. To ensure the script is working, I will add a debug line.  This way, the plugin will write to the console whenever money is added.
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
9. Your script should look similar to the following: <br/>
<p align="center">
  <img width="650" src="https://i.imgur.com/5KSC63Q.png">
</p>
### Building the Plugin
1. When you are satisfied with your script you will need to build it.
2. Set the solution configuration from Debug to **Release** <br/>
<p align="center">
  <img width="300" src="https://i.imgur.com/pFriMul.png">
</p>
3. Select **Build** then **Build Solution** <br/>
<p align="center">
  <img width="300" src="https://i.imgur.com/7A179Rd.png">
</p>
4. If there are no errors you should be able to find your plugin in _LocationOfProject\bin\release_ <br/>
There will be multiple .dll files make sure to grab the one named after your project.  In my case _COM3D2.GitHubTutorial.Plugin.dll_
### Testing the Plugin
1. Take your plugin.dll and move it to the COM3D2\Sybaris\UnityInjector folder
2. Launch the game and take a look at the console towards the top of the console I can see my script has loaded <br/>
<p align="center">
  <img width="850"src="https://i.imgur.com/fv2fTZJ.png">
</p>
4. I will now load a save and make note of my money. <br/>
<p align="center">
  <img width="500" src="https://i.imgur.com/IEPaIvG.jpg">
</p>
5. Pressing M displays the debug in the console, yet the money has not updated. <br/>
<p align="center">
  <img width="300" src="https://i.imgur.com/eECuYQi.png">
</p>
6. However, if I travel into the maid screen then back out to the office, the UI has a chance to update my CR balance <br/>
<p align="center">
  <img width="300" src="https://i.imgur.com/9TnGpRl.png">
</p>
7. I now have an additional 1,000,000 CR.  The script has worked!<br/>
## Closing
* The script written above is very simple yet it should help you ease your way into plugin writing for COM3D2
* It is highly recommended to examine other CM3D2/COM3D2 plugins to see what's possible
* You can use dnSpy to examine the game's assemblies (eg. Assembly-CSharp.dll) to examine what is going on under the hood with COM3D2's code.