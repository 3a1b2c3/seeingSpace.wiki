- [Bounded and Unbounded Neural Radiance Fields](#bounded-and-unbounded-neural-radiance-fields)
  * [Spatial distortions](#spatial-distortions)
  * [Mip-NeRF 360: Unbounded Anti-Aliased Neural Radiance Fields](#mip-nerf-360--unbounded-anti-aliased-neural-radiance-fields)
  * [Mega-NeRF: Scalable Construction of Large-Scale NeRFs for Virtual Fly-Throughs 2022](#mega-nerf--scalable-construction-of-large-scale-nerfs-for-virtual-fly-throughs-2022)
- [Combining multiple Nerfs to a map](#combining-multiple-nerfs-to-a-map)
    + [Learning to Factorize and Relight a City, 2020](#learning-to-factorize-and-relight-a-city--2020)
  * [Building NeRF at City Scale, 2021](#building-nerf-at-city-scale--2021)
  * [Urban Radiance Fields](#urban-radiance-fields)
  * [LIDAR Constrained NeRF on Outdoor Scenes](#lidar-constrained-nerf-on-outdoor-scenes)
  * [Block-NeRF, 2022](#block-nerf--2022)
  * [Google live view, 2022](#google-live-view--2022)
  * [Apple fly around, 2022](#apple-fly-around--2022)
  * [NeRFusion: Fusing Radiance Fields for Large-Scale Scene Reconstruction, 2022](#nerfusion--fusing-radiance-fields-for-large-scale-scene-reconstruction--2022)
  * [NeRFuser, 2023](#nerfuser--2023)
  * [PlaNeRF: SVD Unsupervised 3D Plane Regularization for NeRF Large-Scale Scene Reconstruction, 2023](#planerf--svd-unsupervised-3d-plane-regularization-for-nerf-large-scale-scene-reconstruction--2023)
- [Hybrid large scale rendering](#hybrid-large-scale-rendering)
  * [Neural Fields meet Explicit Geometric Representations for Inverse Rendering of Urban Scenes, 2023](#neural-fields-meet-explicit-geometric-representations-for-inverse-rendering-of-urban-scenes--2023)
- [Nerf compositing for avatars](#nerf-compositing-for-avatars)
  * [Unconstrained Images](#unconstrained-images)
      - [NeRF in the Wild: Neural Radiance Fields for Unconstrained Photo Collections, Martin-Brualla, 2021](#nerf-in-the-wild--neural-radiance-fields-for-unconstrained-photo-collections--martin-brualla--2021)
      - [Crowdsampling the Plenoptic Function with NeRF, published 2020](#crowdsampling-the-plenoptic-function-with-nerf--published-2020)
      - [NeROIC: Neural Object Capture and Rendering from Online Image Collection, 2022](#neroic--neural-object-capture-and-rendering-from-online-image-collection--2022)
  * [Towards Instant 3D Capture (with a cell phone): Nerfies](#towards-instant-3d-capture--with-a-cell-phone---nerfies)
  * [Neural Residual Flow Fields for Efficient Video Representations](#neural-residual-flow-fields-for-efficient-video-representations)
- [Multi-resolution Nerfs<a name="multiscale">](#multi-resolution-nerfs-a-name--multiscale--)
  * [MipNerf supersampling, 2021](#mipnerf-supersampling--2021)
  * [Zip-NeRF: Anti-Aliased Grid-Based Neural Radiance Fields, 2023](#zip-nerf--anti-aliased-grid-based-neural-radiance-fields--2023)
  * [SUDS: Scalable Urban Dynamic Scenes, 2023](#suds--scalable-urban-dynamic-scenes--2023)
  * [Semantic-Aware Implicit Neural Audio-Driven Video Portrait Generation,(NeRF), 2022](#semantic-aware-implicit-neural-audio-driven-video-portrait-generation--nerf---2022)
- [Google Reconstructing indoor spaces with NeRF, 2023](#google-reconstructing-indoor-spaces-with-nerf--2023)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

### Bounded and Unbounded Neural Radiance Fields
Real forward-facing scenes and synthetic bounded scenes

#### Spatial distortions

If you are trying to reconstruct a scene or object from images, you may wish to consider adding a spatial distortion.
When rendering a target view of a scene, the camera will emit a camera ray for each pixel and query the scene at points along this ray. We can choose where to query these points using different samplers. 

These samplers have some notion of bounds that define where the ray should start and terminate. If you know that everything in your scenes exists within some predefined bounds (ie. a cube that a room fits in) then the sampler will properly sample the entire space. If however the scene is unbounded (ie. an outdoor scene) defining where to stop sampling is challenging. One option to increase the far sampling distance to a large value (ie. 1km). Alternatively we can warp the space into a fixed volume. Below are supported distortions.
* https://docs.nerf.studio/en/latest/nerfology/model_components/visualize_spatial_distortions.html

#### Mip-NeRF 360: Unbounded Anti-Aliased Neural Radiance Fields
https://jonbarron.info/mipnerf360/

<img src="https://user-images.githubusercontent.com/74843139/205421727-a6e83716-d6df-4768-bbad-566ca1506440.png" width=500>
 
#### Mega-NeRF: Scalable Construction of Large-Scale NeRFs for Virtual Fly-Throughs 2022
We explore how to leverage neural radiance fields (NeRFs) to build interactive 3D environments from large-scale visual captures spanning buildings or even multiple city blocks collected primarily from drone data. In contrast to the single object scenes against which NeRFs have been traditionally evaluated, this setting poses multiple challenges including (1) the need to incorporate thousands of images with varying lighting conditions, all of which capture only a small subset of the scene, (2) prohibitively high model capacity and ray sampling requirements beyond what can be naively trained on a single GPU, and (3) an arbitrarily large number of possible viewpoints that make it unfeasible to precompute all relevant information beforehand (as real-time NeRF renderers typically do).
https://arxiv.org/abs/2112.10703 

<img src="https://user-images.githubusercontent.com/74843139/152052076-e6dd606a-ad0a-4ef9-88b0-a13eccb6a7a1.png" width=500>

https://github.com/cmusatyalab/mega-nerf


###  Combining multiple Nerfs to a map

 ##### Learning to Factorize and Relight a City, 2020
A learning-based framework for disentangling
outdoor scenes into temporally-varying illumination and permanent scene
factors imagery from Google Street View, where the same locations are
captured repeatedly through time.  
<img src="https://twitter.com/i/status/1292919826726424578" width=500>
 
 ![image](https://user-images.githubusercontent.com/74843139/139244166-ba465b77-425b-4767-8e76-003046ca24de.png)

<img src="https://user-images.githubusercontent.com/74843139/138553169-1b84b49a-0c6a-4915-a89e-d1ae4a09f803.pngg" width=400><img src="https://user-images.githubusercontent.com/74843139/135739588-00789dba-9ddc-45a8-bc44-5a9f5c0fc7da.png" width=500>

<small><i>Source: https://en.wikipedia.org/wiki/Light_stage</i></small>
 
<img src="https://user-images.githubusercontent.com/74843139/137584537-473c169d-bfeb-4f8e-a6ef-a5b80d7e71f1.png" width=500><img src="https://user-images.githubusercontent.com/74843139/137585106-e23fda39-222b-45ae-a3e0-f6bf6b5e6ef0.png" width=500>
 


#### Building NeRF at City Scale, 2021

Instead of having different pictures a few centimeters apart this approach can handle have pictures from thousands of kilometers apart, ranging from satellites to pictures taken on the road. As you can see, NeRF alone fails to use such drastically different pictures to reconstruct the scenes. CityNeRF is capable of packing city-scale 3D scenes into a unified model, which preserves high-quality details across scales varying from satellite-level to ground-level.

 Source:

First trains the neural network successively from distant viewpoints to close-up viewpoints -- and to train the neural network on transitions in between these "levels". This was inspired by "level of detail" systems currently in use by traditional 3D computer rendering systems. "Joint training on all scales results in blurry texture in close views and incomplete geometry in remote views. Separate training on each scale yields inconsistent geometries and textures between successive scales." So the system starts at the most distant level and incorporates more and more information from the next closer level as it progresses from level to level.

Modifies the neural network itself at each level by adding what they call a "block". A block has two separate information flows, one for the more distant and one for the more close up level being trained at that moment. It's designed in such a way that a set of information called "base" information is determined for the more distant level, and then "residual" information (in the form of colors and densities) that modifies the "base" and adds detail is calculated from there.

As current CityNeRF is built upon static scenes, it cannot handle inconsistency in the training data. We observed that, in Google Earth Studio [1], objects with slender geometry, such as a lightning rod, flicker as the camera pulls away. Artifacts like flickering moir patterns in the windows of skyscrapers, and differences in detail manifested as distinct square regions on the globe are also observed in the rendered images served as the ground truths2. Such defects lead to unstable rendering results around certain regions and bring about inconsistencies. A potential remedy is to treat it as a dynamic scene and associate each view with an appearance code that is jointly optimized as suggested in [6, 10]. Another potential limitation is on computation. The progressive strategy naturally takes longer training time, hence requires more computational resources.

* https://city-super.github.io/citynerf/img/video3.mp4 https://city-super.github.io/citynerf/

#### Urban Radiance Fields
https://urban-radiance-fields.github.io

Now implemented in nerfstudio https://github.com/nerfstudio-project/nerfstudio/pull/1173

<img src="https://user-images.githubusercontent.com/74843139/207987303-638d3113-069a-4929-9423-56ed30bf9d18.png" width=500>


#### LIDAR Constrained NeRF on Outdoor Scenes
https://www.yigitarastunali.com/project/lidar-constrainted-nerf-on-outdoor-scenes/

<img src="https://user-images.githubusercontent.com/74843139/207987220-74a0a806-1efd-47dc-ba7a-22e2633ca5a3.png" width=500>


#### Block-NeRF, 2022
A method that enables large-scale scene reconstruction by representing the environment using multiple compact NeRFs that each fit into memory. At inference time, Block-NeRF seamlessly combines renderings of the relevant NeRFs for the given area. In this example, we reconstruct the Alamo Square neighborhood in San Francisco using data collected over 3 months. Block-NeRF can update individual blocks of the environment without retraining on the entire scene, as demonstrated by the construction on the right.

<img src="https://user-images.githubusercontent.com/74843139/188249310-bc85e5bf-d999-4849-ae5c-a01b31c59f8a.png" width=500>

Video results can be found on the project website [waymo.com/research/block-nerf](https://waymo.com/research/block-nerf/).

* Unofficial implementation https://github.com/dvlab-research/BlockNeRFPytorch


#### Manhattan Scenes with Unknown Manhattan Frame" was accepted to ICCV23. 
Nikola Popovic, Danda Pani Paudel, Luc Van Gool

*arXiv: https://arxiv.org/abs/2212.01331
![image](https://github.com/3a1b2c3/seeingSpace/assets/74843139/b527e9e5-db99-436b-beb4-9ba5b789b83c)




#### Google live view, 2022
Uses Pixelstreaming, since google and apple are actively competing who is first techical detauls on both solutions are sparse 

![Demo](https://github.com/3a1b2c3/seeingSpace/blob/main/ezgif_3_dfaea12729.gif)

* https://www.tomsguide.com/news/google-maps-getting-immersive-view-to-explore-cities-in-breath-taking-3d

#### Apple fly around, 2022

Instructions:
https://support.apple.com/en-au/guide/iphone/iph81a3f978/ios

<img src="https://user-images.githubusercontent.com/74843139/188246245-493b40bf-1d5b-48f2-b79c-dbc8600433a4.png" width=500>

#### NeRFusion: Fusing Radiance Fields for Large-Scale Scene Reconstruction, 2022
https://arxiv.org/pdf/2203.11283.pdf
![image](https://user-images.githubusercontent.com/74843139/230531528-8f54e278-5709-4d3e-9246-e526664d2454.png)

#### NeRFuser, 2023
* https://github.com/3a1b2c3/nerfuser based on bnerfstudio
![image](https://github.com/3a1b2c3/seeingSpace/assets/74843139/1f9f1455-2970-418a-9e07-94362a99ce34)


#### PlaNeRF: SVD Unsupervised 3D Plane Regularization for NeRF Large-Scale Scene Reconstruction, 2023
* https://arxiv.org/abs/2305.16914

![image](https://github.com/3a1b2c3/seeingSpace/assets/74843139/5b5714f6-69d7-49b0-a28e-0df15d51910c)

### Hybrid large scale rendering
####  Neural Fields meet Explicit Geometric Representations for Inverse Rendering of Urban Scenes, 2023
our contributions as follows:
* We propose a novel neural field representation that decomposes
scene into geometry, spatially varying materials,
and HDR lighting.
* To achieve efficient ray-tracing within a neural scene representation,
we introduce a hybrid renderer that renders
**primary rays through volumetric rendering, and models
the secondary rays using physics-based rendering**. This enables
high-quality inverse rendering of large urban scenes.
*We model the HDR lighting and material properties of the
scene, making our representation well suited for downstream
applications such as relighting and virtual object
insertion with cast shadows.


<img src="https://user-images.githubusercontent.com/74843139/230715504-dc95b632-989b-4c51-9657-8dc2410fd623.png" width=600>

Neural G-buffer rendering To perform volume rendering
*contains a normal map, a base color map, a material map and a depth map
* to predict the normal
direction for any 3D location, and estimate the normal
vectors through volume rendering of the normal field. We
further regularize the predicted normal directions to be consistent
with normals computed from the gradient of SD Field

Given the G-buffer, we can now perform
the shading pass. To this end, we first extract an explicit
mesh S of the scene from the optimized SD field using
marching cubes

abs: https://buff.ly/3KfDtLH
project page: https://buff.ly/3m7VUdr

<img src="https://user-images.githubusercontent.com/74843139/230531820-f2d02fe2-17cb-46d4-ac42-7608750fc9e1.png" width=600>


### Nerf compositing for avatars 
https://www.unite.ai/creating-full-body-deepfakes-by-combining-multiple-nerfs/

<img src="https://user-images.githubusercontent.com/74843139/196308291-30b3f21e-e87e-41d7-ba0b-7e8cd6313599.png" width=500>


  
####  Unconstrained Images
###### NeRF in the Wild: Neural Radiance Fields for Unconstrained Photo Collections, Martin-Brualla, 2021
Can handle inages with variable illumination (not photometrically static) cars and people may move, construction
may begin or end, seasons and weather may change,
 

###### Crowdsampling the Plenoptic Function with NeRF, published 2020
Given a large number of **tourist photos taken at different times of day**, this machine learning based approach learns to construct a continuous set of light fields and to synthesize novel views capturing all-times-of-day scene appearance. achieve convincing changes across a variety of times of day and lighting conditions.
mask out transient objects such as people and cars during training and evaluation.

<img src="https://user-images.githubusercontent.com/74843139/134799704-32fd77d0-f71e-47aa-b763-fcef4af17e9d.png" width=500>

<small><i>Source: https://www.semanticscholar.org/paper/Crowdsampling-the-Plenoptic-Function-Li-Xian</i></small>
 
          
<img src="https://user-images.githubusercontent.com/74843139/135809964-0501661b-2cfa-4ab2-a818-0f60bd6fd152.png" width=500>


<small><i>Source: Crowdsampling the Plenoptic Function, 2020</i></small>
                                                                                                                
unsupervised manner. The approach takes unstructured Internet photos spanning
some range of time-varying appearance in a scene and learns how to reconstruct a
plenoptic slice, a representation of the light field that respects temporal structure
in the plenoptic function when interpolated over time|for each of the viewing
conditions captured in our input data. By designing our model to preserve the
structure of real plenoptic functions, we force it to learn time-varying phenomena
like the motion of shadows according to sun position. This lets us, for example,
recover plenoptic slices for images taken at different times of day and interpolate between them to observe how shadows move as
the day progresses (best seen in our supplemental video).
 
 ![image](https://user-images.githubusercontent.com/74843139/142287041-711bee64-63fe-49b5-922b-f1046733b430.png)
https://www.pyimagesearch.com/2021/11/17/computer-graphics-and-deep-learning-with-nerf-using-tensorflow-and-keras-part-2/
 
Optimize for **Photometric Loss**: The difference between the predicted color of the pixel (shown in Figure 9) and the actual color of the pixel makes the photometric loss. This eventually allows us to perform backpropagation on the MLP and minimize the loss.
In effect, we learn a representation of the scene that can produce high-quality views from a continuum
of viewpoints and viewing conditions that vary with time.
 
 <img src="https://user-images.githubusercontent.com/74843139/135836081-9dacc9ba-0ddb-4665-8e54-359b1e500dfa.png" width=500>

        
 <small><i>Source: NeRF-W Nerf in the wild</i></small>
NeRF-W disentangles lighting from the underlying 3D scene geometry. The latter remains consistent even as the former changes.                                                                                                                                                          
<img src="https://user-images.githubusercontent.com/74843139/135751323-ef8582a0-575d-41fb-9a40-861fbbbd35d3.png" width=500>
                                                                                                                
<small><i>Source: nerf in the wild</i></small>
                                                        
* Reference implementation (nerf and nerf in the wild using pytorch) https://github.com/kwea123/nerf_pl
           
###### NeROIC: Neural Object Capture and Rendering from Online Image Collection, 2022
https://formyfamily.github.io/NeROIC/ We present a novel method to acquire object representations from online image collections, capturing high-quality geometry and material properties of arbitrary objects from photographs with varying cameras, illumination, and backgrounds. 

                                                                                                     
#### Towards Instant 3D Capture (with a cell phone): Nerfies
<img src="https://user-images.githubusercontent.com/74843139/137580135-e9373469-3c76-42ff-b44c-7b11878e776c.png" width=500>


 <small><i>Source: Advances in Neural Rendering, https://www.neuralrender.com/</i></small>
#### Neural Residual Flow Fields for Efficient Video Representations
Article:https://lnkd.in/gsMbpD-7
Code Repo:https://lnkd.in/gRWvhra5
Implicit neural representation (INR) has emerged as a powerful paradigm for representing signals, such as images, videos, 3D shapes, etc. Although it has shown the ability to represent fine details, its efficiency as a data representation has not been extensively studied. In INR, the data is stored in the form of parameters of a neural network and general purpose optimization algorithms do not generally exploit the spatial and temporal redundancy in signals. In this paper, we suggest a novel INR approach to representing and compressing videos by explicitly removing data redundancy. Instead of storing raw RGB colors, we propose Neural Residual Flow Fields (NRFF), using motion information across video frames and residuals that are necessary to reconstruct a video. Maintaining the motion information, which is usually smoother and less complex than the raw signals, requires far fewer parameters. Furthermore, reusing redundant pixel values further improves the network parameter efficiency. Experimental results have shown that the proposed method outperforms the baseline methods by a significant margin.

###  Multi-resolution Nerfs<a name="multiscale">
#### MipNerf supersampling, 2021
The rendering procedure used by neural radiance fields (NeRF) samples a scene with a single ray per pixel and may therefore produce renderings that are excessively blurred or aliased when training or testing images observe scene content at different resolutions. The straightforward solution of **supersampling** by rendering with multiple rays per pixel is impractical for NeRF, because rendering each ray requires querying a multilayer perceptron hundreds of times. 
https://github.com/google/mipnerf

See also:
* https://github.com/3a1b2c3/seeingSpace/wiki/Nerf-for-3d-mapping:-aka-Google-live-view-and-Apple-Fly-around

#### Zip-NeRF: Anti-Aliased Grid-Based Neural Radiance Fields, 2023

abs: https://buff.ly/3zZnHQm
project page: https://buff.ly/3mw97wG

![image](https://user-images.githubusercontent.com/74843139/232167328-89b58927-1462-4882-a2ef-07e7f6ef615f.png)

#### SUDS: Scalable Urban Dynamic Scenes, 2023
two key innovations: (a) we factorize the scene
into three separate hash table data structures to efficiently
encode static, dynamic, and far-field radiance fields, and
(b) we make use of unlabeled target signals consisting of
RGB images, sparse LiDAR, off-the-shelf self-supervised
2D descriptors, and most importantly, 2D optical flow

3 components: a static branch
that models stationary topography that is consistent across
videos, a dynamic branch that handles both transient (e.g.,
parked cars) and truly dynamic objects (e.g., pedestrians),
and an environment map that handles far-field objects and
sky. We model each branch using a multi-resolution hash
table with scene partitioning, allowing SUDS to scale to an
entire city spanning over 100 km2.

* https://haithemturki.com/suds/
![image](https://user-images.githubusercontent.com/74843139/232184879-e66898ac-ccf5-45a5-a728-d08ac310d5e6.png)

We learn an explicit shadow field (a) as a
pointwise reduction on static color, enabling better depth reconstruction
and static/dynamic factorization than without (
![image](https://user-images.githubusercontent.com/74843139/232171716-90907416-a7e2-4d33-914d-3b109c977012.png)

#### Semantic-Aware Implicit Neural Audio-Driven Video Portrait Generation,(NeRF), 2022
Animating high-fidelity **video portrait with speech audio
is crucial for virtual reality and digital entertainment.
While most previous studies rely on accurate explicit structural
information, recent works explore the implicit scene
representation of Neural Radiance Fields (NeRF) for realistic
generation.

* https://alvinliu0.github.io/projects/SSP-NeRF
 
### Google Reconstructing indoor spaces with NeRF, 2023
https://ai.googleblog.com/2023/06/reconstructing-indoor-spaces-with-nerf.html

![image](https://github.com/3a1b2c3/seeingSpace/assets/74843139/06b9fa0b-d8fa-4bf5-a1af-12981f8c9dd3)
