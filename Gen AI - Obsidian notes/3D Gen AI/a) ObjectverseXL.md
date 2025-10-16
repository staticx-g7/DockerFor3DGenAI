## The Complete Objaverse-XL Process - Detailed Explanation

  

### Phase 1: Planning and Preparation

  

**What Objaverse-XL Is:**

Objaverse-XL is a research project by the Allen Institute for AI that aimed to create the world's largest collection of 3D models for training AI systems. Think of it like creating a massive library where instead of books, they're collecting every 3D model they can find on the internet.[^3][^4][^1]

  

**The Goal:**

Gather millions of diverse 3D objects so that AI models can learn what objects look like in 3D space, how they're structured, and how to generate new ones.[^1][^3]

  

**Why This Matters:**

Before Objaverse-XL, the largest dataset was ShapeNet with only 51,000 models. That's like trying to teach someone about all animals by only showing them 51 pictures. Objaverse-XL provides 10.2 million examples - 200 times more learning material![^4][^1]

  

### Phase 2: Identifying Where 3D Models Live on the Internet

  

**The Research Team's Discovery:**

They identified five major places on the internet where people store 3D models:[^2][^1]

  

**1. GitHub (Software Development Platform)**

  

- **What it is:** A website where programmers share code and files

- **Why 3D models are there:** Game developers, researchers, and hobbyists upload 3D assets for their projects

- **Scale:** Contains about 5.5 million 3D model files scattered across millions of repositories

- **Types of models:** Game assets, character models, architectural elements, research datasets, open-source 3D tools

- **Example:** A game developer might upload all the 3D models for a Unity game project, including trees, buildings, and characters

  

**2. Sketchfab (3D Artist Community)**

  

- **What it is:** A platform specifically for 3D artists to showcase their work, like Instagram for 3D models

- **Why models are there:** Professional and amateur artists upload their creations to build portfolios and share with the community

- **Scale:** About 2 million high-quality 3D models

- **Types of models:** Characters, environments, props, creatures, vehicles - mostly artistic and game-ready

- **Quality level:** Generally very high because these are made by professional artists

- **Example:** A 3D character artist uploads their fantasy dragon model to showcase their skills

  

**3. Thingiverse (3D Printing Community)**

  

- **What it is:** A website where people share designs for 3D printing

- **Why models are there:** Makers and engineers create functional objects that others can print

- **Scale:** Over 1 million printable models

- **Types of models:** Tools, replacement parts, toys, household items, mechanical components

- **Characteristic:** These models are designed to be functional and printable, so they have good, clean geometry

- **Example:** Someone designs a custom phone stand or a replacement knob for a washing machine

  

**4. Polycam (3D Scanning App)**

  

- **What it is:** A smartphone app that lets people scan real-world objects using their phone camera

- **Why models are there:** Users scan objects around them - furniture, statues, buildings, anything physical

- **Scale:** Around 100,000 scanned objects

- **Types of models:** Real-world objects captured through photogrammetry

- **Unique quality:** These represent actual physical objects with realistic proportions and textures

- **Example:** A tourist scans a statue in a museum or someone scans their vintage car

  

**5. Smithsonian Institute (Museum Collection)**

  

- **What it is:** The official Smithsonian museum's digital archive

- **Why models are there:** The museum professionally scanned historical artifacts, fossils, and cultural objects for preservation and education

- **Scale:** About 10,000+ carefully curated models

- **Types of models:** Historical artifacts, dinosaur bones, cultural objects, scientific specimens

- **Quality level:** Extremely high - professional museum-quality scans

- **Example:** A 3D scan of the Wright Brothers' airplane or Abraham Lincoln's life mask

  
  

### Phase 3: Web Crawling - Finding All the Files

  

**How They Found 37 Million Files:**

  

**The Search Strategy:**

The team programmed computers to automatically search these websites for any file with a 3D model extension. Think of it like telling a robot: "Go to every page on GitHub and find anything that ends in .obj, .glb, .fbx, .stl, etc."[^5][^1]

  

**What File Extensions Mean:**

  

