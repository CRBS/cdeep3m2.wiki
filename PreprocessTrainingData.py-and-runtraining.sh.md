## Task:

Two main scripts to generate a trained model

## Scripts:

``PreprocessTrainingData.py /data/images /data/labels/ /data/augmented``

Generates augmented data which is used for training

``runtraining.sh --numiterations 50000 /data/augmented /data/trainednet``

Performs the actual training (~1h per 1000 iterations of each model on a modern GPU).

## Input arguments:

**PreprocessTrainingData.py**
* a folder with sequential training images (.png or .tif files)
* a folder with corresponding labels (binary images with zeros for background and 1 for object labels)
* the folder where to write the augmented data

**runtraining.sh**
* optinal: number of iterations for training (e.g. --numiterations 50000)
* the with the augmented data (from PreprocessTrainingData.py)
* output folder where the trained model is written


## Example Command:
``runpreditcion.sh trained_net_dir images_dir predict_outdir``


## Output directory:
``ls /data/trainednet``

**1fm  3fm  5fm**  VERSION  parallel.jobs  readme.txt  train_file.txt  valid_file.txt

``ls /data/trainednet/1fm``
deploy.prototxt  label_class_selection.prototxt  *log*  solver.prototxt  train_val.prototxt  *trainedmodel*

### Content

**trainedmodel** 1fm_classifer_iter_60000.caffemodel  1fm_classifer_iter_60000.solverstate

Snapshots of the trained model, to perform predictions and to continue training from this solverstate.

**log** accuracy.pdf  loss.pdf  out.log  out.log.test  out.log.train

Log files tracking the loss and accuracy. accuracy.pdf and loss.pdf are plots created with PlotValidation.py to track the performance over time.

### Optional Settings:

**Augmentations:** 
We group the augmentations into three types
* *Primary augmentations*: (= flipping, rotations) do not change the image, and are always performed.
* *Secondary augmentations*: alter noise, contrast, brightness of images
* *Tertiary augmentations*: alter image size, and object sizes

*Secondary and tertiary augmentations* can be controlled in their strength (secondary: -1 to 10 and tertiary: 0 to 10).
Example: ``PreprocessTrainingData.py /data/images /data/labels/ -1 3 /data/augmented``

This means secondary augmentation = -1, which is a standard denoising built into CDeep3M2
tertiary augmentation = 3, which means moderate resizing operations are performed.
