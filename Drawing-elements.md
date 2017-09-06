The plugin supports drawing a variety of elements on top of the map:
* [Point Annotations]()
* [Circles]()
* [Images]()
* [Polylines]()
* [Polygons]()

For examples please check the demo inside the package.

## Point Annotations

Example:

```csharp
var londonLocation = new LocationCoordinate2D(51.5285582, -0.2417005);
pointAnnotation = new PointAnnotation(londonLocation, "London", "London is the capital of Great Britain");
map.AddAnnotation(pointAnnotation);
```
<img src="https://github.com/TarasOsiris/unity-apple-maps-docs/blob/master/images/draw/pin-annotation.png" width="400">

## Circles

Example:

```csharp
var berlinLocation = new LocationCoordinate2D(52.485589, 13.442331);

var circle = new Circle(berlinLocation, 100000)
{
    LineWidth = 1,
    FillColor = new Color(0.25f, 0.35f, 1f, 0.5f),
    StrokeColor = new Color(1f, 0.22f, 0.33f, 1f),
    LineDashPattern = new[] {15f, 15f, 15f}
};
map.AddOverlay(circle);
```

<img src="https://github.com/TarasOsiris/unity-apple-maps-docs/blob/master/images/draw/circle.png" width="400">

## Images

Example:

```csharp
const double northBound = 40.773941;
const double southBound = 40.712216;
const double eastBound = -74.12544;
const double westBound = -74.22655;
imageOverlay = new OverlayImage("newark.jpg", new LocationCoordinate2D(40.740, -74.18), northBound, southBound, eastBound, westBound);
map.AddOverlay(imageOverlay);
```
<img src="https://github.com/TarasOsiris/unity-apple-maps-docs/blob/master/images/draw/image-overlay.png" width="400">

## Polylines

Example:

```csharp
polyline = new Polyline(new List<LocationCoordinate2D>
{
    new LocationCoordinate2D(37.002361, -114.110389),
    new LocationCoordinate2D(41.958444, -114.020981),
    new LocationCoordinate2D(45.008024, -111.008123),
    new LocationCoordinate2D(44.987813, -104.078093)
})
{
    LineWidth = 2,
    LineCap = LineCap.Square,
    LineJoin = LineJoin.Bevel,
    LineDashPattern = new[] {10f, 5f, 10f},
    LineDashPhase = 15,
    MeterLimit = 15,
    StrokeColor = Color.red
};
map.AddOverlay(polyline);
```

<img src="https://github.com/TarasOsiris/unity-apple-maps-docs/blob/master/images/draw/polyline.png" width="400">

## Polygons

Example:

```csharp
polygon = new Polygon(new List<LocationCoordinate2D>
{
    new LocationCoordinate2D(37, -109.04),
    new LocationCoordinate2D(41.05, -109.04),
    new LocationCoordinate2D(41.05, -102.04),
    new LocationCoordinate2D(37, -102.04)
})
{
    LineWidth = 4,
    LineCap = LineCap.Square,
    LineJoin = LineJoin.Bevel,
    LineDashPattern = new[] {1f, 3f, 8f},
    LineDashPhase = 100,
    MeterLimit = 15,
    StrokeColor = Color.yellow
};
map.AddOverlay(polygon);
```

<img src="https://github.com/TarasOsiris/unity-apple-maps-docs/blob/master/images/draw/polygon.png" width="400">