- **.glb / .gltf** = Modern 3D format used in web and games (like a JPEG for 3D)

- **.obj** = Older universal format (like a BMP for 3D)

- **.fbx** = Professional format used in game development and animation

- **.stl** = 3D printing format (only geometry, no textures)

- **.blend** = Blender software's native format

- **.ply** = Point cloud format (often from 3D scans)

- **.usdz** = Apple's format for AR/VR

  

**The Crawling Process:**

  

**Step 1: Building the Index**

Imagine you're creating a massive spreadsheet. For each website, the crawler systematically visits every page and records:

  

- "I found a 3D file here!"

- "This is its name"

- "This is its location (URL)"

- "This is how big it is"

- "This is when it was uploaded"

- "This is what license it has"

  

This took about 3 months of continuous searching across all five sources.[^1]

  

**Step 2: Filtering the Initial List**

Out of 37 million files found, they needed to decide which ones were worth downloading:

  

**Too Small = Not Worth It:**

If a file is only 5 KB, it's probably just a test file or a tiny cube, not a real 3D model. They set a minimum size of around 10 KB.[^1]

  

**Too Large = Impractical:**

If a file is 2 GB, it's so complex that it would crash most computers and take forever to process. They set a maximum around 500 MB.[^1]

  

**Accessible = Can Download:**

Some files were in private repositories or behind paywalls. They only took files that were publicly accessible.[^1]

  

**Result:** From 37 million files found, about 14 million passed these initial filters and were worth downloading.[^2][^1]

  

### Phase 4: The Massive Download Operation

  

**Downloading 14 Million Files:**

  

Think of this like downloading 14 million songs, except each "song" is a 3D model file. This is an enormous data transfer operation.[^2][^1]

  

**The Challenge:**

  

- **Volume:** About 150 terabytes of data (150,000 gigabytes)

- **Time:** Downloading one file at a time would take decades

- **Internet bandwidth:** Would clog a normal internet connection for years

  

**Their Solution - Parallel Downloading:**

They used approximately 100 computers running simultaneously, each downloading different files at the same time. Imagine 100 people each downloading different movies simultaneously versus one person downloading them one-by-one.[^1]

  

**The Timeline:**

Even with 100 computers working in parallel, this took about 3 months of continuous downloading, 24 hours a day, 7 days a week.[^1]

  

**What They Got:**

At the end, they had 14 million 3D model files saved on their servers, stored in a massive data warehouse.[^1]

  

### Phase 5: Validation - Testing Every Single File

  

**The Problem:**

Just because a file has a .glb extension doesn't mean it's actually a valid 3D model. Some files are corrupted, some are empty, some are broken.[^5][^1]

  

**The Validation Process:**

  

**Using Blender as a Judge:**

Blender is professional 3D software used by artists and game developers. They used it as their testing tool - if Blender can't open it, it's not usable.[^1]

  

**For Each of the 14 Million Files:**

  

**Test 1: Can It Open?**

Try to import the file into Blender. If Blender crashes or shows an error, the file is invalid.[^1]

  

**Test 2: Does It Contain Geometry?**

Check if there are actual 3D shapes inside. Some files are empty or only contain camera data or lights but no actual objects.[^1]

  

**Test 3: Is the Geometry Reasonable?**

  

- **Too simple:** Less than 3 vertices = not a real 3D model, just a point or line

- **Too complex:** More than 10 million vertices = too detailed, would crash most systems[^1]

  

**Test 4: Can It Be Rendered?**

Try to create a picture (render) of the object. If Blender can't produce an image, the geometry is broken.[^1]

  

**Test 5: Is the Bounding Box Valid?**

Every 3D object exists in a space. If the object's boundaries are infinite or zero, something is wrong with the data.[^1]

  

**The Infrastructure:**

They set up approximately 100 powerful computers, each running Blender, testing thousands of files per day. Each computer would:

  

1. Load a file

2. Run all tests

3. Mark it as valid or invalid

4. Move to the next file

5. Repeat 24/7 for several months[^1]

  

**The Results:**

  

- **Started with:** 14 million downloaded files

