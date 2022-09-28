
## BRDF and light extraction
- [BRDF and light extraction](#brdf-and-light-extraction)
  * [NeRD: Neural Reflectance Decomposition from Image Collections](#nerd--neural-reflectance-decomposition-from-image-collections)
  * [Full scene de-compositing](#full-scene-de-compositing)
  * [nvdiffrast](#nvdiffrast)
* [Comparison of methods](#comparison-of-methods)
* [SAMURAI: Shape And Material from Unconstrained Real-world Arbitrary Image collections](#samurai--shape-and-material-from-unconstrained-real-world-arbitrary-image-collections)


The papers for comparison below are
NeRF for Outdoor Scene Relighting now has code, diffuse illumination only [Nerf_OSR_2112.05140.pdf](https://drive.google.com/file/d/1OG2kz_3NPK8udGuxTYYJAjuEM0zvvTht/view?usp=sharing) 
 https://github.com/r00tman/NeRF-OSR
And they have a new paper with global illumination (not outdoors, no code) 
Neural Radiance Transfer Fields for Relightable Novel-view Synthesis with Global Illumination
https://people.mpi-inf.mpg.de/~llyu/projects/2022-NRTF/data/video.mp4
[gi.pdf](https://drive.google.com/file/d/1tghe025PUM0YES08-sY7L9g1Zl4m5tpB/view?usp=sharing)
Might not work for real outdoor scenes?

NerFactor [NerFactor_2106.01970.pdf](https://drive.google.com/file/d/1C2v1H9VTAdn1W6LV-sCzMAD2HkZ-zFv9/view?usp=sharing)
(maybe PhysSG) [Zhang_PhySG_Inverse_Rendering_With_Spherical_Gaussians_for_Physics-Based_Material_Editing_CVPR_2021_paper.pdf](https://drive.google.com/file/d/11rzWtTiCxwngVYjyGGvGgOGeH-O6jLch/view?usp=sharing)
Wenzheng Chen, Joey Litalien, Jun Gao, Zian Wang,
Clement Fuji Tsang, Sameh Khalis, Or Litany, and Sanja
Fidler. DIB-R++: Learning to Predict Lighting and Material
with a Hybrid Differentiable Renderer. In Advances in
Neural Information Processing Systems (NeurIPS), 2021.
NVIDIA mesh from Nerf (“ours” in table) [NVIDIA_Extracting.pdf](https://drive.google.com/file/d/1-O1d4PdNVNMu9l_kt-ehrt3AgokLJwke/view?usp=sharing)
Runable fast code https://github.com/NVlabs/nvdiffrec/blob/main/render/light.py (big gpu likely as well)
Has many of the parts already


<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


### NeRD: Neural Reflectance Decomposition from Image Collections
 NeRD is a  method that can decompose image collections from multiple views taken under varying or fixed illumination conditions. The object can be rotated, or the camera can turn around the object. The result is a neural volume with an explicit representation of the appearance and illumination in the form of the BRDF and Spherical Gaussian (SG) environment illumination.
 
<img src="https://user-images.githubusercontent.com/74843139/137691538-a069ec6c-86f2-459d-b0e0-a53966399245.png" width=500>
NeRD [NeRD_2012.03918.pdf](https://drive.google.com/file/d/13lNSe_ucRs3Z7Zme63RmtmAAuuRmuIy1/view?usp=sharing)
Same authors as NerD: Neural PIL [NeuralPIL_2110.14373.pdf](https://drive.google.com/file/d/1IqCYJfz8HHJXof7fJnHf7WlhelYTRI8_/view?usp=sharing) Split sum
https://github.com/cgtuebingen/Neural-PIL.git - tensorflow

### Full scene de-compositing
### Nvdiffrast – Modular Primitives for High-Performance Differentiable Rendering
https://github.com/NVlabs/nvdiffrast/

## Comparison of methods for inverse scene lighting
![image](https://user-images.githubusercontent.com/74843139/192628853-d9d083d9-a082-4d1f-a81f-e54422dac750.png)
Ours refers to nvdiffrast

## SAMURAI: Shape And Material from Unconstrained Real-world Arbitrary Image collections
abs: https://t.co/eviBoaJ1Zw
project page: https://t.co/nT1wciK2Ti

