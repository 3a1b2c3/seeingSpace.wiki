- [Nerf Rendering Basics](#nerf-rendering-basics)
  * [Ray marching](#ray-marching)
    + [In Nerfstudio](#in-nerfstudio)
  * [Resolution](#resolution)
    + [NeRF-SR: High Quality Neural Radiance Fields using Supersampling, 2022](#nerf-sr--high-quality-neural-radiance-fields-using-supersampling--2022)
    + [4K-NeRF: High Fidelity Neural Radiance Fields at Ultra High Resolutions, 2022](#4k-nerf--high-fidelity-neural-radiance-fields-at-ultra-high-resolutions--2022)
  * [Depth, 2022](#depth--2022)
    + [DoF-NeRF: Depth-of-Field Meets Neural Radiance Fields](#dof-nerf--depth-of-field-meets-neural-radiance-fields)
- [Web rendering](#web-rendering)
  * [Conversion to mesh or voxel](#conversion-to-mesh-or-voxel)
    + [Conversion to mesh](#conversion-to-mesh)
      - [MobileNeRF: Exploiting the Polygon Rasterization Pipeline, 2022](#mobilenerf--exploiting-the-polygon-rasterization-pipeline--2022)
    + [Conversion to Voxel](#conversion-to-voxel)
      - [Plenoxels: Radiance Fields without Neural Networks, 2021<a name="plenoxel">](#plenoxels--radiance-fields-without-neural-networks--2021-a-name--plenoxel--)
    + [Point-Based Rendering](#point-based-rendering)
    + [Baking Neural Radiance Fields for Real-Time View Synthesis, 2021](#baking-neural-radiance-fields-for-real-time-view-synthesis--2021)
    + [PlenOctrees For Real-time Rendering of Neural Radiance Fields, 2021, NeRF-SH](#plenoctrees-for-real-time-rendering-of-neural-radiance-fields--2021--nerf-sh)
  * [Real-Time Neural Light Field on Mobile Devices, 2022](#real-time-neural-light-field-on-mobile-devices--2022)
  * [MERF: Memory-Efficient Radiance Fields for Real-time View Synthesis in Unbounded Scenes, 2023](#merf--memory-efficient-radiance-fields-for-real-time-view-synthesis-in-unbounded-scenes--2023)
  * [Real-Time Neural Appearance Models, 2023](#real-time-neural-appearance-models--2023)
- [Compression](#compression)
  * [Compressing Volumetric Radiance Fields to 1 MB, 2022](#compressing-volumetric-radiance-fields-to-1-mb--2022)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

**Faster Inference and real time rendering**  will be crucial to see Nerf adopted widely.

At the moment a high end NVIDIA graphics card is required severely limiting the number of machines Nerf's can be generated an viewed on on unless cloud computing is used.


## Nerf Rendering Basics
### Ray marching

Neural radiance field (NeRF) use techniques from volume
rendering to accumulate samples of this scene representation along rays to render
the scene from any viewpoint called raymarching. 

<img src="https://user-images.githubusercontent.com/74843139/210166868-f167da7c-c6d0-4fbe-800e-f90f650a0f7f.png" width=450>
<img src="https://user-images.githubusercontent.com/74843139/210168145-02534820-4851-4075-af08-6882e71651ac.png" width=450>

Raytracing (geometry) vs raymarching (volumes)

<img src="https://theaisummer.com/static/neural-rendering-9426a8c169c8b05ed9970f29d6ba1a26.gif" width=450>

Ray tracing means analytically determining intersection between a ray and some geometry. Lets take the example of a sphere and a ray. Using [math](https://www.scratchapixel.com/lessons/3d-basic-rendering/minimal-ray-tracer-rendering-simple-shapes/ray-sphere-intersection) you can calculate exactly if the ray will hit that sphere and exactly where. The great part is that math **doesn’t involve any iteration**. So what that means is that regardless of where your ray is, where or how far away the sphere is, you will ALWAYS be able to calculate the intersection position (or lack thereof) with a few math operations. 

ray marching works on all sorts of fun SDFs but is iterative and slower. Ray marching is a little different, particularly with signed distance fields (SDF). The marching is an iterative process based on the SDF. What that means is that it’s interactive and that performance WILL change based on your SDF and the position of your sphere.

#### In Nerfstudio
<img src="https://user-images.githubusercontent.com/74843139/205427473-b393a6be-ba2e-4c2e-b8e3-79f914b0ba7b.png" width=500><img src="https://user-images.githubusercontent.com/74843139/205427850-cc82ee27-99fc-4cd1-a463-f11390d9636d.png" width=500>

In NeRF we take advantage of a hierarchical sampling scheme that first uses a uniform sampler and is followed by a PDF sampler.

The uniform sampler distributes samples evenly between a predefined distance range from the camera. These are then used to compute an initial render of the scene. The renderer optionally produces weights for each sample that correlate with how important each sample was to the final renderer.

The PDF sampler uses these weights to generate a new set of samples that are biased to regions of higher weight. In practice, these regions are near the surface of the object.


For all sampling, we use Stratified samples during optimization and unmodified samples during inference.

* Source https://docs.nerf.studio/en/latest/nerfology/model_components/visualize_samplers.html

### Resolution
#### NeRF-SR: High Quality Neural Radiance Fields using Supersampling, 2022
*https://arxiv.org/pdf/2112.01759.pdf

#### 4K-NeRF: High Fidelity Neural Radiance Fields at Ultra High Resolutions, 2022
https://github.com/frozoul/4K-NeRF

<img src="https://user-images.githubusercontent.com/74843139/207790064-a84ee079-dbc3-44f6-ab2e-27795c91dca1.png" width=500>

### Depth, 2022
#### DoF-NeRF: Depth-of-Field Meets Neural Radiance Fields

* https://arxiv.org/abs/2208.00945
Neural Radiance Field (NeRF) and its variants have exhibited great success on
representing 3D scenes and synthesizing photo-realistic novel views. However,
they are generally based on the pinhole


## Web rendering 

### Conversion to mesh or voxel

Neural radiance field (NeRF) techniques from volume
rendering to accumulate samples of this scene representation along rays to render
the scene from any viewpoint. 

While its possible to convert Nerfs to more traditional geometry its hard to preserve view dependent effects that make them interesting in first place.
https://github.com/3a1b2c3/seeingSpace/wiki/4%29-Nerf-Editing%3A-Relighting%2C-mesh-extraction-and-scene-segmentation/_edit

<img src="https://user-images.githubusercontent.com/74843139/210169324-a60bd732-afb7-455e-b540-adf8c96f2638.png  width=450>

#### Conversion to mesh
The neural network can also be converted to mesh in certain circumstances
https://github.com/bmild/nerf/blob/master/extract_mesh.ipynb), we need to first infer which locations are occupied by the object. This is done by first create a grid volume in the form of a cuboid covering the whole object, then use the nerf model to predict whether a cell is occupied or not. This is the main reason why mesh construction is only available for 360 inward-facing scenes as forward facing scenes.

Mesh based rendering has been around long and gpus are optimized for it. 


##### MobileNeRF: Exploiting the Polygon Rasterization Pipeline, 2022
for Efficient Neural Field Rendering on Mobile Architectures

The NeRF is represented as a set of polygons with textures representing binary opacities and feature vectors. Traditional rendering of the polygons with a z-buffer yields an image with features at every pixel, which are interpreted by a small, view-dependent MLP running in a fragment shader to produce a final pixel color. This approach enables NeRFs to be rendered with the traditional polygon rasterization pipeline, which provides massive pixel-level parallelism, achieving interactive frame rates on a wide range of compute platforms, including mobile phones. 

* https://mobile-nerf.github.io/

<img src="https://user-images.githubusercontent.com/74843139/205428954-042fe84e-01be-47b5-96de-a962d0cb12ef.png" width=500>
<img src="https://user-images.githubusercontent.com/74843139/210168314-7bce5d15-897a-4230-9fb3-ccf38d1db413.png" width=500>


#### Conversion to Voxel
##### Plenoxels: Radiance Fields without Neural Networks, 2021<a name="plenoxel">
[Plenoptic voxels](https://arxiv.org/abs/2112.05131) (Plenoxels) replace the MLP in the center of NeRF with a sparse 3D grid. Each query point is interpolated from its surrounding voxels. New 2D views are hence rendered without running a neural network, which greatly reduces complexity and computational requirements. Plenoxels provide a similar visual quality to NeRF while being two orders of magnitude faster.
Proposes a **view-dependent sparse voxel model, Plenoxel (plenoptic volume element)**, that can optimize to the same fidelity as Neural Radiance Fields (NeRFs) without any neural networks. Our typical optimization time is 11 minutes on a single GPU, a speedup of two orders of magnitude compared to NeRF. 

 <img src="https://user-images.githubusercontent.com/74843139/145987706-63c6d595-e8d2-47bb-bd8d-dfdf2a4674b8.png" width=400>

 Source https://github.com/sxyu/svox2
 
 Also https://github.com/naruya/VaxNeRF
https://avishek.net/2022/12/05/pytorch-guide-plenoxels-nerf-part-2.html

https://www.youtube.com/watch?v=nRCOsBHt97E


#### Point-Based Rendering
ADOP: Approximate Differentiable One-Pixel Point Rendering, 

*https://t.co/npOqsAstAx https://t.co/LE4ZdckQPO

#### Baking Neural Radiance Fields for Real-Time View Synthesis, 2021
<img src="https://user-images.githubusercontent.com/74843139/208053984-5ec0944d-420e-42d4-acf7-98bf25f6905d.png" width=400>
Precompute and store (i.e. "bake") it as a novel representation called a Sparse Neural Radiance Grid (SNeRG) that enables real-time rendering on commodity hardware.
* https://arxiv.org/pdf/2103.14645.pdf

#### PlenOctrees For Real-time Rendering of Neural Radiance Fields, 2021, NeRF-SH

Neural Radiance Fields (NeRFs) in real time using PlenOctrees, an octree-based 3D representation which supports view-dependent effects. Our method can render 800x800 images at more than 150 FPS, which is over 3000 times faster than conventional NeRFs. We do so without sacrificing quality while preserving the ability of NeRFs to perform free-viewpoint rendering of scenes with arbitrary geometry and view-dependent effects. Real-time performance is achieved by pre-tabulating the NeRF into a PlenOctree. 

In order to preserve view-dependent effects such as specularities, we factorize the appearance via closed-form spherical basis functions. Specifically, we show that it is possible to train NeRFs to predict a spherical harmonic representation of radiance, removing the viewing direction as an input to the neural network. Furthermore, we show that PlenOctrees can be directly optimized to further minimize the reconstruction loss, which leads to equal or better quality compared to competing methods. Moreover, this octree optimization step can be used to reduce the training time, as we no longer need to wait for the NeRF training to converge fully. Our real-time neural rendering approach may potentially enable new applications such as 6-DOF industrial and product visualizations, as well as next generation AR/VR systems. PlenOctrees are amenable to in-browser rendering as well; 
* https://alexyu.net/plenoctrees/  

<img src="https://user-images.githubusercontent.com/74843139/149097640-ad95f396-6c55-48cf-880a-90712b40c1f9.png" width=400>  <img src="https://user-images.githubusercontent.com/74843139/149097424-e24176d4-aebe-4085-8e79-460cd2998048.png" width=400>
Source https://alexyu.net/plenoctrees/

**Realtime online demo**:
https://alexyu.net/plenoctrees/demo/?load=https://angjookanazawa.com/plenoctree_data/ficus_cams.draw.npz;https://angjookanazawa.com/plenoctree_data/ficus.npz&hide_layers=1



### Real-Time Neural Light Field on Mobile Devices, 2022

(https://arxiv.org/abs/2212.08057v1)

<img src="https://user-images.githubusercontent.com/74843139/210168987-637645c8-f480-47d3-a810-36f9288602a2.png" width=500>

### MERF: Memory-Efficient Radiance Fields for Real-time View Synthesis in Unbounded Scenes, 2023
* https://merf42.github.io/ has live demos

<img src="https://user-images.githubusercontent.com/74843139/221346615-e24d922c-6299-4f42-9b5d-3e35e7d4bb45.png" width=500>

### Real-Time Neural Appearance Models, 2023
https://research.nvidia.com/labs/rtr/neural_appearance_models
![image](https://user-images.githubusercontent.com/74843139/236577000-d0a0daa8-1ece-4211-80a0-bcc8a811f2ff.png)


## Compression
### Compressing Volumetric Radiance Fields to 1 MB, 2022
https://github.com/AlgoHunt/VQRF
