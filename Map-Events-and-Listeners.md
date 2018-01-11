You can register listeners for certain map events. Currently supported events:
* When map location is clicked
* When certain pin was selected

## Listening for Map Tap Events

On callback you receive location that user tapped

```csharp
_map.SetOnClickListener(location =>
{
    Debug.Log(location);
});
```

## Listening for pin selection events

This listener will be called whenever pin that has callout is selected and callout is shown. (This happens after click on pin annotation)

```csharp
_map.SetOnPinSelectedListener((location, title, subtitle) => { 
    Debug.Log(string.Format("Selected pin with location: {0}, title: {1}, subitle: {2}", location, title, subtitle)); 
});
```