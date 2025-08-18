The Vision Transformer (ViT) architecture applies transformer-based modeling, originally developed for NLP, to sequences of image patches for visual tasks. Instead of using convolutional layers, ViT treats an image as a sequence of non-overlapping patches, embeds them, and feeds them into a standard transformer encoder.

This implementation supports ViT models of various sizes trained on ImageNet-1K and provides flexible configuration options for patch sizes, model depth, and hidden dimensions. The transformer layers operate over patch embeddings with added positional information, enabling strong performance in image classification tasks when pretrained on large datasets.

Refer to (https://github.com/kennykos/modelzoo/tree/vit/src/cerebras/modelzoo/data/vision/classification/data)[https://github.com/kennykos/modelzoo/tree/vit/src/cerebras/modelzoo/data/vision/classification/data] for setting up the ImageNet dataset.

Before running cszoo fit, change the `data_dir` in the config files to the absolute path of the ImageNet directory. The easiest way to do so is to set an `IMAGENET_DIR` environment variable (i.e., `cd` into the ImageNet dir and set `export IMAGENET_DIR=$(pwd)`) and then run `sed -i "s|data_dir: imagenet_dir|data_dir: ${IMAGENET_DIR}|" <path/to/config/yaml>`. The config file can then be validated with `cszoo validate`.

For more information on using our ViT implementation, visit its [model page](https://training-docs.cerebras.ai/rel-2.5.0/model-zoo/models/vision/vit) in our documentation.
