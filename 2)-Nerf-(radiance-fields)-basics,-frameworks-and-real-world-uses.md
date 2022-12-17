- [Neural implicit surfaces](#neural-implicit-surfaces)
- [Nerf Basics, 2020](#nerf-basics--2020)
    + [The original NERf paper, 2020](#the-original-nerf-paper--2020)
    + [Instant Neural Graphics Primitives (NGP), 2022](#instant-neural-graphics-primitives--ngp---2022)
- [Speed optimizations](#speed-optimizations)
  * [Encodings](#encodings)
    + [Hash encoding](#hash-encoding)
- [Open Nerf Frameworks](#open-nerf-frameworks)
  * [Kaolin Wisp: A PyTorch Library and Engine for Neural Fields Research, 2022](#kaolin-wisp--a-pytorch-library-and-engine-for-neural-fields-research--2022)
  * [Pytorch3D](#pytorch3d)
  * [Nerf Factory, 2022](#nerf-factory--2022)
  * [Nerf Studio, 2022](#nerf-studio--2022)
  * [Kornia, 2022](#kornia--2022)
- [Known real world uses](#known-real-world-uses)
  * [3d Mapping](#3d-mapping)
  * [VR](#vr)
  * [Product visualization](#product-visualization)
  * [Video conferencing](#video-conferencing)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

## Neural implicit surfaces

<img src="https://user-images.githubusercontent.com/74843139/208043306-8ec9f672-a77c-4483-a924-e85f2a12e8a4.png" width=600>

## Nerf Basics, 2020
#### The original NERf paper, 2020
https://www.matthewtancik.com/nerf
Representing Scenes as Neural Radiance Fields for View Synthesis

* https://www.youtube.com/watch?v=nCpGStnayHk Two Minute Papers explanation

Represent a static scene as a continuous 5D function that outputs the radiance emitted in each direction (theta, phi) at each point (x; y; z) in space, and a density at each point which acts like a differential opacity controlling how much radiance is accumulated by a ray passing through (x; y; z).

Uses regressing from a single 5D coordinate (x; y; z; theta, phi) to a single volume density and view-dependent RGB color.

NeRF uses a differentiable volume rendering formula to train a coordinate-based multilayer perceptron (MLP) to directly predict color and opacity from 3D position and 2D viewing direction. It is a recent and popular volumetric rendering technique to generate images is Neural Radiance Fields (NeRF) due to its exceptional simplicity and performance for synthesizing high-quality images of complex real-world scenes.

The key idea in NeRF is to represent the entire volume space with a continuous function, parameterized by a multi-layer perceptron (MLP), bypassing the need to discretize the space into voxel grids, which usually suffers from resolution constraints. It allows real-time synthesis of photorealistic new views.

NeRF is good with complex geometries and deals with occlusion well.
![image](https://user-images.githubusercontent.com/74843139/192733599-093181d7-4bbb-4d68-8b92-a50b0605f87c.png)

##### Encodings comparison
Whereas discrete signal
representations like pixel images or voxels approximate continuous
signals with regularly spaced samples of the signal, these neural
fields approximate the continuous signal directly with a continuous,
parametric function, i.e., a MLP which takes in coordinates as input
and outputs a vector (such as color or occupancy).

![image](https://user-images.githubusercontent.com/74843139/171330509-9bd51295-76ab-47b1-b0fd-826697081557.png)
Neural approximations of scalar- and vector fields, such as signed distance
functions and radiance fields, have emerged as accurate, high-quality representations.
State-of-the-art results are obtained by conditioning a neural
approximation with a lookup from trainable feature grids

From Instant Neural Graphics Primitives with a Multiresolution Hash Encoding

A demonstration of the reconstruction quality of different encodings and parametric data structures for storing trainable feature embeddings. Each
configuration was trained for 11 000 steps using our fast NeRF implementation (Section 5.4), varying only the input encoding and MLP size. The number of
trainable parameters (MLP weights + encoding parameters), training time and reconstruction accuracy (PSNR) are shown below each image. Our encoding (e)
with a similar total number of trainable parameters as the frequency encoding configuration (b) trains over 8× faster, due to the sparsity of updates to the parameters and smaller MLP. Increasing the number of parameters (f) further improves reconstruction accuracy without significantly increasing training time.


Comparison of Encodings (from instant nerf paper)
A practical introduction https://keras.io/examples/vision/nerf/#setup

###  Nerf methods in comparison
<img src="https://user-images.githubusercontent.com/74843139/141678579-c914e43a-b5f7-48a8-b1ea-bd3e35b8e871.png" width=300>
<img src="https://user-images.githubusercontent.com/74843139/141678596-380bfa7e-495f-43e3-86d4-ec545014d368.png" width=300>
<img src="https://user-images.githubusercontent.com/74843139/141678625-f08b60c2-0c8f-4a57-a460-4faf7a3470ca.png" width=300>

<small><i>Advances in Neural Rendering, https://arxiv.org/abs/2111.05849</i></small>
 <small><i>Source: Advances in Neural Rendering, https://www.neuralrender.com/</i></small>




* **Camera calibration** is often assumed to be a prerequisite, while in practice, this information is rarely accessible, and requires to be pre-computed with conventional techniques, such as  **Structure form motion (SfM) **. 
* A common SfM frame work is Colmap https://colmap.github.io/


Neural volume rendering refers to methods that generate images or video by tracing a ray into the scene and taking an integral of some sort over the length of the ray. Typically a neural network like a multi-layer perceptron (MLP) encodes a function from the 3D coordinates on the ray to quantities like density and color, which are integrated to yield an image. One of the reasons NeRF is able to render with great detail is because it encodes a 3D point and associated view direction on a ray using periodic activation functions, i.e., Fourier Features.

The impact of the NeRF paper lies in its brutal simplicity: just an MLP taking in a 5D coordinate and outputting density and color yields photoreastic results. The initial model had limitations: Training and rendering is slow and it can only represent static scenes. It “bakes in” lighting. A trained NeRF representation does not generalize to other scenes or objects. All of these problems have since developed further, there are even realtime nerfs now.
A good overview can be found in "NeRF Explosion 2020", https://dellaert.github.io/NeRF.

https://user-images.githubusercontent.com/74843139/135747420-4d91bc80-2893-44a4-8d32-16bf7024b4f2.mp4

https://dellaert.github.io/NeRF/ Source: https://towardsdatascience.com/nerf-and-what-happens-when-graphics-becomes-differentiable-88a617561b5d

A deeper integration of graphics knowledge into the network is possible based on differentiable graphics modules. Such a differentiable module can for example implement a complete computer graphics renderer, a 3D rotation, or an illumination model. Such components add a physically inspired inductive bias to the network, while still allowing for end-to-end training via backpropagation. This can be used to analytically enforce a truth about the world in the network structure, frees up network capacity, and leads to better generalization, especially if only limited training data is available.

![image](https://user-images.githubusercontent.com/74843139/198404501-9ad61388-9c7d-4615-9918-2d6c59bdd581.png)

Source: Advances in Neural Rendering, https://www.neuralrender.com/

#### Instant Neural Graphics Primitives (NGP), 2022
Speed up interactive nerf generation to almost realtime by using CUDA and Hash encoding (described below) making it accessible to a wider audience.
Implementation of four neural graphics primitives, being neural radiance fields (NeRF), signed distance functions (SDFs), neural images, and neural volumes. In each case, we train and render a MLP with multiresolution hash input encoding using the tiny-cuda-nn framework.

https://github.com/NVlabs/instant-ngp/raw/master/docs/assets_readme/fox.gif
See also https://github.com/3a1b2c3/seeingSpace/wiki/NVIDIA-instant-Nerf-on-google-colab,-train-a-nerf-without-a-massive-gpu
* Practical tip for capturing https://www.linkedin.com/posts/jonathanstephens_how-to-capture-images-for-3d-reconstruction-activity-6979541705494597632-rlRs


## Speed optimizations
### Encodings
Encodings comparison https://docs.nerf.studio/en/latest/nerfology/model_components/visualize_encoders.html

Whereas discrete signal representations like pixel images or voxels approximate continuous signals with regularly spaced samples of the signal, these neural fields approximate the continuous signal directly with a continuous, parametric function, i.e., a MLP which takes in coordinates as input and outputs a vector (such as color or occupancy).

image Neural approximations of scalar- and vector fields, such as signed distance functions and radiance fields, have emerged as accurate, high-quality representations. State-of-the-art results are obtained by conditioning a neural approximation with a lookup from trainable feature grids

From Instant Neural Graphics Primitives with a Multiresolution Hash Encoding

A demonstration of the reconstruction quality of different encodings and parametric data structures for storing trainable feature embeddings. Each configuration was trained for 11 000 steps using our fast NeRF implementation (Section 5.4), varying only the input encoding and MLP size. The number of trainable parameters (MLP weights + encoding parameters), training time and reconstruction accuracy (PSNR) are shown below each image. Our encoding (e) with a similar total number of trainable parameters as the frequency encoding configuration (b) trains over 8× faster, due to the sparsity of updates to the parameters and smaller MLP. Increasing the number of parameters (f) further improves reconstruction accuracy without significantly increasing training time.

Comparison of Encodings (from instant nerf paper) A practical introduction https://keras.io/examples/vision/nerf/#setup

The term peak signal-to-noise ratio (PSNR) is an expression for the ratio between the maximum possible value (power) of a signal and the power of distorting noise that affects the quality of its representation
![image](https://user-images.githubusercontent.com/74843139/194294276-a4f192b2-5e5f-4760-ae84-d2a0dd4588d4.png)

#### Hash encoding
<img src="https://user-images.githubusercontent.com/74843139/192751015-62e0a246-b403-44fc-a07e-f638ebc6c2df.png" width=550>


<img src="https://user-images.githubusercontent.com/74843139/192751685-362f781e-ee10-45ab-9dd3-7c592be1aa07.png" width=550>
https://github.com/NVlabs/instant-ngp

## Open Nerf Frameworks


### Kaolin Wisp: A PyTorch Library and Engine for Neural Fields Research, 2022
* https://github.com/NVIDIAGameWorks/kaolin-wisp
* Nice gui,CUDA accelerated
* All non-commercial use permitted 
* SDF and nerf
No marching cubes. Nerf is generally not great at explicit surface reconstruction, it is light in space. Marching cubes is low quality. Not included in kaolin wisp anyways. I would go with [nvdiffrec](https://github.com/NVlabs/nvdiffrec) if a textured model is your goal.

See also https://github.com/3a1b2c3/seeingSpace/wiki/Code-Experiments:-Nerf-frameworks
![image](https://user-images.githubusercontent.com/74843139/194696448-9a93646a-d619-4022-951d-2b374b8c851f.png)

### Pytorch3D
Has some Nerf features planned
* https://ai.facebook.com/blog/implicitron-a-new-modular-extensible-framework-for-neural-implicit-representations-in-pytorch3d/

* https://pytorch3d.org/

### Nerf Factory, 2022
* Apache licensed [NeRF](https://kakaobrain.github.io/NeRF-Factory/docs/performance/nerf/)
*[NeRF++](https://kakaobrain.github.io/NeRF-Factory/docs/performance/nerfpp/)
*[DVGO](https://kakaobrain.github.io/NeRF-Factory/docs/performance/dvgo/)
*[Plenoxels](https://kakaobrain.github.io/NeRF-Factory/docs/performance/plenoxel/)
*[Mip-NeRF](https://kakaobrain.github.io/NeRF-Factory/docs/performance/mipnerf/)
*[Mip-NeRF 360](https://kakaobrain.github.io/NeRF-Factory/docs/performance/mipnerf360/)
*[Ref-NeRF](https://kakaobrain.github.io/NeRF-Factory/docs/performance/refnerf/)

* https://kakaobrain.github.io/NeRF-Factory/

### Nerf Studio, 2022
* Nerfstudio provides a simple API that allows for a simplified end-to-end process of creating, training, and visualizing NeRFs. The library supports an interpretable implementation of NeRFs by modularizing each component.
* Uses tiny cuda nn for fast MLPs in nerfacto, which uses CUDA under the hood. For our instant-ngp implementation, uses  nerfacc which also had CUDA

* Apache License
* Nerfacto: our de facto NeRF method combines modules focused on quality with modules focused on faster rendering. Nerfstudio easily lets us experiment with the best of both worlds!
The `nerfacto` method has two main differences compared to `NGP`, it contracts an unbounded scene into a bounded region (this makes far objects shaper) and is uses a neural network to predict where object surfaces are (NGP stores and occupancy voxel grid)

* NeRF: Representing Scenes as Neural Radiance Fields for View Synthesis
* Instant NGP: Instant Neural Graphics Primitives with a Multiresolution Hash Encoding
* Mipnerf: A Multiscale Representation for Anti-Aliasing Neural Radiance Fields
* NerfW: Neural Radiance Fields for Unconstrained Photo Collections
* Semantic NeRF: In-Place Scene Labeling and Understanding with Implicit Scene Representation

* https://docs.nerf.studio/en/latest/index.html

### Kornia, 2022
https://github.com/kornia/kornia/releases/tag/v0.6.8

## Known real world uses
###  3d Mapping
* immersive view https://github.com/3a1b2c3/seeingSpace/wiki/3)-Nerf-for-3d-mapping:-aka-Google-live-view-and-Apple-Fly-around

### VR
* Meta research https://www.youtube.com/watch?v=hvfV-iGwYX8&t=4400s

###  Product visualization
* https://lumalabs.ai/

Result https://captures.lumalabs.ai/me
Texture 
![image](https://user-images.githubusercontent.com/74843139/198239136-d1d7e141-7929-4b5c-af6a-17898165de1b.png)


### Video conferencing
* Google project Starline https://blog.google/technology/research/project-starline-expands-testing/

![image](https://user-images.githubusercontent.com/74843139/195474099-33598a21-3a3d-455b-b5f0-762a7e68884d.png)
