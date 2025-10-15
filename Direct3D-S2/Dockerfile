# Direct3D-S2 Docker Environment
FROM nvidia/cuda:12.1.0-devel-ubuntu22.04

LABEL name="direct3d-s2" maintainer="direct3d-s2"

# Create workspace folder and set it as working directory
RUN mkdir -p /workspace
WORKDIR /workspace

# Update package lists and install dependencies
RUN apt-get update && apt-get install -y \
    build-essential \
    git \
    git-lfs \
    wget \
    vim \
    nano \
    unzip \
    pkg-config \
    cmake \
    curl \
    libegl1-mesa-dev \
    libglib2.0-0 \
    libglvnd0 \
    libgl1 \
    libglx0 \
    libegl1 \
    libgles2 \
    libglvnd-dev \
    libgl1-mesa-dev \
    libegl1-mesa-dev \
    libgles2-mesa-dev \
    mesa-utils-extra \
    libeigen3-dev \
    python3-dev \
    python3-setuptools \
    libcgal-dev \
    libsparsehash-dev \
    && rm -rf /var/lib/apt/lists/*

# Set environment variables
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
ENV LD_LIBRARY_PATH=/usr/lib64:$LD_LIBRARY_PATH
ENV PYOPENGL_PLATFORM=egl

# Set CUDA environment variables
ENV CUDA_HOME=/usr/local/cuda
ENV PATH=${CUDA_HOME}/bin:${PATH}
ENV LD_LIBRARY_PATH=${CUDA_HOME}/lib64:${LD_LIBRARY_PATH}
ENV TORCH_CUDA_ARCH_LIST="6.0;6.1;7.0;7.5;8.0;8.6;8.9;9.0"

# Limit parallel compilation to avoid OOM
ENV MAX_JOBS=2

# Install Miniforge (conda-forge by default, no TOS issues)
RUN wget https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh && \
    chmod +x Miniforge3-Linux-x86_64.sh && \
    ./Miniforge3-Linux-x86_64.sh -b -p /workspace/miniforge3 && \
    rm Miniforge3-Linux-x86_64.sh

# Update PATH environment variable
ENV PATH=/workspace/miniforge3/bin:${PATH}

# Initialize conda
RUN conda init bash

# Set conda to always auto-approve
RUN conda config --set always_yes true

# Create and activate conda environment
RUN conda create -n direct3d-s2 python=3.10 -y && echo "source activate direct3d-s2" > ~/.bashrc
ENV PATH=/workspace/miniforge3/envs/direct3d-s2/bin:$PATH

# Install conda packages
RUN conda install Ninja -y
RUN conda install cuda -c nvidia/label/cuda-12.1.0 -y
RUN conda install libstdcxx-ng -y

# Install PyTorch with CUDA 12.1 support
RUN pip install torch==2.5.1 torchvision==0.20.1 xformers --index-url https://download.pytorch.org/whl/cu121

# Clone Direct3D-S2 repository
RUN git clone https://github.com/DreamTechAI/Direct3D-S2.git
WORKDIR /workspace/Direct3D-S2

# Install Direct3D-S2 dependencies
RUN pip install -r requirements.txt

# Install additional dependencies
RUN pip install timm kornia gradio

# Install TorchSparse properly with full compilation (CRITICAL - DO NOT SKIP)
RUN cd /workspace && \
    git clone https://github.com/mit-han-lab/torchsparse.git && \
    cd torchsparse && \
    export MAX_JOBS=2 && \
    export TORCH_CUDA_ARCH_LIST="6.0;6.1;7.0;7.5;8.0;8.6;8.9;9.0" && \
    pip install --no-build-isolation . && \
    python -c "import torchsparse; import torchsparse.backend; print('✅ TorchSparse successfully compiled')"

# Modify app.py to use v1.1 (faster) and bind to 0.0.0.0 for Docker access
RUN cd /workspace/Direct3D-S2 && \
    sed -i 's/direct3d-s2-v-1-0/direct3d-s2-v-1-1/g' app.py || true && \
    sed -i 's/demo.launch()/demo.launch(server_name="0.0.0.0", server_port=7860, share=False)/g' app.py || true && \
    echo "✅ App configured for v1.1 model and Docker access"

# Set global library paths to ensure proper linking at runtime
ENV LD_LIBRARY_PATH=/workspace/miniforge3/envs/direct3d-s2/lib:${LD_LIBRARY_PATH}

# Activate conda environment by default
RUN echo "conda activate direct3d-s2" >> ~/.bashrc
SHELL ["/bin/bash", "--login", "-c"]

# Create comprehensive test script
RUN cat > /workspace/test_installation.sh << 'EOF'
#!/bin/bash
echo "🧪 Testing Direct3D-S2 installation..."
echo ""
python -c "import torch; print(f'✅ PyTorch {torch.__version__} with CUDA {torch.version.cuda}')" || echo "❌ PyTorch import failed"
python -c "import torchsparse; import torchsparse.backend; print('✅ TorchSparse with backend loaded successfully')" || echo "❌ TorchSparse backend failed"
python -c "import direct3d_s2; print('✅ Direct3D-S2 imported successfully')" || echo "❌ Direct3D-S2 import failed"
python -c "import timm, kornia, gradio; print('✅ Additional dependencies imported successfully')" || echo "❌ Some dependencies missing"
echo ""
nvidia-smi --query-gpu=name,memory.total --format=csv,noheader || echo "⚠️  GPU not detected"
echo ""
echo "🎉 Installation check complete!"
echo ""
echo "To start the app: cd /workspace/Direct3D-S2 && python app.py"
echo "Then access at: http://localhost:7860"
EOF
RUN chmod +x /workspace/test_installation.sh

# Create manual TorchSparse recompilation script (backup)
RUN cat > /workspace/compile_torchsparse.sh << 'EOF'
#!/bin/bash
echo "🔧 Manual TorchSparse recompilation..."
cd /workspace
rm -rf torchsparse
git clone https://github.com/mit-han-lab/torchsparse.git
cd torchsparse
export MAX_JOBS=2
export TORCH_CUDA_ARCH_LIST="6.0;6.1;7.0;7.5;8.0;8.6;8.9;9.0"
python setup.py clean --all
pip install --no-build-isolation . -v
python -c "import torchsparse; import torchsparse.backend; print('✅ TorchSparse recompiled successfully')"
EOF
RUN chmod +x /workspace/compile_torchsparse.sh

# Create quick start script
RUN cat > /workspace/start_gradio.sh << 'EOF'
#!/bin/bash
cd /workspace/Direct3D-S2
echo "🚀 Starting Direct3D-S2 Gradio interface..."
echo "📍 Access at: http://localhost:7860"
echo "⚡ Using v1.1 model (faster inference)"
echo "💡 Tip: Use 512 resolution for faster generation (~15 min)"
echo ""
python app.py
EOF
RUN chmod +x /workspace/start_gradio.sh

# Set working directory to Direct3D-S2 project
WORKDIR /workspace/Direct3D-S2

# Expose Gradio default port
EXPOSE 7860

# Set default command with helpful instructions
CMD ["/bin/bash", "-c", "echo '╔════════════════════════════════════════════════════════════╗' && \
echo '║     Welcome to Direct3D-S2 Docker Environment! (v1.1)     ║' && \
echo '╚════════════════════════════════════════════════════════════╝' && \
echo '' && \
echo '🧪 Test installation:    /workspace/test_installation.sh' && \
echo '🚀 Start Gradio:         /workspace/start_gradio.sh' && \
echo '🔧 Recompile TorchSparse: /workspace/compile_torchsparse.sh' && \
echo '' && \
echo '📊 Quick Start:' && \
echo '   python app.py' && \
echo '   Then open: http://localhost:7860' && \
echo '' && \
echo '⚡ Performance Tips:' && \
echo '   - Use 512 resolution (~15 min) instead of 1024 (~40 min)' && \
echo '   - v1.1 model is ~2x faster than v1.0' && \
echo '   - Enable remesh=True to reduce triangle count' && \
echo '' && \
/bin/bash"]
