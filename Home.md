# Steps to process images with CDeep3M2:

* [Training: train the CNN to recognize objects in 3D image stacks (or 2D images)](https://github.com/CRBS/cdeep3m2/wiki/PreprocessTrainingData.py-and-runtraining.sh)

* [Prediction: image segmentation](https://github.com/CRBS/cdeep3m2/wiki/runprediction.sh)

* [Transfer Learning: adapt a pre-trained model to a new dataset or different object](https://github.com/CRBS/cdeep3m2/wiki/Transfer-Learning)

For prediction and transfer learning you can use either a [pre-trained model from the modelzoo](https://cdeep3m.crbs.ucsd.edu/home/pre_trained_models) or your own model generated during training.