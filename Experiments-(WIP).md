## Experiments

### Visualize nerf in less than 100 line of code with pytorch
If you can't explain it simply, you don't understand it well enough. 
* https://github.com/MaximeVandegar/Papers-in-100-Lines-of-Code

https://keras.io/examples/vision/nerf/
https://colab.research.google.com/github/keras-team/keras-io/blob/master/examples/vision/ipynb/nerf.ipynb#scrollTo=bPIeu6Dh1lDL https://keras.io/api/callbacks/tensorboard/

<img src="https://user-images.githubusercontent.com/74843139/173186428-88e44f77-dd0d-42f0-869e-92016e9477cd.png" width=450>

NeRF proposes a hierarchical structure. The overall network architecture is composed of two networks: the coarse network and the fine network.

The model is a multi-layer perceptron (MLP), with ReLU as its non-linearity.
<img src="https://user-images.githubusercontent.com/74843139/173189059-e4282e87-ca21-423d-924b-030ab51c3f7c.png" width=450><img src="https://user-images.githubusercontent.com/74843139/173189095-8dea65e4-58e0-459f-ba6e-6632bb17d52b.png" width=250>

MLP first processes the input 3D coordinate x with **8 fully-connected layers** (using ReLU activations and 256 channels per layer), and outputs sigma and a 256-dimensional feature vector. This feature vector is then concatenated with the camera ray's viewing direction and passed to one additional fully-connected layer (using a ReLU activation and 128 channels) that output the view-dependent RGB color."*

```python
class NerfModel(nn.Module): # pytorch
    def __init__(self, embedding_dim_pos=20, embedding_dim_direction=8, hidden_dim=128):
        super(NerfModel, self).__init__()
        self.block1 = nn.Sequential(nn.Linear(embedding_dim_pos * 3, hidden_dim), nn.ReLU(),
                                    nn.Linear(hidden_dim, hidden_dim), nn.ReLU(),
                                    nn.Linear(hidden_dim, hidden_dim), nn.ReLU(),
                                    nn.Linear(hidden_dim, hidden_dim), nn.ReLU(), )
        self.block2 = nn.Sequential(nn.Linear(embedding_dim_pos * 3 + hidden_dim, hidden_dim), nn.ReLU(),
                                    nn.Linear(hidden_dim, hidden_dim), nn.ReLU(),
                                    nn.Linear(hidden_dim, hidden_dim), nn.ReLU(),
                                    nn.Linear(hidden_dim, hidden_dim + 1), )
        self.block3 = nn.Sequential(nn.Linear(embedding_dim_direction * 3 + hidden_dim, hidden_dim // 2), nn.ReLU(), )
        self.block4 = nn.Sequential(nn.Linear(hidden_dim // 2, 3), nn.Sigmoid(), )

        self.embedding_dim_pos = embedding_dim_pos
        self.embedding_dim_direction = embedding_dim_direction
        self.relu = nn.ReLU()
```

Shoot a ray through each pixel and sample some points on the ray. A ray is commonly parameterized by the equation r(t) = o + td where t is the parameter, o is the origin and d is the unit directional vector 

   * https://towardsdatascience.com/nerf-representing-scenes-as-neural-radiance-fields-for-view-synthesis-ef1e8cebace4
Figure 1. the overall architecture of NeRF, which uses positional encoding rather than naive input.
* D-nerf https://github.com/albertpumarola/D-NeRF 
![image](https://user-images.githubusercontent.com/74843139/173187574-2f29393b-24af-4998-9c3f-3a9b17104d0b.png)


### Nerf_pl pytorch implementation (https://github.com/kwea123/nerf_pl)

The code is largely based on NeRF implementation (see master or dev branch), the main difference is the model structure and the rendering process, which can be found in the two files under models/.

* http://assimp.sourceforge.net/lib_html/index.html
* http://www.fullofstars.de/importing-ply-files.html

### https://github.com/google/mipnerf
Local Light Field Fusion (LLFF) [28] LLFF is designed for producing photorealistic novel views for well-sampled forward facing scenes. It uses a trained 3D
convolutional network to directly predict a discretized frustum-sampled RGBα
grid (multiplane image or MPI [52]) for each input view, then renders novel
views by alpha compositing and blending nearby MPIs into the novel viewport

The regularizer coalesces distributed density (along each ray) to a minimal spaced discrete sample where possible. Basically it squeezes soft data to a solid surface. This is what's responsible for eliminating all the floaters.
![image](https://user-images.githubusercontent.com/74843139/172794887-173e1dbe-3995-4d4e-9ed9-f0cddd459751.png)


### More Hashnerf (pytorch)
* https://github.com/irajsb/UE4_Assimp/wiki/How-To-Build#step-3--build-assimp
to Unreal
* https://github.com/yashbhalgat/HashNeRF-pytorch
enum class GridType {
	Hash,
	Dense,
	Tiled,
};

https://github.com/3a1b2c3/torch-ngp

### Rendering in different implementations
https://keras.io/examples/vision/nerf/
https://www.unrealengine.com/marketplace/en-US/product/point-cloud-kit
engine

**Original nerf**

We synthesize views by querying 5D coordinates along camera rays and use classic volume rendering techniques to project the output colors and densities into an image. Because volume rendering is naturally differentiable, the only input required to optimize our representation is a set of images with known camera poses https://github.com/bmild/nerf/blob/20a91e764a28816ee2234fcadb73bd59a613a44c/run_nerf.py#L60
**Hash_nerf**

* https://github.com/3a1b2c3/HashNeRF-pytorch/blob/main/run_nerf.py#L76
* https://github.com/NVlabs/instant-ngp/blob/66a965d2816809d0ba645dcf10b2006025543c62/src/testbed_image.cu#L284

TiNeuVox
![image](https://user-images.githubusercontent.com/74843139/173188678-f944f98c-6596-49da-80e5-2cdf706fce54.png)

#### Web
* https://phog.github.io/snerg/
* https://microsoft.github.io/FastNeRF/
* https://github.com/3a1b2c3/vixel web gl voxel
* https://github.com/NVlabs/instant-ngp/discussions/494
Short of baking the NeRF into a data structure more amenable to webgl rendering (such as [PlenOctrees](https://alexyu.net/plenoctrees/)), you'd have to re-implement the entire inference pipeline of [tiny-cuda-nn](https://github.com/nvlabs/tiny-cuda-nn) in glsl, express the trained weights of the hash encoding + neural network in terms of textures, and then run that.

[Real time demo](https://alexyu.net/plenoctrees/demo/?load=https://people.eecs.berkeley.edu/~kanazawa/cachedir/plenoctree_data/chair_cams.draw.npz;https://people.eecs.berkeley.edu/~kanazawa/cachedir/plenoctree_data/chair.npz&hide_layers=1)
![image](https://user-images.githubusercontent.com/74843139/173166358-e171ed04-0bec-4bdd-a8fe-8b15fcad54ac.png)

#### ReLU Fields
https://geometry.cs.ucl.ac.uk/group_website/projects/2022/relu_fields


### Photogrammetry vs Nerf meshes

### Dynamic [TiNeuVox in Colab](https://github.com/3a1b2c3/seeingSpace/tree/main/TiNeuVox)
https://github.com/hustvl/TiNeuVox
![image](https://user-images.githubusercontent.com/74843139/172493841-a760ebdb-51da-4dbc-befb-f6e866fafb56.png)

