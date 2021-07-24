Whenever a ([discriminative](https://en.wikipedia.org/wiki/Discriminative_model)) model is trained on dataset, it learns to model the probabilities of certain events, given the input i.e. P(Y|X).

However, many evaluation metrics do not take into account the probability predicted by the model but rather converts it into a discrete value indicating the presence of the event. This might be done by thresholding P(Y|X) or somehow otherwise transforming the model outputs.

An example of this is a simple classification problem, suppose we have 3 possible events A, B and C. If the model predicts the probabilities [0.5, 0.2, 0.3] for the respective events, with a threshold of 0.5, we only detect the event A. Thus, when we compute the accuracy metric, we only consider the presence of A and the absence of B and C rather than their respective probabilities as predicted by the model.


However, this poses an issue in practice. If we have any kind of data imbalance in our training or evaluation dataset, we could have probabilities that are either over confident or under confident and this may not be reflected in the evaluations. For example, in the same scenario above, if the model predicts the following probabilities [0.9, 0.1, 0.1], the accuracy doesn't change even though the probabilities are very different.

In order to mitigate this problem, we introduce the idea of model calibration.

Model calibration is a process applied to a model after training in order to match the probabilities produced by the model to the true likelihood of events. This is especially important for location-specific training where each location has its own unique likelihood of events.

We currently offer multiple approaches to calibrate classification, detection and segmentation models and can work with additional custom models as the need arises.

The methods we support are:
1. Logistic/platt scaling
2. Isotonic regression
3. Temperature scaling
4. Histogram binning
5. Beta calibration
6. Bayesian binning into quantiles (BBQ)
7. Ensemble of near isotonic regression (ENIR)

In addition, we report several calibration metrics to quantify miscalibration:
1. Expected Calibration Error
2. Maximum Calibration Error
3. Average Calibration Error
4. Maximum Mean Calibration Error
5. Prediction interval coverage probability 
6. Brier Score
7. Negative Log-Likelihood