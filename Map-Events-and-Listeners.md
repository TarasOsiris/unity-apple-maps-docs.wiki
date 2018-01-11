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