# WIP

The content of the map is spatially organized into Mercator tiles. This is described in more detail [here](https://docs.microsoft.com/en-us/bingmaps/articles/bing-maps-tile-system).

One of the most important sources of content that map uses is texture data. A texture will be overlaid on the map for each visible tile.

The textures used to render the map are configurable via the [TextureTileLayer](Microsoft.Maps.Unity#TextureTileLayer) abstraction. A TextureTileLayer is responsible for requesting and providing texture data on a per-tile basis. The map calls into the layer to request the textures relevant for the given view.

A default implementation is provided by the [DefaultTextureTileLayer](Microsoft.Maps.Unity#DefaultTextureTileLayer) which uses Bing Maps imagery to provide texture data. More details about the default layer are provided [here](Configuring-the-MapRenderer#defaulttexturetilelayer).

## Stacking layers
Moreover, TextureTileLayers can be stacked. This allows for different textures to be overlaid on top of one another, e.g. a transparent weather texture can be overlaid on-top of the DefaultTextureTileLayer's base imagery.

The order of the layers can be configured through the MapRenderer's Editor UI. Layers can be dragged up or down the list to rearrange the priority.

Up to 4 texture tile layers can be applied  to the map.

## HttpTextureTileLayer
A common scenario is to request textures from a remote server. The HttpTextureTileLayer provided as part of the SDK makes this process easier. Tiled data sources are typically requested by a standardized X, Y and zoom level format.

To use the HttpTextureTileLayer, specify a URL with the **these** placeholders, e.g.:

> http[]()://www.\<web service name\>.com/{**x**}/{**y**}/{**zoomlevel**}

This format can be adapted to actual URLs.

## Implementing a TextureTileLayer
 TODO