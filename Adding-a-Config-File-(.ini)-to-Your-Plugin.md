### WIP
## Foreword
* This tutorial will be shown using Microsoft Visual Studio Community 2019 as the IDE
* The plugin is written for COM3D2 1.32.1 + Sybaris 2.1
* It is assumed that you have already set up your game to load plugins
* This tutorial will be building off of the guide [Creating Your First COM3D2 UnityInjector Plugin](https://github.com/denikson/COM3D2_Plugin_Wiki/wiki/Creating-Your-First-COM3D2-UnityInjector-Plugin)
## Adding the Config File
### Prepping the Plugin
1. Pull up the code from the previous [tutorial](https://github.com/denikson/COM3D2_Plugin_Wiki/wiki/Creating-Your-First-COM3D2-UnityInjector-Plugin)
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
* Let's change this plugin so the user can decide how much money to add, instead of a fixed 1000000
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
4. Add a variable for the default money amount, and a variable for the value that will hold the value loaded from the config.  I will name mine ```DEFAULT_CR``` and ```CR```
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
### Designing the config