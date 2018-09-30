The inspector has many buttons, dropdowns and fields. While it may look intimidating, I suggest playing around with it for a few minutes in a new project to become more familiar with it's layout and functionality.

## Reference Terrain
A reference Terrain object is needed for the Terrain Heatmap to function, this is a way of ensuring that your original terrain object does not get changed in anyway by the plugin and you can quickly toggle between the two objects.

Next to the object picker for the reference terrain is a refresh button, clicking this button will update the size, position, rotation and `TerrainData` of the Terrain Heatmap to match that of it's reference Terrain Object. So if you make any changes to your original Terrain object, be sure to click refresh if you want to apply the changes!

## Display Heatmap
This checkbox toggles between displaying the Terrain Heatmap or your reference Terrain object layer.

## Display Heatmap Data Points
Enabling this feature will display all the 'data points' that your Terrain Heatmap has, this effectively allows you to see more clearly the resolution of the heatmap. When this option is enabled, a Unity gizmo will be drawn at the location of each point, the maximum number of data points is the same as the resolution of the Terrain object's texture.

## Real-time updates
This toggles real-time updating, the update parameters are determined by the 'Real Time Update Chunks (Multiplier)' and the update interval.

## Editor Updates
This toggles real time updates in the Unity Editor. The update parameters are determined by the Real Time Update Chunks and the update Interval.

## Real Time Update Chunks (Multiplier)
The Real Time Update Chunks stagger the real time updating throughout the Heatmap. Each chunk is generated at the interval specified by Update Interval. 
The number of chunks is best thought of as a resolution, setting the number of chunks to 1 means the entire Heatmap is updated at once. Setting to 2 means the Heatmap will be updated in a 2x2 grid.

## Update Interval(s)
The Update Interval between each real time update. Each update will update one chunk on the Heatmap, so note this is the update interval between the chunks and not the interval between each time the Heatmap is fully updated. 

Setting the Update Interval to 0 will result in each update processing one frame after the last update has completed. This is possible without ruining performance because all the calculations for the updates are performed on another thread when using the real time update functionality.

## Selected Heatmap
This allows you to cycle through all the Heatmaps on the Terrain Heatmap object, you can have multiple Heatmaps on one Terrain Heatmap object and switch between them at runtime to display different sets of data

## Name
This the name of the currently selected Heatmap, it can be used to select a Heatmap by name. 

## Base Value
This is the default value assigned to a data point on the Heatmap that does not have any source of data influencing it. 

When using the default HeightMap data source you will notice changing the base value has no effect, because the value of each data point is being taken explicitly from the height of the Terrain at that point, however when using a Custom data source, changing the base value will offset the value of every data point on the Heatmap, even those that have a custom data node object effecting it.

## Auto Constrain
Enabling Auto Constrain will automatically adjust the Highest Value Limit and the Lowest Value Limit to the highest and lowest value in the data set provided respectively. Effectively eliminating all clipping by values at points being too high or low to be displayed on the Heatmap.
 
While aesthetically pleasing this isn’t always desirable, as very large values will wash out lower ones.  

Enabling Auto Constrain will hide the Highest Value Limit and Lowest Value Limit fields as they will be being set automatically. 

You can invert the Auto Constrain feature by enabling the flip toggle that appears next to it.

## Highest Value Limit
The Highest Value Limit is the threshold for the highest value displayed on the Heatmap. Any values higher will appear clipped.

## Lowest Value Limit
The Lowest Value Limit is the threshold for all the lowest values displayed on the Heatmap. Any values lower will appear clipped.

## Flip Constraints
The flip constrains button will swap the values of the Highest Value Limit and Lowest Value Limit, inverting the colours of the Heatmap.  

When Auto-Constrain is enabled, this button is hidden and a toggle labelled ‘Flip’ appears next to the Auto Constrain toggle, this offers the same functionality 

## Resolution
Changing the resolution of the Heatmap changes the number of data points being used to sample the Heatmap data. You can see the effects of this by enabling **Display Heatmap Data Points** and changing the resolution.
 
Increasing the resolution of the Heatmap will result in higher fidelity but longer processing times. 

## Interpolation Mode
The interpolation mode is used to interpolate all the values between each data point, using **Nearest Neighbour** mode results in pixilated looking Heatmaps because each pixel on the Terrain’s texture is mapped directly to the closest data point’s value. 

Using **Bilinear Interpolation** mode results in smoother looking Heatmaps but take longer to process.
 
Note: Bilinear interpolation works best when the size of the reference Terrain Object is a power of 2. Eg (512). This is because of rounding errors introduced by dividing the size of the Terrain object by the resolution of the Heatmap. If you’re setup is causing these rounding errors, then a warning message should be displayed below the Interpolation Mode field in the inspector. Rounding errors will result in clipped looking Heatmaps.

## Data Source
There are currently two different data source supported:
- Height Map - Use Height Map data from the Terrain Object to generate a Heatmap.
- Custom -  Selecting custom will display the **Custom Data Field** underneath the Data Source field, entering a string in here will only display the values of Heatmap Data Nodes with the same string in this field. This allows you to have multiple types of data to be displayed. At the moment, you can only display one filter at a time but in the future this may be expanded to allow displaying data from multiple sources on one Heatmap. 

## Texture Source
The default parameter for the Texture Source is Default Colors, this is a very basic Heatmap with 5 colors, from lowest value to highest value: blue, cyan, green, yellow and red. You cannot edit any properties of these textures, but they’re useful for testing Heatmap data. 
### Custom Texture Source
When you select to use a custom texture source, 3 buttons will appear and a warning dialogue telling you no textures have been provided. 

Using the **Add Texture** button, you can use the dialog box that appears to add your own colours/textures that will be used for the heatmap.

## Add New Heatmap
Clicking this button will generate a new Default Heatmap on your Terrain Heatmap object, you can navigate through the Heatmaps using the Selected Heatmap navigation buttons in the inspector.

## Remove Heatmap
Clicking this button deletes the selected Heatmap from the Terrain Heatmap, at the moment this is irreversible (so use with caution). If your Terrain Heatmap object only has one Heatmap, this button will be greyed out, you cannot delete the last Heatmap on your Terrain Heatmap object. 

## Generate Heatmap
Clicking this button will update the entire Heatmap using the current parameters, and will utilise the main thread. 