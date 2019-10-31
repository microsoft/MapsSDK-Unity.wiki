The [`MapContourLineLayer`](Microsoft.Maps.Unity#mapcontourlinelayer) enables rendering of contour lines, i.e. lines of constant elevation. The interval between lines is adjusted automatically based on the zoom level. 

<p align="center">
    <img src="Content/ContourLines-EagleMesa.png"> 
    <img src="Content/ContourLines-MtStHelens.png">
    <img src="Content/ContourLines-NorthAbsarokaWilderness.png">
</p>

To setup:
* Add a [`MapContourLineLayer`](Microsoft.Maps.Unity#mapcontourlinelayer) component to the MapRenderer's GameObject.
* Adjust interval, color and width as needed.

<img src="Content/MapContourLineLayer.png">

Elevation units are in meters.
