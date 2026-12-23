################################################################################
# Dockerfile that builds 'yanwk/comfyui-extras:nunchaku-r1'.
# Used for compiling fastvideo-kernel.
################################################################################

ARG REGISTRY=docker.io

FROM ${REGISTRY}/yanwk/comfyui-boot:cu134-megapak-pt216-base2 AS buildingStage

WORKDIR /WORK/wheels

# Limit CPU/RAM usage during builds. Set to 1 to avoid crash on GitHub CI.
ARG MAX_JOBS=3

################################################################################

RUN git clone --depth=1 --no-tags --recurse-submodules --shallow-submodules \
https://github.com/nunchux-ai/nunchaku.git \
/WORK/nunchaku

WORKDIR /WORK/nunchaku

ENV TORCH_CUDA_ARCH_LIST='7.5;8.0;8.6;8.9+PTX;12.0+PTX'
ENV NUNCHAKU_INSTALL_MODE=ALL
ENV NUNCHAKU_BUILD_WHEELS=1

RUN pip install \
build ninja cache-dit controlnet-aux "datasets<4" facexlib insightface onnxruntime \
opencv-python pre-commit pytest pytest-rerunfailures timm torchmetrics

RUN pip install "git+https://github.com/huggingface/image_gen_aux.git"

RUN python3.13 -m build --wheel --no-isolation --outdir /WORK/wheels .

################################################################################
# Save the result
FROM ${REGISTRY}/library/alpine:latest AS savingStage

LABEL maintainer="YAN Wenkun <code@yanwk.fun>"

COPY --from=buildingStage /WORK /WORK
