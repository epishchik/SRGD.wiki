## About

A [competition](https://www.kaggle.com/competitions/super-resolution-in-video-games) based on the SRGD dataset has been launched on the Kaggle platform and will run until August 26, 2024. The SRGD dataset will be publicly available on Huggingface after the competition ends.

## Description
### Context
Video games require a lot of computing resources such as GPU, CPU, RAM, etc. To reduce the computing cost, some companies such as [NVIDIA](https://www.nvidia.com/en-us/), [AMD](https://www.amd.com/en.html) create their own solutions based on super resolution technologies. This is because it may be faster to render at a lower resolution and then upscale the image than to just render at high resolution.

They use not only RGB, but also other types of data (you can read about it in their reports), but in this competition only RGB images collected using the [Unreal Engine](https://www.unrealengine.com/en-US) game engine are submitted.

There aren't a lot of datasets for super resolution in games, so we hope that the collected dataset will give independent developers more room to get started in this area. And this competition is a great opportunity to learn about super resolution technologies.

### Materials for beginners
- [Deep Learning for Single Image Super-Resolution: A Brief Review](https://arxiv.org/abs/1808.03344)
- [Collection of Super Resolution papers](https://github.com/ChaofWang/Awesome-Super-Resolution)
- [NVIDIA DLSS](https://developer.nvidia.com/rtx/dlss)
- [AMD FSR](https://www.amd.com/en/technologies/fidelityfx-super-resolution)

## Evaluation
Submissions are evaluated on [Peak Signal-to-Noise Ratio (PSNR)](https://en.wikipedia.org/wiki/Peak_signal-to-noise_ratio) between the predicted high resolution images and the observed high resolution images.

### Submission File
For each `id` in the test set, you need to take the `filename` image from the `test/lr` folder, predict the high-resolution image and encode it using [rle](https://en.wikipedia.org/wiki/Run-length_encoding), [zlib](https://docs.python.org/3/library/zlib.html#zlib.compress), and [base64](https://docs.python.org/3/library/base64.html#base64.b64encode). Note that the `rle` column consists of `str` with `bytes` in it, the metric calculation script will use the `eval` function to get `bytes` from `str`.

    id,filename,rle
    0,"00321.png","b'eNpj4AIAAAwACw=='"
    1,"02346.png","b'eNpj4AIAAAwACw=='"
    2,"00505.png","b'eNpj4AIAAAwACw=='"
    etc.

### Encoding Script
To encode a single frame, use the example below. Other scripts that may be useful can be found [here](https://github.com/Pe4enIks/SRGB/tree/main/kaggle).

```python
import base64
import zlib

import cv2
import numpy as np


def encode(img: np.ndarray) -> bytes:
    """
    Lossless encoding of images for submission on kaggle platform.

    Parameters
    ----------
    img : np.ndarray
        cv2.imread(f) - BGR image in (h, w, c) format, c = 3 (even for png format).

    Returns
    -------
    bytes
        Encoded image as bytes.
    """
    img_to_encode = img.astype(np.uint8)
    img_to_encode = img_to_encode.flatten()
    img_to_encode = np.append(img_to_encode, -1)

    cnt, rle = 1, []
    for i in range(1, img_to_encode.shape[0]):
        if img_to_encode[i] == img_to_encode[i - 1]:
            cnt += 1
            if cnt > 255:
                rle += [img_to_encode[i - 1], 255]
                cnt = 1
        else:
            rle += [img_to_encode[i - 1], cnt]
            cnt = 1

    compressed = zlib.compress(bytes(rle), zlib.Z_BEST_COMPRESSION)
    base64_bytes = base64.b64encode(compressed)
    return base64_bytes


img = cv2.imread("filename")
encoded_img = str(encode(img))
```