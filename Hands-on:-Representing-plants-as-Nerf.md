- [Public data sets](#public-data-sets)
  * [Nerfs from flowers](#nerfs-from-flowers)
  * [Tree and drones](#tree-and-drones)
  * [Tree capture challenges](#tree-capture-challenges)
- [Tests](#tests)
  * [Drone flight free standing leavy tree, Orbits in 4 heights](#drone-flight-free-standing-leavy-tree--orbits-in-4-heights)
    + [Mesh](#mesh)
    + [Footage: High Orbit](#footage--high-orbit)
    + [Mid](#mid)
    + [Low](#low)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


## Public data sets
 datasets for agriculture/forestry (mostly photo-based for ag.):
https://github.com/blutjens/awesome-forests
https://plantcv.danforthcenter.org/pages/data.html
https://www.quantitative-plant.org/dataset
GitHub
GitHub - blutjens/awesome-forests: 🌳 A curated list of ground-truth...
🌳 A curated list of ground-truth forest datasets for the machine learning and forestry community. - GitHub - blutjens/awesome-forests: 🌳 A curated list of ground-truth forest datasets for the machi...
GitHub - blutjens/awesome-forests: 🌳 A curated list of ground-truth...
Quantitative Plant | Image datasets
Website presenting the available image analysis softwares and models for plants.

### Nerfs from flowers
* Good fit for frequency based encoding
* Easy to capture from ground
<img src="https://user-images.githubusercontent.com/74843139/190413454-cf3715b8-5ea1-421e-92f5-605dd40afa7d.png" width=550>

<a href="https://github.com/3a1b2c3/seeingSpace/wiki/NVIDIA-instant-Nerf-on-google-colab,-train-a-nerf-without-a-massive-gpu">See also my macro photo test</a>

### Tree and drones

### Tree capture challenges
* Wind moves leaves, so they look blurry
* Dense leaves hide branches, leaves tend to look blurry
![image](https://user-images.githubusercontent.com/74843139/190414855-ea1339b6-3d83-4967-aeee-aae8b11a128e.png)
* Shadows, High contrast, not easy to shot drone HDR

<img src="https://github.com/3a1b2c3/seeingSpace/blob/main/Animation.gif">
Resolution limitations, nerf dont enlarge things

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

