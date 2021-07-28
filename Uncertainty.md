In theory, the best model is the one with the highest score on a particular task. However, in practice, what matters is not just the performance on an evaluation set (which may not be completely representative of the real-world), but an accurate estimation of uncertainty as well.

In practice, high confidence errors can lead to devastating outcomes. At the same time, defaulting to a high uncertainty all the time can render the system inoperable. Certainly in many situations, it is appropriate to err on the side of assertiveness than caution to achieve the greatest safety (E.g. in the context of autonomous driving, a lane change). Thus, it is important for the model to produce accurate uncertainty estimates to ensure smooth operation and error handling.

There are many approaches in the literature to train a model to produce accurate uncertainty estimates as part of a training procedure and these signals can be useful during real-time operation. On the other hand, another source of information can be from the probability estimates of a model that is not explicitly trained to produce uncertainty scores. 

In both cases, a location-specific model is able to produce a more reliable uncertainty estimate because the target distribution is more customized. In the open-world model case, there may be many false positives and not enough true negatives detected by the model simply because the distribution is too vast for the model to learn perfectly and/or for it to not get confused by.

For example, a model trained on US data but deployed in Australia might trigger a false positive on the following image:
![img](https://raw.githubusercontent.com/NuronLabs/nuronworld-docs/master/images/aus_bus.jpeg)

False negatives may occur when the area has location-specific elements that are not commonly represented in the training dataset e.g. hanging traffic lights.
![img](https://raw.githubusercontent.com/NuronLabs/nuronworld-docs/master/images/hanging_traffic_lights.jpeg)

The NuronWorld platform enables improved uncertainty estimation via location-specific networks and also provides a platform the monitor uncertainty on a location-specific basis for a rapid response time.