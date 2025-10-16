### What Is a Diffusion Model?

  

A **Diffusion Model** is a type of generative AI that learns to create data (like 3D models) by learning to reverse a gradual noise-adding process. Think of it like watching a video of ink diffusing into water in reverse - instead of seeing clear water become murky, you see murky water gradually become clear and reveal a beautiful image.[^6][^9][^10]

  

**The Core Concept:**[^9][^10][^6]

  

Diffusion models work in two phases:

  

1. **Forward Diffusion (Destruction):** Gradually add noise to real data until it becomes completely random static

2. **Reverse Diffusion (Generation):** Learn to remove noise step-by-step, transforming random static back into coherent data

  

**The Analogy:**

Imagine you have a clear photograph of a chair. You progressively spray it with paint over 1,000 steps until it's completely covered and unrecognizable. A diffusion model learns this destruction process, then learns to reverse it - starting with the painted-over mess and gradually removing paint layers until the original photo reappears.[^10][^9]

  

### The Two Processes in Detail

  

**1. Forward Diffusion Process (Adding Noise)**[^11][^6][^9][^10]

  

This is the **training data preparation** phase where we systematically corrupt clean 3D models.

  

**The Step-by-Step Process:**

  

**Starting Point: Clean 3D Model**

  

```

T=0: Original 3D chair from Objaverse-XL

- Clear voxel representation: 64×64×64 grid

- Each voxel: 0 (empty) or 1 (solid)

- Perfectly represents a chair

```

  

**Adding Noise Gradually (1000 steps):**[^12][^9]

  

```

Step 1 (t=1): Add tiny amount of noise

- Noise variance β₁ = 0.0001 (very small)

- Take each voxel value and add tiny random variation

- Original voxel: 1.0 → After noise: 0.998

- Chair still 99.9% recognizable

  

Step 2 (t=2): Add slightly more noise

- Noise variance β₂ = 0.0002

- Original values getting more corrupted

- Chair 99.8% recognizable

  

Step 10 (t=10):

- Accumulated noise becoming noticeable

- Chair 99% recognizable

- Some voxels starting to look fuzzy

  

Step 100 (t=100):

- Chair 90% recognizable

- Edges getting blurry

- Overall shape still clear

- Some fine details lost

  

Step 300 (t=300):

- Chair 70% recognizable

- Major features (seat, legs, backrest) visible

- Surface details completely gone

- Looks like a blurry sketch

  

Step 500 (t=500):

- Chair 50% recognizable

- Vague furniture shape

- Hard to tell it's specifically a chair

- Lots of random noise throughout

  

Step 700 (t=700):

- Chair 30% recognizable

- Barely looks like furniture

- Mostly random noise

- Faint suggestion of object shape

  

Step 900 (t=900):

- Chair 10% recognizable

- Almost pure noise

- Tiny hint of structure remaining

- Mostly garbage data

  

Step 1000 (t=1000): Pure Random Noise

- Chair 0% recognizable

- Complete static

- No structure whatsoever

- Indistinguishable from random numbers

- Each voxel: random value between 0 and 1

```

  

**The Mathematical Formula:**[^9][^11]

  

```

At each timestep t:

  

x_t = √(1 - β_t) × x_{t-1} + √β_t × ε

  

Where:

- x_t = noisy data at step t

- x_{t-1} = data from previous step

- β_t = noise variance (how much noise to add)

- ε = random Gaussian noise (mean=0, std=1)

  

The √(1 - β_t) term shrinks the original signal

The √β_t term scales the added noise

Together they create progressive degradation

```

  

**Noise Schedule:**[^12][^9]

  

The β values increase gradually across the 1000 steps:

  

```

β_1 = 0.0001

β_2 = 0.0002

β_3 = 0.0003

...

β_500 = 0.015

...

β_1000 = 0.02

  

Early steps: Tiny noise (preserve structure)

Middle steps: Moderate noise (blur details)

Late steps: Heavy noise (destroy everything)

```

  

**Why 1000 Steps?**[^10][^9]

  

