# Instant Meshes Remesher Docker

  

A Docker-based tool for quad remeshing 3D models (OBJ/PLY/STL/GLB) using Instant Meshes. Supports auto-conversion of GLB to OBJ via Assimp and an “auto” mode to select optimal vertex count.

  

***

  

## Features

  

- **Automatic GLB → OBJ conversion**

- **Quad remeshing** with Instant Meshes

- **Auto-detect vertex count** based on original mesh size

- **Simple CLI**: `remesh.sh <input> <output> [vertices|auto]`

  

***

  

## Prerequisites

  

- Docker installed on your system

- A GLB, OBJ, PLY, or STL file to remesh

  

***

  

## Installation

  

1. **Clone or copy** the Dockerfile to your local machine under a folder, e.g., `docker-remesher/`.

2. **Navigate** to the folder:

  

```bash

cd docker-remesher

```

  

3. **Build** the Docker image:

  

```bash

docker build -t remesher:latest -f Dockerfile.remesher .

```

  
  

***

  

## Usage

  

1. **Prepare directories** on your host:

  

```bash

mkdir -p input output

```

  

2. **Place** your model file in `input/`.

    - Supported formats: `.glb`, `.obj`, `.ply`, `.stl`

    - Example:

  

```bash

cp /path/to/model.glb input/test.glb

```

  

3. **Run** the remesher:

    - **Fixed vertex count**

  

```bash

docker run --rm \

  -v $(pwd)/input:/input:ro \

  -v $(pwd)/output:/output \

  remesher:latest \

  /input/test.glb /output/test_remeshed.obj 10000

```

  

    - **Auto vertex mode** (50% of original mesh vertices):

  

```bash

docker run --rm \

  -v $(pwd)/input:/input:ro \

  -v $(pwd)/output:/output \

  remesher:latest \

  /input/test.glb /output/test_auto.obj auto

```

  

4. **Check** the `output/` folder:

  

```bash

ls output/

# test_remeshed.obj

# test_auto.obj

```

  
  

***

  

## remesh.sh Script

  

- **Arguments**

  

1. `<input>`: Path to your model (`.glb`, `.obj`, `.ply`, `.stl`)

2. `<output>`: Desired `.obj` output path

3. `[vertices|auto]`: Number of target vertices, or `auto` for 50% of original

- **Behavior**

    - Converts GLB to OBJ if needed

    - Computes target vertices (`auto` = half of original)

    - Runs Instant Meshes with preset parameters (`-d -c 6 -S 2 --boundaries`)

  

***

  

## Customization

  

- **Vertex fraction** in auto mode: Adjust the divisor in the script

- **Instant Meshes flags**: Modify `-c` (crease angle), `-S` (smoothing), or add flags in `remesh.sh`

- **Datasets**: Pre-downloaded in `/opt/datasets` for advanced features

  

***

  

## Troubleshooting

  

- **URL or download errors**: Ensure the S3 links in the Dockerfile are unwrapped (no `[]`)

- **Assimp conversion fails**: Verify `assimp-utils` is installed and input file is valid

- **Permission issues**: Try running with `sudo` or check Docker volume permissions

  

***
