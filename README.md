# Regularization-L1-L2

![L1 vs L2 Regularization](regularization.png)

Regularization is an important concept in machine learning that helps prevent overfitting. It works by adding a penalty to the model’s cost function so that the model does not rely too much on any one feature.

L1 and L2 regularization are two common techniques. L1 adds the absolute values of the weights, which can reduce some weights to zero. This helps in feature selection by removing less important features. L2 adds the squared values of the weights, which makes them smaller but does not remove them completely.

In simple terms, L1 creates a simpler model by selecting only important features, while L2 keeps all features but controls their influence. Both methods help improve model performance on new, unseen data.

Sometimes, a combination of both methods, called Elastic Net, is used to get the benefits of both feature selection and stable learning.
