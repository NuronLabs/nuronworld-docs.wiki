Layers are the primary abstraction used for location-specific neural networks.

A layer defines a set of geofences where each contains a location-specific model.

In cases where the local model is not reliable, it defaults to the global model.

When a layer is created, the API automatically analyzes the complexity of the underlying data with configurable metrics and segments the underlying geographical area into bounded geofences. This may be overrided with a custom partition or a grid.

Each geofence is initialized with a base model that can then be adapted to fit the distribution of the particular location.

Visualization of a layer:
![Layer](https://github.com/NuronLabs/nuronworld-docs/blob/master/images/layer.png)