# ==============================================================================
# TRELLIS 3D Generation - Docker Image
# ==============================================================================
# Description: Production-ready Docker image for Microsoft TRELLIS
#              Image-to-3D generation with CUDA 12.1 support
# GPU Support: RTX 3000/4000 series (Ampere/Ada Lovelace architectures)
# Author: Custom build for RTX 4080
# Version: 1.0
# ==============================================================================

FROM nvidia/cuda:12.1.0-cudnn8-devel-ubuntu22.04

# ==============================================================================
# Environment Configuration
# ==============================================================================

ENV DEBIAN_FRONTEND=noninteractive \
    CUDA_HOME=/usr/local/cuda-12.1 \
    PATH=${CUDA_HOME}/bin:${PATH} \
    LD_LIBRARY_PATH=${CUDA_HOME}/lib64:${LD_LIBRARY_PATH} \
    ATTN_BACKEND=flash-attn \
    SPCONV_ALGO=native \
    PYTHONUNBUFFERED=1 \
    TORCH_CUDA_ARCH_LIST="8.0;8.6;8.9" \
    FORCE_CUDA="1"

# Fix for apt repository timestamp validation errors
RUN echo 'Acquire::Check-Valid-Until "false";' > /etc/apt/apt.conf.d/99no-check-valid-until

# ==============================================================================
# System Dependencies Installation
# ==============================================================================

RUN apt-get update && apt-get install -y \
    # Build tools
    git \
    wget \
    build-essential \
    cmake \
    ninja-build \
    gcc-11 \
    g++-11 \
    # Python
    python3.10 \
    python3.10-venv \
    python3-pip \
    # Graphics libraries
    libgl1-mesa-glx \
    libglib2.0-0 \
    libsm6 \
    libxext6 \
    libxrender-dev \
    libgomp1 \
    # Image processing
    libjpeg-dev \
    zlib1g-dev \
    # Text editor for manual fixes
    nano \
    && rm -rf /var/lib/apt/lists/*

# Set gcc-11 as default (CUDA 12.1 compatibility)
RUN update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-11 100 && \
    update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-11 100 && \
    update-alternatives --install /usr/bin/python python /usr/bin/python3.10 1 && \
    update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.10 1

# ==============================================================================
# TRELLIS Repository Setup
# ==============================================================================

WORKDIR /workspace

# Clone TRELLIS with all submodules
RUN git clone --recurse-submodules https://github.com/microsoft/TRELLIS.git && \
    cd TRELLIS && \
    git submodule update --init --recursive

WORKDIR /workspace/TRELLIS

# ==============================================================================
# Python Environment Setup
# ==============================================================================

# Create virtual environment
RUN python3.10 -m venv /opt/trellis-env

ENV PATH=/opt/trellis-env/bin:${PATH}

# Upgrade pip and build tools
RUN pip install --no-cache-dir --upgrade pip setuptools wheel

# ==============================================================================
# PyTorch Installation (CUDA 12.1)
# ==============================================================================

RUN pip install --no-cache-dir \
    torch==2.4.0 \
    torchvision==0.19.0 \
    --index-url https://download.pytorch.org/whl/cu121

# ==============================================================================
# Core Dependencies
# ==============================================================================

RUN pip install --no-cache-dir \
    # Image processing
    pillow \
    imageio \
    imageio-ffmpeg \
    opencv-python-headless \
    rembg \
    onnxruntime \
    # Scientific computing
    scipy \
    numpy \
    # 3D processing
    trimesh \
    open3d \
    xatlas \
    pyvista \
    pymeshfix \
    # Utilities
    tqdm \
    easydict \
    ninja \
    igraph \
    transformers

# ==============================================================================
# Specialized ML Libraries
# ==============================================================================

# Install utils3d
RUN pip install --no-cache-dir \
    git+https://github.com/EasternJournalist/utils3d.git@9a4eb15e4021b67b12c460c7057d642626897ec8

# Install xformers (memory-efficient attention)
RUN pip install --no-cache-dir \
    xformers==0.0.27.post2 \
    --index-url https://download.pytorch.org/whl/cu121

# Install flash-attention (faster attention mechanism)
RUN pip install --no-cache-dir flash-attn --no-build-isolation

# Install kaolin (NVIDIA 3D deep learning library)
RUN pip install --no-cache-dir \
    kaolin -f https://nvidia-kaolin.s3.us-east-2.amazonaws.com/torch-2.4.0_cu121.html

# ==============================================================================
# CUDA Extensions Installation
# ==============================================================================

RUN mkdir -p /tmp/extensions

# nvdiffrast - Differentiable rasterizer
RUN git clone https://github.com/NVlabs/nvdiffrast.git /tmp/extensions/nvdiffrast && \
    pip install /tmp/extensions/nvdiffrast

# diffoctreerast - Octree-based rasterizer
RUN git clone --recurse-submodules https://github.com/JeffreyXiang/diffoctreerast.git /tmp/extensions/diffoctreerast && \
    pip install /tmp/extensions/diffoctreerast

# mip-splatting - 3D Gaussian splatting
RUN git clone https://github.com/autonomousvision/mip-splatting.git /tmp/extensions/mip-splatting && \
    pip install /tmp/extensions/mip-splatting/submodules/diff-gaussian-rasterization/

# vox2seq - Optional extension (skip if not present)
RUN if [ -d "/workspace/TRELLIS/extensions/vox2seq" ]; then \
        cp -r /workspace/TRELLIS/extensions/vox2seq /tmp/extensions/vox2seq && \
        pip install /tmp/extensions/vox2seq; \
    else \
        echo "vox2seq not found, skipping (optional component)"; \
    fi

# spconv - Sparse convolution library
RUN pip install --no-cache-dir spconv-cu120

# ==============================================================================
# Gradio Web Interface
# ==============================================================================

RUN pip install --no-cache-dir \
    gradio==4.44.1 \
    gradio_litmodel3d==0.0.1 \
    pydantic==2.10.6

# ==============================================================================
# Application Configuration
# ==============================================================================

# Fix app.py to bind to all interfaces (enable Docker port forwarding)
RUN sed -i 's/demo.launch()/demo.launch(server_name="0.0.0.0", server_port=7860)/' app.py

# Create input/output directories
RUN mkdir -p /workspace/TRELLIS/inputs /workspace/TRELLIS/outputs

# Clean up temporary files
RUN rm -rf /tmp/extensions

# ==============================================================================
# Container Configuration
# ==============================================================================

EXPOSE 7860

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD python -c "import torch; assert torch.cuda.is_available()" || exit 1

ENTRYPOINT ["python"]
CMD ["app.py"]

# ==============================================================================
# Build Information
# ==============================================================================
# Build command:
#   docker build -t trellis:latest .
#
# Run command:
#   docker run --gpus all -p 7860:7860 \
#     -v ./inputs:/workspace/TRELLIS/inputs \
#     -v ./outputs:/workspace/TRELLIS/outputs \
#     trellis:latest
#
# Image size: ~33GB
# GPU Memory: Minimum 16GB VRAM recommended
# ==============================================================================
