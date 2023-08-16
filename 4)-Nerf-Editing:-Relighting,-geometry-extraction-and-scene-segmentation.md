- [Shading/BRDF and light extraction](#shading-brdf-and-light-extraction)
    + [The rendering equation<a name="requation"> (published in 1986)](#the-rendering-equation-a-name--requation----published-in-1986-)
  * [Relighting with 4D Incident Light Fields](#relighting-with-4d-incident-light-fields)
    + [NeRFNeR: Neural Radiance Fields with Reflections](#nerfner--neural-radiance-fields-with-reflections)
    + [NeRD: Neural Reflectance Decomposition from Image Collections, 2021](#nerd--neural-reflectance-decomposition-from-image-collections--2021)
    + [Neural PIL, 2022](#neural-pil--2022)
    + [NeRFactor: Neural Factorization of Shape and Reflectance Under an Unknown Illumination, 2021](#nerfactor--neural-factorization-of-shape-and-reflectance-under-an-unknown-illumination--2021)
    + [PhySG: Inverse Rendering with Spherical Gaussians for Physics-based Material Editing and Relighting, 2021](#physg--inverse-rendering-with-spherical-gaussians-for-physics-based-material-editing-and-relighting--2021)
    + [NVIDIA DIB-R++: Learning to Predict Lighting and Material with a Hybrid Differentiable Renderer, 2021](#nvidia-dib-r----learning-to-predict-lighting-and-material-with-a-hybrid-differentiable-renderer--2021)
    + [DE-NeRF: DEcoupled Neural Radiance Fields for View-Consistent Appearance Editing and High-Frequency Environmental Relighting, 2023](#de-nerf--decoupled-neural-radiance-fields-for-view-consistent-appearance-editing-and-high-frequency-environmental-relighting--2023)
    + [Global illumination, 2022](#global-illumination--2022)
      - [Neural Radiance Transfer Fields for Relightable Novel-view Synthesis with Global Illumination, 2022](#neural-radiance-transfer-fields-for-relightable-novel-view-synthesis-with-global-illumination--2022)
    + [Efficient and Differentiable Shadow Computation for Inverse Problems, 2022](#efficient-and-differentiable-shadow-computation-for-inverse-problems--2022)
    + [Other](#other)
  * [Comparison of methods for inverse scene lighting](#comparison-of-methods-for-inverse-scene-lighting)
  * [Full scene de-compositing](#full-scene-de-compositing)
    + [NVIDIA Nvdiffrast – Modular Primitives for High-Performance Differentiable Rendering, 2022](#nvidia-nvdiffrast---modular-primitives-for-high-performance-differentiable-rendering--2022)
    + [SAMURAI: Shape And Material from Unconstrained Real-world Arbitrary Image collections, 2022](#samurai--shape-and-material-from-unconstrained-real-world-arbitrary-image-collections--2022)
    + [NeAI: A Pre-convoluted Representation for Plug-and-Play Neural Ambient Illumination, 2023](#neai--a-pre-convoluted-representation-for-plug-and-play-neural-ambient-illumination--2023)
    + [IntrinsicNeRF: Learning Intrinsic Neural Radiance Fields for Editable Novel View Synthesis, 2022](#intrinsicnerf--learning-intrinsic-neural-radiance-fields-for-editable-novel-view-synthesis--2022)
    + [2022 nvdiffrec: Textured meshes form scenes](#2022-nvdiffrec--textured-meshes-form-scenes)
  * [Editing and In painting](#editing-and-in-painting)
    + [Samsung SPIn-NeRF: Multiview Segmentation and Perceptual Inpainting with Neural Radiance Fields](#samsung-spin-nerf--multiview-segmentation-and-perceptual-inpainting-with-neural-radiance-fields)
  * [Segmentation of 3D Scenes](#segmentation-of-3d-scenes)
    + [NeSF: Neural Semantic Fields for Generalizable Semantic Segmentation of 3D Scenes](#nesf--neural-semantic-fields-for-generalizable-semantic-segmentation-of-3d-scenes)
    + [Fine-Grained Entity Segmentation](#fine-grained-entity-segmentation)
    + [Palett Nerf, 2022](#palett-nerf--2022)
    + [LERF: Language Embedded Radiance Fields](#lerf--language-embedded-radiance-fields)
  * [Reference-guided Controllable Inpainting of Neural Radiance Fields, 2023](#reference-guided-controllable-inpainting-of-neural-radiance-fields--2023)
  * [Conversion to geometry](#conversion-to-geometry)
  * [Gap filling with diffusion, 2023](#gap-filling-with-diffusion--2023)
    + [NeuralEditor: Editing Neural Radiance Fields via Manipulating Point Clouds, 2023](#neuraleditor--editing-neural-radiance-fields-via-manipulating-point-clouds--2023)
      - [DynIBaR Neural Dynamic Image-Based Rendering, 2023](#dynibar-neural-dynamic-image-based-rendering--2023)
        * [TSDF (truncated signed distance function) Fusion](#tsdf--truncated-signed-distance-function--fusion)
        * [Poisson surface reconstruction](#poisson-surface-reconstruction)
  * [nerf2mesh, 2023](#nerf2mesh--2023)
  * [Neural Microfacet Fields for Inverse Rendering 2023](#neural-microfacet-fields-for-inverse-rendering-2023)
    + [https://github.com/UX-Decoder/Segment-Everything-Everywhere-All-At-Once](#https---githubcom-ux-decoder-segment-everything-everywhere-all-at-once)
    + [Relighting Neural Radiance Fields with Shadow and Highlight Hints, SIGGRAPH 2023](#relighting-neural-radiance-fields-with-shadow-and-highlight-hints--siggraph-2023)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

# Shading/BRDF and light extraction
Over the past year (2020), we’ve learned how to make the rendering process differentiable, and turn it into a deep learning module. This sparks the imagination, because the deep learning motto is: “If it’s differentiable, we can learn through it”. If we know how to differentially go from 3D to 2D, it means we can use deep learning and backpropagation to go back from 2D to 3D as well.

Inverse lighting is a hard and unconstrained problem with ambiguities among shape, reactance, and lighting.
Nerfs are the combined result of shading and lighting so to recover light from scene we also learn about scene shading.

### The rendering equation<a name="requation"> (published in 1986) 
Lets go back to the rendering equation, which describes **physical light transport** for a **single camera or the human vision**.
A point in the scene is imaged by measuring the **emitted and reflected light** that converges on the sensor plane. **Radiance (L)** represents the ray strength, measuring the combined angular and spatial power densities. Radiance can be used to indicate how much of the power emitted by the light source that is reflected, transmitted or absorbed by a surface will be captured by a camera facing that surface from a specified angle of view.


<img src="https://user-images.githubusercontent.com/74843139/135806961-3278e761-d91a-4fc7-b3bd-a58b68123fff.png" width=400><img src="https://user-images.githubusercontent.com/74843139/198822215-bcf476e7-2453-4935-a5f1-7b80ea9c0e94.png" width=400>

If we solve inverse lighting we also automatically know about **inverse shading** (called the BRDF).

## Relighting with 4D Incident Light Fields
It is possible to **re-light and de-light real objects** illuminated by a 4D incident light field, representing the illumination of an environment. By exploiting the richness in angular and spatial variation of the light field, objects can be relit with a high degree of realism.

Another dimension in which NeRF-style methods have been augmented is in how to deal with lighting, typically through latent codes that can be used to re-light a scene. 
NeRF-W was one of the first follow-up works on NeRF, and optimizes a latent appearance code to enable learning a neural scene representation from less controlled multi-view collections.

Neural Reflectance Fields improve on NeRF by adding a local reflection model in addition to density. It yields impressive relighting results, albeit from single point light sources. NeRV uses a second “visibility” MLP to support arbitrary environment lighting and “one-bounce” indirect illumination.


### NeRFNeR: Neural Radiance Fields with Reflections
https://bennyguo.github.io/nerfren/
![image](https://github.com/3a1b2c3/seeingSpace/assets/74843139/d0a2ddf5-1bda-41e6-8adf-936996027aaf)


<img src="https://user-images.githubusercontent.com/74843139/137584259-4e0a264d-8758-4775-aa75-5ea72c18e585.png" width=500>

                                                                                                                
<img src="https://user-images.githubusercontent.com/74843139/137581185-52635c88-28ce-4997-8bb6-8ac8e7dc108d.png" width=500><img src="https://user-images.githubusercontent.com/74843139/137581670-950f5679-921c-48db-b0c1-5dff7997d4ef.png" width=500>

<small><i>Source: https://en.wikipedia.org/wiki/Light_stage</i></small>

<img src="https://user-images.githubusercontent.com/74843139/137583652-53fa4751-18cc-45f9-a569-6d7505111c1c.png" width=500><img src="https://user-images.githubusercontent.com/74843139/137583799-8fd93d70-1930-47b1-b313-cc77c92ec32d.png" width=500>

<small><i>Source:</i></small>
                                                                                                                
<img src="https://user-images.githubusercontent.com/74843139/137583877-47f21587-0bdb-412c-b035-1d906ae65d85.png" width=500>

<small><i>Source: Advances in Neural Rendering, https://www.neuralrender.com/</i></small>

### NeRD: Neural Reflectance Decomposition from Image Collections, 2021
NeRD is a  method that can decompose image collections from multiple views taken under varying or fixed illumination conditions. The object can be rotated, or the camera can turn around the object. The result is a neural volume with an explicit representation of the appearance and illumination in the form of the BRDF and Spherical Gaussian (SG) environment illumination.
 
<img src="https://user-images.githubusercontent.com/74843139/137691538-a069ec6c-86f2-459d-b0e0-a53966399245.png" width=500>

https://markboss.me/publication/2021-nerd/

### Neural PIL, 2022

Same authors as NerD: Neural PIL 
https://github.com/cgtuebingen/Neural-PIL.git - tensorflow

<img src="https://user-images.githubusercontent.com/74843139/192760316-45632b09-1f16-467e-be9f-a7ac28ebd5b8.png" width=500>


### NeRFactor: Neural Factorization of Shape and Reflectance Under an Unknown Illumination, 2021
<img src="https://user-images.githubusercontent.com/74843139/192768459-cfd83224-68b1-41f2-ae7b-5ba83f027abc.png" width=500>
* https://people.csail.mit.edu/xiuming/projects/nerfactor/
* https://github.com/google/nerfactor

### PhySG: Inverse Rendering with Spherical Gaussians for Physics-based Material Editing and Relighting, 2021
<img src="https://user-images.githubusercontent.com/74843139/192761049-2514fc49-d17f-4105-b39a-e5c890d538f5.png" width=500>

### NVIDIA DIB-R++: Learning to Predict Lighting and Material with a Hybrid Differentiable Renderer, 2021
https://nv-tlabs.github.io/DIBRPlus/
Also used for generative code in https://nv-tlabs.github.io/GET3D/

![image](https://user-images.githubusercontent.com/74843139/193070826-8d9b8262-a57d-4876-9cba-22539637e2a8.png)

 

### DE-NeRF: DEcoupled Neural Radiance Fields for View-Consistent Appearance Editing and High-Frequency Environmental Relighting, 2023
http://geometrylearning.com/DE-NeRF/
![image](https://github.com/3a1b2c3/seeingSpace/assets/74843139/f3179fe5-0334-4fb0-9327-df7f6683ad95)

### Global illumination, 2022
#### Neural Radiance Transfer Fields for Relightable Novel-view Synthesis with Global Illumination, 2022
Main limitation of all other methods is the simplified shading model, not accounting for global illumination or shadows.
Once the BSDF is obtained, the path tracer can be used to synthesize one-light-at-a-time (OLAT)
renderings of the scene

we show results of our method on real scenes of the DTU
dataset [10]. We can successfully synthesize high-quality novel views and plausible
relighting. This shows that our method is robust to such real world captures,
which are very challenging due to the lack of very precise camera calibration and
foreground segmentation, camera noise, and other effects that are typically not
present in synthetic datasets

<img src="https://user-images.githubusercontent.com/74843139/192771416-5c86037b-79c6-4627-9cac-604613332f53.png" width=500>
<img src="https://user-images.githubusercontent.com/74843139/192789354-4bfb6809-ff9d-44d1-bc8d-189b784d5ba3.png" width=500>

* https://people.mpi-inf.mpg.de/~llyu/projects/2022-NRTF/data/video.mp4
* https://people.mpi-inf.mpg.de/~llyu/projects/2022-NRTF/

### Efficient and Differentiable Shadow Computation for Inverse Problems, 2022
* https://people.mpi-inf.mpg.de/~mhaberma/projects/2021-diffshadow/

### Other
* NeRF for Outdoor Scene Relighting now has code, diffuse illumination only 
 https://github.com/r00tman/NeRF-OSR


## Comparison of methods for inverse scene lighting

<img src="https://user-images.githubusercontent.com/74843139/192628853-d9d083d9-a082-4d1f-a81f-e54422dac750.png" width=500>

Ours refers to Nvdiffrast here

## Full scene de-compositing
### NVIDIA Nvdiffrast – Modular Primitives for High-Performance Differentiable Rendering, 2022
* https://github.com/NVlabs/nvdiffrast/

### SAMURAI: Shape And Material from Unconstrained Real-world Arbitrary Image collections, 2022
Same authors as Nerd paper above

* project page: https://t.co/nT1wciK2Ti

<img src="https://user-images.githubusercontent.com/74843139/192757410-b21d7390-0b63-4243-9ed0-915f73083879.png" width=500>

<img src="https://user-images.githubusercontent.com/74843139/192761239-77516cc4-d364-4de1-ba91-9e808fdf4699.png" width=500>

https://half-potato.gitlab.io/posts/nmf/
[Neural Microfacet Fields - Alexander Mai's Homepage](https://half-potato.gitlab.io/posts/nmf/)
A method for recovering materials, geometry (volumetric density), and environmental illumination from a collection of images of a scene.
###  NeAI: A Pre-convoluted Representation for Plug-and-Play Neural Ambient Illumination, 2023

abs: https://buff.ly/41JfMmh
project page: https://buff.ly/43NImF0
![image](https://user-images.githubusercontent.com/74843139/233356671-2bdf9f32-1f62-4acb-a648-2e35acba71ed.png)


### IntrinsicNeRF: Learning Intrinsic Neural Radiance Fields for Editable Novel View Synthesis, 2022

* https://zju3dv.github.io/intrinsic_nerf/

<img src="https://user-images.githubusercontent.com/74843139/194207365-9ffe1686-9876-4090-9ca8-37f4e9f9e18e.png" width=500>

### 2022 nvdiffrec: Textured meshes form scenes
https://github.com/NVlabs/nvdiffrecmc
See https://github.com/3a1b2c3/seeingSpace/wiki/Hands-on:-Getting-started-and-Nerf-frameworks#nvdiffrec--mesh-and-light-reconstruction-from-images

## Editing and In painting
### Samsung SPIn-NeRF: Multiview Segmentation and Perceptual Inpainting with Neural Radiance Fields
https://spinnerf3d.github.io/
![image](https://user-images.githubusercontent.com/74843139/204160408-63ea458f-8cac-477f-b7e4-4c459a8fa736.png)

## Segmentation of 3D Scenes
### NeSF: Neural Semantic Fields for Generalizable Semantic Segmentation of 3D Scenes 
* https://www.youtube.com/watch?v=nRCOsBHt97E
* https://nesf3d.github.io/
![image](https://user-images.githubusercontent.com/74843139/205165840-20af0c43-a37a-4fb3-907b-eaffd144a17b.png)

### Fine-Grained Entity Segmentation
* http://luqi.info/entityv2.github.io/
![image](https://user-images.githubusercontent.com/74843139/206114163-e2239f86-0e3d-406d-ad5f-2218385f138f.png)


### Palett Nerf, 2022
* https://palettenerf.github.io/

![image](https://user-images.githubusercontent.com/74843139/209113379-c2e8f61b-8643-4a09-9c7c-dc467d8bfad7.png)

### LERF: Language Embedded Radiance Fields
* Grounding CLIP vectors volumetrically inside a NeRF allows flexible natural language queries in 3D

abs: https://buff.ly/42nMomv
project page: https://buff.ly/42nMpXB

![image](https://user-images.githubusercontent.com/74843139/226216682-ce095ee4-9151-4ea7-9d8f-9fa797074459.png)


Reference-guided Controllable Inpainting of Neural Radiance Fields

abs: https://buff.ly/3KVoUNX
project page: https://buff.ly/3UPwjmq


## Reference-guided Controllable Inpainting of Neural Radiance Fields, 2023
abs: https://buff.ly/3KVoUNX
project page: https://buff.ly/3UPwjmq
![image](https://user-images.githubusercontent.com/74843139/233330900-645f0a4b-ab44-4f00-af03-c58765eac3f4.png)


## Conversion to geometry

The neural network can also be converted to mesh in certain circumstances
https://github.com/bmild/nerf/blob/master/extract_mesh.ipynb), we need to first infer which locations are occupied by the object. This is done by first create a grid volume in the form of a cuboid covering the whole object, then use the nerf model to predict whether a cell is occupied or not. This is the main reason why mesh construction is only available for 360 inward-facing scenes as forward facing scenes.

Mesh based rendering has been around long and gpus are optimized for it. 


<img src="https://user-images.githubusercontent.com/74843139/210167263-4567765a-097a-4769-bbbe-10cb1f0939ee.png" width=450>

* https://docs.nerf.studio/en/latest/quickstart/export_geometry.html

## Gap filling with diffusion, 2023
Deceptive-NeRF: Enhancing NeRF Reconstruction using Pseudo-Observations from Diffusion Models
https://arxiv.org/format/2305.15171

### NeuralEditor: Editing Neural Radiance Fields via Manipulating Point Clouds, 2023
https://immortalco.github.io/NeuralEditor/
![image](https://user-images.githubusercontent.com/74843139/236797522-e7a2d946-0312-4b67-ab52-578cceb0521b.png)

[#nerf](https://www.linkedin.com/feed/hashtag/?keywords=nerf&highlightedUpdateUrns=urn%3Ali%3Aactivity%3A7065177353060061184) [#vfx](https://www.linkedin.com/feed/hashtag/?keywords=vfx&highlightedUpdateUrns=urn%3Ali%3Aactivity%3A7065177353060061184) more a swiss knife [#slowmotion](https://www.linkedin.com/feed/hashtag/?keywords=slowmotion&highlightedUpdateUrns=urn%3Ali%3Aactivity%3A7065177353060061184), 3d [#stabilsation](https://www.linkedin.com/feed/hashtag/?keywords=stabilsation&highlightedUpdateUrns=urn%3Ali%3Aactivity%3A7065177353060061184) [#stereo](https://www.linkedin.com/feed/hashtag/?keywords=stereo&highlightedUpdateUrns=urn%3Ali%3Aactivity%3A7065177353060061184) and the kitchen sink
https://lnkd.in/gaDFaNQq

#### DynIBaR Neural Dynamic Image-Based Rendering, 2023
Retiming, Stabilization, stereo with nerf reconstruction
https://dynibar.github.io/

![image](https://github.com/3a1b2c3/seeingSpace/assets/74843139/46c7f7b7-d407-483e-823a-4cccf8535cc4)

##### TSDF (truncated signed distance function) Fusion 
is a meshing algorithm that uses depth maps to extract a surface as a mesh. This method works for all models.

##### Poisson surface reconstruction



## nerf2mesh, 2023
better licensing pytorch
https://github.com/3a1b2c3/nerf2mesh

![image](https://user-images.githubusercontent.com/74843139/232436822-c80f4bae-de27-455b-96da-8c14ed4dd38e.png)
![image](https://github.com/3a1b2c3/seeingSpace/assets/74843139/9dc16b7f-f2c2-4289-9d85-d60e40a3d59a)

## Neural Microfacet Fields for Inverse Rendering 2023
https://half-potato.gitlab.io/posts/nmf/
[Neural Microfacet Fields - Alexander Mai's Homepage](https://half-potato.gitlab.io/posts/nmf/)
A method for recovering materials, geometry (volumetric density), and environmental illumination from a collection of images of a scene.

### https://github.com/UX-Decoder/Segment-Everything-Everywhere-All-At-Once
https://github.com/UX-Decoder/Segment-Everything-Everywhere-All-At-Once
![image](https://github.com/3a1b2c3/seeingSpace/assets/74843139/c17759b4-e5b9-448d-b62b-bb1cbc5f046a)


### Relighting Neural Radiance Fields with Shadow and Highlight Hints, SIGGRAPH 2023
https://nrhints.github.io/
![image](https://github.com/3a1b2c3/seeingSpace/assets/74843139/8c5115f4-2871-4ed1-a20f-c6f725496fe4)
