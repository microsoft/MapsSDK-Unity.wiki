The MapRenderer's SetMapScene API automatically handles animation of the map view. The MapScene instance will specify a target zoom level and location which the MapRenderer will animate to.

![Map Animations](Content/FeatureGuides/BarcelonaPlacesAnimation.gif)

The SetMapScene API returns a yieldable object that can be used within a co-routine to wait until the animation has completed.

```csharp
    private IEnumerator AnimateThroughScenes()
    {
            foreach (var scene in MapScenes)
            {
                yield return _map.SetMapScene(scene);
            }
    }
```

A similar approach is used in the [CityTour scene](Sample-project#CityTourExample.unity) of the sample project.

Note, it is **not** required to call the animation from a co-routine. If the yield-ing to wait for the animation to complete is not useful, the object returned from SetMapScene can be ignored.

If during an animation the center or zoom level properties change for other reasons, e.g. the map is being manipulated via other input sources, then the animation will automatically cancel.

## MapScene types
| Name | Description |
| -------------- | --- |
| MapSceneOfLocationAndZoomLevel | Map is focused to the specified location and zoom level |
| MapSceneOfLabelAndZoomLevel | Map is focused to the specified label's location and the specified zoom level |
| More to be added... |  |
