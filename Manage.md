# Manage
The NuronWorld platform makes model management simple.

Managing the training, deployment and data for several custom models is a complex process.

The API abstracts this complexity away, enabling simple management of models.

The NuronWorld APIs seamlessly plug into proprietary training, evaluation and deployment infrastructure without having to replace any of the existing components.

The API enables management of location-specific data, models, training and deployment using the following abstractions:
- [Layer][layer]
    - A collection of geofences over a geographic boundary (e.g. City, Country, Neighborhood).
    - Multiple layers may be specified over any particular geographic boundary for different purposes (e.g. Urban street vs. Freeway operation, Agent type, Task type, etc.).
- [Geofence][geofence]
    - A bounded section within a layer that contains a location-specific model.
    - Each geofence can be independently adapted and monitored for safety.

[layer]: https://www.github.com/NuronLabs/nuronworld-docs/wiki/Layer
[geofence]: https://www.github.com/NuronLabs/nuronworld-docs/wiki/Geofence