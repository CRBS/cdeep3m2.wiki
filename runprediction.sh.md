runprediction.sh

## Example Command:
``runpreditcion.sh trainoutdir imagesdir predictoutdir``


## Output directory:
``ls $predictoutdir``

**1fm  3fm  5fm**  DONE  **augimages**  de_augmentation_info.json  **enhanced  ensembled  logs  overlay**  package_processing_info.txt  predict.config  readme.txt


### Content

**enhanced:** Autoenhanced images in CDeep3M2

**ensembled:** ensemble of predictions (normally of 1fm, 3fm and 5fm)

**overlay:** Predictions overlayed on top of the enhanced images

### Additional Settings:
**Models:**
--models 1fm,3fm,5fm

**Augspeed:**
--augspeed 1 (options are: 1, 2, 4 or 10)

**Denoising:**

If you wish to turn of denoising e.g. in order to use models trained with CDeep3M 1.X, set this value to 0 in runprediction.sh: 

--denoise 0

example:

``runprediction.sh --denoise 0 trainoutdir imagesdir predictoutdir``