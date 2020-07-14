## 1. Install required software

| [![Windows 10 Creators Update](Content/WindowsIcon.png)](https://www.microsoft.com/software-download/windows10) [Windows 10 FCU](https://www.microsoft.com/software-download/windows10)| [![Unity](Content/UnityIcon.png)](https://unity3d.com/get-unity/download) [Unity 2019.3+](https://unity3d.com/get-unity/download)| [![Visual Studio 2017+](Content/VisualStudioIcon.png)](http://dev.windows.com/downloads) [Visual Studio 2017+](http://dev.windows.com/downloads)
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

For more information about how developer key usage is accounted, see [Understanding Bing Maps Transactions](https://docs.microsoft.com/en-us/bingmaps/getting-started/bing-maps-dev-center-help/understanding-bing-maps-transactions).

## 3. Setup a Unity project

### Option 1: Clone the sample project

This [repo](https://github.com/Microsoft/MapsSDK-Unity) contains a sample project which can be cloned or downloaded and then opened in Unity.
The sample project includes the latest version of the SDK, a recent snapshot of MRTK, and a collection of sample scenes.

This is a useful template for new projects because the setup and configuration is already complete.

See the [Sample Project](https://github.com/Microsoft/MapsSDK-Unity/wiki/Sample-project) documentation for more details.

### Option 2: Start from scratch

In some cases, like integrating the SDK into an existing Unity project, it is preferred to install the SDK directly rather than starting from the pre-configured sample project.

The steps below describe how to configure the Unity Package Manager in order to install the SDK.

1. Open the file `Packages/manifest.json` located in the Unity project folder.

   Append the `scopedRegistries` section below:

    ``` json
    {
      "scopedRegistries": [
        {
          "name": "Maps SDK for Unity",
          "url": "https://unity.virtualearth.net/npm/registry/",
          "scopes": [
            "com.microsoft.maps"
          ]
        }
      ],
      "dependencies": {
        "existing dependencies"
      }
    ```
  
2. Open an existing Unity project or create a new project.

3. After the project options, go to go to `Window -> Package Manager` and configure as follows...
    * Ensure `All Packages` option is selected.
    * Open the `Advanced` menu and enable `Show Preview Packages`.
    * Finally, click the `Refresh` button at the bottom of the package list.

    The `Maps SDK for Unity` option should now be shown in the list of packages. 

    ![](Content/GettingStarted-PackageManager.png)

4. `Install` the Maps SDK package to complete the setup.

## 4. Create a map

After installing the SDK, to add a map to the scene:

1. Create a new GameObject.
2. Add a MapRenderer component to the GameObject: `Add component` -> `Scripts` -> `Microsoft.Maps.Unity` -> `MapRenderer`
3. In the MapSession component, provide the developer key. This component is automatically added.

For the sample scenes, a Bing Maps developer key will also need to be provided in the corresponding MapSession components.

Once a valid key is provided, the map will render at runtime and in the editor as well. See [[Configuring the MapRenderer]] for more details.

## Updating the SDK

When new versions of the SDK are published, they will be shown in Package Manager.

To be notified when new versions are available, watch for updates to the the [Changelog](https://github.com/Microsoft/MapsSDK-Unity/blob/master/CHANGELOG.md).

## Migrating to 0.9.0+

Versions before the release of 0.9.0 were provided as a NuGet package and used a NuGet plugin for Unity to manage installation
and updates of the SDK.

As of version 0.9.0, the SDK is available as a Unity package which can be installed and updated from within the editor using the Package Manager window.

To migrate from an older version of the SDK to 0.9.0 or newer, follow the steps below.

### 1. NuGet -> UPM

To migrate from the NuGet package to the NPM package:

1. Remove the Microsoft.Maps.Unity NuGet package.
    * `Nuget -> Manage Nuget Packages`
    * Go to `Installed` tab
    * Uninstall `Microsoft.Maps.Unity`
2. If no other NuGet packages are being used in the project, the NuGet plugin can be removed by deleting the following:
    * `Assets\Nuget` directory
    * `Assets\Nuget.config`
    * `Assets\Packages` directory
    * `Assets\Packages.config`
3. Next, [follow the steps here](Getting-started#option-2-start-from-scratch) to install the latest version of the SDK via the Package Manager.

### 2. Fixing script errors due to GUID changes

Version 0.9.0 introduced various breaking changes due to moving components from the DLL to scripts.

An editor extension has been provided to automate the process of upgrading the GUIDs.

![](Content/GettingStarted-UpgradeComponentGUIDs.png)

In the editor, go to `Assets -> Maps SDK for Unity -> Upgrade Component GUIDs`

Other breaking changes to APIs are not automated. If more information is required to resolve other errors in the scripts,
refer to the [Changelog](https://github.com/microsoft/MapsSDK-Unity/blob/master/CHANGELOG.md) for description of APIs that were modified.