- Too few steps (e.g., 10): Jumps too quickly, hard for the network to learn

- Too many steps (e.g., 10,000): Wasteful, takes forever to train and generate

- 1000 steps: Sweet spot - smooth enough to learn, fast enough to be practical

  

**2. Reverse Diffusion Process (Removing Noise)**[^11][^9][^10]

  

This is the **actual generation** phase where we learn to undo the noise addition.

  

**The Learning Objective:**[^9][^10]

  

Train a neural network to predict: "Given noisy data at step t, what did it look like at step t-1?"

  

**Training the Denoising Network:**

  

**Architecture:**[^10][^9]

  

```

Input:

- Noisy 3D voxel grid (64×64×64)

- Timestep t (which noise level we're at)

- Optional: Text condition ("a wooden chair")

  

Network (U-Net architecture in 3D):

├── Encoder (downsample)

│   ├── 3D Convolution: 64×64×64 → 32×32×32

│   ├── 3D Convolution: 32×32×32 → 16×16×16

│   ├── 3D Convolution: 16×16×16 → 8×8×8

│   └── Bottleneck: 8×8×8 (compressed representation)

│

├── Decoder (upsample) with skip connections

│   ├── 3D Deconvolution: 8×8×8 → 16×16×16

│   ├── 3D Deconvolution: 16×16×16 → 32×32×32

│   ├── 3D Deconvolution: 32×32×32 → 64×64×64

│   └── Output: Predicted noise

  

Output:

- Noise prediction (what noise was added at this step)

```

  

**Training Example:**[^9][^10]

  

```

1. Take a real chair from Objaverse-XL

2. Randomly pick timestep t=347

3. Add noise to get x_347 (chair at 34.7% noise level)

4. Feed to network: Network(x_347, t=347)

5. Network predicts: "The noise added was ε_pred"

6. Compare to actual noise: ε_actual

7. Calculate loss: MSE(ε_pred, ε_actual)

8. Backpropagate and update network weights

9. Repeat millions of times for all timesteps and all 10M models

```

  

**What the Network Learns:**[^10][^9]

  

At each timestep, it learns different levels of structure:

  

```

t=900-1000 (Heavy noise):

"Remove random static, reveal basic object category"

Network learns: furniture vs. not furniture

  

t=700-900 (Moderate-heavy noise):

"Remove blur, reveal object type"

Network learns: chair vs. table vs. sofa

  

t=400-700 (Moderate noise):

"Remove fuzziness, reveal major features"

Network learns: has armrests, has wheels, has cushions

  

t=100-400 (Light noise):

"Remove grain, reveal fine details"

Network learns: wood texture, exact curves, joints

  

t=1-100 (Minimal noise):

"Remove final artifacts, polish surface"

Network learns: sharp edges, smooth surfaces

```

  

**The Denoising Formula:**[^11][^9]

  

```

At each reverse step:

  

x_{t-1} = (1/√α_t) × (x_t - ((1-α_t)/√(1-ᾱ_t)) × ε_θ(x_t, t)) + σ_t × z

  

Where:

- x_t = current noisy state

- x_{t-1} = less noisy state (one step cleaner)

- ε_θ = predicted noise from neural network

- α_t = 1 - β_t (signal retention rate)

- ᾱ_t = cumulative product of all α values up to t

- σ_t = noise variance for this step

- z = small random noise (for diversity)

  

Translation: "Subtract predicted noise, add tiny randomness"

```

  
  

### Generation Process After Training

  

**Creating a New 3D Model from Scratch:**[^6][^9][^10]

  

**Step 1: Start with Pure Noise**

  

```

t=1000: Random voxel grid (64×64×64)

Each voxel: random number from Gaussian(0,1)

Looks like: Complete static, no structure whatsoever

```

  

**Step 2: Denoise Iteratively (1000 steps backward)**

  

