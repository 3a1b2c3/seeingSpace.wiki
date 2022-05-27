## Experiments
###  NVIDIA Instant Nerf for the rest of us
https://github.com/NVlabs/instant-ngp
is probably the first commercial Nerf application out there

Reduces this cost with a versatile
new input encoding that permits the use of a smaller network without sacrificing
quality, thus significantly reducing the number of floating point
and memory access operations: a small neural network is augmented by a
multiresolution hash table of trainable feature vectors whose values are optimized
through stochastic gradient descent.

### Colab 
It needs an NVIDIA card with 8 GB memory but its possible torun on 
https://colab.research.google.com/drive/10TgQ4gyVejlHiinrmm5XOvQQmgVziK3i?usp=sharing
https://github.com/NVlabs/instant-ngp/discussions/147

--scene data/nerf/fox --mode nerf --screenshot_spp 4 --marching_cubes_res 64 --gui
https://github.com/NVlabs/instant-ngp/blob/master/docs/nerf_dataset_tips.md

### https://github.com/kwea123/nerf_pl

The code is largely based on NeRF implementation (see master or dev branch), the main difference is the model structure and the rendering process, which can be found in the two files under models/.

http://assimp.sourceforge.net/lib_html/index.html
http://www.fullofstars.de/importing-ply-files.html

https://github.com/irajsb/UE4_Assimp/wiki/How-To-Build#step-3--build-assimp
to Unreal


https://www.unrealengine.com/marketplace/en-US/product/point-cloud-kit

## Instant Neural Graphics Primitives with a Multiresolution Hash Encoding
https://github.com/bycloudai/instant-ngp-Windows (fork of Nvidia)
My graphics card with 4 GB memory couldn;t do it, now trying this implementations...

https://github.com/yashbhalgat/HashNeRF-pytorch
enum class GridType {
	Hash,
	Dense,
	Tiled,
};

https://github.com/3a1b2c3/torch-ngp

https://github.com/kwea123/MINER_pl