- **Passed validation:** 10.2 million files (about 73% success rate)

- **Failed:** 3.8 million files were deleted[^2][^1]

  

**Why Files Failed:**

  

- 22% were corrupted during download

- 8% had broken or empty geometry

- 15% were in formats Blender couldn't properly import

- 5% were so complex they crashed Blender[^1]

  
  

### Phase 6: Deduplication - Removing Copies

  

**The Duplicate Problem:**

  

**Why Duplicates Exist:**

  

- The same 3D model might be uploaded to multiple GitHub repositories

- Artists might post the same model on both Sketchfab and Thingiverse

- People fork (copy) GitHub projects, creating duplicate files

- The same model might exist in multiple file formats (.obj and .glb versions)[^1]

  

**How to Detect Duplicates:**

  

**File Hashing Explained:**

Imagine taking a book and creating a unique fingerprint for it. If two books have the exact same fingerprint, they're identical copies. That's what hashing does for computer files.[^1]

  

**The Process:**

The computer reads every single byte of each 3D model file and mathematically calculates a unique 256-character code (called a SHA-256 hash). If two files produce the exact same hash code, they're perfect duplicates.[^1]

  

**Example:**

  

```

File 1: dragon_model_from_github.glb

Hash: "abc123def456..."

  

File 2: dragon_copy_from_sketchfab.glb  

Hash: "abc123def456..."

  

Same hash = Same file = Delete one copy

```

  

**The Scale:**

They compared the hashes of all 10.2 million valid files against each other. This required comparing each file to every other file - billions of comparisons.[^1]

  

**Results:**

While the paper states they ended with 10.2 million unique models after deduplication, they actually found and removed approximately 4.7 million duplicates from an initial set of about 14.9 million valid files.[^2][^1]

  

### Phase 7: Rendering Multi-View Images

  

**Why This Step Matters:**

  

**The Training Problem:**

AI models don't learn directly from 3D files. They learn from images. But a single photo of an object only shows one angle. To understand a 3D object, AI needs to see it from many angles.[^6][^1]

  

**The Solution:**

For each of the 10.2 million 3D models, they automatically generated 12 different photographs from different camera angles.[^2][^1]

  

**The Rendering Process:**

  

**Camera Setup:**

Imagine placing a 3D model on a turntable (like you see in car commercials). Position a camera at eye level, pointing at the object. Now spin the turntable 30 degrees and take another photo. Repeat 12 times until you've gone full circle.[^1]

  

**For Each Model:**

  

1. Import the 3D model into Blender

2. Center it in the scene

3. Add lighting so you can see it clearly

4. Position camera 5 units away

5. Take photo \#1 (0 degrees)

6. Rotate object 30 degrees

7. Take photo \#2 (30 degrees)

8. Rotate another 30 degrees

9. Take photo \#3 (60 degrees)

10. Continue for all 12 views

11. Save all images[^2][^1]

  

**The Math:**

  

- 10.2 million models

- × 12 views each

- = 122.4 million images total[^1]

  

**The Infrastructure:**

This was the most computationally expensive part. They used approximately 200 computers with powerful graphics cards (GPUs) running Blender continuously for about 6 months.[^1]

  

**Rendering Speed:**

Each image took about 5-10 seconds to render. With 200 machines working in parallel, they could render about 20,000 images per hour, but it still took half a year to complete.[^1]

  

**Storage Requirements:**

Each image was saved at 512×512 pixel resolution as a PNG file (about 500 KB each). Multiply that by 122.4 million images = approximately 600 terabytes of rendered images.[^2][^1]

  

### Phase 8: Metadata Creation

  

**What is Metadata:**

Metadata is "data about data" - information describing each 3D model.[^7][^1]

  

**For Each Model, They Recorded:**

  

**Basic Information:**

  

- Unique identifier (UID) - like a serial number

- Original source (GitHub, Sketchfab, etc.)

- Original URL where it was found

- File format (.glb, .obj, etc.)

- File size in bytes

- Date collected[^1]

  

**Geometric Properties:**

  

- Number of vertices (points in 3D space)