```

Step 1000 → 999:

Input: Pure noise

Network predicts: "90% of this is noise, 10% might be object"

Remove predicted noise

Result: Slightly less noisy (0.1% structure appears)

  

Step 999 → 998:

Input: 99.9% noise

Network predicts: "This might be furniture"

Remove predicted noise

Result: 0.2% structure (vague blob)

  

Step 990 → 989:

Input: 99% noise

Result: 1% structure (something roundish)

  

Step 950 → 949:

Input: 95% noise

Result: 5% structure (definitely an object)

  

Step 900 → 899:

Input: 90% noise

Result: 10% structure (looks like furniture)

  

Step 800 → 799:

Input: 80% noise

Result: 20% structure (it's a chair!)

  

Step 500 → 499:

Input: 50% noise

Result: 50% structure (chair shape clear, no details)

  

Step 300 → 299:

Input: 30% noise

Result: 70% structure (armrests visible, legs defined)

  

Step 100 → 99:

Input: 10% noise

Result: 90% structure (almost complete chair, slight blur)

  

Step 10 → 9:

Input: 1% noise

Result: 99% structure (sharp chair, tiny grain)

  

Step 1 → 0:

Input: 0.1% noise

Result: 100% clean (perfect 3D chair model!)

```

  

**Final Output:**

A brand new, never-before-seen 3D chair model created from pure randomness!

  

### Conditional Generation (Text-to-3D)

  

**Adding Control with Text Prompts:**[^3][^9][^10]

  

Instead of pure randomness, we can guide the generation with text.

  

**How It Works:**

  

**1. Text Encoding:**

  

```

Text prompt: "a wooden office chair with armrests"

↓

CLIP or T5 text encoder

↓

Text embedding: [512 numbers capturing semantic meaning]

```

  

**2. Conditioning the Network:**

  

```

Modified network input:

- Noisy 3D voxel grid (64×64×64)

- Timestep t

- Text embedding (512 numbers)

  

The network learns:

"Given this noise, this timestep, and this text description,

 what noise should I remove to create an object matching the text?"

```

  

**3. Training with Conditions:**

  

```

1. Take chair from Objaverse-XL

2. Get its description: "modern gaming chair with RGB lights"

3. Encode text to embedding

4. Add noise to chair (get x_t)

5. Network(x_t, t, text_embedding) → predicts noise

6. Compare to actual noise

7. Update network to better match text to objects

```

  

**4. Generation with Text:**

  

```

User input: "Victorian armchair with velvet upholstery"

  

t=1000: Pure noise + text embedding

    ↓ [Denoise guided by "Victorian armchair"]

t=900: Vague furniture shape (Victorian style hints)

    ↓

t=700: Clearly a chair (curved Victorian elements)

    ↓

t=500: Armchair with ornate details

    ↓

t=300: Victorian decorative elements visible

    ↓

t=100: Velvet texture appearing

    ↓

t=0: Complete Victorian velvet armchair!

```

  
  

### 3D-Specific Diffusion Implementations

  

**Approach 1: Voxel Diffusion (Direct 3D)**[^5][^13][^3]

  

```

Operate directly on 64×64×64 voxel grids

Advantages:

✅ True 3D understanding

✅ Consistent geometry from all angles

  

Disadvantages:

❌ Memory intensive (64³ = 262,144 values)

❌ Limited resolution

❌ Slow processing

```

  

**Approach 2: Multi-View Diffusion (2D to 3D)**[^4][^5][^3]

  

```

Diffuse on 2D rendered views, reconstruct 3D

Process:

1. Take 12 rendered views of object

2. Apply 2D diffusion to each view

3. Ensure consistency across views

4. Reconstruct 3D from consistent 2D views

  

Advantages:

✅ Leverages powerful 2D diffusion models

✅ Higher resolution possible

✅ Can use pretrained image diffusers

  

Example: Zero123 model

Input: 1 view of an object

Output: 11 additional consistent views

Result: 12-view set → 3D reconstruction

```

  

**Approach 3: NeRF Diffusion**[^14][^5][^3]

  

```

Diffuse on NeRF representations

Process:

1. Represent 3D as NeRF parameters

2. Apply diffusion to NeRF latent space

3. Decode NeRF to get 3D object

  

Advantages:

✅ Continuous 3D representation

✅ View-consistent by design

✅ Photorealistic rendering

```

  

