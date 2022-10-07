- [Nerf Basics, 2020](#nerf-basics--2020)
    + [The original NERf paper, 2020](#the-original-nerf-paper--2020)
    + [Instant Neural Graphics Primitives, 2022](#instant-neural-graphics-primitives--2022)
- [Speed optimizations](#speed-optimizations)
  * [Encodings](#encodings)
    + [Hash encoding](#hash-encoding)
- [Open Nerf Frameworks](#open-nerf-frameworks)
  * [Kaolin Wisp: A PyTorch Library and Engine for Neural Fields Research, 2022](#kaolin-wisp--a-pytorch-library-and-engine-for-neural-fields-research--2022)
  * [Pytorch3D](#pytorch3d)
  * [Nerf Factory, 2022](#nerf-factory--2022)
  * [Nerf Studio, 2022](#nerf-studio--2022)
- [Known real world uses](#known-real-world-uses)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


## Nerf Basics, 2020
#### The original NERf paper, 2020
https://www.matthewtancik.com/nerf
Representing Scenes as Neural Radiance Fields for View Synthesis

![image](https://user-images.githubusercontent.com/74843139/192733599-093181d7-4bbb-4d68-8b92-a50b0605f87c.png)

* **Camera calibration** is often assumed to be a prerequisite, while in practice, this information is rarely accessible, and requires to be pre-computed with conventional techniques, such as  **Structure form motion (SfM) **. 
* A common SfM frame work is Colmap https://colmap.github.io/


#### Instant Neural Graphics Primitives, 2022
Speed up interactive nerf generation to almost realtime by using CUDA and Hash encoding (described below) making it accessible to a wider audience.
Implementation of four neural graphics primitives, being neural radiance fields (NeRF), signed distance functions (SDFs), neural images, and neural volumes. In each case, we train and render a MLP with multiresolution hash input encoding using the tiny-cuda-nn framework.

https://github.com/NVlabs/instant-ngp/raw/master/docs/assets_readme/fox.gif
See also https://github.com/3a1b2c3/seeingSpace/wiki/NVIDIA-instant-Nerf-on-google-colab,-train-a-nerf-without-a-massive-gpu



## Speed optimizations
### Encodings
The term peak signal-to-noise ratio (PSNR) is an expression for the ratio between the maximum possible value (power) of a signal and the power of distorting noise that affects the quality of its representation
![image](https://user-images.githubusercontent.com/74843139/194294276-a4f192b2-5e5f-4760-ae84-d2a0dd4588d4.png)

#### Hash encoding
<img src="https://user-images.githubusercontent.com/74843139/192751015-62e0a246-b403-44fc-a07e-f638ebc6c2df.png" width=550>


<img src="https://user-images.githubusercontent.com/74843139/192751685-362f781e-ee10-45ab-9dd3-7c592be1aa07.png" width=550>
https://github.com/NVlabs/instant-ngp

## Open Nerf Frameworks


### Kaolin Wisp: A PyTorch Library and Engine for Neural Fields Research, 2022
* https://github.com/NVIDIAGameWorks/kaolin-wisp
* All non-commercial use permitted 
No marching cubes. Nerf is generally not great at explicit surface reconstruction, it is light in space. Marching cubes is low quality. Not included in kaolin wisp anyways. I would go with [nvdiffrec](https://github.com/NVlabs/nvdiffrec) if a textured model is your goal.

See also https://github.com/3a1b2c3/seeingSpace/wiki/Code-Experiments:-Nerf-frameworks

### Pytorch3D
Has some Nerf features planned
* https://ai.facebook.com/blog/implicitron-a-new-modular-extensible-framework-for-neural-implicit-representations-in-pytorch3d/

* https://pytorch3d.org/

### Nerf Factory, 2022
* Apache licensed [NeRF](https://kakaobrain.github.io/NeRF-Factory/docs/performance/nerf/)
[NeRF++](https://kakaobrain.github.io/NeRF-Factory/docs/performance/nerfpp/)
[DVGO](https://kakaobrain.github.io/NeRF-Factory/docs/performance/dvgo/)
[Plenoxels](https://kakaobrain.github.io/NeRF-Factory/docs/performance/plenoxel/)
[Mip-NeRF](https://kakaobrain.github.io/NeRF-Factory/docs/performance/mipnerf/)
[Mip-NeRF 360](https://kakaobrain.github.io/NeRF-Factory/docs/performance/mipnerf360/)
[Ref-NeRF](https://kakaobrain.github.io/NeRF-Factory/docs/performance/refnerf/)
* including Plenoxels
* https://kakaobrain.github.io/NeRF-Factory/

### Nerf Studio, 2022
* Nerfstudio provides a simple API that allows for a simplified end-to-end process of creating, training, and visualizing NeRFs. The library supports an interpretable implementation of NeRFs by modularizing each component.
* Uses tiny cuda nn for fast MLPs in nerfacto, which uses CUDA under the hood. For our instant-ngp implementation, uses  nerfacc which also had CUDA

* Apache License
Nerfacto: our de facto NeRF method combines modules focused on quality with modules focused on faster rendering. Nerfstudio easily lets us experiment with the best of both worlds!

*NeRF: Representing Scenes as Neural Radiance Fields for View Synthesis
* Instant NGP: Instant Neural Graphics Primitives with a Multiresolution Hash Encoding
* Mipnerf: A Multiscale Representation for Anti-Aliasing Neural Radiance Fields
* NerfW: Neural Radiance Fields for Unconstrained Photo Collections
* Semantic NeRF: In-Place Scene Labelling and Understanding with Implicit Scene Representation

* https://docs.nerf.studio/en/latest/index.html

## Known real world uses
* Mapping https://github.com/3a1b2c3/seeingSpace/wiki/3)-Nerf-for-3d-mapping:-aka-Google-live-view-and-Apple-Fly-around
* Product visualization