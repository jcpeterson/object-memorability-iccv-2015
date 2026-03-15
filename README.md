# What makes an object memorable? (Dataset)

This repository hosts the dataset for the ICCV 2015 paper, **"What makes an object memorable?"**

## Reference

If you use this dataset in your research, please cite the following paper:

> Dubey, R.\*, Peterson, J.\*, Khosla, A., Yang, M.-H., & Ghanem, B. (2015). **What makes an object memorable?** *Proceedings of the IEEE International Conference on Computer Vision (ICCV)*.
>
> *\* Indicates equal contribution*

## Overview

This project provides an initial attempt to answer the question: *what exactly about an image is remembered?* To do this, both the images and object segmentations from the PASCAL-S dataset were augmented with ground truth memorability scores. This dataset sheds light on the various factors and properties that make an object memorable (or forgettable) to humans, and serves as a benchmark for exploring the effectiveness of deep learning and other computational approaches in predicting object memorability.

## Data Files

The dataset includes the following directories and files:

* **`pascal_images/`**: Contains all 850 images from the PASCAL-S dataset used in the experiments.
* **`filtered_object_images/`**: Contains the 3,412 object segments from the 850 PASCAL-S images. For ease of use, all object segmentations are labeled according to their corresponding image number. *(Refer to Section 2 of the paper for details regarding how these object segments were filtered).*
* **`memorability_maps/`**: Contains the ground truth memorability maps for all 850 images in the dataset.
* **`object-mem-scores.csv`**: Contains the memorability scores for all object segments across the 850 images. *(Refer to Section 2.1 of the paper for the method and procedure used to collect these scores).*
* **`image-mem-scores.csv`**: Contains the overall *image* memorability scores for all images in the dataset. *(Refer to Section 3.4 of the paper for further details regarding the experiment procedure).*
