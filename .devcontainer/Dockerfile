# syntax=docker/dockerfile:1
#
# Development container for Basalt: the CUDA 13 devel toolkit and the build
# tools, on Ubuntu 24.04, which carries the GCC 13 and Python 3.12 the engine
# builds with (docs/platforms.md).
#
# The workspace is mounted into the container by the dev container tooling, so
# nothing is copied in here; the image holds the toolchain alone. The venv is
# made in the workspace by postCreateCommand in devcontainer.json.
#
# The host needs an NVIDIA Blackwell GPU (compute capability 12.0) and a driver
# of the R580 branch or newer for the GPU tests and for serving;
# devcontainer.json passes the cards through with --gpus all. Building needs no
# GPU: the engine is compiled for sm_120 with no device present.

ARG CUDA_TAG=13.4.3

FROM nvidia/cuda:${CUDA_TAG}-devel-ubuntu24.04

# cmake, ninja and ccache are the build tools, git for the repository itself,
# python3 and python3-venv for the venv. The FFmpeg libraries are what the
# server loads at run time for video input, as the release image carries them.
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates cmake git ccache \
        ninja-build python3 python3-venv \
        libavcodec60 libavformat60 libavutil58 libswscale7 \
    && rm -rf /var/lib/apt/lists/*