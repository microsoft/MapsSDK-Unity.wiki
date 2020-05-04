## 1. Install required software
| [![Windows 10 Creators Update](Content/WindowsIcon.png)](https://www.microsoft.com/software-download/windows10) [Windows 10 FCU](https://www.microsoft.com/software-download/windows10)| [![Unity](Content/UnityIcon.png)](https://unity3d.com/get-unity/download) [Unity 3D 2019.latest](https://unity3d.com/get-unity/download)| [![Visual Studio 2017+](Content/VisualStudioIcon.png)](http://dev.windows.com/downloads) [Visual Studio 2017+](http://dev.windows.com/downloads)
| :--- | :--- | :--- |
| To develop apps for mixed reality headsets, you need the Windows 10 Fall Creators Update or newer | Check the [[Unity Support Matrix]] for a list of supported Unity versions | Visual Studio is used for code editing, deploying and building UWP app packages | The Emulators allow you test your app without the device in a simulated environment |

## 2. Create a Bing Maps key
A Bing Maps developer key is required to enable the mapping functionality of the SDK.

1. Sign-in to the [Bing Maps Dev Center](https://www.bingmapsportal.com/). 
    * For new accounts, follow the instructions at [Creating a Bing Maps Account](https://docs.microsoft.com/en-us/bingmaps/getting-started/bing-maps-dev-center-help/creating-a-bing-maps-account). 

2. Select **My keys** under **My Account**, and select the option to create a new key. 

3. Provide the following required information to create a key:
    * **Application name**: The name of the application.
    * **Key type**: _Basic_ or _Enterprise_. Key types are explained [here](https://www.microsoft.com/en-us/maps/create-a-bing-maps-key).
    * **Application type**: Select _Other Public Mobile App_.

4. Click the **Create** button. The new key displays in the list of available keys. This key will be used later when setting up the Unity project.

See the [[Understanding transactions]] page for more details about transaction accounting.

## 3. Setup a Unity project
### Option 1: Import the Unity asset package
Use the [Releases](https://github.com/Microsoft/MapsSDK-Unity/releases) page to download a Unity asset package for the SDK.

To import a package into Unity, from the editor go to the `Assets` -> `Import Package` -> `Custom Package...`

### Option 2: Clone the sample project
The [repo](https://github.com/Microsoft/MapsSDK-Unity) contains the full sample project which can be cloned or downloaded and then opened in Unity.

See the [Sample Project](https://github.com/Microsoft/MapsSDK-Unity/wiki/Sample-project) documentation for more details.

## 4. Create a map
After importing the SDK, to add a map to the scene...
1. Create a new GameObject.
2. Add a MapRenderer component to the GameObject: `Add component` -> `Scripts` -> `Microsoft.Maps.Unity` -> `MapRenderer`
3. In the MapRenderer component, provide the Bing Maps developer key.

For the sample scenes, a Bing Maps developer key will also need to be provided in the MapRenderer.

Once a valid key is provided, the map will render at runtime and in the editor as well. See [[Configuring the MapRenderer]] for more details.

## Updating the SDK
The sample project and the packages provided at the [Releases](https://github.com/Microsoft/MapsSDK-Unity/releases) page both use [NuGet for Unity](https://github.com/GlitchEnzo/NuGetForUnity) to import the SDK into a Unity project.

As newer versions of the SDK are released, you will have to use the NuGet for Unity plugin to update. There is no automatic update. 

To see if updates are available to the NuGet package...
1. In the Unity, go to `NuGet` -> `Manage NuGet Packages`
2. Open the `Updates` tab.
3. Any available updates to the Microsoft.Maps.Unity NuGet package will be shown here.

**Important note for SDK versions after 0.7.0**: These versions of the SDK rely on native plugins. If a MapRednerer has been previously loaded in the editor, the NuGet update will fail since the native plugin files cannot be modified as they are in-use. If this happens, open a scene with out a MapRenderer in Unity and then close Unity and reopen. Since Unity will launch to the scene without a MapRenderer, no native plugins will be loaded, and the NuGet update will proceed without issue.

See the [Changelog](https://github.com/Microsoft/MapsSDK-Unity/blob/master/CHANGELOG.md) for more details about features and bug fixes available in specific versions of the NuGet package.