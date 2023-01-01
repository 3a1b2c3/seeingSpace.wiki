- [Picking a Nerf framework](#picking-a-nerf-framework)
  * [Hardware: NVIDIA rtx graphics card for local run](#hardware--nvidia-rtx-graphics-card-for-local-run)
  * [Clouds options](#clouds-options)
  * [Languages and tools](#languages-and-tools)
  * [Running on the cloud](#running-on-the-cloud)
    + [No code cloud app: Nerf as a service Lumalabs.ai (beta)](#no-code-cloud-app--nerf-as-a-service-lumalabsai--beta-)
  * [On your local machine (or hybrid with cloud/Google Colab)](#on-your-local-machine--or-hybrid-with-cloud-google-colab-)
    + [Nerfstudios (Local and cloud)](#nerfstudios--local-and-cloud-)
    + [NVIDIA Instant ngp, nvdiffrec and Kaolin wisp library](#nvidia-instant-ngp--nvdiffrec-and-kaolin-wisp-library)
      - [NVIDIA Instant nerf](#nvidia-instant-nerf)
      - [Kaolin wisp: A PyTorch Library and Engine for Neural Fields Research](#kaolin-wisp--a-pytorch-library-and-engine-for-neural-fields-research)
      - [nvdiffrec: mesh and light reconstruction from images](#nvdiffrec--mesh-and-light-reconstruction-from-images)
  * [NeRF-Factory](#nerf-factory)
- [NeRF datasets](#nerf-datasets)
- [Popular NeRF datasets](#popular-nerf-datasets)
- [Picking a Nerf framework](#picking-a-nerf-framework-1)
  * [Hardware: NVIDIA rtx graphics card for local run](#hardware--nvidia-rtx-graphics-card-for-local-run-1)
  * [Languages and tools](#languages-and-tools-1)
  * [Running on the cloud Google colab](#running-on-the-cloud-google-colab)
    + [No code cloud app: Nerf as a service Lumalabs.ai (beta)](#no-code-cloud-app--nerf-as-a-service-lumalabsai--beta--1)
  * [On your local machine (or hybrid with cloud/Google Colab)](#on-your-local-machine--or-hybrid-with-cloud-google-colab--1)
    + [Nerfstudios (Local and cloud)](#nerfstudios--local-and-cloud--1)
    + [NVIDIA Instant ngp, nvdiffrec and Kaolin wisp library](#nvidia-instant-ngp--nvdiffrec-and-kaolin-wisp-library-1)
      - [NVIDIA Instant nerf](#nvidia-instant-nerf-1)
      - [Kaolin wisp: A PyTorch Library and Engine for Neural Fields Research](#kaolin-wisp--a-pytorch-library-and-engine-for-neural-fields-research-1)
      - [nvdiffrec: mesh and light reconstruction from images](#nvdiffrec--mesh-and-light-reconstruction-from-images-1)
  * [NeRF-Factory](#nerf-factory-1)
  * [Kornia](#kornia)
  * [Google research](#google-research)
- [NeRF datasets](#nerf-datasets-1)
  * [Popular NeRF datasets](#popular-nerf-datasets-1)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


So after seeing everybody's cool Nerfs you want to try yourself. 
By now we are in the lucky position to have some **real choices when it comes to creating Nerf's***.


TLDR: Your choices will depend on your **available hardware and ability to install and run mostly python code locally or the cloud** (no actual coding required). If you use a fisheye camera your choices are limited as well.

<a href="Lumalabs.ai">Lumalabs.ai</a> is an easiest **no code option** to get started for more control pick one of **NVIDIA instant ngp or nerfstudio**. 

Join a **Nerf discord** at https://discord.gg/bRCMhXBg or the Nerfstudio discord at https://discord.gg/B2wb62hA and build the future with us

# Picking a Nerf framework
## Hardware: NVIDIA rtx graphics card for local run
Nerf's are expensive to compute.
Your options will depend on whether you have a good NVIDIA graphics card available.
This means a rtx **3 series (3060, 3070,3080 or 3090) or 4 series** graphics card with at least 8 GB RAM is needed. Those cards are most commonly found in gaming machines or above...
Mac's or other computer using non NVIDIA brands of gpus generally wont work with NVIDIA CUDA at all which is used to accelerate Nerf computing and rendering.

Don't be to disappointed if your card doesn't fit the bill. You can still run on the cloud.

## Clouds options
Most framework can be run on the cloud but do not provide a gui there, Nerfstudio being the exception

* **Google Colab** can be free or a cheap monthly plan with no setup https://colab.research.google.com. The graphic cards available are sufficient to train nerfs
* Ready-to-run **AWS Cloud Image** pre-installed with Nerfstudio and Instant-NGP: https://aws.amazon.com/marketplace/pp/prodview-j557wovfkxxbk - and Stable Diffusion is included as well ready to run
Individual framworks have 

## Languages and tools
Most of the frameworks use NVIDIA CUDA, specifically Tinycuda and PyTorch and a camera tracker called Colmap.

## Running on the cloud
### No code cloud app: Nerf as a service Lumalabs.ai (beta)
A very easy to use no code app in closed free beta. You can sign up and just upload images or use their iOs app.
Rapid development, but since its a beta **still unclear what the commercial product will be like**...

My recommendation for a quick no code start into Nerfs.

* Friendly community and discord channel (invitation only)
* The future pricing and **license situation is unclear** at this point
* Mesh, texture and point cloud export
* Fisheye and insta360 camera support
* Closed source, but rest api
* Web viewer doesn't really show nerfs (but renderings and meshes)
* https://lumalabs.ai/

<img src="https://user-images.githubusercontent.com/74843139/210122332-7804d253-e34e-42b5-b19d-a35a3ad7fac6.png" width=450>


## On your local machine (or hybrid with cloud/Google Colab)
### Nerfstudios (Local and cloud)
Very active development and community.
Large range of Nerf models Mip-NeRF, Nerfact, Instant-NGP and Semantic[ NeRF](https://docs.nerf.studio/en/latest/nerfology/methods/nerf.html)-W

Nerfstudios is **my recommendation if you are comfortable with git and running some python**.
Seems the most future proof at this point.


* Open source, Apache license, can be used commercially
* Great documentation: https://docs.nerf.studio/en/latest/
* Friendly discord community Nerfstudio discord at https://discord.gg/B2wb62hA
* Native Cloud/Google Colab support with a web gui
* Fisheye and insta360 camera support
* Polycam 3d integration, https://poly.cam
* Mesh, texture and point cloud export
* A sdf version is also available https://autonomousvision.github.io/sdfstudio/

<img src="https://user-images.githubusercontent.com/74843139/210121606-2e7b05a2-9a3a-43ec-9d6f-f40a77e14e18.png" width=450> <img src="https://user-images.githubusercontent.com/74843139/210158127-7d5ddd04-498e-4bd5-a3c1-85865b8a0349.png" width=450>

### NVIDIA Instant ngp, nvdiffrec and Kaolin wisp library
#### NVIDIA Instant nerf
Is the original paper and comes with a gui. **Fast and easy to use**.
All written in CUDA, needs modest tech skills to build and not very suitable for custom development.
Can do some rendering but has **little active development now and probably wont be a product ever**.
Offers a single nerf model and some sdf, good way to start with Nerfs still.

* https://github.com/NVlabs/instant-ngp
* NVIDIA instant Nerf uses a commercial license, please check it [here](https://github.com/NVlabs/instant-ngp)
* Large community, some documentation, some user support in their github
* Local rendering and gui require a rtx **3 series (3060-3090) or 4 series** graphics card
* No Colab support but its possible to run it there. See my tests
 <a href="https://github.com/3a1b2c3/seeingSpace/wiki/NVIDIA-instant-Nerf-on-google-colab,-train-a-nerf-without-a-massive-gpu">Step by step</a>
* Limited/low res mesh export and fisheye support

<img src="https://user-images.githubusercontent.com/74843139/210157781-f7680385-6b30-49ca-a443-fdfd7b67685a.png" width=450>

#### Kaolin wisp: A PyTorch Library and Engine for Neural Fields Research
Setup is a bit involved but it has a **nice gui, great speed and fast iterations**.
More research than creator oriented.  
Good for custom coding, library gets some active development.

* Proprietary license, free for non-commercial use
* Some user support in their github https://github.com/NVIDIAGameWorks/kaolin-wisp
* No Colab/Cloud support
* No mesh, texture and point cloud export
* No Fisheye and insta360 camera support

<img src="https://user-images.githubusercontent.com/74843139/184026110-c4b4363f-8a97-439f-b3f6-ecb48ed12592.png" width=450><img src="https://user-images.githubusercontent.com/74843139/184026317-d393f453-634d-4098-a6d2-225233c25cbe.png" width=450>



####  nvdiffrec: mesh and light reconstruction from images
Technically not Nerf but joint optimization of topology, materials and lighting from multi-view image observations as described in the paper [Extracting Triangular 3D Models, Materials, and Lighting From Images](https://nvlabs.github.io/nvdiffrec/).
No longer under development

Recovering env maps from unmasked input

<img src="https://user-images.githubusercontent.com/74843139/176844599-fdc7e08f-e13d-4dc5-823f-f86521c07b61.png" width=450> <img src="https://user-images.githubusercontent.com/74843139/189911550-49cb767b-ddd2-4ba1-a558-665b6b021e20.png" width=450>
https://github.com/NVlabs/nvdiffrec

## NeRF-Factory
I haven't looked deeply into it but there is also 
https://github.com/kakaobrain/NeRF-Factory
Seems more research than creator oriented.  

This contains PyTorch-implementation of 7 popular NeRF models.
    * NeRF: [[Project Page]](https://www.matthewtancik.com/nerf) [[Paper]](https://arxiv.org/abs/2003.08934) [[Code]](https://github.com/bmild/nerf)
   *  NeRF++: [[Paper]](http://arxiv.org/abs/2010.07492) [[Code]](https://github.com/Kai-46/nerfplusplus)
   * DVGO: [[Project Page]](https://sunset1995.github.io/dvgo/) [[Paper-v1]](https://arxiv.org/abs/2111.11215) [[Paper-v2]](https://arxiv.org/abs/2206.05085) [[Code]](https://github.com/sunset1995/DirectVoxGO)
   *  Plenoxels: [[Project Page]](https://alexyu.net/plenoxels/) [[Paper]](https://arxiv.org/abs/2112.05131) [[Code]](https://github.com/sxyu/svox2)
   * Mip-NeRF: [[Project Page]](https://jonbarron.info/mipnerf/) [[Paper]](https://arxiv.org/abs/2103.13415) [[Code]](https://github.com/google/mipnerf)
   *  Mip-NeRF360: [[Project Page]](https://jonbarron.info/mipnerf360/) [[Paper]](https://arxiv.org/abs/2111.12077) [[Code]](https://github.com/google-research/multinerf)
   * Ref-NeRF: [[Project Page]](https://dorverbin.github.io/refnerf/) [[Paper]](https://arxiv.org/abs/2112.03907) [[Code]](https://github.com/google-research/multinerf)
* Apache License


# NeRF datasets
Some tips capturing data
https://www.linkedin.com/posts/jonathanstephens_how-to-capture-images-for-3d-reconstruction-activity-6979541705494597632-rlRs

# Popular NeRF datasets
If you done want to use your own data here are some proven ones. License may vary

*   NeRF Blender: [link](https://drive.google.com/drive/folders/128yBriW1IG_3NJ5Rp7APSTZsJqdJdfc1)
*    NeRF LLFF: [link](https://drive.google.com/drive/folders/128yBriW1IG_3NJ5Rp7APSTZsJqdJdfc1)
*    Tanks and Temples: [link](https://drive.google.com/file/d/11KRfN91W1AxAW6lOFs4EeYDbeoQZCi87/view?usp=sharing)
*     LF: [link](https://drive.google.com/file/d/1gsjDjkbTh4GAR9fFqlIDZ__qR9NYTURQ/view?usp=sharing)
*      NeRF-360: [link](https://drive.google.com/drive/folders/128yBriW1IG_3NJ5Rp7APSTZsJqdJdfc1)
*      NeRF-360-v2: [link](https://jonbarron.info/mipnerf360/)
*      Shiny Blender: [link](https://dorverbin.github.io/refnerf/)

So after seeing everybody's cool Nerfs you want to try yourself. Here is your step by step guide to choosing one:


TLDR: Your choices will depend on your **available hardware and ability to run mostly python code locally or the cloud** (no actual coding required). If you use a fisheye camera your choices are limited as well.

<a href="Lumalabs.ai">Lumalabs.ai</a> is an easiest **no code option** to get started for more control pick one of **NVIDIA instant ngp or nerfstudio**. 

Join a **Nerf discord** at https://discord.gg/bRCMhXBg or the Nerfstudio discord at https://discord.gg/B2wb62hA and build the future with us

# Picking a Nerf framework
## Hardware: NVIDIA rtx graphics card for local run
Nerf's are expensive to compute.
Your options will depend on whether you have a good NVIDIA graphics card available.
This means a rtx **3 series (3060-3090) or 4 series** graphics card with at least 8 GB RAm most commonly found in gaming machines or above.. 
Mac's generally wont work with NVIDIA CUDA which is used to accelerate Nerf computing and rendering

Don't be to disappointed if your card doesn't fit the bill. You can still run on the cloud.

## Languages and tools
Most of the frameworks use CUDA, specifically Tinycuda and PyTorch and a camera tracker called Colmap.

## Running on the cloud Google colab
### No code cloud app: Nerf as a service Lumalabs.ai (beta)
A very easy to use no code app in closed free beta. You can sign up and just upload images or use their iOs app.
Rapid development, but since its a beta **still unclear what the commercial product will be like***...
My recommendation for a quick no code start into Nerfs.

* Friendly community and discord channel
* Fisheye and insta360 support
* Mesh, texture and point cloud export
* The license situation is unclear at this point
* https://lumalabs.ai/

<img src="https://user-images.githubusercontent.com/74843139/210122332-7804d253-e34e-42b5-b19d-a35a3ad7fac6.png" width=450>

## On your local machine (or hybrid with cloud/Google Colab)
### Nerfstudios (Local and cloud)
Very active development and community.
Large range of Nerf models Mip-NeRF, Nerfact, Instant-NGP and Semantic[ NeRF](https://docs.nerf.studio/en/latest/nerfology/methods/nerf.html)-W
Nerfstudios is my recommendation if you are comfortable with git and running some basic python
Seems the most future proof at this point.


* Apache license, can be used commercially
* Great documentation https://docs.nerf.studio/en/latest/
* Friendly discord community Nerfstudio discord at https://discord.gg/B2wb62hA
* Native Cloud/Google Colab support with a web gui
* Fisheye and insta360 support
* Mesh, texture and point cloud export
* A sdf version is also available https://autonomousvision.github.io/sdfstudio/

<img src="https://user-images.githubusercontent.com/74843139/210121606-2e7b05a2-9a3a-43ec-9d6f-f40a77e14e18.png" width=450> <img src="https://user-images.githubusercontent.com/74843139/210121606-2e7b05a2-9a3a-43ec-9d6f-f40a77e14e18.png" width=450>
![image](https://user-images.githubusercontent.com/74843139/210158127-7d5ddd04-498e-4bd5-a3c1-85865b8a0349.png)

### NVIDIA Instant ngp, nvdiffrec and Kaolin wisp library
#### NVIDIA Instant nerf
Is the original paper and comes with a gui. Can do some rendering but has little active development and probably wont be a product ever.
Offers a single nerf model and some sdf.
All written in CUDA, needs modest tech skills to build and not very suitable for custom development.

* https://github.com/NVlabs/instant-ngp
* NVIDIA instant Nerf uses a **commercial license**, please check it [here](https://github.com/NVlabs/instant-ngp)
* Some user support in their github
* No offical cloud/Colab support but it is possible to run it there without the gui
 <a href="https://github.com/3a1b2c3/seeingSpace/wiki/NVIDIA-instant-Nerf-on-google-colab,-train-a-nerf-without-a-massive-gpu">Step by step</a>
<img src="https://user-images.githubusercontent.com/74843139/210157689-da0dff85-6451-4759-9419-fb9e2c9a4252.png" width=450>
  * https://github.com/camenduru/instant-ngp-colab

* Limited Mesh export
![image](https://user-images.githubusercontent.com/74843139/210157781-f7680385-6b30-49ca-a443-fdfd7b67685a.png)

#### Kaolin wisp: A PyTorch Library and Engine for Neural Fields Research
Setup is a bit involved but it has a nice gui, great speed and fast iterations.
Good for custom coding, all python, modular, documented and library gets some some development.

* Some support in their github https://github.com/NVIDIAGameWorks/kaolin-wisp
* **Proprietary license**, free for non-commercial use
* No Colab/Cloud support
* No mesh, texture and point cloud export

<img src="https://user-images.githubusercontent.com/74843139/184026110-c4b4363f-8a97-439f-b3f6-ecb48ed12592.png" width=450><img src="https://user-images.githubusercontent.com/74843139/184026317-d393f453-634d-4098-a6d2-225233c25cbe.png" width=450>



####  nvdiffrec: mesh and light reconstruction from images
Technically not Nerf but joint optimization of topology, materials and lighting from multi-view image observations as described in the paper [Extracting Triangular 3D Models, Materials, and Lighting From Images](https://nvlabs.github.io/nvdiffrec/).
No longer under development

Recovering env maps from unmasked input
<img src="https://user-images.githubusercontent.com/74843139/176844599-fdc7e08f-e13d-4dc5-823f-f86521c07b61.png" width=450> <img src="https://user-images.githubusercontent.com/74843139/189911550-49cb767b-ddd2-4ba1-a558-665b6b021e20.png" width=450>
https://github.com/NVlabs/nvdiffrec

## NeRF-Factory
I haven't looked deeply into it but there is also 
https://github.com/kakaobrain/NeRF-Factory

This contains PyTorch-implementation of 7 popular NeRF models.
    * NeRF: [[Project Page]](https://www.matthewtancik.com/nerf) [[Paper]](https://arxiv.org/abs/2003.08934) [[Code]](https://github.com/bmild/nerf)
   *  NeRF++: [[Paper]](http://arxiv.org/abs/2010.07492) [[Code]](https://github.com/Kai-46/nerfplusplus)
   * DVGO: [[Project Page]](https://sunset1995.github.io/dvgo/) [[Paper-v1]](https://arxiv.org/abs/2111.11215) [[Paper-v2]](https://arxiv.org/abs/2206.05085) [[Code]](https://github.com/sunset1995/DirectVoxGO)
   *  Plenoxels: [[Project Page]](https://alexyu.net/plenoxels/) [[Paper]](https://arxiv.org/abs/2112.05131) [[Code]](https://github.com/sxyu/svox2)
   * Mip-NeRF: [[Project Page]](https://jonbarron.info/mipnerf/) [[Paper]](https://arxiv.org/abs/2103.13415) [[Code]](https://github.com/google/mipnerf)
   *  Mip-NeRF360: [[Project Page]](https://jonbarron.info/mipnerf360/) [[Paper]](https://arxiv.org/abs/2111.12077) [[Code]](https://github.com/google-research/multinerf)
   * Ref-NeRF: [[Project Page]](https://dorverbin.github.io/refnerf/) [[Paper]](https://arxiv.org/abs/2112.03907) [[Code]](https://github.com/google-research/multinerf)
* Apache License

## Kornia
Haven't tried this yet, let me know if you do

https://github.com/kornia/kornia/releases/tag/v0.6.8
* Apache License

## Google research
Haven't tried this yet, let me know if you do

https://github.com/google-research/google-research/blob/master/trainable_grids/Voxel_based_Radiance_Fields.ipynb

# NeRF datasets
Some tips capturing Nerf data
https://www.linkedin.com/posts/jonathanstephens_how-to-capture-images-for-3d-reconstruction-activity-6979541705494597632-rlRs

## Popular NeRF datasets
If you done want to use your own data here are some proven ones. License may vary

* NeRF Blender: [link](https://drive.google.com/drive/folders/128yBriW1IG_3NJ5Rp7APSTZsJqdJdfc1)
* NeRF LLFF: [link](https://drive.google.com/drive/folders/128yBriW1IG_3NJ5Rp7APSTZsJqdJdfc1)
* Tanks and Temples: [link](https://drive.google.com/file/d/11KRfN91W1AxAW6lOFs4EeYDbeoQZCi87/view?usp=sharing)
* LF: [link](https://drive.google.com/file/d/1gsjDjkbTh4GAR9fFqlIDZ__qR9NYTURQ/view?usp=sharing)
* NeRF-360: [link](https://drive.google.com/drive/folders/128yBriW1IG_3NJ5Rp7APSTZsJqdJdfc1)
* NeRF-360-v2: [link](https://jonbarron.info/mipnerf360/)
* Shiny Blender: [link](https://dorverbin.github.io/refnerf/)
