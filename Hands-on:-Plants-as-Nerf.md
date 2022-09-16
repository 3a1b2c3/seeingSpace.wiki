### Flowers
* Good fit for frequency based encoding
* Easy to capture
<img src="https://user-images.githubusercontent.com/74843139/190413454-cf3715b8-5ea1-421e-92f5-605dd40afa7d.png" width=350>

<a href="https://github.com/3a1b2c3/seeingSpace/wiki/NVIDIA-instant-Nerf-on-google-colab,-train-a-nerf-without-a-massive-gpu">See also</a>

### Tree and drones

### Tree capture challenges
* Wind moves leaves
* Dense leaves hide branches, leaves tend to look blurry
![image](https://user-images.githubusercontent.com/74843139/190414855-ea1339b6-3d83-4967-aeee-aae8b11a128e.png)
* Shadows, High contrast, not easy to shot drone HDR

<img src="https://github.com/3a1b2c3/seeingSpace/blob/main/Animation.gif)

* **Colmap tracking**: dont track flights separately
  * After frame crop: Single camera specified, but images have different dimensions
  * Register different flighs globally : **Different orbit trackings dont align globally**  https://colmap.github.io/faq.html?highlight=model_merger#register-localize-new-images-into-an-existing-reconstruction
  
 Lower and mid-low cameras
 
<img src="https://user-images.githubusercontent.com/74843139/176993258-85264544-335f-43fc-887a-a7dcfd62357f.png" width=350>


## Tests
Synthetic Nerf data in NVIDIA instant nerf (from https://drive.google.com/drive/folders/1JDdLGDruGNXWnM1eqY1FNL9PlStjaKWi)

Render and mesh (inflation parameters dont work well for leaves)

<img src="https://user-images.githubusercontent.com/74843139/176431246-2e8a6b6d-27e6-47a1-b328-dda01ff19989.png" width=350> <img src="https://user-images.githubusercontent.com/74843139/176431505-1ba21455-883d-4b14-bb1a-7b4ff9035798.png" width=350>

### Drone flight free standing leavy tree, Orbits in 4 heights
DJI Footage (4 flights, ca 50s each, 25 fps, ca 2K resolution). 4GB memory

![image](https://user-images.githubusercontent.com/74843139/177137827-90f06d74-5e67-4e9d-b464-55b92eeab851.png)
2 layers, 11 GB memory

<img src="https://user-images.githubusercontent.com/74843139/176993881-b86f40e6-2a73-4074-9969-a3193a789422.png" width=350>

Codec:

<img src="https://user-images.githubusercontent.com/74843139/176144506-17ff3ad6-aa12-4659-8d57-485e4d84bd3b.png" width=250>

<img src="https://user-images.githubusercontent.com/74843139/176697475-7adad518-ac32-4cd8-af7f-ebcb5363c112.png" width=400> <img src="https://user-images.githubusercontent.com/74843139/176680251-77d74bf4-a18d-4b92-a7b5-494701dee946.png" width=400>


Cutting planes

First test (Realtime rendering instant Nerf, fps 6, from 300 images, aabb 16):
Details are blurry

![](Animation.gif)

#### Mesh
max 700 voxels on this machine

<img src="https://user-images.githubusercontent.com/74843139/176664010-f596a698-b10e-4fa8-a508-7231d15ad8ea.png" width=500>

<img src="https://user-images.githubusercontent.com/74843139/176787410-981ed5d9-11a3-4c28-9f64-0fa4e81c68ea.png" width=400>


#### Footage: High Orbit

<img src="https://user-images.githubusercontent.com/74843139/175939609-109e3380-65ec-4a18-8fc2-980a9ca01d7b.png" width=300><img src="https://user-images.githubusercontent.com/74843139/176050201-c0d5e407-e3f8-4602-a5a2-c1f063c2cedd.png" width=450>

<img src="https://user-images.githubusercontent.com/74843139/176680907-f7accd66-7754-4abb-9243-21f2f92d7a0a.png" width=450>

<img src="https://user-images.githubusercontent.com/74843139/176137064-2ae47ecb-5668-4673-871a-320d4c1c3825.png" width=300>

#### Mid

<img src="https://user-images.githubusercontent.com/74843139/176139509-623d32d2-4a7f-4565-9751-a5328398d92d.png" width=300> <img src="https://user-images.githubusercontent.com/74843139/176638373-b995618b-9b4c-4cab-bc4a-1c07ef404f8d.png" width=300>


#### Low

<img src="https://user-images.githubusercontent.com/74843139/176141287-ec44e7e1-98db-4d08-bea3-46f70643a07d.png" width=200><img src="https://user-images.githubusercontent.com/74843139/176130414-a08893c7-3417-4fc3-a75b-b16442d15b90.png" width=450>


* Resolution:


### Old tests
### Drone flight, Shutterstock
<img src="https://user-images.githubusercontent.com/74843139/175770603-c5254903-fffa-410e-a045-be43f7e56ea5.png" width=450><img src="https://user-images.githubusercontent.com/74843139/175770998-cc82e1ab-3a87-44aa-86f2-c66e92f92a38.png" width=350>
* Resoluion:
* Number of images:
* Source: https://www.istockphoto.com/video/monumental-tree-carob-view-orbital-drone-in-sunset-golden-autumn-gm1205593501-347357177


Instant Nerf with default seetings

### Phone video Shrub (vertial)
<img src="https://user-images.githubusercontent.com/74843139/175767106-67b2f57c-c6c1-4613-93f7-97f4496243a9.png" width=350> <img src="https://user-images.githubusercontent.com/74843139/175768473-5a2837ec-cea6-490b-8e6e-ab9aefa4d2ae.png" width=350>
* Resoluion:
* Number of images:
* Source:

### Turntable
<img src="https://user-images.githubusercontent.com/74843139/175758951-9fc5ce28-2131-4d69-a598-ea8587cd7f91.png" width=450> <img src="https://user-images.githubusercontent.com/74843139/175768759-0c4d9421-ec84-457f-9250-a35e2e461253.png" width=350>
* Resoluion:
* Number of images:
* Source:
https://www.youtube.com/watch?v=HnGMnDhSeDo&t=5s
https://www.youtube.com/watch?v=KZzsthoJOFE
https://www.dreamstime.com/stock-video-potted-bonsai-tree-dainty-white-flowers-potted-bonsai-tree-dainty-white-flowers-spinning-around-low-angle-side-view-video144052258#tab2
https://www.istockphoto.com/video/bonsai-tree-home-decor-gm1306128496-396798111


Memory on colab doesnt allow more than "aabb_scale": 4,


![image](https://user-images.githubusercontent.com/74843139/177930420-ad04084c-ae8c-440a-9bda-c05b0048b682.png)

## References
Which Nerf
* https://github.com/NVlabs/instant-ng
* https://github.com/NVlabs/nvdiffrec mesh reconstruction
<img src="https://user-images.githubusercontent.com/74843139/179863471-0a90ed60-efa1-4523-9a61-7e4ce0142538.png" width=250>

* https://towardsdatascience.com/its-nerf-from-nothing-build-a-vanilla-nerf-with-pytorch-7846e4c45666?gi=5223194de7c7
<img src="https://user-images.githubusercontent.com/74843139/176894504-8edb0e1a-c442-4633-8c90-5fd0ff1d6855.png" width=450>

<img src="https://user-images.githubusercontent.com/74843139/178102237-ba9ce52c-02a4-4396-9fdf-7d7fb0468bbd.png" width=350>

## Goals
https://docs.google.com/document/d/1tCs036ywp1dwMfMBuobNFDSenLl2ukSFF5Pms8o6m64/edit?usp=sharing


