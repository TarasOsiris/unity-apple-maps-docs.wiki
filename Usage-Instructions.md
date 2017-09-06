For reference see the Example folder inside unitypackage. It must provide exhaustive overview of plugin functionality.

## Creating, Showing and Dismissing AppleMapsView

To create the Apple map view simply create an object and pass the created options to the constructor. After this call `Show` method passing rectangle that represents the position on the screen as a parameter. You can create and show multiple map view instances at the same time.

Minimum code to show the map:

```csharp
var options = new AppleMapOptions();
var map = new AppleMapsView(options);
var screenPosition = new Rect(10, 10, 300, 300);
map.Show(screenPosition);
```

Dismissing the map:

```csharp
map.Remove();
```

## Apple Map Options

To customize what location is shown on the map and many many more settings, set all the configurations on the options object that you pass to view constructor.

Example of creating map view configuration:

```csharp
AppleMapOptions CreateMapOptions()
{
    var latLng = new LocationCoordinate2D(regionLat.value, regionLng.value);
    var span = new CoordinateSpan(regionLatSpan.value, regionLngSpan.value);
    
    var options = new AppleMapOptions();
    options.Region(new CoordinateRegion(latLng, span))
        .MapType((MapViewType) mapType.value)
        .ScrollEnabled(scrollGesturesToggle.isOn)
        .RotateEnabled(rotateGesturesToggle.isOn)
        .ZoomEnabled(zoomGesturesToggle.isOn)
        .PitchEnabled(pitchGesturesToggle.isOn)
        .ShowBuildings(buildingsToggle.isOn)
        .ShowCompass(compassToggle.isOn)
        .ShowPointsOfInterest(pointsOfInterestToggle.isOn)
        .ShowScale(scaleToggle.isOn)
        .ShowTraffic(trafficToggle.isOn);

    return options;
}
```

## Updating map properties

You can update certain properties after the map has been created. See `AppleMapsView.cs` for complete list of properties that you can set/get.

Example:

```csharp
map.MapType = MapViewType.Satellite;
map.CoordinateRegion = AppleMapsDemoUtils.BerlinRegion;
map.IsScrollEnabled = true;
map.IsRotateEnabled = true;
map.IsZoomEnabled = true;
map.IsPitchEnabled = true;
map.ShowsBuildings = true;
map.ShowsCompass = true;
map.ShowsPointsOfInterest = true;
map.ShowsScale = true;
map.ShowsTraffic = true;
```

## Changing view size and screen position

You can change the map view size and its position at any point in time.

Example:

```csharp
var newScrenPosition = new Rect(100, 100, Screen.width / 2, Screen.height / 2);
map.SetScreenPosition(newScrenPosition);
```

## Setting displayed position and animating camera

You can set the portion of the map that is currently shown and optionally animate the change

Example:

```csharp
// Animate camera to show Berlin area
var animated = true;
var berlinLocation = new LocationCoordinate2D(52.485589, 13.442331);
map.SetRegion(new CoordinateRegion(berlinLocation, new CoordinateSpan(5, 5)), animated);

// Just center the camera on location not changing the current zoom level
var animated = true;
map.SetCenter(new LocationCoordinate2D(52.485589, 13.442331), animated);
```