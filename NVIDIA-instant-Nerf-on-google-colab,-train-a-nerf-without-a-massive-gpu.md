Because my **gtx graphics card is a bit too old** to train instant Nerf locally I am working on a **google colab** setup for NVIDIA Instant Nerf, so you can try before buying a new one... Google Colab is free although you can get Pro subscription.

###  NVIDIA Instant Nerf for the rest of us
https://github.com/NVlabs/instant-ngp is probably the first commercial Nerf application out there. Let's get started.

**Note:** NVIDIA instant Nerf uses a **commercial license**, please check it [here](https://github.com/NVlabs/instant-ngp)

Need advice picking the right Nerf framework: 
<a href="https://github.com/3a1b2c3/seeingSpace/wiki/Hands-on:-Getting-started-and-Nerf-frameworks">Getting started-and Nerf frameworks</a>


## TLDR: the theory

Instant nerf reduces the computational cost with a versatile
new **input encoding that permits the use of a smaller network without sacrificing
quality**, thus significantly reducing the number of floating point
and memory access operations: a small neural network is augmented by a
multiresolution hash table of trainable feature vectors whose values are optimized
through stochastic gradient descent. [Video](https://nvlabs.github.io/instant-ngp/assets/mueller2022instant.mp4)

Read the **paper**: [here](https://github.com/NVlabs/instant-ngp).

The long version and more theory about neural rendering is [here](https://github.com/3a1b2c3/seeingSpace/wiki/Sehender-Raum-:-Seeing-Space)

## Train your Nerf (for free) on Google's Colab
Instant Nerf needs an **NVIDIA graphics card** with 8 GB memory but it is also possible to run on **Goolge's free colab** offering. My smaller gtx 1090 card is theoretically supported but i had CUDA memory errors all the time. So i found this [discussion](https://github.com/NVlabs/instant-ngp/discussions/147).

https://colab.research.google.com/drive/10TgQ4gyVejlHiinrmm5XOvQQmgVziK3i?usp=sharing

We can do all the steps but the network training and rendering on our **local machine**.

* **Download the [juniper notebook](https://github.com/3a1b2c3/seeingSpace/blob/main/Experiments/Hashing/instantNerfCUDA/instant_ngp.ipynb)
The included **Fox example** trained in a bit over **half an hour to train on Colab** for me, so you will loose some "instant":
Training: 100% 99995/100000 [37:44<00:00, 44.16step/s, loss=0.000291]

![image](https://user-images.githubusercontent.com/74843139/170633660-c46573b0-d881-4589-85f5-1378e818a295.png)


## Step by step
### Overview
1. Find camera positions in your images with [Colmap](https://colmap.github.io/), i did that on my local computer but nothing wrong with running that python script on the cloud. Most existing data already has a transforms.json files with that data
2. Train the network (via a notebook) from images, optional save a snapshot .mgspack file (in Colab on the cloud)
3. Export a mesh or render from a new camera (in Colab on the cloud) using the snapshot file is fast

### Prepare and upload your source data (on Goolge drive)

* Sign up or log into **google drive**.
* Upload the **notebook** file from https://github.com/3a1b2c3/seeingSpace/blob/main/instantNerf/instant_ngp.ipynb to your drive
* There is some example data included with the code or you can download standard nerf data 
* If you use your **own data** follow the instants nerfs instructions for **colmap** to create the camera transforms as a transforms.json file. 
You may want to adjust **aabb_scale** (the bounding box) in the transforms.json file to save memory, [details](https://github.com/NVlabs/instant-ngp/blob/master/docs/nerf_dataset_tips.md)
The COLMAP frame is [right, down, forwards] or [x, -y, -z]. 

* If you use your own data upload your images and transforms.json file to a **folder in google drive** 
Some tips on [shooting for nerf](https://www.linkedin.com/video/event/urn:li:ugcPost:6937545698653446145/)
* If you run out of memory you can use fewer images, scale them down 
* or limit the number of threads in the script by adding a flag --SiftExtraction.num_threads arg=1 to this lien (https://www.linkedin.com/in/katrinschmid/) 9:01 PM
https://github.com/NVlabs/instant-ngp/blob/57a6f0946428f1385833a927d4be5e2017849762/scripts/colmap2nerf.py#L88

<img src="https://user-images.githubusercontent.com/74843139/172032036-f33a63f2-6a88-4ae5-b8df-fbbb72463592.png" width=450>

I am using this CC licensed [footage](https://www.pexels.com/video/close-up-video-of-flowers-5235130/).

Here is the result:

![tilt](https://user-images.githubusercontent.com/74843139/172166701-4a54bf1f-134a-46ac-986a-9479b7592b21.gif)


You can download the data [here](https://github.com/3a1b2c3/seeingSpace/tree/main/instantNerf/data/macro) if you do not want to build it and run Colmap yourself. I also uploaded the zipped .obj mesh result.

### Run the training in Google Colab

* You can open a notebook in google drive and you are able to run it in in Colab
* Make sure your **Colab runtime has a gpu** by choosing the connect option (under Runtime menu): 
<img src="https://user-images.githubusercontent.com/74843139/171074610-c4919e98-3c3e-4fc4-8412-722d791888fe.png" width=350>

* Run all cells in the notebook 
* The code connects to your **google drive and will prompt for your login**, for alternatives see link below in Colab resources.
This will mount the drive to a file path so can access it like any other folder
<img src="https://user-images.githubusercontent.com/74843139/171066923-eb6b450a-521f-40c8-8469-d8753d561e78.png" width=350><img src="https://user-images.githubusercontent.com/74843139/171066795-d1ffa85a-7034-4b2a-bc63-30bd3bd4cd82.png" width=450>

Google Colab File tab

* Your notebook will first **install and build instant Nerf** from NVIDIA's github, that can take a few minutes

* We are using the **python wrapper script run.py** since it gives you more options than the testbed.exe to run without gui.
<img src="https://user-images.githubusercontent.com/74843139/171290326-d4d698a6-a9a5-4875-be5d-21e9697dfd92.png" width=650>
Here are its options

You can run a cell with just the help
!python ./scripts/run.py -h
command to see all script options
* I am initially using something like 
!python ./scripts/run.py --mode nerf --scene /content/drive/MyDrive/ColabNERF/table/images --save_snapshot /content/drive/MyDrive/ColabNERF/table/snap/mySnap.mgspack


<img src="https://user-images.githubusercontent.com/74843139/171077811-d56dd365-5bef-40db-a926-525986f9e1ee.png" width=250>

<img src="https://user-images.githubusercontent.com/74843139/171081766-740aa561-e22b-4ad9-9e1e-8466446b5dd1.png" width=650>

Training Progress displayed in the notebook

### Save snapshots, images and models
#### Training/Snapshots (.msgpack)
* A **binary snapshot file** lets you re-run a Nerf without re-training or continue training, mine turned out some 90 MB
I just keep the snap shot on google drive.

* You can also download the snapshot and use it with gui on yor local machine if you have a local build of instant nerf
* from google drive png
width and screenshot_dir parameter have to be specified for this to work


The syntax to train, save and render a model is somewhat like
```python
# some variables
scene="/content/sample_data" # the folder containing transform.json
screenshot_dir="/content/sample_data/renders" 
snap="/content/sample_data/snap/chair_abb8.msgpack"
width=1080
height=1080
!python ./scripts/run.py --mode nerf --scene {scene} --width {width}  --height {height}   --screenshot_dir {screenshot_dir}  --save_snapshot {snap1}
# --load_snapshot {snap1} 

![image](https://user-images.githubusercontent.com/74843139/171987438-f71de8c6-e76b-4fc2-a662-410107b35673.png)

```
### Exporting Meshes (obj/ply)
Meshes are generated using *[marching cubes](https://en.wikipedia.org/wiki/Marching_cubes)*.
To export one add this flag to your run.py:
```python
 --save_mesh /content/drive/MyDrive/ColabNERF/table/render/m.obj 
```
* obj model raymarching

### Rendering (--screenshot_transforms)
To animate a camera you need a json file with per frame camera settings similar to transforms.json from colmap, i included my as camera.json.
Somebody made a tool that makes this easier here https://nerf-pathtools.netlify.app/

![image](https://user-images.githubusercontent.com/74843139/172029672-16ecbb87-b291-45a6-ab56-6210412a2ff4.png)

Download files or drive


#### Missing script but nice in gui
* Camera editor
* Crop aabb, there is a bug https://github.com/NVlabs/instant-ngp/issues/683
testbed.render_aabb = ngp.BoundingBox([0.25, -1.5, -1.5], [1.5, 2.5, 2.5])
to presumably set the initial rendering confines, and
testbed.compute_and_save_marching_cubes_mesh(args.save_mesh, [res, res, res], ngp.BoundingBox([0.25, -1.5, -1.5], [1.5, 2.5, 2.5])

### Inspiration
* Sunk ship reconstruction https://vimeo.com/716255237



Please feel free to contribute or call out any errors 

### Colab resources
*  https://towardsdatascience.com/an-informative-colab-guide-to-load-image-datasets-from-github-kaggle-and-local-machine-75cae89ffa1e
* https://research.google.com/colaboratory/local-runtimes.html
* Local build on windows https://github.com/bycloudai/instant-ngp-Windows