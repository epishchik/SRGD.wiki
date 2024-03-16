## Description

[Image Super Resolution](https://paperswithcode.com/task/image-super-resolution) is a machine learning task where the goal is to increase the resolution of an image, often by a factor of 4x or more, while maintaining its content and details as much as possible. The end result is a high resolution version of the original image. This task can be used for various applications such as improving image quality, enhancing visual detail, and increasing the accuracy of computer vision algorithms.

Video games require a lot of computing resources such as GPU, CPU, RAM, etc. To reduce the computing cost, some companies such as [NVIDIA](https://www.nvidia.com/en-us/), [AMD](https://www.amd.com/en.html) create their own solutions based on super resolution technologies. This is because it may be faster to render at a lower resolution and then upscale the image than to just render at high resolution.

We've collected a dataset mostly using the [Unreal Engine](https://www.unrealengine.com/en-US) game engine. There aren't a lot of datasets for super resolution in games, so we hope that the collected dataset will give independent developers more room to get started in this area. This dataset can be used as a benchmark for super resolution models in the domain of video games.

## Examples

Original HR        |  Pretrained Real-ESRGAN | Finetuned Real-ESRGAN |
:-----------------:|:-------------------------:|:-------:|
| 1080p | 270p $\rightarrow$ 1080p | 270p $\rightarrow$ 1080p |
|<img src="https://github.com/Pe4enIks/SRGB/blob/main/images/examples/hillside_sample.png" width="480" />  |  <img src="https://github.com/Pe4enIks/SRGB/blob/main/images/examples/hillside_sample_pr.png" width="480" /> | <img src="https://github.com/Pe4enIks/SRGB/blob/main/images/examples/hillside_sample_ft.png" width="480" /> |
|<img src="https://github.com/Pe4enIks/SRGB/blob/main/images/examples/stylized_rendering.png" width="480" />  |  <img src="https://github.com/Pe4enIks/SRGB/blob/main/images/examples/stylized_rendering_pr.png" width="480" /> | <img src="https://github.com/Pe4enIks/SRGB/blob/main/images/examples/stylized_rendering_ft.png" width="480" /> |
|<img src="https://github.com/Pe4enIks/SRGB/blob/main/images/examples/action_rpg.png" width="480" />  |  <img src="https://github.com/Pe4enIks/SRGB/blob/main/images/examples/action_rpg_pr.png" width="480" /> | <img src="https://github.com/Pe4enIks/SRGB/blob/main/images/examples/action_rpg_ft.png" width="480" /> |
|<img src="https://github.com/Pe4enIks/SRGB/blob/main/images/examples/slay_animation_sample.png" width="480" />  |  <img src="https://github.com/Pe4enIks/SRGB/blob/main/images/examples/slay_animation_sample_pr.png" width="480" /> | <img src="https://github.com/Pe4enIks/SRGB/blob/main/images/examples/slay_animation_sample_ft.png" width="480" /> |
|<img src="https://github.com/Pe4enIks/SRGB/blob/main/images/examples/electric_dreams_env.png" width="480" />  |  <img src="https://github.com/Pe4enIks/SRGB/blob/main/images/examples/electric_dreams_env_pr.png" width="480" /> | <img src="https://github.com/Pe4enIks/SRGB/blob/main/images/examples/electric_dreams_env_ft.png" width="480" /> |