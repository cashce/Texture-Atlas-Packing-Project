# Texture Atlas Packing Project
4 December 2026  
**By Caroline Cash**  
Independent student research project exploring the atlas packing problem and traditional heuristic packing algorithms, as well as designing a genetic algorithm for packing textures.
# I. Overview
This project aims to demonstrate the usage of 4 heuristic packing algorithms and a genetic packing algorithm for rectangular 2D textures in an atlas. In addition to the packing algorithms, a shape generator was created for easier testing of the algorithms. Files pertaining to the demonstration of the genetic algorithm are listed in Section III. Genetic Algorithm Demonstration.

---
# II. Packing Algorithms
* **Note:** See Section *V. Usage Instructions* for code examples of the following algorithms.

The following algorithms can be used to pack rectangular shapes. The first four heuristic algorithms are found in the Texture Atlas Packer Class. The genetic algorithm is found in the Genetic Atlas Packer Class. For either class, textures that cannot fit into the atlas will not be packed.
## A. Greedy Approach
The greedy algorithm is an approach defined by simple rules. Each texture is packed based on a Top-Left fit heuristic, i.e., the first texture is packed to the top-left corner of the atlas, and the next textures are packed to the leftmost side of the highest point in the atlas; if the highest point of the atlas cannot fit the texture, the next highest point is checked until the texture can be fit.  This implementation does not allow for rotations of the textures being packed.
## B. Skyline Algorithm
The skyline algorithm also packs with a Top-Left fit heuristic; unlike the greedy algorithm, it allows $90\degree$ rotations of the rectangles being packed and tracks the *skyline*. The *skyline* tracks the bottom contour of all packed rectangles, which leaves the area under the *skyline* as available space for packing. Initially, the *skyline* spans across the top edge of the atlas and is updated in segments as rectangles are packed based on least wasted space. Any empty space above the *skyline* is not tracked and can not be used for packing textures.
## C. Guillotine Algorithm
The guillotine algorithm works by dividing up empty space into rectangles after each shape is packed. Textures are packed based on the Top-Left fit heuristic within free space regions, and $90\degree$ rotations of rectangles being packed are allowed. For each texture to be packed, the free regions created are iterated across, and the region with the Best-Area fit is selected. The remaining empty space of the selected free region is divided into other rectangular free regions.
## D. MaxRects Algorithm
The MaxRects algorithm works similarly to the guillotine algorithm. However, free regions are divided up into maximal rectangles and are allowed to overlap with other free space regions, which allows for a larger, more inclusive search space for packing compared to guillotine and skyline. Textures are packed based on the Top-Left fit heuristic within free space regions, and $90\degree$ rotations of rectangles being packed are allowed.
## E. Genetic Algorithm
Genetic algorithms (GAs) are metaheuristic algorithms that provide a general framework for solving a problem heuristically, but can be altered to provide solutions across various domains. GAs work iteratively; first, a population of potential solutions is randomly generated and scored with a fitness function. The best-performing members of the solution pool are chosen for reproduction, where a child solution is created by crossover and mutation. Crossover is the manipulation of the parents' features to determine the features of the child solution, and mutation is an operation that changes these features at random. Once the child solution is created, the weakest members of the population are erased, and the child is added to the population. This process of scoring, selection, reproduction, and elitism is repeated for a set number of iterations or until a specified fitness score is reached.

The Genetic Atlas Packer (GAP) class uses a variation of the skyline packing algorithm from the Texture Atlas Packer class; this variation doesn't allow for rotations of shapes being packed. Like the algorithms of the Texture Atlas Packer class, the algorithm takes a set of textures or rectangles to be packed, but the GAP initializes a population of different packing permutations for the GA to use. Two fitness functions are available to use: an empty-space calculation and a skyline fitness score that calculates the remaining packing space under the skyline and penalizes packing patterns that do not pack all of the rectangles. Two solutions are chosen during selection and one child is created each iteration. The crossover operation takes a random subset of the packing pattern from the first parent to make the child solution's packing pattern and fills in the remaining pattern with the leftover rectangles from the second parent. The mutation operation randomly rotates the rectangles in the packing pattern by $90\degree$. The child solution replaces the worst-performing member of the population, and the algorithm runs for a set number of iterations.

## F. Comparison of Algorithms
The following simulation was run using 20 rectangles generated from the Shape Generator Class with the minimum side length set to 20 and the maximum side length set to 200. The Shape Generator class was initialized with a random seed of 42, and an atlas size of 512px by 512px was used to pack each of the 20 random sets of generated rectangles. The rectangles were not sorted before packing.

The genetic algorithm was run with a random seed of 42 and its standard parameters: population size of 20, crossover rate of 0.8, mutation rate of 0.1, empty space fitness calculation, and 50 generations.

See the `test.py` file to run the benchmark tests and configure different parameters.

| Algorithm  | Avg. Execution Time (s) | Avg. Empty Space |
| ---------- | ----------------------- | ---------------- |
| Greedy     | 1.593840                | 0.25             |
| Skyline    | 0.000552                | 0.25             |
| Guillotine | 0.000526                | 0.38             |
| MaxRects   | 0.000730                | 0.23             |
| Genetic    | 0.024383                | 0.17             |  

