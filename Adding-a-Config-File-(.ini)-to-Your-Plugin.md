### WIP
## Foreword
* This tutorial will be shown using Microsoft Visual Studio Community 2019 as the IDE
* The plugin is written for COM3D2 1.32.1 + Sybaris 2.1
* It is assumed that you have already set up your game to load plugins
* This tutorial will be building off of the guide [Creating Your First COM3D2 UnityInjector Plugin](https://github.com/denikson/COM3D2_Plugin_Wiki/wiki/Creating-Your-First-COM3D2-UnityInjector-Plugin)
## Adding the Config File
### Prepping the Plugin
1. Pull up the code from the previous [tutorial](https://github.com/denikson/COM3D2_Plugin_Wiki/wiki/Creating-Your-First-COM3D2-UnityInjector-Plugin).
```csharp
using UnityEngine;
using UnityInjector;
using UnityInjector.Attributes;

namespace COM3D2.GitHubTutorial.Plugin
{
    [PluginName("GitHubTutorial"),
    PluginVersion("1.0.0.0")]

    public class GitHubTutorial : PluginBase
    {
        private void Update()
        {
            if (Input.GetKeyDown(KeyCode.M))
            {
                GameMain.Instance.CharacterMgr.status.money = GameMain.Instance.CharacterMgr.status.money + 1000000;
                Debug.Log("Key pressed, adding money");
            }
        }
    }
}
```
* Let's change this plugin so the user can decide how much money to add, instead of a fixed 1000000.
2. Start by adding reference to ```ExIni.dll``` by adding ```using ExIni;``` to the top of your script
3. Add the ```Awake()``` method to the plugin
```csharp
using UnityEngine;
using UnityInjector;
using UnityInjector.Attributes;
using ExIni;

namespace COM3D2.GitHubTutorial.Plugin
{
    [PluginName("GitHubTutorial"),
    PluginVersion("1.0.0.0")]

    public class GitHubTutorial : PluginBase
    {
        private void Awake()
        {

        }

        private void Update()
        {
            if (Input.GetKeyDown(KeyCode.M))
            {
                GameMain.Instance.CharacterMgr.status.money = GameMain.Instance.CharacterMgr.status.money + 1000000;
                Debug.Log("Key pressed, adding money");
            }
        }
    }
}
```
* The ```Awake()``` method is called once the script is loaded, so it's a good place to load variables from the config
4. Add a variable for the default money amount, and a variable for the value that will hold the value loaded from the config.  I will name mine ```DEFAULT_CR``` and ```CR```.
```csharp
using UnityEngine;
using UnityInjector;
using UnityInjector.Attributes;
using ExIni;

namespace COM3D2.GitHubTutorial.Plugin
{
    [PluginName("GitHubTutorial"),
    PluginVersion("1.0.0.0")]

    public class GitHubTutorial : PluginBase
    {
        private const long DEFAULT_CR = 1000000;
        private long CR;

        private void Awake()
        {

        }

        private void Update()
        {
            if (Input.GetKeyDown(KeyCode.M))
            {
                GameMain.Instance.CharacterMgr.status.money = GameMain.Instance.CharacterMgr.status.money + 1000000;
                Debug.Log("Key pressed, adding money");
            }
        }
    }
}
```
5. The plugin is prepped to load values from the config.
### Designing the config (.ini)
* Before we start referencing parts of the INI file in the plugin, it's a good idea to have the file made.
* The INI file will go inside of the ```Unity Injector\Config``` folder.
* The INI will have the following naming convention ```<PluginName>.ini``` where ```<PluginName>``` is the name of the plugin class.  
1. Based on the above, for my example I will create a file called ```GitHubTutorial.ini``` in the ```Unity Injector\Config``` directory.
2. Inside the INI file we can create sections using brackets ```[]```.  I will create a section called ```[Settings]```.  Under each section you can place properties.  I will place a property called ```CR_Amount``` and set it equal to 5000000.
```
[Settings]
CR_Amount=5000000
```
3. It is also a good idea to give the user information on what each property does.  You can do this using semicolons ```;```.
```
[Settings]
;How much money to add with each button press
CR_Amount=5000000
```
4. Save the INI file
### Loading Values
* To load the values from the config file, I will design a ```LoadConfig()``` method.
1. Start by creating a shell for the method:
```csharp
private void LoadConfig()
{

}
```
2. Add an IniKey which will summon a small computer fairy who will navigate through your hard drive and eventually find the appropriate INI file.  It will gather the data from the file and bring it back to the plugin so it can function correctly.  (I don't know how to explain this please help)
```csharp
private void LoadConfig()
{
    IniKey key = Preferences["Settings"]["CR_Amount"];
}
```
3. Finally I will add some error checking so the script will not fail if the INI cannot be read.
```csharp
private void LoadConfig()
{
    IniKey key = Preferences["Settings"]["CR_Amount"];
    
    if(string.IsNullOrEmpty(key.Value) || !long.TryParse(key.Value, out CR))
    {
       CR = DEFAULT_CR;
        key.Value = DEFAULT_CR.ToString();
        SaveConfig();
    }
}
```
* This check will create the config file with using default value in the event it cannot be loaded.
4. The plugin should now look similar to the following:
```csharp
using UnityEngine;
using UnityInjector;
using UnityInjector.Attributes;
using ExIni;

namespace COM3D2.GitHubTutorial.Plugin
{
    [PluginName("GitHubTutorial"),
    PluginVersion("1.0.0.0")]

    public class GitHubTutorial : PluginBase
    {
        private const long DEFAULT_CR = 1000000;
        private long CR;

        private void LoadConfig()
        {
            IniKey key = Preferences["Settings"]["CR_Amount"];
    
            if(string.IsNullOrEmpty(key.Value) || !long.TryParse(key.Value, out CR))
            {
                CR = DEFAULT_CR;
                key.Value = DEFAULT_CR.ToString();
                SaveConfig();
            }
        }

        private void Awake()
        {

        }

        private void Update()
        {
            if (Input.GetKeyDown(KeyCode.M))
            {
                GameMain.Instance.CharacterMgr.status.money = GameMain.Instance.CharacterMgr.status.money + 1000000;
                Debug.Log("Key pressed, adding money");
            }
        }
    }
}
```
5. Make sure to add reference to the ```LoadConfig()``` method inside of the ```Awake()``` method.
```csharp
private void Awake()
{
    LoadConfig();
}
```
6. Lastly, make sure to change the ```1000000``` money to the value being loaded from the INI.  In my case I will change it to ```CR```:
```csharp
GameMain.Instance.CharacterMgr.status.money = GameMain.Instance.CharacterMgr.status.money + CR;
```
7. Build the plugin and place it so it can be loaded into COM3D2.