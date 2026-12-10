# Color Splash: automatic colorization of grayscale photos

![Color Splash](logo.png)

Color Splash is a desktop tool that colorizes black-and-white photos and webcam frames. It wraps the pretrained colorization network of [Zhang, Isola and Efros, *Colorful Image Colorization* (ECCV 2016)](https://arxiv.org/abs/1603.08511) in a simple PySimpleGUI interface, using OpenCV's DNN module for inference.

## How it works

The network predicts color from lightness alone, working in the CIE Lab color space:

1. Convert the input image from BGR to Lab and keep the lightness channel **L**.
2. Resize L to 224 × 224 and mean-centre it (L − 50).
3. The network predicts a distribution over 313 quantized **ab** color bins per pixel; the cluster centres (`model/pts_in_hull.npy`) are loaded as a 1 × 1 convolution to turn that distribution into **ab** values.
4. Upsample the predicted **ab** channels to the original resolution and recombine them with the original full-resolution L.
5. Convert Lab back to BGR, clip to [0, 1] and save as 8-bit.

## Setup

```bash
pip install opencv-python numpy PySimpleGUI
```

Download the pretrained weights `colorization_release_v2.caffemodel` ([mirror](https://mega.nz/file/tzIyAJZK#l1_iOPulwOApQ2SKBgjyZVtuTFgIX6HOZgnewG4NldM), original release in the [authors' repository](https://github.com/richzhang/colorization)) and place it in `model/`.

```bash
python Colorizer.py
```

## Credits

The colorization model, its architecture (`colorization_deploy_v2.prototxt`) and the ab cluster centres are by Richard Zhang, Phillip Isola and Alexei A. Efros. This repository contributes the application around the model: the GUI, image and webcam input, and the pre- and post-processing pipeline.

```bibtex
@inproceedings{zhang2016colorful,
  title     = {Colorful Image Colorization},
  author    = {Zhang, Richard and Isola, Phillip and Efros, Alexei A},
  booktitle = {ECCV},
  year      = {2016}
}
```

## License

MIT (see [LICENSE](LICENSE)) for the code in this repository. The pretrained model is subject to its authors' license.
