################################################################################
# Dockerfile that builds 'yanwk/comfyui-extras:fastvideo-kernel-py313-r3'.
# Used for compiling fastvideo-kernel.
################################################################################

ARG REGISTRY=docker.io

FROM ${REGISTRY}/yanwk/comfyui-boot:cu134-megapak-pt216-base2 AS buildingStage

WORKDIR /WORK/wheels

# Limit CPU/RAM usage during builds. Set to 1 to avoid crash on GitHub CI.
ARG MAX_JOBS=2

################################################################################

RUN pip install uv build scikit-build-core

RUN git clone --depth=1 --no-tags --recurse-submodules --shallow-submodules \
https://github.com/hao-ai-lab/FastVideo.git \
/WORK/FastVideo

WORKDIR /WORK/FastVideo/fastvideo-kernel

# Override requires
RUN sed -i \
's/torch==2.12.0/torch==2.16.0+cu134/g' \
pyproject.toml

# Fix for CMAKE missing package configuration file (covered in the base image)
# ENV CMAKE_PREFIX_PATH=/usr/local/lib64/python3.13/site-packages/torch/share/cmake
# ENV CUDACXX=$CUDA_HOME/bin/nvcc

ARG TORCH_CUDA_ARCH_LIST='8.0;8.6;8.9+PTX;10.0;12.0+PTX'
ARG CMAKE_ARGS="-DFASTVIDEO_KERNEL_BUILD_EXTENSION=ON"

RUN python3.13 -m build --wheel --no-isolation --outdir /WORK/wheels .

################################################################################
# Save the result
FROM ${REGISTRY}/library/alpine:latest AS savingStage

LABEL maintainer="YAN Wenkun <code@yanwk.fun>"

COPY --from=buildingStage /WORK /WORK
