## Setup

The sample project is included in the [repo](https://github.com/Microsoft/MapsSDK-Unity), which can be cloned or downloaded, then opened in Unity.

[Sign up for a Bing maps developer key](https://github.com/microsoft/MapsSDK-Unity/wiki/Getting-started#2-create-a-bing-maps-key) to enable the mapping functionality in the sample scenes.

## Unity configuration

* The sample project uses Unity **2019.4**.
* The API compatibility level is set to **.NET Standard 2.0**.
* For mixed-reality devices, the stereo rendering mode is set to **Single Pass Instanced** on supported platforms.

## Example scenes

### 2DMapExample.unity

| <img src="Content/Symbolic-2DMapExample.png" width=300> | <img src="Content/Aerial-2DMapExample.png" width=300>  |
|---|---|

This scene demonstrates a basic use case of a flat interactable map. This scene is not intended for mixed-reality devices, but rather 2D screens, e.g. desktops, laptops, and phones. 

The map is pannable and zoomable via mouse or touch interactions. The search bar can be used to find cities and addresses. The style can be changed as well to show a symbolic imagery or aerial imagery. A traffic visualization layer can be toggled on and off.

### CityTourExample.unity

<img src="Content/ExampleScenes-CityTourExample.png" width=650>

This scene continually animates the map to various landmarks around Seattle to demonstrate how the map can dynamically stream 3D data.

The `MapScene` related APIs are used to chain the animations together.

### CustomElevationExample.unity

<img src="Content/ExampleScenes-CustomElevationExample.png" width=650>

This scene uses a custom `ElevationTileLayer` to display a higher resolution set of tiles for a specific area.

This scene also demonstrates how to use a custom shader for the terrain, which in this case integrates the rendering with Unity's standard shader.

### HudExample.unity

<img src="Content/ExampleScenes-HudExample.png" width=650>

Displays a "2D"/flat map using `TextureTileLayer`s to overlay weather radar imagery and using `MapScene` animations to change the location of the map.

The map is oriented to face the camera, i.e. stands up, so this is more similar to a 2D UI component that may be used in a heads-up display rather than as a 3D object in the scene.

### MapPinExample.unity

<img src="Content/ExampleScenes-MapPinExample.png" width=650>

This scene demonstrates how to use the `MapPin` system to pin `GameObjects` to the map. The `MapContourLineLayer` is used to emphasize elevation.

The MRTK input system is configured for panning, zooming, and rotating the map. For Windows Mixed Reality touch controllers, these actions are mapped to the right-hand controller.

### MapServiceExample.unity

<img src="Content/ExampleScenes-MapServiceExample.png" width=650>

Demonstrates how to use the `MapLocationFinder` to reverse geocode locations and display the results on a `MapRenderer`.

This scene uses MRTK's input system to interact with the `MapRenderer` via motion controllers or hand controls. As locations are selected on the MapRenderer via these sorts of input, the selected location is reverse geocoded and the resulting address is displayed via a `MapPin`.

### UnityARMapExample.unity

<img src="Content/ExampleScenes-UnityARMapExample.png" width=650>

Provides a basic AR table top scenario on mobile devices. Through the touch display the user can rotate and scale the map, go to various locations and change the shape of the map.

This scene is meant to be built to mobile devices (Android and iOS), follow the instructions within the scene for a successful build.

> Further information on working with mobile devices can be found on MRTK's guide [here](https://microsoft.github.io/MixedRealityToolkit-Unity/version/releases/2.2.0/Documentation/CrossPlatform/UsingARFoundation.html)

### WeatherCubeExample.unity

<img src="Content/ExampleScenes-WeatherCubeExample.png" width=650>

A scene intended for use with HoloLens/HoloLens 2.

Displays the Space Needle with pre-canned weather information.

MRTK's `BoundingBox` script is used to scale and rotate the map.

## Mixed Reality Toolkit

The project includes a drop of the Mixed Reality Toolkit to handle various tasks like controller tracking, rendering, and input management.

Custom profiles are provided that can route touch-controller input to map interactions like panning and zooming.

## TextMeshPro

TextMeshPro is used for `MapLabels` and various UI text.

TextMeshPro text rendering is very high quality. In mixed reality scenarios, where readability of text is sometimes challenging, TextMeshPro works quite well.
