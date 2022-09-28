- [Shading/BRDF and light extraction](#shading-brdf-and-light-extraction)
  * [NeRD: Neural Reflectance Decomposition from Image Collections, 2021](#nerd--neural-reflectance-decomposition-from-image-collections--2021)
  * [Neural PIL, 2022](#neural-pil--2022)
  * [NeRFactor: Neural Factorization of Shape and Reflectance Under an Unknown Illumination, 2021](#nerfactor--neural-factorization-of-shape-and-reflectance-under-an-unknown-illumination--2021)
  * [PhySG: Inverse Rendering with Spherical Gaussians for Physics-based Material Editing and Relighting, 2021](#physg--inverse-rendering-with-spherical-gaussians-for-physics-based-material-editing-and-relighting--2021)
  * [DIB-R++: Learning to Predict Lighting and Material with a Hybrid Differentiable Renderer, 2021](#dib-r----learning-to-predict-lighting-and-material-with-a-hybrid-differentiable-renderer--2021)
  * [Global illumination, 2022](#global-illumination--2022)
  * [Efficient and Differentiable Shadow Computation for Inverse Problems, 2022](#efficient-and-differentiable-shadow-computation-for-inverse-problems--2022)
  * [Other](#other)
- [Comparison of methods for inverse scene lighting](#comparison-of-methods-for-inverse-scene-lighting)
- [Full scene de-compositing](#full-scene-de-compositing)
  * [Nvdiffrast – Modular Primitives for High-Performance Differentiable Rendering, 2022](#nvdiffrast---modular-primitives-for-high-performance-differentiable-rendering--2022)
  * [SAMURAI: Shape And Material from Unconstrained Real-world Arbitrary Image collections, 2022](#samurai--shape-and-material-from-unconstrained-real-world-arbitrary-image-collections--2022)
- [Shading/BRDF and light extraction](#shading-brdf-and-light-extraction-1)
  * [NeRD: Neural Reflectance Decomposition from Image Collections, 2021](#nerd--neural-reflectance-decomposition-from-image-collections--2021-1)
  * [Neural PIL, 2022](#neural-pil--2022-1)
  * [NeRFactor: Neural Factorization of Shape and Reflectance Under an Unknown Illumination, 2021](#nerfactor--neural-factorization-of-shape-and-reflectance-under-an-unknown-illumination--2021-1)
  * [PhySG: Inverse Rendering with Spherical Gaussians for Physics-based Material Editing and Relighting, 2021](#physg--inverse-rendering-with-spherical-gaussians-for-physics-based-material-editing-and-relighting--2021-1)
  * [DIB-R++: Learning to Predict Lighting and Material with a Hybrid Differentiable Renderer, 2021](#dib-r----learning-to-predict-lighting-and-material-with-a-hybrid-differentiable-renderer--2021-1)
  * [Global illumination, 2022](#global-illumination--2022-1)
  * [Efficient and Differentiable Shadow Computation for Inverse Problems, 2022](#efficient-and-differentiable-shadow-computation-for-inverse-problems--2022-1)
  * [Other](#other-1)
- [Comparison of methods for inverse scene lighting](#comparison-of-methods-for-inverse-scene-lighting-1)
- [Full scene de-compositing](#full-scene-de-compositing-1)
  * [Nvdiffrast – Modular Primitives for High-Performance Differentiable Rendering, 2022](#nvdiffrast---modular-primitives-for-high-performance-differentiable-rendering--2022-1)
  * [SAMURAI: Shape And Material from Unconstrained Real-world Arbitrary Image collections, 2022](#samurai--shape-and-material-from-unconstrained-real-world-arbitrary-image-collections--2022-1)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


## Shading/BRDF and light extraction
Inverse lighting is a hard and unconstrained problem with ambiguities among shape, reactance, and lighting.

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

### DIB-R++: Learning to Predict Lighting and Material with a Hybrid Differentiable Renderer, 2021
https://nv-tlabs.github.io/DIBRPlus/

### Global illumination, 2022
Neural Radiance Transfer Fields for Relightable Novel-view Synthesis with Global Illumination
<img src="https://user-images.githubusercontent.com/74843139/192771416-5c86037b-79c6-4627-9cac-604613332f53.png" width=500>

* https://people.mpi-inf.mpg.de/~llyu/projects/2022-NRTF/data/video.mp4
* https://people.mpi-inf.mpg.de/~llyu/projects/2022-NRTF/

### Efficient and Differentiable Shadow Computation for Inverse Problems, 2022
https://people.mpi-inf.mpg.de/~mhaberma/projects/2021-diffshadow/

### Other
* NeRF for Outdoor Scene Relighting now has code, diffuse illumination only 
 https://github.com/r00tman/NeRF-OSR


## Comparison of methods for inverse scene lighting

<img src="https://user-images.githubusercontent.com/74843139/192628853-d9d083d9-a082-4d1f-a81f-e54422dac750.png" width=500>

Ours refers to Nvdiffrast here

## Full scene de-compositing
### Nvdiffrast – Modular Primitives for High-Performance Differentiable Rendering, 2022
* https://github.com/NVlabs/nvdiffrast/

### SAMURAI: Shape And Material from Unconstrained Real-world Arbitrary Image collections, 2022
Same authors as Nerd paper above

project page: https://t.co/nT1wciK2Ti

<img src="https://user-images.githubusercontent.com/74843139/192757410-b21d7390-0b63-4243-9ed0-915f73083879.png" width=500>

<img src="(https://user-images.githubusercontent.com/74843139/192761239-77516cc4-d364-4de1-ba91-9e808fdf4699.png" width=500>




<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


## Shading/BRDF and light extraction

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

### DIB-R++: Learning to Predict Lighting and Material with a Hybrid Differentiable Renderer, 2021
https://nv-tlabs.github.io/DIBRPlus/

### Global illumination, 2022
Neural Radiance Transfer Fields for Relightable Novel-view Synthesis with Global Illumination

https://people.mpi-inf.mpg.de/~llyu/projects/2022-NRTF/data/video.mp4
https://people.mpi-inf.mpg.de/~llyu/projects/2022-NRTF/

### Efficient and Differentiable Shadow Computation for Inverse Problems, 2022
https://people.mpi-inf.mpg.de/~mhaberma/projects/2021-diffshadow/

### Other
* NeRF for Outdoor Scene Relighting now has code, diffuse illumination only 
 https://github.com/r00tman/NeRF-OSR


## Comparison of methods for inverse scene lighting

<img src="https://user-images.githubusercontent.com/74843139/192628853-d9d083d9-a082-4d1f-a81f-e54422dac750.png" width=500>

Ours refers to Nvdiffrast here
<img src="https://user-images.githubusercontent.com/74843139/192761679-78142a23-be7b-4d62-8a2d-7c2cd47b004b.png" width=500>

## Full scene de-compositing
### Nvdiffrast – Modular Primitives for High-Performance Differentiable Rendering, 2022
* https://github.com/NVlabs/nvdiffrast/
<img src="https://user-images.githubusercontent.com/74843139/192761679-78142a23-be7b-4d62-8a2d-7c2cd47b004b.png" width=500>

### SAMURAI: Shape And Material from Unconstrained Real-world Arbitrary Image collections, 2022
Same authors as NERD paper above

project page: https://t.co/nT1wciK2Ti

<img src="https://user-images.githubusercontent.com/74843139/192757410-b21d7390-0b63-4243-9ed0-915f73083879.png" width=500>

<img src="(https://user-images.githubusercontent.com/74843139/192761239-77516cc4-d364-4de1-ba91-9e808fdf4699.png" width=500>


