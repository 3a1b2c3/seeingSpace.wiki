- [Instant ngp, nvdiffrec and Kaolin wisp library](#instant-ngp--nvdiffrec-and-kaolin-wisp-library)
  * [Kaolin wisp library on windows](#kaolin-wisp-library-on-windows)
- [nvdiffrec: mesh and light reconstruction from images](#nvdiffrec--mesh-and-light-reconstruction-from-images)
  * [Recovering env maps from unmasked input](#recovering-env-maps-from-unmasked-input)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

So after seeing everybody's cool Nerfs you want to try yourself. Here is your step by step guide to choosing one

## Graphics card
Your options will depend on wheter you have a good NVIDIA graphics card avaialable

### Nerf studios
To build tinycuda on a machine with low ram
export MAX_JOBS=1 
Known and unsolved RAM blowout bug building tinyCUDA and cuda 11.3 https://github.com/NVlabs/tiny-cuda-nn/issues/175. I am upgrading to cuda 11.6 again

## Instant ngp, nvdiffrec and Kaolin wisp library
### Kaolin wisp library on windows

Kaolin Wisp: A PyTorch Library and Engine for Neural Fields Research. 
Nice gui, great speed, fast iterations

https://github.com/NVIDIAGameWorks/kaolin-wisp/commit/ec5ef7b0088899326b368ed49cc61f391fa06f60 i only had to change like 5 lines to make it run on windows.
Lets see if it can run on colab

![image](https://user-images.githubusercontent.com/74843139/184026110-c4b4363f-8a97-439f-b3f6-ecb48ed12592.png)

![image](https://user-images.githubusercontent.com/74843139/184026317-d393f453-634d-4098-a6d2-225233c25cbe.png)


## nvdiffrec: mesh and light reconstruction from images

![image](https://user-images.githubusercontent.com/74843139/176844599-fdc7e08f-e13d-4dc5-823f-f86521c07b61.png)

Joint optimization of topology, materials and lighting from multi-view image observations as described in the paper [Extracting Triangular 3D Models, Materials, and Lighting From Images](https://nvlabs.github.io/nvdiffrec/).

For differentiable marching tetrahedons, we have adapted code from NVIDIA's [Kaolin: A Pytorch Library for Accelerating 3D Deep Learning Research](https://github.com/NVIDIAGameWorks/kaolin).

### Recovering env maps from unmasked input
![image](https://user-images.githubusercontent.com/74843139/189911550-49cb767b-ddd2-4ba1-a558-665b6b021e20.png)