- Number of faces (triangles)

- Bounding box dimensions (width × height × depth)

- Volume (how much 3D space it occupies)

- Surface area

- Whether it has holes (is it "watertight")[^1]

  

**Visual Properties:**

  

- Does it have textures/colors?

- Does it have materials defined?

- Quality score (based on geometry cleanliness)[^1]

  

**Semantic Information:**

They ran AI models to automatically tag each object:

  

- Object category (chair, car, building, etc.)

- Style (realistic, cartoon, low-poly)

- Likely use case (game asset, 3D printing, architectural)[^5][^1]

  

All this information was compiled into a massive database - essentially a searchable catalog of all 10.2 million models.[^1]

  

### Phase 9: Storage and Distribution

  

**The AWS S3 Infrastructure:**

  

**What is S3:**

Amazon S3 (Simple Storage Service) is like a massive warehouse in the cloud where you can store unlimited files. Unlike your computer's hard drive, it's designed to store petabytes of data and let millions of people download simultaneously.[^8][^9]

  

**How They Organized It:**

  

**Folder Structure:**

  

```

objaverse-xl/ (main bucket)

├── github/ (5.5 million objects)

│   ├── annotations.json (metadata)

│   └── files/

│       ├── abc123def456.glb

│       ├── abc123def789.glb

│       └── ... (5.5 million files)

│

├── sketchfab/ (2 million objects)

│   ├── annotations.json

│   └── files/

│

├── thingiverse/ (1 million objects)

├── polycam/ (100k objects)

├── smithsonian/ (10k objects)

│

└── renders/ (122.4 million images)

    ├── abc123def456/

    │   ├── 000.png

    │   ├── 030.png

    │   ├── 060.png

    │   └── ... (12 images)

    └── ... (10.2 million folders)

```

  

**Making It Public:**

They configured S3 to allow anyone in the world to download the files for free (for research purposes). This is unusual - most large datasets are kept private or require payment.[^9][^1]

  

**The Distribution System:**

  

**When You Download a Model:**

  

1. Your computer sends a request: "I want model abc123def456"

2. The request goes over the internet to AWS data centers

3. AWS finds the file in their storage system

4. AWS sends the file back to you

5. File saves on your computer[^8]

  

**Geographic Distribution:**

AWS has data centers all over the world. They replicate the data to multiple locations, so people in Europe, Asia, and America all get fast download speeds.[^9]

  

### Phase 10: Quality Analysis and Documentation

  

**Additional Processing:**

  

**NSFW Filtering:**

They ran automated systems to detect and flag any inappropriate content, ensuring the dataset is safe for research use.[^5][^1]

  

**CLIP Embeddings:**

For each rendered image, they generated "embeddings" - mathematical representations that capture what the image contains. This helps researchers search for similar objects.[^5][^1]

  

**License Tracking:**

They documented which license each original file had (MIT, Creative Commons, GPL, etc.) so users know the legal terms.[^1]

  

**Research Paper:**

They wrote a detailed academic paper explaining their methodology, published the statistics, and released all documentation.[^3][^1]

  

## The Final Product

  

**What You Get When You Use Objaverse-XL:**

  

Access to 10.2 million diverse 3D objects covering virtually every category of object humans have modeled:

  

- Furniture, vehicles, buildings

- Characters, creatures, plants

- Tools, mechanical parts, electronics

- Historical artifacts, natural objects

- Abstract art, game assets, scientific models[^4][^1]

  

Each with:

  

- The original 3D file

- 12 rendered views from different angles

- Complete metadata

- Free, open access for research[^1]

  
  

## Why This Matters for AI

  

**Training Data Quality:**

Before Objaverse-XL, 3D AI models were trained on tiny datasets and couldn't generalize well. Now, with 200x more training data, AI can learn:

  

- What objects look like from all angles

- How different object categories are structured

- The relationship between 2D images and 3D geometry

- How to generate entirely new 3D objects[^4][^1]

  

This breakthrough enabled systems like Point-E, Shap-E, Zero123, and many others to generate high-quality 3D models from text or images.
