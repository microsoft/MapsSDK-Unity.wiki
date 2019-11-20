The content of the map is spatially organized into Mercator tiles.

| <img src="https://docs.microsoft.com/en-us/bingmaps/articles/media/209e5af1-34c1-45f6-ba24-41df3e1a1b10.jpg" width="400"/> |
| :---: |
| [_Bing Maps tile system_](https://docs.microsoft.com/en-us/bingmaps/articles/bing-maps-tile-system) |

The content used to render the map, including the textures, are also spatially divided into these Mercator tiles. 

The texture source used to render the map can be configured via the [TextureTileLayer](Microsoft.Maps.Unity#TextureTileLayer) system. The map calls into a layer to request the textures relevant for the given view. The layer is responsible for requesting and providing texture data on a per-tile basis. 

A default implementation is provided by the [DefaultTextureTileLayer](Microsoft.Maps.Unity#DefaultTextureTileLayer) which uses Bing Maps imagery. More details about the default layer are provided [here](Configuring-the-MapRenderer#defaulttexturetilelayer).

## Stacking layers
Moreover, TextureTileLayers can be stacked. This allows for different texture sources to be overlaid on top of one another, e.g. a transparent weather texture can be overlaid on-top of the DefaultTextureTileLayer's base imagery.

<img src="Content/TextureTileLayerList.png"/>

As shown above, the order of the layers can be configured through the MapRenderer's Editor UI. Layers can be dragged up or down the list to rearrange the priority.

Below the weather texture source is overlaid on the base map imagery.

<img src="Content/HttpTextureTileLayer-Weather.png" width="400"/>

Up to 4 texture tile layers can be applied  to the map.

Transparency is represented in the alpha channel of the texture and assumed to not to be premultiplied into the color channels.

## HttpTextureTileLayer
A common scenario is to request textures from a remote server. The [HttpTextureTileLayer](Microsoft.Maps.Unity#httptexturetilelayer) provided as part of the SDK makes this simpler.

Tiled data sources are typically requested by a standardized X, Y and zoom level format.

To use the HttpTextureTileLayer, specify a URL with the **these** placeholders:

> http[]()://www.\<web service name\>.com/{**x**}/{**y**}/{**zoomlevel**}

<img src="Content/HttpTextureTileLayer.png"/>

## Implementing a custom TextureTileLayer
If a different data source is required or the HttpTextureTileLayer does not work with a specific tile format, a custom implementation can be created by extending from the TextureTileLayer.

In general, TextureTileLayers can be used to provide data from a variety of sources:
* Remote servers
* Local disk
* Textures generated procedurally

A TextureTileLayer implementation must provide a `GetTexture` method.

```C#
public class FooTextureTileLayer : TextureTileLayer
{
    public override async Task<TextureTile> GetTexture(TileId tileId, CancellationToken cancellationToken = default)
    {
        // Request, load, and/or process data asynchronously...

        // For PNG/JPG...
        return TextureTile.FromImageData(/*...*/);

        // For GPU consumable format (RGB24, RGBA32, etc...)
        return TextureTile.FromRawData(/*...*/);
    }
}
```

`GetTexture` is called asynchronously-- not on the Unity thread. So web requests or file IO can be performed here without impacting framerate.