**Approach 4: Triplane Diffusion**[^5][^3]

  

```

Use three 2D feature planes (XY, XZ, YZ)

These planes encode 3D information efficiently

  

Process:

1. Represent 3D object as 3 feature planes

2. Apply 2D diffusion to each plane simultaneously

3. Decode triplanes to 3D voxels/mesh

  

Advantages:

✅ More efficient than full 3D

✅ Better than pure 2D (has 3D awareness)

✅ Good quality-speed tradeoff

```

  
  

### Score Distillation Sampling (SDS) for 3D

  

**A Revolutionary Technique:**[^3][^5]

  

SDS uses a pretrained 2D diffusion model (like Stable Diffusion) to guide 3D generation without any 3D training data!

  

**How DreamFusion/SDS Works:**[^3]

  

```

Goal: Generate 3D model from text "a hamburger"

  

1. Initialize: Random 3D NeRF

  

2. Render: Create 2D image from random viewpoint

   NeRF → Render → Blurry mess image

  

3. Add noise: Make it noisy at timestep t

   Blurry mess → Add noise → Very noisy image

  

4. Denoise with 2D model: Use Stable Diffusion

   Stable Diffusion says: "To make this look like a hamburger,

   move pixels in these directions..."

5. Calculate gradient:

   "If I change the 3D NeRF this way, the 2D rendering

   will look more like a hamburger"

  

6. Update NeRF: Adjust 3D parameters

  

7. Repeat 10,000 times from different angles

  

Result: NeRF that renders as a hamburger from all angles!

```

  

**The Magic:**[^3]

No 3D training data needed! The 2D model's knowledge transfers to 3D through multi-view optimization.

  

### Training Diffusion Models on Objaverse-XL

  

**The Complete Pipeline:**[^15][^5][^3]

  

**Dataset Preparation:**

  

```

From Objaverse-XL: 10.2 million 3D models

For each model:

- Convert to 64×64×64 voxel grid

- Normalize (center and scale)

- Generate 12 rendered views (512×512 images)

- Extract text descriptions (if available)

```

  

**Training Loop:**[^9][^10]

  

```

For 500,000 iterations:

  

1. Sample batch of 32 models from Objaverse-XL

  

2. For each model:

   a. Randomly pick timestep t (1 to 1000)

   b. Add noise to get x_t

   c. Feed (x_t, t, text) to network

   d. Network predicts noise ε_pred

   e. Compare to actual noise ε_actual

   f. Calculate loss: ||ε_pred - ε_actual||²

  

3. Average loss across batch

  

4. Backpropagate through network

  

5. Update weights with Adam optimizer

  

6. Log progress every 1000 iterations

  

7. Save checkpoint every 10,000 iterations

```

  

**Training Resources:**[^3]

  

- **Time:** 2-4 weeks on 8× A100 GPUs

- **Memory:** ~40 GB per GPU

- **Dataset:** 150 TB (full Objaverse-XL)

- **Compute:** ~5,000 GPU-hours

- **Cost:** \$10,000-20,000 in cloud compute

  
  

### Advantages of Diffusion Models for 3D

  

**Strengths:**[^16][^17][^6][^3]

  

1. **State-of-the-Art Quality:** Currently produces the best 3D generation results[^5][^3]

2. **Stable Training:** Unlike GANs, always converges[^6]

3. **Flexible Conditioning:** Easy to add text, image, or sketch guidance[^3]

4. **Iterative Refinement:** Can generate progressively, seeing intermediate results[^9]

5. **Mode Coverage:** Generates diverse outputs, no mode collapse[^6]

6. **Controllable:** Can guide generation at any step[^10][^9]

  

**Weaknesses:**[^5][^6][^3]

  

1. **Slow Generation:** Requires 1000 forward passes (seconds to minutes)[^10][^9]

2. **Memory Intensive:** Storing 1000 noise levels uses lots of RAM[^3]

