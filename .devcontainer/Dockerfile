# syntax=docker/dockerfile:1
#
# Development container for Basalt: the CUDA 13 devel toolkit and the build
# tools, on Ubuntu 24.04, which carries the GCC 13 and Python 3.12 the engine
# builds with (docs/platforms.md).
#
# The workspace is mounted into the container by the dev container tooling.
# Only the requirements files are copied in to install the Python packages in
# the image.
#
# The host needs an NVIDIA Blackwell GPU (compute capability 12.0) and a driver
# of the R580 branch or newer for the GPU tests and for serving;
# devcontainer.json passes the cards through with --gpus all. Building needs no
# GPU: the engine is compiled for sm_120 with no device present.

ARG CUDA_TAG=13.4.3

FROM nvidia/cuda:${CUDA_TAG}-devel-ubuntu24.04

# cmake, ninja and ccache are the build tools, git for the repository itself,
# and python3 for the venv. The FFmpeg libraries are what the
# server loads at run time for video input, as the release image carries them.
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates cmake git ccache \
        ninja-build python3 python3-venv \
        libavcodec60 libavformat60 libavutil58 libswscale7 \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt requirements-test.txt /tmp/
RUN python3 -m venv /opt/basalt-venv \
    && /opt/basalt-venv/bin/pip install --no-cache-dir \
        -r /tmp/requirements-test.txt pytest pytest-xdist \
    && rm /tmp/requirements.txt /tmp/requirements-test.txt

ENV VIRTUAL_ENV=/opt/basalt-venv
ENV PATH="${VIRTUAL_ENV}/bin:${PATH}"