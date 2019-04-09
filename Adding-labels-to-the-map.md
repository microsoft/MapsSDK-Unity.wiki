The labeling support allows for displaying the names of cities and neighborhoods on the map.

The MapLabel component is used to transfer label text to the GameObject. How this label is rendered is up to you, but the best approaches would involve using one of Unity's various text components, e.g. TextMeshPro.

Refer to the [sample project](https://github.com/Microsoft/MapsSDK-Unity/wiki/Sample-project) to see a concrete example of such a prefab.

After the MapLabel prefab has been created, a MapLabelLayer component must be added to the MapRenderer. Then the MapLabel prefab is associated with the corresponding field in the MapLabelLayer.

![Map Label Layer](Content/MapLabelLayer.png)

Only one MapLabelLayer component can be added to a MapRenderer GameObject.

