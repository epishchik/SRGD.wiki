## Submodules
Pull all submodules.
```bash
git submodule update --init --recursive
```

## Configure environment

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

## Download weights

### DVC

Use dvc to download weights and other data from Yandex S3.
```bash
dvc pull
```

### Pickle

Use the [direct link](https://disk.yandex.ru/d/P1w6Tis0cjoclQ) or the script below.
```bash
cd utils
python3 download_weights.py \
  --download-source "https://disk.yandex.ru/d/P1w6Tis0cjoclQ"
```

### Onnx

Use the [direct link](https://disk.yandex.ru/d/csDaOUeCKxQk7g) or the script below.
```bash
cd utils
python3 download_weights.py \
  --download-source "https://disk.yandex.ru/d/csDaOUeCKxQk7g"
```

## TensorRT & Triton

### TensorRT

There are two ways to get TensorRT:
- Follow the official [guide](https://docs.nvidia.com/deeplearning/tensorrt/install-guide/index.html) and install it locally.
- Pull the official [docker image](https://catalog.ngc.nvidia.com/orgs/nvidia/containers/tensorrt).

If you choose local installation don't forget to add trtexec to PATH.
```bash
export PATH="/usr/src/tensorrt/bin:$PATH"
```

### Triton
There are preconfigured config.pbtxt files in the [triton_models](https://github.com/Pe4enIks/SRGB/tree/main/triton_models) folder, all you need to do is place model.plan in the correct folders.

- Convert onnx models to .plan using the [onnx2trt.sh](https://github.com/Pe4enIks/SRGB/blob/main/optimization/onnx2trt.sh) script, 
- Install [nvidia-docker](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html).
- Pull the official [docker image](https://catalog.ngc.nvidia.com/orgs/nvidia/containers/tritonserver).

## MLFlow + S3 + PostgreSQL

Enter your credentials in the [.env](https://github.com/Pe4enIks/SRGB/blob/main/mlflow/.env) file.

Set up your [AWS credentials](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html).
```bash
mkdir -p ~/.aws
nano ~/.aws/credentials
```

```text
[default]
aws_access_key_id = access_key_id
aws_secret_access_key = secret_access_key
```

Set up your [MLFlow credentials](https://mlflow.org/docs/latest/auth/index.html#using-credentials-file).
```bash
mkdir -p ~/.mlflow
touch ~/.mlflow/credentials
```

```text
[mlflow]
mlflow_tracking_username = user
mlflow_tracking_password = password
```

Set up the environment variable `MLFLOW_S3_ENDPOINT_URL`.
```bash
export MLFLOW_S3_ENDPOINT_URL="http://localhost:9000"
```

Now you can create the entire setup in a single command using a written docker-compose.yaml file.
```bash
cd mlflow
docker compose up -d --build
```

## Web API service

Use docker compose to build the service, there are two profiles to use:
- torch_backend: models will use pytorch checkpoints and backend.
- triton_backend: triton will operate models and inference process via API.

```bash
docker compose --profile torch_backend up -d --build
docker compose --profile triton_backend up -d --build
```

Bugfix for ["Failed to initialize NVML: Unknown Error"](https://bbs.archlinux.org/viewtopic.php?id=266915) when running `nvidia-smi` inside an api container.