## Overview
There are many metrics for the super resolution task, the most popular being PSNR, SSIM, and LPIPS. All implementations have been used from the [pytorch-image-quality (piq)](https://github.com/photosynthesis-team/piq) library.

## Full-Reference (FR)

### PSNR

[Peak Signal-to-Noise Ratio (PSNR)](https://en.wikipedia.org/wiki/Peak_signal-to-noise_ratio#:~:text=Peak%20signal%2Dto%2Dnoise%20ratio%20(PSNR)%20is%20an,the%20fidelity%20of%20its%20representation.) is an engineering term for the ratio between the maximum possible power of a signal and the power of corrupting noise that affects the fidelity of its representation.

$$
PSNR = 10 * log_{10}(\frac{MAX_I^2}{MSE}) = 20 * log_{10}(\frac{MAX_I}{\sqrt{MSE}}) = 20 * log_{10}(MAX_I) - 10 * log_{10}(MSE)
$$

$MSE$ is calculated between the predicted image and the reference image. $MAX_I = 2^B - 1$ where $B$ is a number of bits to represent the pixel value, we use 8-bit images, so $MAX_I = 255$.

### SSIM

[Structural Similarity Index Measure (SSIM)](https://en.wikipedia.org/wiki/Structural_similarity_index_measure#:~:text=The%20structural%20similarity%20index%20measure,of%20digital%20images%20and%20videos.) is a method for predicting the perceived quality of digital television and cinematic pictures, as well as other kinds of digital images and videos. It is also used for measuring the similarity between two images. The SSIM index is calculated on sliding windows of an image, we use $11 \times 11$ pixels window. 

The SSIM formula is based on three comparison measurements between the samples of $x$ and $y$: luminance ($l$), contrast ($c$) and structure ($s$).

$$
l(x, y) = \frac{2 \mu_x \mu_y + c_1}{\mu_x^2 + \mu_y^2 + c_1}
$$

$$
c(x, y) = \frac{2 \sigma_x \sigma_y + c_2}{\sigma_x^2 + \sigma_y^2 + c_2}
$$

$$
s(x, y) = \frac{\sigma_{xy} + c_3}{\sigma_x \sigma_y + c_3}
$$

$$
SSIM(x, y) = l(x, y)^{\alpha} * c(x, y)^{\beta} * s(x, y)^{\gamma}
$$

with:
- $\mu_x$ the pixel sample mean of $x$.
- $\mu_y$ the pixel sample mean of $y$.
- $\sigma_x^2$ the variance of $x$.
- $\sigma_y^2$ the variance of $y$.
- $\sigma_{xy}$ the covariance of $x$ and $y$.
- $c_1 = (k_1 L)^2, c_2 = (k_2 L)^2, c_3 = \frac{c_2}{2}$ three variables to stabilize the division with weak denominator.
- $L = 2^B - 1 = 255$ the dynamic range of the pixel-values.
- $k_1 = 0.01$ and $k_2 = 0.03$ by default.
- $\alpha = 1, \beta = 1, \gamma = 1$ by default.

### FSIM

### HaarPSI

### LPIPS

## No-Reference (NR)

### BRISQUE