3. **Training Cost:** Requires massive compute resources[^5]

4. **Resolution Limits:** Hard to do high-res 3D (memory constraints)[^3]

  

### Real-World Applications

  

**DreamFusion (Google, 2022):**[^3]

  

- Text-to-3D using only 2D diffusion model

- "A panda making latte art"

- Generated photorealistic 3D models

  

**Point-E (OpenAI, 2022):**

  

- Fast 3D point cloud generation

- 1-2 minutes per model

- Lower quality but practical speed

  

**Shap-E (OpenAI, 2023):**

  

- Text and image to 3D

- Generates implicit representations

- Seconds per model

  

**Magic3D (NVIDIA, 2023):**[^3]

  

- High-resolution text-to-3D

- Two-stage: coarse then fine

- Publication-quality results

  

**Recent (2024-2025):**[^4][^5][^3]

  

- Gen-3Diffusion: Single image to 3D in 22 seconds

- Multi-view diffusion models

- 3D Gaussian splatting diffusion

- Real-time generation approaching

  

***

  

## Summary: How Diffusion Models Work for 3D

  

```

FORWARD DIFFUSION (Training Data Prep):

Clean 3D Chair

    → Add tiny noise (step 1)

    → Add more noise (step 2)

    → ... (998 more steps)

    → Pure random noise (step 1000)

  

LEARN TO REVERSE IT:

Neural network learns at each step:

"Given noisy chair at step t, predict the noise added"

  

GENERATION (Inference):

Pure random noise (step 1000)

    → Remove predicted noise (step 999)

    → Remove predicted noise (step 998)

    → ... (998 more steps)

    → Clean 3D chair (step 0)

  

WITH TEXT CONDITIONING:

"A Victorian armchair" (text embedding)

    + Random noise

    → Guided denoising

    → Victorian armchair matching description!

```

  

**The Key Insight:**

By learning to gradually remove noise, the model learns the structure of 3D objects at every level of detail - from basic shapes to fine textures. This makes diffusion models incredibly powerful for generating high-quality 3D content![^6][^9][^10][^3]

  

Diffusion models are currently the state-of-the-art for 3D generation and are used in most modern text-to-3D and image-to-3D systems today.[^5][^3]

<span style="display:none">[^1][^2][^7][^8]</span>

  

<div align="center">⁂</div>

  

[^1]: https://www.nature.com/articles/s41598-025-98705-6

  

[^2]: https://www.youtube.com/watch?v=EoAm1yZR-ao

  

[^3]: https://cg.cs.tsinghua.edu.cn/papers/CVMJ-2025-diffusion.pdf

  

[^4]: https://yuxuan-xue.com/gen-3diffusion/

  

[^5]: https://www.sciopen.com/article/10.26599/CVM.2025.9450452

  

[^6]: https://www.ibm.com/think/topics/diffusion-models

  

[^7]: https://lilianweng.github.io/posts/2024-04-12-diffusion-video/

  

[^8]: https://en.wikipedia.org/wiki/Diffusion_model

  

[^9]: https://www.sapien.io/blog/how-diffusion-models-work-a-detailed-step-by-step-guide

  

[^10]: https://www.exxactcorp.com/blog/deep-learning/diffusion-and-denoising-explaining-text-to-image-generative-ai

  

[^11]: https://www.geeksforgeeks.org/data-science/denoising-diffusion-probabilistic-models/

  

[^12]: https://milvus.io/ai-quick-reference/how-do-diffusion-models-handle-different-types-of-noise-during-sampling

  

[^13]: http://3dgan.csail.mit.edu

  

[^14]: https://openaccess.thecvf.com/content/ICCV2023/papers/Chen_Single-Stage_Diffusion_NeRF_A_Unified_Approach_to_3D_Generation_and_ICCV_2023_paper.pdf

  

[^15]: https://arxiv.org/html/2307.05663

  

[^16]: https://www.alpha3d.io/kb/3d-modelling/nerf-gan-diffusion-models/

  

[^17]: https://www.ibm.com/think/topics/generative-adversarial-networks