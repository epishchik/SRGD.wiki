## Installation

### Configure environment

I'd recommend using [poetry](https://python-poetry.org/) because it's great for solving problems with project dependencies, and I've used it as my main package manager.

Before starting, you need to install poetry, please follow the official [guide](https://python-poetry.org/docs/#installing-with-the-official-installer).

There are several optional dependency groups which you can use (you can find them in [pyproject.toml](https://github.com/Pe4enIks/SRGB/blob/main/pyproject.toml)):
- **ml**: main ml libraries as torch, timm, transformers, etc and various preconfigured models.
- **exp**: environment for experiments (only if you want to deal with experiments: model training, validation, etc).
- **api**: dependencies needed for the api service.
- **ui**: dependencies needed for the web ui service.
- **optimization**: libraries to optimize models inference performance.

Once you've selected the groups you need, run the environment creation.
```bash
poetry install --with group1,group2,...,groupn
```

For example, the api service uses the following command.
```bash
poetry install --with api,ml,optimization
```

But if you don't want to bother with poetry, you can use the traditional [requirements.txt](https://github.com/Pe4enIks/SRGB/blob/main/requirements.txt).
```bash
pip install -r requirements.txt
```

### TensorRT & Triton

#### TensorRT

There are two ways to get TensorRT:
- Follow the official [guide](https://docs.nvidia.com/deeplearning/tensorrt/install-guide/index.html) and install it locally.
- Pull the official [docker image](https://catalog.ngc.nvidia.com/orgs/nvidia/containers/tensorrt).

If you choose local installation don't forget to add trtexec to PATH.
```bash
export PATH="/usr/src/tensorrt/bin:$PATH"
```

#### Triton

- Install [nvidia-docker](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html).
- Pull the official [docker image](https://catalog.ngc.nvidia.com/orgs/nvidia/containers/tritonserver).

### MLFlow + S3 + PostgreSQL

### Web API service
