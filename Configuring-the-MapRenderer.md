## Credentials

A valid Bing Maps Key is required for the `MapRenderer` to stream and render data.

See [[Getting started]] for information on how to sign-up for a key.

<img src="Content/MapRenderer-APISettings.png" width="500">

Once a valid key has been provided, the map will render in the editor as well, unless the `Show Map Data in Editor` option has been disabled.

## Location and zoom level

The view of the map can be configured in the Location foldout.

<img src="Content/MapRenderer-Location.png" width="500">

The `Center` is the geolocation where the map is currently focused, represented as a latitude and longitude in degrees. 

The `ZoomLevel` is the area of the map that is visible. Lower zoom levels correspond to zooming out, higher zoom levels correspond to zooming in.

The map uses a web Mercator projection.

## Map layout

The shape, dimension and collider type of the map can be configured in the layout section.

<img src="Content/MapRenderer-Layout.png" width="500">

The shape of the map can be a block or a cylinder. The default is block.

| <img src="Content/MapRenderer-Block.png" width="400"> | <img src="Content/MapRenderer-Cylinder.png" width="400"> |
| ----- | -------- |
| Block | Cylinder |

Dimensions are specified in local space. For convenience, the sizes scaled to Unity's world space are displayed in the editor as well.

![MapRenderer-Dimensions](Content/MapRenderer-Dimensions.png)

The map collider can be modified by `MapColliderType`.

* **No Collider**: No map collider.
* **Base Only**: Collider covering the base of the map.
* **Full Extents**: Collider covering the full extents of the map.

| <img src="Content/MapCollider-NoCollider.png" width="400"> | <img src="Content/MapCollider-BaseOnly.png" width="400"> | <img src="Content/MapCollider-FullExtents.png" width="400"> |
|-------------|-----------|--------------|
| No collider | Base Only | Full Extents |

### _A note on performance_

Larger map dimensions will require more data to be downloaded and rendered. This will affect the overall performance of the app. It is recommended to stay with the default settings or smaller, or only increase the map dimensions on devices that are capable. Regardless, the map dimensions are clamped to a maximum size.

## Render settings

The visuals of the map can be configured in the render settings.

<img src="Content/MapRenderer-Render.png" width="600">

Like a `MeshRenderer`, the `MapRenderer` can be configured to cast and/or receive shadows.

The side of the map, referred to as the clipping volume wall, will be visible by default. If this visual is not necessary for your scenario, it can be disabled to prevent the additional rendering overhead.

The color of the map edge can also be customized in the render settings.

| <img src="Content/MapRenderer-RenderSettings-1.png" width="400"> | <img src="Content/MapRenderer-RenderSettings-2.png" width="400"> |
|---- |---- |
| Shadows and clipping volume wall enabled | Shadows and clipping volume wall disabled. |

### Map Terrain Type

The type of terrain rendered by the map can be modified with the `MapTerrainType`.

* **Default**: The map terrain consists of either elevation data or high resolution 3D models.
* **Elevated**: The map terrain consists only of elevation data. No high resolution 3D models are used.
* **Flat**: Both elevation and high resolution 3D models are disabled. The map terrain surface will be flat.

| <img src="Content/MapTerrainType-Default.png" width="512"> | <img src="Content/MapTerrainType-Elevated.png" width="512"> | <img src="Content/MapTerrainType-Flat.png" width="512"> |
|---- |---- |---- |
| Default | Elevated | Flat |

If the scenario does not require the higher resolution data, disabling it can improve performance. Likewise, the `Flat` type requires the least amount of performance overhead.

### Custom materials and shaders

It is possible to replace the material used for either the terrain or the clipping volume wall.

When doing this, it is recommended to make a copy of the base shaders, which are imported as part of the NuGet package under _lib\unity\map\Resources_. Use the copies made of these shaders as the starting point for new materials.

For reference, shaders are checked into the repo [here](https://github.com/Microsoft/MapsSDK-Unity/tree/master/SupportingScripts/Shaders).

Importantly, the `ENABLE_ELEVATION_TEXTURE` keyword used by the shaders will need to be maintained. Certain draw calls for the terrain require an elevation texture while others do not.

## DefaultTextureTileLayer

 A [TextureTileLayer](Customizing-map-textures) specifies which texture source to use for map tiles. The MapRenderer will automatically be instantiated with the DefaultTextureTileLayer.

<img src="Content/MapRenderer-DefaultTextureTileLayer.png" width="500">

The DefaultTextureTileLayer specifically uses Bing Maps imagery and can be configured to use different styles and variations of this imagery. The default setting is to use aerial imagery.

| <img src="Content/TextureTileLayer-Aerial-RoadsAndLabels.png" width="512"> | <img src="Content/TextureTileLayer-Symbolic-Light.png" width="512"> | <img src="Content/TextureTileLayer-Symbolic-Dark.png" width="512"> |
|---- |---- |---- |
| Aerial, Roads & Labels | Symbolic Light | Symbolic Dark |

## Quality settings

The quality, i.e. the level of detail, rendered by the map for a given zoom level can be modified in the quality settings. Similarly, the maximum size reserved for caching data can be configured here as well.

<img src="Content/MapRenderer-QualitySettings.png" width="500">

It is important to note that the level of detail offset can have a large impact on performance. The trade-off being higher quality will come with a higher performance impact where the cache size will grow more quickly. Lowering the quality may be beneficial on devices that are performance constrained.
