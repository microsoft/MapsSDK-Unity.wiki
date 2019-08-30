In order to properly attribute the map data providers, applications are required to display the copyright text specified by the map. This copyright text may change based on the current view of the `MapRenderer`.

By default, the `MapCopyrightLayer` is added by the `MapRenderer` to the `GameObject`. This layer handles displaying the copyrights automatically.

<img src="Content/MapRenderer-Copyright.png" width="400">
<br/><br/>

The color and font used for the default copyright display can be customized in the layer settings.

![MapRenderer-CopyrightOptions](Content/MapRenderer-CopyrightOptions.png)

If the default placement of the copyright text displayed by the `MapCopyrightLayer` is unacceptable, this component can be disabled and the text can be displayed manually by retrieving the copyright text string from the `MapRenderer.Copyright` property and rendering it with a `TextMesh` or `TextMeshPro` component. The copyright text must be displayed in a conspicuous manner, near in proximity to the map.