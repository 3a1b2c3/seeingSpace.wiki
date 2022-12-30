[Picking a Nerf framework](#picking-a-nerf-framework)
  * [NVIDIA Graphics card](#nvidia-graphics-card)
  * [Running on the cloud](#running-on-the-cloud)
    + [No code](#no-code)
  * [On your local machine (or hybrid with cloud)](#on-your-local-machine--or-hybrid-with-cloud-)
    + [Nerf studios](#nerf-studios)
  * [NVIDIA Instant ngp, nvdiffrec and Kaolin wisp library](#nvidia-instant-ngp--nvdiffrec-and-kaolin-wisp-library)
    + [Kaolin wisp library on windows](#kaolin-wisp-library-on-windows)
  * [nvdiffrec: mesh and light reconstruction from images](#nvdiffrec--mesh-and-light-reconstruction-from-images)
    + [Recovering env maps from unmasked input](#recovering-env-maps-from-unmasked-input)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

So after seeing everybody's cool Nerfs you want to try yourself. Here is your step by step guide to choosing one:

# Picking a Nerf framework
## NVIDIA Graphics card
Nerf's are expensive to compute.
Your options will depend on whether you have a good NVIDIA graphics card available.
This means a 3 (3060-3090) or 4 series graphics card with at least 8 GB ram in it. 
Mac's generally wont work with NVIDIA CUDA which is used to accelerate Nerf computing and rendering

Dont be to disappointed if your card doesn't fit the bill you can still run on the cloud.
Join Nerf discord at https://discord.gg/bRCMhXBg or the Nerfstudio discord at https://discord.gg/B2wb62hA and build the future with us

## Running on the cloud
### No code: https://lumalabs.ai
Is a no code app in closed free beta. Einfach Anmelden und uploaden. The license situation is unclear at this point

## On your local machine (or hybrid with cloud)
### Nerf studios
To build tinycuda on a machine with low ram
export MAX_JOBS=1 
Known and unsolved RAM blowout bug building tinyCUDA and cuda 11.3 https://github.com/NVlabs/tiny-cuda-nn/issues/175. I am upgrading to cuda 11.6 again

## NVIDIA Instant ngp, nvdiffrec and Kaolin wisp library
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