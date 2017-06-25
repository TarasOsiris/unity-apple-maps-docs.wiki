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
