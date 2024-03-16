## Overview
There are many metrics for the super resolution task, the most popular being PSNR, SSIM, and LPIPS. All implementations have been used from the [pytorch-image-quality (piq)](https://github.com/photosynthesis-team/piq) library.

## Full-Reference (FR)

### PSNR

[Peak signal-to-noise ratio (PSNR)](https://en.wikipedia.org/wiki/Peak_signal-to-noise_ratio#:~:text=Peak%20signal%2Dto%2Dnoise%20ratio%20(PSNR)%20is%20an,the%20fidelity%20of%20its%20representation.) is an engineering term for the ratio between the maximum possible power of a signal and the power of corrupting noise that affects the fidelity of its representation.

$$
PSNR = 10 * log_{10}(\frac{MAX_I^2}{MSE}) = 20 * log_{10}(\frac{MAX_I}{\sqrt{MSE}}) = 20 * log_{10}(MAX_I) - 10 * log_{10}(MSE)
$$

$MSE$ is calculated between the noisy image and the reference image. $MAX_I = 2^B - 1$ where $B$ is a number of bits to represent the pixel value, we use 8-bit images, so $MAX_I = 255$.

### SSIM

### FSIM

### HaarPSI

### LPIPS

## No-Reference (NR)

### BRISQUE