FROM pytorch/pytorch:1.13.1-cuda11.7-cudnn8-runtime

ENV DEBIAN_FRONTEND=noninteractive \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    NUMBA_CACHE_DIR=.numba_cache

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        build-essential \
        git \
        pkg-config \
        libespeak-ng-dev \
        espeak-ng \
        espeak-ng-data \
        libssl-dev && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /workspace

COPY . .

RUN python -m pip install "pip<24.1" setuptools wheel cython==0.29.37 && \
    python -m pip install \
        torch==1.13.1+cu117 \
        torchaudio==0.13.1+cu117 \
        --extra-index-url https://download.pytorch.org/whl/cu117 && \
    python -m pip install \
        pytorch-lightning==1.7.7 \
        torchmetrics==0.11.4 && \
    python -m pip install "piper-phonemize @ git+https://github.com/rhasspy/piper-phonemize.git" && \
    python -m pip install -e src/python
