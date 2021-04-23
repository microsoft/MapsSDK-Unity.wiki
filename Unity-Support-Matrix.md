The Maps SDK is targeted towards Unity's Standalone and UWP platforms.

Problems using the Maps SDK which relate to specific configurations and versions of Unity can be filed on the [Issues](https://github.com/Microsoft/MapsSDK-Unity/issues) page.

Use the [Unity Hub](https://unity3d.com/get-unity/download) to install the latest Unity editor versions for a specific release.

### Support matrix
| Unity Version   | Standalone Windows     | UWP             | Android             | iOS             |
| --------------- | --------------- | --------------- | --------------- | --------------- |
| 2017 and lower | :x: | :x: | :x: | :x: |
| 2018.4 LTS | ✅ | :warning: | ✅ | ✅ |
| 2019.4 LTS  | ✅ | ✅ | ✅ | ✅ |
| 2020.3 LTS  | ✅ | ✅ | ✅ | ✅ |

:warning:**The .NET Scripting backend on UWP is not supported.** This option is only available in 2018 and was removed in later Unity versions. (IL2CPP is supported.)


### Managed Code Stripping
Unity removes unused code during builds to decrease code size and improve build times through a process called [managed code stripping](https://docs.unity3d.com/Manual/ManagedCodeStripping.html).

Various code stripping levels can be used specified in the Player Settings.

When using this SDK, the recommendation is to use a managed stripping level of  **Medium** or lower.