The results show that the Greedy algorithm performs efficiently when packing rectangles; however, it is by far the slowest-executing algorithm of the group. Skyline and MaxRects execute much faster than the Greedy algorithm and produce similar leftover space proportions. The weakest performer, Guillotine, likely struggles because it divides empty space in the atlas into non-overlapping rectangles, whereas MaxRects tracks maximal free rectangles, which can overlap with other free rectangles in the list. While the Genetic algorithm does not pack the fastest, it does best at minimizing the empty space after packing in a much faster manner than greedy.

---
# III. Genetic Algorithm Demonstration
Several files in the project pertain to a demonstration of the capabilities of GAP compared to Blender's packing algorithm. `demo.py` reads in the packed atlas from Blender (Vampire.png or Vampire_diffuse_transparent.png from the PackedTexture folder), unpacks the textures into the UnpackedTextures folder, repacks the extracted textures using GAP, and exports the repacked atlas into the PackedTexture folder. 
* GA_packed.png — packed textures using GAP
* GA_packed_UV_maps.png — packed UV maps using GAP
* GA_packed_rect_maps.png — packed UV maps' bounding boxes (colored for easy visualization) using GAP 
## Unpacking Packed Textures
The `manual_unpacker.py` file contains an `unpack_atlas()` function that extracts the textures from a packed atlas by extracting every distinct object from the transparent background of the sprite sheet and exports the extracted texture to a specified folder.
## Tuning Parameters of GAP
The `demo_param_tuning.py` file uses the unpacked textures of the Blender packed atlas and runs GAP in order to find the optimal parameters for the algorithm: mutation rate, crossover rate, population size, and number of generations are found, and trend graphs are exported to the param_tuning_visuals folder.

---
# IV. Installation Instructions
This project is developed in Python.

Dependencies needed to run this project:
```
pip install numpy cv2 deap
```

---
# V. Usage Instructions
To use the algorithms in this project, either create rectangles from the Shape Generator class or read in the files from disk.
## Shape Generator
```
seed = 42
num_rects = 50
min_size = 25
max_size = 200

generator = ShapeGenerator(seed)
rectangles = generator.generate_rectangles(num_rects, min_size, max_size)
```
## Reading Textures from Disk
To upload textures from disk, ensure that the image files are stored in a folder and are PNG or JPG files.
```
folder_path = "path/to/folder"
textures = [f for f in os.listdir(folder_path) if f.endswith(('.png', '.jpg'))]
```

--- 
Texture Atlas Packer and Genetic Atlas Packer both support the packing of generated shapes and textures from disk.
## Texture Atlas Packer
```
##--------------- RUN 1 OF THE FOLLOWING ---------------

## generated shapes
atlas_packer = TextureAtlasPacker(rectangles)

## textures from disk
atlas_packer = TextureAtlasPacker(textures, folder_path)

##------------------------------------------------------
##-------- TEXTURE ATLAS PACKER FUNCTIONALITIES --------

SORT_BY = "none"
# sorting options -> "none", "area", "perimeter", "shortest side", "longest side"
atlas_packer.sort_texture_dimensions(SORT_BY)

ATLAS_WIDTH = 2048
ATLAS_HEIGHT = 2048
# standard atlas dimension is 1024x1024
atlas_packer.set_atlas_dimensions(ATLAS_WIDTH, ATLAS_HEIGHT)

ALGORITHM = "skyline"
# algorithm options -> "greedy", "skyline", "maxrects", "guillotine"
atlas_packer.pack(ALGORITHM)

# visualizes atlas in new window after packing
atlas_packer.visualize_atlas()
```

## Genetic Atlas Packer
```
##-------- GENETIC ATLAS PACKER FUNCTIONALITIES --------

# preset parameter values are filled in below
# fitness_fn options -> "skyline fitness" or None (empty_space)
genetic_packer = GeneticAtlasPacker(textures, pop_size=20, cx_rate=0.8,
	mut_rate=0.1,
	algorithm="skyline",
	seed=42,
	fitness_fn=None,
	atlas_width=1024,
	atlas_height=1024,
)

# generations preset to 50
# runs genetic algorithm with specified parameters from above
genetic_packer.run(generations=50)

# returns best packing permutation
genetic_packer.pack_best()

# returns empty space of best packed atlas
genetic_packer.empty_space()

# visualizes best packed atlas
# update folder_path if using textures from disk
genetic_packer.visualize_atlas(folder_path=None)

# exports visualization
# update folder_path if using textures from disk
# output_path specifies where the atlas is exported to
genetic_packer.export_atlas(output_path, folder_path=None)


# returns empty space of best packed atlas
genetic_packer.empty_space()
```
---
# VI. Future Work
## Rectilinear Shape Packing
The algorithms presented in this project all support the packing of rectangular textures; however, this greatly limits the packing of more complex textures, such as UV maps. Future support for rectilinear shapes would help fit complex shapes more tightly, but at the cost of increased mathematical complexity when placing textures into the atlas and identifying overlap of packed shapes.

---
# Acknowledgements and Credits
* Caroline Cash — Author, College of Charleston Undergraduate Student 2026
* Anurag Tiwari — Advising Professor, College of Charleston 2026

## Sources
* Distributed Evolutionary Algorithms in Python (DEAP) — François Michel De Rainville, Félix-Antoine Fortin, Marc-André Gardner, Marc Parizeau and Christian Gagné — https://github.com/DEAP/deap
*  “On genetic algorithms for the packing of polygons and rectangles” (Computer Methods in Applied Mechanics and Engineering) — Jakobs, S. (1996) — [https://doi.org/10.1016/0377-2217(94)00166-9](https://doi.org/10.1016/0377-2217\(94\)00166-9)
