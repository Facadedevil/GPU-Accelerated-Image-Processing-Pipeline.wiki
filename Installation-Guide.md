
This guide explains how to install and set up the GPU-accelerated image processing pipeline.

## System Requirements

- CUDA-capable GPU with compute capability 6.0+
- NVIDIA driver version 450.0 or higher
- CUDA Toolkit 11.0 or higher
- For Python implementation: Python 3.7+ and PyTorch 1.9+

## Python Implementation

### Option 1: Installing from PyPI (Recommended)

```bash
pip install gpu-image-processing
```

### Option 2: Installing from Source

```bash
# Clone the repository
git clone https://github.com/Facadedevil/GPU-Accelerated-Image-Processing-Pipeline.git
cd GPU-Accelerated-Image-Processing-Pipeline

# Install dependencies
pip install -r python/requirements.txt

# Install in development mode
pip install -e .
```

## CUDA Implementation

### Option 1: Using CMake (Recommended)

```bash
# Navigate to CUDA directory
cd cuda

# Create build directory
mkdir build && cd build

# Configure and build
cmake ..
make

# Install (optional)
make install
```

### Option 2: Using Makefile

```bash
# Navigate to CUDA directory
cd cuda

# Build library and examples
make

# Run tests (optional)
make run_tests
```

## Verifying Installation

To verify that the installation was successful:

### Python

```python
from gpu_image_processing import GPUImageProcessor

# Check if GPU is available
processor = GPUImageProcessor()
print(f"GPU available: {processor.is_gpu_available()}")
```

### CUDA

```bash
# Run the basic example
./bin/basic_example

# Check output for successful execution
```

## Troubleshooting

### Common Issues

1. **CUDA not found**: Ensure CUDA Toolkit is installed and in your PATH
2. **Compilation errors**: Check that your NVIDIA driver is compatible with the CUDA version
3. **Runtime errors**: Verify that your GPU has compute capability 6.0+

If you encounter any other issues, please open an issue on our [[GitHub repository](https://github.com/Facadedevil/GPU-Accelerated-Image-Processing-Pipeline/issues)](https://github.com/Facadedevil/GPU-Accelerated-Image-Processing-Pipeline/issues).