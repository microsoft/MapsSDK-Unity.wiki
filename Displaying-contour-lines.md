The [`MapContourLineLayer`](Microsoft.Maps.Unity#mapcontourlinelayer) enables rendering of contour lines, i.e. lines of constant elevation. The interval between lines is adjusted automatically based on the zoom level. 

| <img src="Content/ContourLines-EagleMesa.png"> | <img src="Content/ContourLines-MtStHelens.png">
|:---:|:---:
| _Eagle Mesa, Monument Valley_ | _Mt. St. Helens_

<img src="Content/ContourLines-DeschutesRiver.png">|<img src="Content/ContourLines-NorthAbsarokaWilderness.png">
|:---:|:---:
| _Deschutes River valley_ | _North Absaroka Wilderness_

To setup:

* Add a [`MapContourLineLayer`](Microsoft.Maps.Unity#mapcontourlinelayer) component to the MapRenderer's GameObject.
* Adjust interval, color and width as needed.

<img src="Content/MapContourLineLayer.png">
