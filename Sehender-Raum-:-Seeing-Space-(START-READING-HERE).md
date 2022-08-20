## Notes about capturing, rendering and digitally reconstruction the world
When I learned about **traditional computer graphics and photogrammetry** I missed the big picture about how all the pieces connect: with hardware, physics and machine learning aspects. It made it harder to understand recent research and its meaning for the field. Rendering 3D models from 2D images remains a challenging problem but incredible progress has been made since I first became interested in the topic 20 years ago (see below)

Catching up with newer research in image based rendering: A TLDR on how traditional **computer graphics fits with computer vision, machine learning and capture hardware**.
into image-based, learning-based, and geometry-based methods

I am very interested in "neural rendering" and love to hear from anybody in the field https://www.linkedin.com/in/katrinschmid/

- ["Classic rendering" in computer graphics](#-classic-rendering--in-computer-graphics)
  * [The rendering equation<a name="requation"> (published in 1986)](#the-rendering-equation-a-name--requation----published-in-1986-)
- [Inverse and Differential rendering (aka "Computervision")](#inverse-and-differential-rendering--aka--computervision--)
- [Neural Rendering, ca 1990s](#neural-rendering--ca-1990s)
- [Image-based rendering (IBR): Plenoptic function and capture](#image-based-rendering--ibr---plenoptic-function-and-capture)
  * [The Plenoptic function (Adelson and Bergen, 1991)](#the-plenoptic-function--adelson-and-bergen--1991-)
    + [The plenoptic function is also inspired by multi-faceted **insect eyes or lens arrays**.](#the-plenoptic-function-is-also-inspired-by-multi-faceted---insect-eyes-or-lens-arrays--)
  * [Static 5D and 4D Lightfields: capture and rendering (Andrey Gershun, 1936)](#static-5d-and-4d-lightfields--capture-and-rendering--andrey-gershun--1936-)
    + [Capturing, storing and compressing static and dynamic light fields](#capturing--storing-and-compressing-static-and-dynamic-light-fields)
      - [Neural Scene representations](#neural-scene-representations)
        * [Input format: Local Light Field Fusion (LLFF)<a name="llff">, 2019](#input-format--local-light-field-fusion--llff--a-name--llff----2019)
        * [Multi Sphere Image, Multi-plane image (MPI)<a name="mpi">, local layered representation format and DeepMPI representation (2.5 D), 2020](#multi-sphere-image--multi-plane-image--mpi--a-name--mpi----local-layered-representation-format-and-deepmpi-representation--25-d---2020)
        * [Parametric Encoding: Acorn: Adaptive coordinate networks for neural scene representation, 2021](#parametric-encoding--acorn--adaptive-coordinate-networks-for-neural-scene-representation--2021)
        * [multi-resolution decomposition](#multi-resolution-decomposition)
        * [Conversion to mesh or voxel](#conversion-to-mesh-or-voxel)
        * [Point-Based Rendering](#point-based-rendering)
        * [PlenOctrees For Real-time Rendering of Neural Radiance Fields, 2021, NeRF-SH](#plenoctrees-for-real-time-rendering-of-neural-radiance-fields--2021--nerf-sh)
        * [Plenoxels: Radiance Fields without Neural Networks, 2021<a name="plenoxel">](#plenoxels--radiance-fields-without-neural-networks--2021-a-name--plenoxel--)
        * [Point-NeRF: Point-based Neural Radiance Fields, 2022](#point-nerf--point-based-neural-radiance-fields--2022)
        * [Mixed scene representations for neural rendering, 2019](#mixed-scene-representations-for-neural-rendering--2019)
          + [Instant Neural Graphics Primitives](#instant-neural-graphics-primitives)
      - [Compression](#compression)
    + [Novel (virtual) 2D view synthesis from plenoptic samples](#novel--virtual--2d-view-synthesis-from-plenoptic-samples)
      - [3d scene reconstruction and inverse and differential rendering](#3d-scene-reconstruction-and-inverse-and-differential-rendering)
        * [Inverse rendering and differential rendering: explicitly reconstructing the scene](#inverse-rendering-and-differential-rendering--explicitly-reconstructing-the-scene)
      - [Novel view synthesis with neural rendering: Volume Rendering with Radiance Fields](#novel-view-synthesis-with-neural-rendering--volume-rendering-with-radiance-fields)
        * [Neural Radiance Fields (NeRF)<a name="nerf"> rendering: Representing Scenes as Neural Radiance Fields, published 2020 Mildenhall](#neural-radiance-fields--nerf--a-name--nerf---rendering--representing-scenes-as-neural-radiance-fields--published-2020-mildenhall)
      - [Unconstrained Images](#unconstrained-images)
          + [NeRF in the Wild: Neural Radiance Fields for Unconstrained Photo Collections, Martin-Brualla, 2021](#nerf-in-the-wild--neural-radiance-fields-for-unconstrained-photo-collections--martin-brualla--2021)
          + [Crowdsampling the Plenoptic Function with NeRF, published 2020](#crowdsampling-the-plenoptic-function-with-nerf--published-2020)
          + [NeROIC: Neural Object Capture and Rendering from Online Image Collection, 2022](#neroic--neural-object-capture-and-rendering-from-online-image-collection--2022)
      - [Towards Instant 3D Capture (with a cell phone): Nerfies](#towards-instant-3d-capture--with-a-cell-phone---nerfies)
      - [Neural Residual Flow Fields for Efficient Video Representations](#neural-residual-flow-fields-for-efficient-video-representations)
    + [Multi-resolution Nerfs<a name="multiscale">](#multi-resolution-nerfs-a-name--multiscale--)
      - [MipNerf supersampling, 2021](#mipnerf-supersampling--2021)
      - [Building NeRF at City Scale, 2021](#building-nerf-at-city-scale--2021)
      - [Block-NeRF, 2022](#block-nerf--2022)
      - [Mega-NeRF: Scalable Construction of Large-Scale NeRFs for Virtual Fly-Throughs](#mega-nerf--scalable-construction-of-large-scale-nerfs-for-virtual-fly-throughs)
      - [Semantic-Aware Implicit Neural Audio-Driven Video Portrait Generation,(NeRF), 2022](#semantic-aware-implicit-neural-audio-driven-video-portrait-generation--nerf---2022)
    + [Relighting with 4D Incident Light Fields](#relighting-with-4d-incident-light-fields)
      - [Relighting with NeRF](#relighting-with-nerf)
        * [Learning to Factorize and Relight a City](#learning-to-factorize-and-relight-a-city)
        * [NeRD: Neural Reflectance Decomposition from Image Collections](#nerd--neural-reflectance-decomposition-from-image-collections)
    + [Nerf for computer vision task : Scene Labelling<a name="labelling"> and Understanding with Implicit Scene Representation, 2021](#nerf-for-computer-vision-task---scene-labelling-a-name--labelling---and-understanding-with-implicit-scene-representation--2021)
      - [Pose Estimation](#pose-estimation)
    + [Nerf methods in comparison](#nerf-methods-in-comparison)
          + [Combining LIDAR and radiance fields](#combining-lidar-and-radiance-fields)
        * [Deformable/Animation](#deformable-animation)
        * [Open problems / research topics](#open-problems---research-topics)
- [Conclusion](#conclusion)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

# "Classic rendering" in computer graphics
Classical computer graphics methods approximate the physical process of image formation in the real world: light sources emit photons that interact with the objects in the scene, as a function of their geometry and material properties, before being recorded by a camera. This process is known as **light transport**.
The process of transforming a scene definition including cameras, lights, surface geometry and material into a simulated camera image is known as **rendering**.

The two most common approaches to rendering are rasterization and raytracing.
* **Rasterization** is a **feedforward** process in which geometry is transformed into the image domain, sometimes in back-to-front order known as painter’s algorithm. 
* **Raytracing** is a process in which rays are cast backwards from the image pixels into a virtual scene, and reflections and refractions are simulated by recursively casting new **rays from the intersections** with the geometry.

<img src="https://user-images.githubusercontent.com/74843139/134789211-04ab96e8-04e5-4571-8437-8907bd98e58b.png" width=400>
 
## The rendering equation<a name="requation"> (published in 1986) 

The rendering equation describes **physical light transport** for a **single camera or the human vision**.
A point in the scene is imaged by measuring the **emitted and reflected light** that converges on the sensor plane. **Radiance (L)** represents the ray strength, measuring the combined angular and spatial power densities. Radiance can be used to indicate how much of the power emitted by the light source that is reflected, transmitted or absorbed by a surface will be captured by a camera facing that surface from a specified angle of view.

<img src="https://user-images.githubusercontent.com/74843139/179208812-cf096331-be9b-4898-849f-49cfda361cf1.png" width=600>

<img src="https://user-images.githubusercontent.com/74843139/135806961-3278e761-d91a-4fc7-b3bd-a58b68123fff.png" width=400><img src="https://user-images.githubusercontent.com/74843139/134788604-b920d1c9-bb65-408a-9eb1-eab3ea1d4408.png" width=400>
 
<small><i>Source: https://www.semanticscholar.org/paper/Inverse-Rendering-and-Relighting-From-Multiple-Plus-Liu-Do/da1ba94e01596d0241d7d426b071ae9731d148b3,  https://www.mdpi.com/2072-4292/13/13/2640, Rendering for Data Driven Computational Imaging, Tristan Swedish</i></small>
 
 # Inverse and Differential rendering (aka "Computervision")
Inverse graphics attempts to take **sensor data** and **infer 3D geometry, illumination, materials, and motions** such that a graphics renderer could realistically reproduce the observed scene. Renderers, however, are designed to solve the forward process of image synthesis. To go in the other direction, we propose an approximate differentiable renderer (DR) that explicitly models the relationship between changes in model parameters and image observations.

<img src="https://user-images.githubusercontent.com/74843139/139812431-9a4b8e20-76e8-41bd-a919-d0c425ec1d80.png" width=450><img src="https://user-images.githubusercontent.com/74843139/138063471-bee20562-8233-4492-8ee5-1a4327ac70f2.png" width=450><img src="https://user-images.githubusercontent.com/74843139/138079918-bc47baac-e49a-48d5-8dbe-558a357d3ef2.png" width=450>
 
<small><i>Source: http://rgl.epfl.ch/publications/NimierDavidVicini2019Mitsuba2</i></small>
 
 Inverse rendering and differentiable rendering have been
a topic of research for some time. However, major breakthroughs
have only been made in recent years due to improved
hardware and advancements in deep learning.
 
 # Neural Rendering, ca 1990s
Is a relative new technique that combines **classical or other 3D representation and renderer with deep neural networks** that rerender the classical render into a more complete and realistic views. In contrast to **Neural Image-based Rendering (N-IBR)**, neural rerendering does not use input views at runtime, and instead relies on the deep neural network to recover the missing details.
**Deepfakes** are an early neural rendering technique in which a person in an existing image or video is replaced with someone else's likeness.
The original approach is believed to be based on **Korshunova et al (2016)**, which used a convolutional neural network (CNN).
 
A typical neural rendering approach takes as input images corresponding to certain scene conditions (for example, viewpoint, lighting, layout, etc.), builds a "neural” scene representation from them, and "renders” this representation under novel scene properties to synthesize novel images.
 
The learned scene representation is not restricted by simple scene modeling approximations and can be optimized for high quality novel images. At the same time, neural rendering approaches incorporate ideas from classical graphics—in the form of input features, scene representations, and network architectures—to make the learning task easier, and the output more controllable. Neural rendering has many important use cases such as semantic photo manipulation, novel view synthesis, relighting, free viewpoint video, as well as facial and body reenactment.
 
<img src="https://user-images.githubusercontent.com/74843139/137432875-74ca25c1-dcf1-4126-ac03-ad5c5c703fce.png" width=450> <img src="https://user-images.githubusercontent.com/74843139/137667708-cb8541fa-5758-476a-bf5e-e4548ad5a858.png" width=500>
  
<small><i>Source: Advances in Neural Rendering, https://www.neuralrender.com/</i></small>
 <small><i>Source: Advances in Neural Rendering, https://www.neuralrender.com/</i></small>
 
Artifacts such as ghosting, blur, holes, or seams can arise due to view-dependent effects, imperfect proxy geometry or too few source images. To address these issues, N-IBR methods replace the heuristics often found in classical IBR methods with learned blending functions or corrections that take into account view-dependent effects.
 
<img src="https://user-images.githubusercontent.com/74843139/137408495-4ab043d4-ddd8-420d-9d12-f768b6336b5c.png" width=450>
 
<small><i>Source: Advances in Neural Rendering, https://www.neuralrender.com/</i></small>
 
# Image-based rendering (IBR): Plenoptic function and capture
Computational imaging (CI) is a class of imaging systems that, starting from an imperfect physical measurement and prior
knowledge about the class of objects or scenes being imaged, deliver estimates of a specific object or scene presented to the imaging system.

In contrast to classical rendering, which projects 3D content to the 2D plane, image-based rendering techniques generate novel images by transforming an existing set of images, typically by warping and compositing them together. The essence of image-based rendering technology is to obtain all the visual information of the scene directly through images.
Its used in computer graphics and computer vision, and it is also widely used in virtual reality technology. 


## The Plenoptic function (Adelson and Bergen, 1991)
The world as we see it using our eyes is a continuous three-dimensional function of the spatial coordinates. To generate photo-realistic views of a real-world scene from any viewpoint, it not only requires to understand the 3D scene geometry, but also to model complex **viewpoint-dependent appearance resulting of light transport phenomena**. A photograph is a two-dimensional map of the “number of photons” that map from the three-dimensional scene.
 
While the rendering equation is a useful model for computer graphics some problems are easier to solve by a more generalized light model.
### The plenoptic function is also inspired by multi-faceted **insect eyes or lens arrays**.

<img src="https://user-images.githubusercontent.com/74843139/135706284-64636f81-b20d-429d-ba5c-2d55c5c6df02.png" width=150><img src="https://user-images.githubusercontent.com/74843139/134789523-accc48f7-988b-472f-8fbb-2dc7524a295a.png" width=550>

<small><i>Source: https://en.wikipedia.org/wiki/Compound_eye, Rendering for Data Driven Computational Imaging, Tristan Swedish</i></small>

 
The plenoptic function describes the **degrees of freedom of a light ray with the parameters**: Irradiance, position, wavelength, time, angle, phase, polarization, and bounce. 

<img src="https://user-images.githubusercontent.com/74843139/135736699-8ecb616b-9550-435c-b552-9825c702e7ec.png" width=350><img src="https://user-images.githubusercontent.com/74843139/135750276-9117a3c0-1736-44c2-85d5-697a02a38cbc.png" width=200><img src="https://user-images.githubusercontent.com/74843139/135749914-1c2b8ff7-7e18-4146-ab1a-b2accc62c4c2.png" width=200>

<small><i>Source: Rendering for Data Driven Computational Imaging, Tristan Swedish, https://www.blitznotes.org/ib/physics/waves.html, https://courses.lumenlearning.com/boundless-chemistry/chapter/the-nature-of-light/</i></small>

Light has the properties of waves. Like ocean waves, light waves have crests and troughs.
* The distance between one crest and the next, which is the same as the distance between one trough and the next, is called the **wavelength**. 
* **Wave phase** is the offset of a wave from a given point. When two waves cross paths, they either cancel each other out or compliment each other, depending on their phase. 
* **Irradiance** is the amount of light energy from one thing hitting a square meter of another each second. Photons that carry this energy have wavelengths from energetic X-rays and gamma rays to visible light to the infrared and radio. The unit of irradiance is the watt per square meter.
* **Polarization** and **Bounce** are often omitted for simplicity
* The full equation is also **time dependent**.



## Static 5D and 4D Lightfields: capture and rendering (Gabriel Lippmann, 1908)
Light-field capture was first proposed in 1908 by Nobel laureate physicist [Gabriel Lippmann](https://en.wikipedia.org/wiki/Gabriel_Lippmann) (who also contributed to early color photography).
If Vx, Vy, Vz are fixed, the plenoptic function describes a **panorama** at fixed viewpoint (Vx, Vy, Vz). A regular image with a limited field of view can be regarded as an incomplete plenoptic sample at a fixed viewpoint. As long as we stay outside the convex hull of an object or a scene, if we fix the location of the camera on a plane, we can use two parallel planes (u,v) and (s,t) to simplify the complete 5D plenoptic function to a 4D lightfield plenoptic function.
 
A **Light field** is a mathematical function of one or more variables whose range is a set of multidimensional vectors that describe the **amount of light flowing in every direction through every point in space***. It restricts the information to light outside the **convex hull** of the objects of interest. The 7D plenoptic function can under certain assumptions and relaxations simplify o a **4D light field**, which is easier to sample and operate on.
A hologram is a photographic recording of a light field, rather than an image formed by a lens. 
A light field is a function that describes how light transport occurs throughout a 3D volume. It describes the direction of light rays moving through every x=(x, y, z) coordinate in space and in every direction d, described either as θ and ϕ angles or a unit vector. Collectively they form a 5D feature space that describes light transport in a 3D scene.

The magnitude of each light ray is given by the **radiance** and the space of all possible light rays is given by the five-dimensional plenoptic function. 
The 4D lightfield has **2D spatial (x,y) and 2D angular (u,v)** information that is captured by a plenoptic sensor.
* the **incident light field** Li(u, v, alpha, beta) describing the **irradiance** of light incident on objects in space
* the **radiant light field** Lr (u, v, alpha, beta) quantifying the irradiance created by an object
* time is an optional 5th dimension

 
 
### Capturing, storing and compressing static and dynamic light fields
  
Light field rendering [Levoy and Hanrahan 1996] eschews any geometric
reasoning and simply samples images on a regular grid so
that new views can be rendered as slices of the sampled light field.
Lumigraph rendering [Gortler et al. 1996] showed that using approximate
scene geometry can ameliorate artifacts due to undersampled
or irregularly sampled views.
The plenoptic sampling framework [Chai et al. 2000] analyzes
light field rendering using signal processing techniques and shows
that the Nyquist view sampling rate for light fields depends on the
minimum and maximum scene depths. Furthermore, they discuss
how the Nyquist view sampling rate can be lowered with more
knowledge of scene geometry. Zhang and Chen [2003] extend this
analysis to show how non-Lambertian and occlusion effects increase
the spectral support of a light field, and also propose more general
view sampling lattice patterns.
Rendering algorithms based
 
One type uses an **array of micro-lenses** placed in front of an otherwise conventional image sensor to sense intensity, color, and directional information. Multi-camera arrays are another type. Compared to a traditional photo camera that only captures the intensity of the incident light, a light-field camera provides **angular information** for each pixel. 

In principle, this additional information allows 2D images to be reconstructed at a given focal plane, and hence a **depth map** can be computed.
While **special cameras and cameras arrangements** have been build to capture light fields it is also possible them with a conventional camera or smart phone under certain constraints (see [Crowdsampling the Plenoptic Function](#-crowdsampling-the-plenoptic-function--a-name--crowdsampling--)).

<img src="https://user-images.githubusercontent.com/74843139/134798665-82995833-8751-4944-a3dd-0ea99a376216.png" width=200><img src="https://user-images.githubusercontent.com/74843139/134801063-d3812c40-7696-499b-b168-10b6e44f4a21.png" width=200><img src="https://user-images.githubusercontent.com/74843139/134805766-295077e7-81ef-405b-9ad7-38e8c583a55f.png" width=250><img src="https://user-images.githubusercontent.com/74843139/135706121-e3a5d78a-9dfa-4247-b504-1ba32b1d11ed.png" width=150>
    
<small><i>Source: Stanford light field camera; Right: Adobe (large) lens array, source https://cs.brown.edu/courses/csci1290/labs/lab_lightfields, "Lytro Illum", a discontinued commercially available light field camera</i></small>
 

#### Neural Scene representations

 <img src="https://user-images.githubusercontent.com/74843139/137575482-6c542c8d-e4d0-43f9-8638-9bcf58b58ee8.png" width=600>

<small><i>Source: Advances in Neural Rendering, https://www.neuralrender.com/</i></small>

 <img src="https://user-images.githubusercontent.com/74843139/141668497-c958ab89-63fe-4289-b49f-7f1984914986.png" width=600>

 <small><i>Source: Advances in Neural Rendering, https://www.neuralrender.com/</i></small>
 * If you read code a tiny nerf https://github.com/MaximeVandegar/Papers-in-100-Lines-of-Code/tree/main/NeRF_Representing_Scenes_as_Neural_Radiance_Fields_for_View_Synthesis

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
A practical inntroduction https://keras.io/examples/vision/nerf/#setup

 
#####  Input format: Local Light Field Fusion (LLFF)<a name="llff">, 2019
Used in original [Nerf paper](#nerf) for still images, can get light-fields to the nyquist frequency limit.. 
 
LLFF uses <a href="https://colmap.github.io/">Colmap</a> to calculate the **position of each of the camera*** (poses files), then uses a trained AI to calculate the distance map and from there it generates the MPI, which is the output we'll use to create the MPI videos (and the metadata).
So this pose recentering needs to be applied on real data where the camera poses are arbitrary, is that correct? Leave aside rendering, does it have impact on training: train on llff (real data with arbitrary camera poses) without rencenter_poses and with NDC? Intuitively it depends on how much the default world coordinate differs from the poses_avg, in practice when using COLMAP, do they differ much?

NDC makes very specific assumptions, that the camera is facing along -z and is entirely behind the z=-near plane. So if the rotation is wrong it will fail (in its current implementation). This is analogous to how a regular graphics pipeline like OpenGL 
 Pose_bounds.npy contains 3x5 pose matrices and 2 depth bounds for each image. Each pose has [R T] as the left 3x4 matrix and [H W F] as the right 3x1 matrix.
 
 * https://github.com/Fyusion/LLFF,
 * https://bmild.github.io/llff/
 * https://www.youtube.com/watch?v=LY6MgDUzS3M 


##### Multi Sphere Image, Multi-plane image (MPI)<a name="mpi">, local layered representation format and DeepMPI representation (2.5 D), 2020
MSI: a Multi Sphere Image.
LM: a Layered Mesh with individual layer textures.
LM-TA: a Layered Mesh with a texture atlas.

Deep image or video generation approaches that enable explicit or implicit control of scene properties such as illumination, camera parameters, pose, geometry, appearance, and semantic structure.
MPIs (rgba) have the ability to produce high-quality novel views of complex scenes in real time and the view consistency that arises from a 3D scene representation (in contrast to neural rendering approaches that decode a separate view for each desired viewpoint).

Our method takes in a set of images of a static scene, promotes each image to a local layered representation (MPI), and blends local light fields rendered from these MPIs to render novel views. As a rule of thumb, you should use images where the **maximum disparity between views is no more than about 64 pixels (watch the closest thing to the camera and don't let it move more than ~1/8 the horizontal field of view between images). Our datasets usually consist of 20-30 images captured handheld in a rough grid pattern.
 https://github.com/Fyusion/LLFF
 
<img src="https://user-images.githubusercontent.com/74843139/135738631-e9a72fde-c4d4-46f4-8c1e-1823c6607090.png" width=350><img src="https://user-images.githubusercontent.com/74843139/135738753-1067733d-2d60-45a8-bf9d-3b2dfab83f41.png" width=500>
Its depth-wise resolution is limited by the number of discrete planes, and thus the MPIs cannot be converted to other 3D representations such as mesh, point cloud, etc. I
 
<small><i>Source: https://www.semanticscholar.org/paper/ACORN%3A-Adaptive-Coordinate-Networks-for-Neural-Martel-Lindell/2d0c07aa97b5b422c1ac512b1c184f412a19f28e/</i></small>
 
**DeepMPI (2020)** extends prior work on multiplane images (MPIs) to model viewing conditions that vary with time
Our work makes three key contributions: first, a representation, called a
DeepMPI, for neural rendering that extends prior work on multiplane images
(MPIs) [68] to model viewing conditions that vary with time; second, a method
for training DeepMPIs on sparse, unstructured crowdsampled data that is unreg-
1 [1] describes the plenoptic function as 7D, but we can reduce this to a 4D color lightfield supplemented by time by applying the later observations of [33].
Crowdsampling the Plenoptic Function 3 istered in time



##### Parametric Encoding: Acorn: Adaptive coordinate networks for neural scene representation, 2021
parametric approach uses a tree subdivision of the domain
Rd , wherein a large auxiliary coordinate encoder neural network
(ACORN) [Martel et al. 2021] is trained to output dense feature
grids in the leaf node around x. These dense feature grids, which
have on the order of 10 000 entries, are then linearly interpolated, as
in Liu et al. [2020]. This approach tends to yield a larger degree of
adaptivity compared with the previous parametric encodings, albeit
at greater computational cost which can only be amortized when
sufficiently many inputs x fall into each leaf node.
Sparse parametric encodings.

 <img src="https://user-images.githubusercontent.com/74843139/137810541-4cd98156-5085-4c0a-8edd-e2705605e5cc.png" width=400> <img src="https://user-images.githubusercontent.com/74843139/137811969-34734064-90b2-488e-8f0e-b096084e5d91.png" width=400>

<small><i>Source: https://www.computationalimaging.org/publications/acorn</i></small>
##### multi-resolution decomposition

##### Conversion to mesh or voxel
Neural radiance field (NeRF) techniques from volume
rendering to accumulate samples of this scene representation along rays to render
the scene from any viewpoint

The neural network can also be converted to mesh in certain circumstances
https://github.com/bmild/nerf/blob/master/extract_mesh.ipynb), we need to first infer which locations are occupied by the object. This is done by first create a grid volume in the form of a cuboid covering the whole object, then use the nerf model to predict whether a cell is occupied or not. This is the main reason why mesh construction is only available for 360 inward-facing scenes as forward facing scenes
 
##### Point-Based Rendering
ADOP: Approximate Differentiable One-Pixel Point Rendering, https://t.co/npOqsAstAx https://t.co/LE4ZdckQPO

##### PlenOctrees For Real-time Rendering of Neural Radiance Fields, 2021, NeRF-SH

Neural Radiance Fields (NeRFs) in real time using PlenOctrees, an octree-based 3D representation which supports view-dependent effects. Our method can render 800x800 images at more than 150 FPS, which is over 3000 times faster than conventional NeRFs. We do so without sacrificing quality while preserving the ability of NeRFs to perform free-viewpoint rendering of scenes with arbitrary geometry and view-dependent effects. Real-time performance is achieved by pre-tabulating the NeRF into a PlenOctree. In order to preserve view-dependent effects such as specularities, we factorize the appearance via closed-form spherical basis functions. Specifically, we show that it is possible to train NeRFs to predict a spherical harmonic representation of radiance, removing the viewing direction as an input to the neural network. Furthermore, we show that PlenOctrees can be directly optimized to further minimize the reconstruction loss, which leads to equal or better quality compared to competing methods. Moreover, this octree optimization step can be used to reduce the training time, as we no longer need to wait for the NeRF training to converge fully. Our real-time neural rendering approach may potentially enable new applications such as 6-DOF industrial and product visualizations, as well as next generation AR/VR systems. PlenOctrees are amenable to in-browser rendering as well; 
 https://alexyu.net/plenoctrees/  

 <img src="https://user-images.githubusercontent.com/74843139/149097640-ad95f396-6c55-48cf-880a-90712b40c1f9.png" width=400>  <img src="https://user-images.githubusercontent.com/74843139/149097424-e24176d4-aebe-4085-8e79-460cd2998048.png" width=400>
Source https://alexyu.net/plenoctrees/

**Realtime online demo**:
https://alexyu.net/plenoctrees/demo/?load=https://angjookanazawa.com/plenoctree_data/ficus_cams.draw.npz;https://angjookanazawa.com/plenoctree_data/ficus.npz&hide_layers=1

##### Plenoxels: Radiance Fields without Neural Networks, 2021<a name="plenoxel">

Proposes a **view-dependent sparse voxel model, Plenoxel (plenoptic volume element)**, that can optimize to the same fidelity as Neural Radiance Fields (NeRFs) without any neural networks. Our typical optimization time is 11 minutes on a single GPU, a speedup of two orders of magnitude compared to NeRF. 

 <img src="https://user-images.githubusercontent.com/74843139/145987706-63c6d595-e8d2-47bb-bd8d-dfdf2a4674b8.png" width=400>

 Source https://github.com/sxyu/svox2
 
 Also https://github.com/naruya/VaxNeRF

 ##### Point-NeRF: Point-based Neural Radiance Fields, 2022
Volumetric neural rendering methods like NeRF generate high-quality view synthesis results but are optimized per-scene leading to prohibitive reconstruction time. On the other hand, deep multi-view stereo methods can quickly reconstruct scene geometry via direct network inference. Point-NeRF combines the advantages of these two approaches by using neural 3D point clouds, with associated neural features, to model a radiance field. 

https://arxiv.org/abs/2201.08845


 ##### Mixed scene representations for neural rendering, 2019
 Mixture of Volumetric Primitives for Efficient Neural Rendering

<img src="https://user-images.githubusercontent.com/74843139/149234718-060cb5b1-d086-4d00-b2e9-f3492245ffa9.png" width=400>

Source: https://arxiv.org/pdf/2103.01954.pdf

 ###### Instant Neural Graphics Primitives
See also https://github.com/3a1b2c3/seeingSpace/wiki/NVIDIA-instant-Nerf-on-google-colab,-train-a-nerf-without-a-massive-gpu

Implementation of four neural graphics primitives, being neural radiance fields (NeRF), signed distance functions (SDFs), neural images, and neural volumes. In each case, we train and render a MLP with multiresolution hash input encoding using the tiny-cuda-nn framework.

https://github.com/NVlabs/instant-ngp/raw/master/docs/assets_readme/fox.gif

https://github.com/NVlabs/instant-ngp, needs RTX graphics card

 #### Compression
 TODO
 
### Novel (virtual) 2D view synthesis from plenoptic samples 
 
Synthesize plenoptic slices that can be interpolated to recover local regions of the full plenoptic function.
Given a **dense sampling** of views, photorealistic novel views can be reconstructed by simple light field sample interpolation techniques. For novel view synthesis with **sparser view** sampling, the computer vision and graphics communities have made significant progress by predicting traditional geometry and appearance representations from observed images. The study of image-based rendering is motivated by a simple question: how do we use a finite set of images to reconstruct an infinite set of views.

View synthesis can be approached by either **explicit estimation of scene geometry and color, or using coarser estimates** of geometry to guide interpolation between captured views. 
One approach aims to **explicitly reconstruct the surface geometry** and the appearance on the surface from the observed sparse views, other approaches adopt volume-based representations to directly to model the appearance of the entire space and use volumetric rendering techniques to generate images for 2D displays. 
The raw samples of a light field are saved as disks. resolution large amounts of data

The Volume rendering technique known as **ray marching**<a name="raymarching">. Ray marching is when you shoot out a ray from the observer (camera) through a 3D volume in space and ask a function: what is the color and opacity at this particular point in space? Neural rendering takes the next step by using a neural network to approximate this function. 
 
 <img src="https://user-images.githubusercontent.com/74843139/137583408-aa016bc7-b9c3-4d4b-94bf-1f570e7923c6.png" width=500>

 <small><i>Source: Advances in Neural Rendering, https://www.neuralrender.com/</i></small>
 
<img src="https://user-images.githubusercontent.com/74843139/134803822-801b99d7-5bd7-4ab3-8f12-0eba63eedcd5.png" width=300><img src="https://user-images.githubusercontent.com/74843139/135702022-93723d7a-fb76-4380-8150-7aaceff96757.png" width=300>

<small><i>Source: https://github.com/Arne-Petersen/Plenoptic-Simulation, A System for Acquiring, Processing, and Rendering Panoramic Light Field sStills for Virtual Reality</i></small>
 
<img src="https://user-images.githubusercontent.com/74843139/137581126-fbadc2ff-b2a4-438e-a671-ffa1f36509c0.png" width=500>

<small><i>Source: Advances in Neural Rendering, https://www.neuralrender.com/</i></small>
 
Light field rendering pushes the latter strategy to an extreme by using dense structured sampling of the lightfield to make re-construction guarantees independent of specific scene geometry. Most image based renering algorithms are designed to model static appearance, DeepMPI (Deep Multiplane Images), which further captures viewing condition dependent appearance. 

 **Camera calibration** is often assumed to be prerequisite, while in practise, this information is rarely accessible, and requires to be pre-computed with conventional techniques, such as SfM.
 
#### 3d scene reconstruction and inverse and differential rendering 
##### Inverse rendering and differential rendering: explicitly reconstructing the scene
The key concept behind neural rendering approaches is that they are differentiable. A differentiable function is one whose derivative exists at each point in the domain. This is important because machine learning is basically the chain rule with extra steps: a differentiable rendering function can be learned with data, one gradient descent step at a time. Learning a rendering function statistically through data is fundamentally different from the classic rendering methods we described above, which calculate and extrapolate from the known laws of physics.

They can be classified into explicit and implicit representations. Explicit methods describe scenes as a collection of geometric primitives, such as triangles,
point-like primitives, or higher-order parametric surfaces.
 
<img src="https://user-images.githubusercontent.com/74843139/137583225-4c544c17-9082-43fe-812b-5ea2faef3660.png" width=300>

 <small><i>Source: Advances in Neural Rendering, https://www.neuralrender.com/</i></small>
 
One popular class of approaches uses mesh-based representations of scenes with either use or view-dependent appearance. Differentiable rasterizers or pathtracers can directly optimize mesh representations to reproduce a set of input images using gradient descent.
However, gradient-based mesh optimization based on image reprojection is often dicult, likely because of local minima or poor conditioning of the loss landscape. Furthermore, this strategy requires a template mesh with xed topology to be provided as an initialization before optimization [22], which is typically unavailable for unconstrained real-world scenes.

Inverse rendering aims to estimate physical attributes of a scene, e.g., **reflectance, geometry, and lighting** from image(s).
Also called **Differentiable Rendering** it promises to close the loop between computer vision and graphics.


#### Novel view synthesis with neural rendering: Volume Rendering with Radiance Fields
 In this problem, a neural network learns to **render a scene from an arbitrary viewpoint**. Both of these works use a volume rendering technique known as ray marching. Ray marching is when you shoot out a ray from the observer (camera) through a 3D volume in space and ask a function: what is the color and opacity at this particular point in space? Neural rendering takes the next step by using a neural network to approximate this function.

<img src="https://user-images.githubusercontent.com/74843139/137447390-2134a9a9-50a6-4911-93d7-f87f7114739f.png" width=300>

 <small><i>Source: Advances in Neural Rendering, https://www.neuralrender.com/</i></small>
 

##### Neural Radiance Fields (NeRF)<a name="nerf"> rendering: Representing Scenes as Neural Radiance Fields, published 2020 Mildenhall
* https://www.youtube.com/watch?v=nCpGStnayHk Two Minute Papers explonation

Represent a static scene as a continuous 5D function that outputs the
radiance emitted in each direction (theta, phi) at each point (x; y; z) in space, and a
density at each point which acts like a differential opacity controlling how much
radiance is accumulated by a ray passing through (x; y; z).

Uses regressing from a single 5D coordinate (x; y; z; theta, phi) to a single volume density
and view-dependent RGB color.

NeRF  uses a **differentiable volume rendering** formula to train a coordinate-based multilayer perceptron (MLP)<a name="mlp"> to directly predict color and opacity from 3D position and 2D viewing direction.
It is a recent and popular **volumetric rendering technique** to generate images is Neural Radiance Fields (NeRF) due to its exceptional simplicity and performance for synthesising high-quality images of complex real-world scenes. 
 
The key idea in NeRF is to represent the entire volume space with a continuous function, parameterised by a **multi-layer perceptron (MLP)**, bypassing the need to discretise the space into voxel grids, which usually suffers from resolution constraints.
It allows real-time synthesis of photorealistic new views.
 
NeRF is good with complex geometries and deals with occlusion well.

<img src="https://user-images.githubusercontent.com/74843139/137442095-16fac449-f819-4852-b749-16185cdec895.png" width=300><img src="https://user-images.githubusercontent.com/74843139/135739158-186170f4-ad7f-4734-aceb-24a7db7c02dd.png" width=400> <img src="https://user-images.githubusercontent.com/74843139/137458615-ca69a159-670f-474f-ae14-2171ec577898.png" width=400>

 <small><i>Source: Advances in Neural Rendering, 2021, ttps://www.neuralrender.com/</i></small>

<img src="https://user-images.githubusercontent.com/74843139/137470543-bb2af13d-b18d-49cf-bc2d-a0cdd88941a9.png" width=400><img src="ttps://user-images.githubusercontent.com/74843139/137576118-dcc2167e-5809-4099-83b2-07abf1f39d61.png" width=400>

 <small><i>Source: Advances in Neural Rendering, https://www.neuralrender.com/</i></small>

**Neural volume rendering** refers to methods that generate images or video by tracing a ray into the scene and taking an integral of some sort over the length of the ray. Typically a neural network like a multi-layer perceptron (MLP) encodes a function from the 3D coordinates on the ray to quantities like **density and color**, which are integrated to yield an image. One of the reasons NeRF is able to render with great detail is because it encodes a 3D point and associated view direction on a ray using **periodic activation functions, i.e., Fourier Features**. 
 
The impact of the NeRF paper lies in its brutal simplicity: just an MLP taking in a 5D coordinate and outputting density and color yields photoreastic results.
The inital model had limitions: Training and rendering is slow and it can only represent static scenes. It “bakes in” lighting. A trained NeRF representation does not generalize to other scenes or objects. All of these problems have since developed further, there are even realtime nerfs now.  
A good overview can be found in "NeRF Explosion 2020", https://dellaert.github.io/NeRF.
 
https://user-images.githubusercontent.com/74843139/135747420-4d91bc80-2893-44a4-8d32-16bf7024b4f2.mp4
 
<img src="https://user-images.githubusercontent.com/74843139/137474885-432d596d-3820-4932-854e-61652dfae9a2.png" width=400><img src="https://user-images.githubusercontent.com/74843139/137718556-57c12830-74a9-447e-adec-c65624cd21d0.png" width=400>
 
<small><i>https://dellaert.github.io/NeRF/</i></small>
 <small><i>Source: https://towardsdatascience.com/nerf-and-what-happens-when-graphics-becomes-differentiable-88a617561b5d</i></small>
 
 A deeper integration of graphics knowledge into the network is possible based
on differentiable graphics modules. Such a differentiable module
can for example implement a complete computer graphics renderer, a 3D rotation, or an illumination model. Such components add a physically
inspired inductive bias to the network, while still allowing
for end-to-end training via backpropagation. This can be used to
analytically enforce a truth about the world in the network structure,
frees up network capacity, and leads to better generalization,
especially if only limited training data is available.

<img src="https://user-images.githubusercontent.com/74843139/137445499-1d2f3bae-9aab-46b5-81c2-9f4c4d3fa9e3.png" width=400>

 <small><i>Source: Advances in Neural Rendering, https://www.neuralrender.com/</i></small>
 
  
####  Unconstrained Images
###### NeRF in the Wild: Neural Radiance Fields for Unconstrained Photo Collections, Martin-Brualla, 2021
Can handle inages with variable illumination (not photometrically static) cars and people may move, construction
may begin or end, seasons and weather may change,
 

###### Crowdsampling the Plenoptic Function with NeRF, published 2020
Given a large number of **tourist photos taken at different times of day**, this machine learning based approach learns to construct a continuous set of light fields and to synthesize novel views capturing all-times-of-day scene appearance. achieve convincing changes across a variety of times of day and lighting conditions.
mask out transient objects such as people and cars during training and evaluation.

<img src="https://user-images.githubusercontent.com/74843139/134799704-32fd77d0-f71e-47aa-b763-fcef4af17e9d.png" width=500>

<small><i>Source: https://www.semanticscholar.org/paper/Crowdsampling-the-Plenoptic-Function-Li-Xian</i></small>
 
          
<img src="https://user-images.githubusercontent.com/74843139/135809964-0501661b-2cfa-4ab2-a818-0f60bd6fd152.png" width=500>


<small><i>Source: Crowdsampling the Plenoptic Function, 2020</i></small>
                                                                                                                
unsupervised manner. The approach takes unstructured Internet photos spanning
some range of time-varying appearance in a scene and learns how to reconstruct a
plenoptic slice, a representation of the light field that respects temporal structure
in the plenoptic function when interpolated over time|for each of the viewing
conditions captured in our input data. By designing our model to preserve the
structure of real plenoptic functions, we force it to learn time-varying phenomena
like the motion of shadows according to sun position. This lets us, for example,
recover plenoptic slices for images taken at different times of day and interpolate between them to observe how shadows move as
the day progresses (best seen in our supplemental video).
 
 ![image](https://user-images.githubusercontent.com/74843139/142287041-711bee64-63fe-49b5-922b-f1046733b430.png)
https://www.pyimagesearch.com/2021/11/17/computer-graphics-and-deep-learning-with-nerf-using-tensorflow-and-keras-part-2/
 
Optimize for **Photometric Loss**: The difference between the predicted color of the pixel (shown in Figure 9) and the actual color of the pixel makes the photometric loss. This eventually allows us to perform backpropagation on the MLP and minimize the loss.
In effect, we learn a representation of the scene that can produce high-quality views from a continuum
of viewpoints and viewing conditions that vary with time.
 
 <img src="https://user-images.githubusercontent.com/74843139/135836081-9dacc9ba-0ddb-4665-8e54-359b1e500dfa.png" width=500>

        
 <small><i>Source: NeRF-W Nerf in the wild</i></small>
NeRF-W disentangles lighting from the underlying 3D scene geometry. The latter remains consistent even as the former changes.                                                                                                                                                          
<img src="https://user-images.githubusercontent.com/74843139/135751323-ef8582a0-575d-41fb-9a40-861fbbbd35d3.png" width=500>
                                                                                                                
<small><i>Source: nerf in the wild</i></small>
                                                        
* Reference implementation (nerf and nerf in the wild using pytorch) https://github.com/kwea123/nerf_pl
           
###### NeROIC: Neural Object Capture and Rendering from Online Image Collection, 2022
https://formyfamily.github.io/NeROIC/ We present a novel method to acquire object representations from online image collections, capturing high-quality geometry and material properties of arbitrary objects from photographs with varying cameras, illumination, and backgrounds. 

                                                                                                     
#### Towards Instant 3D Capture (with a cell phone): Nerfies
<img src="https://user-images.githubusercontent.com/74843139/137580135-e9373469-3c76-42ff-b44c-7b11878e776c.png" width=500>


 <small><i>Source: Advances in Neural Rendering, https://www.neuralrender.com/</i></small>
#### Neural Residual Flow Fields for Efficient Video Representations
Article:https://lnkd.in/gsMbpD-7
Code Repo:https://lnkd.in/gRWvhra5
Implicit neural representation (INR) has emerged as a powerful paradigm for representing signals, such as images, videos, 3D shapes, etc. Although it has shown the ability to represent fine details, its efficiency as a data representation has not been extensively studied. In INR, the data is stored in the form of parameters of a neural network and general purpose optimization algorithms do not generally exploit the spatial and temporal redundancy in signals. In this paper, we suggest a novel INR approach to representing and compressing videos by explicitly removing data redundancy. Instead of storing raw RGB colors, we propose Neural Residual Flow Fields (NRFF), using motion information across video frames and residuals that are necessary to reconstruct a video. Maintaining the motion information, which is usually smoother and less complex than the raw signals, requires far fewer parameters. Furthermore, reusing redundant pixel values further improves the network parameter efficiency. Experimental results have shown that the proposed method outperforms the baseline methods by a significant margin.

###  Multi-resolution Nerfs<a name="multiscale">
#### MipNerf supersampling, 2021
The rendering procedure used by neural radiance fields (NeRF) samples a scene with a single ray per pixel and may therefore produce renderings that are excessively blurred or aliased when training or testing images observe scene content at different resolutions. The straightforward solution of **supersampling** by rendering with multiple rays per pixel is impractical for NeRF, because rendering each ray requires querying a multilayer perceptron hundreds of times. 
https://github.com/google/mipnerf

#### Building NeRF at City Scale, 2021
Instead of having different pictures a few centimeters apart this approach can handle have pictures from **thousands of kilometers** apart, ranging from satellites to pictures taken on the road. As you can see, NeRF alone fails to use such drastically different pictures to reconstruct the scenes. 
CityNeRF is capable of packing city-scale 3D scenes into a unified model, which preserves high-quality details across scales
varying from satellite-level to ground-level.
 
<img src="https://user-images.githubusercontent.com/74843139/147981762-5fb3f861-0876-4823-badd-1fe0d9197667.png" width=400>
 <small><i>Source:</i></small>
 
First trains the neural network successively from distant viewpoints to close-up viewpoints -- and to train the neural network on transitions in between these "levels". This was inspired by "level of detail" systems currently in use by traditional 3D computer rendering systems. "Joint training on all scales results in blurry texture in close views and incomplete geometry in remote views. Separate training on each scale yields inconsistent geometries and textures between successive scales." So the system starts at the most distant level and incorporates more and more information from the next closer level as it progresses from level to level.

Modifies the neural network itself at each level by adding what they call a **"block"**. A block has two separate information flows, one for the more distant and one for the more close up level being trained at that moment. It's designed in such a way that a set of information called "base" information is determined for the more distant level, and then "residual" information (in the form of colors and densities) that modifies the "base" and adds detail is calculated from there.

As current CityNeRF is
built upon static scenes, it **cannot handle inconsistency in
the training data**. We observed that, in Google Earth Studio
[1], objects with slender geometry, such as a lightning
rod, flicker as the camera pulls away. Artifacts like flickering
moir patterns in the windows of skyscrapers, and differences
in detail manifested as distinct square regions on the
globe are also observed in the rendered images served as
the ground truths2. Such defects lead to unstable rendering
results around certain regions and bring about inconsistencies.
A potential remedy is to treat it as a dynamic scene and
associate each view with an appearance code that is jointly
optimized as suggested in [6, 10]. Another potential limitation
is on computation. The progressive strategy naturally
takes longer training time, hence requires more computational
resources.
  
 https://city-super.github.io/citynerf/img/video3.mp4
 https://city-super.github.io/citynerf/ 

#### Block-NeRF, 2022
is a method that enables large-scale scene reconstruction by representing the environment using multiple compact
NeRFs that each fit into memory. At inference time, Block-NeRF seamlessly combines renderings of the relevant NeRFs for the given area.
In this example, we reconstruct the Alamo Square neighborhood in San Francisco using data collected over 3 months. Block-NeRF can
update individual blocks of the environment without retraining on the entire scene, as demonstrated by the construction on the right. 

Video
results can be found on the project website waymo.com/research/block-nerf.

#### Mega-NeRF: Scalable Construction of Large-Scale NeRFs for Virtual Fly-Throughs
We explore how to leverage neural radiance fields (NeRFs) to build interactive 3D environments from large-scale visual captures spanning buildings or even multiple city blocks collected primarily from drone data. In contrast to the single object scenes against which NeRFs have been traditionally evaluated, this setting poses multiple challenges including (1) the need to incorporate thousands of images with varying lighting conditions, all of which capture only a small subset of the scene, (2) prohibitively high model capacity and ray sampling requirements beyond what can be naively trained on a single GPU, and (3) an arbitrarily large number of possible viewpoints that make it unfeasible to precompute all relevant information beforehand (as real-time NeRF renderers typically do).
https://arxiv.org/abs/2112.10703 
![image](https://user-images.githubusercontent.com/74843139/152052076-e6dd606a-ad0a-4ef9-88b0-a13eccb6a7a1.png)

#### Semantic-Aware Implicit Neural Audio-Driven Video Portrait Generation,(NeRF), 2022
Animating high-fidelity **video portrait with speech audio
is crucial for virtual reality and digital entertainment.
While most previous studies rely on accurate explicit structural
information, recent works explore the implicit scene
representation of Neural Radiance Fields (NeRF) for realistic
generation.

* https://alvinliu0.github.io/projects/SSP-NeRF
 
### Relighting with 4D Incident Light Fields
It is possible to **re-light and de-light real objects** illuminated by a 4D incident light field, representing the illumination of an environment. By exploiting the richness in angular and spatial variation of the light field, objects can be relit with a high degree of realism.


<small><i>Source:</i></small>
                                                                                                                
#### Relighting with NeRF
Another dimension in which NeRF-style methods have been augmented is in how to deal with lighting, typically through latent codes that can be used to re-light a scene. 
NeRF-W was one of the first follow-up works on NeRF, and optimizes a latent appearance code to enable learning a neural scene representation from less controlled multi-view collections.

Neural Reflectance Fields improve on NeRF by adding a local reflection model in addition to density. It yields impressive relighting results, albeit from single point light sources. NeRV uses a second “visibility” MLP to support arbitrary environment lighting and “one-bounce” indirect illumination.
<img src="https://user-images.githubusercontent.com/74843139/137584259-4e0a264d-8758-4775-aa75-5ea72c18e585.png " width=500>

                                                                                                                
<img src="https://user-images.githubusercontent.com/74843139/137581185-52635c88-28ce-4997-8bb6-8ac8e7dc108d.png" width=500><img src="https://user-images.githubusercontent.com/74843139/137581670-950f5679-921c-48db-b0c1-5dff7997d4ef.png" width=500>

<small><i>Source: https://en.wikipedia.org/wiki/Light_stage</i></small>

<img src="https://user-images.githubusercontent.com/74843139/137583652-53fa4751-18cc-45f9-a569-6d7505111c1c.png" width=500><img src="https://user-images.githubusercontent.com/74843139/137583799-8fd93d70-1930-47b1-b313-cc77c92ec32d.png" width=500>

<small><i>Source:</i></small>
                                                                                                                
<img src="https://user-images.githubusercontent.com/74843139/137583877-47f21587-0bdb-412c-b035-1d906ae65d85.png" width=500>
  <small><i>Source: Advances in Neural Rendering, https://www.neuralrender.com/</i></small>
 
 ##### Learning to Factorize and Relight a City
A learning-based framework for disentangling
outdoor scenes into temporally-varying illumination and permanent scene
factors imagery from Google Street View, where the same locations are
captured repeatedly through time.  
<img src="https://twitter.com/i/status/1292919826726424578" width=500>
 
 ![image](https://user-images.githubusercontent.com/74843139/139244166-ba465b77-425b-4767-8e76-003046ca24de.png)

<img src="https://user-images.githubusercontent.com/74843139/138553169-1b84b49a-0c6a-4915-a89e-d1ae4a09f803.pngg" width=400><img src="https://user-images.githubusercontent.com/74843139/135739588-00789dba-9ddc-45a8-bc44-5a9f5c0fc7da.png" width=500>

<small><i>Source: https://en.wikipedia.org/wiki/Light_stage</i></small>
 
<img src="https://user-images.githubusercontent.com/74843139/137584537-473c169d-bfeb-4f8e-a6ef-a5b80d7e71f1.png" width=500><img src="https://user-images.githubusercontent.com/74843139/137585106-e23fda39-222b-45ae-a3e0-f6bf6b5e6ef0.png" width=500>
 
 ##### NeRD: Neural Reflectance Decomposition from Image Collections
 NeRD is a  method that can decompose image collections from multiple views taken under varying or fixed illumination conditions. The object can be rotated, or the camera can turn around the object. The result is a neural volume with an explicit representation of the appearance and illumination in the form of the BRDF and Spherical Gaussian (SG) environment illumination.
 
<img src="hhttps://user-images.githubusercontent.com/74843139/137691538-a069ec6c-86f2-459d-b0e0-a53966399245.png" width=500>

### nvdiffrec

![image](https://user-images.githubusercontent.com/74843139/176844599-fdc7e08f-e13d-4dc5-823f-f86521c07b61.png)

Joint optimization of topology, materials and lighting from multi-view image observations as described in the paper [Extracting Triangular 3D Models, Materials, and Lighting From Images](https://nvlabs.github.io/nvdiffrec/).

For differentiable marching tetrahedons, we have adapted code from NVIDIA's [Kaolin: A Pytorch Library for Accelerating 3D Deep Learning Research](https://github.com/NVIDIAGameWorks/kaolin).
  
 ### Nerf for computer vision task : Scene Labeling<a name="labeling"> and Understanding with Implicit Scene Representation, 2021
* Decomposing 3D Scenes into Objects via Unsupervised Volume Segmentation
* https://github.com/3a1b2c3/semantic_nerf
* https://nesf3d.github.io/

The intrinsic multi-view consistency and smoothness of NeRF benefit semantics by enabling sparse labels to efficiently propagate.
<img src="https://user-images.githubusercontent.com/74843139/147872350-0553ba7c-5700-4a74-bfc3-22f140b31eeb.pngg" width=400>
 #### Pose Estimation
 
    iNeRF: Inverting Neural Radiance Fields for Pose Estimation, Yen-Chen et al. IROS 2021 | bibtex
    A-NeRF: Surface-free Human 3D Pose Refinement via Neural Rendering, Su et al. Arxiv 2021 | bibtex
    NeRF--: Neural Radiance Fields Without Known Camera Parameters, Wang et al., Arxiv 2021 | github | bibtex
    iMAP: Implicit Mapping and Positioning in Real-Time, Sucar et al., Arxiv 2021 | bibtex
    GNeRF: GAN-based Neural Radiance Field without Posed Camera, Meng et al., Arxiv 2021 | bibtex
    BARF: Bundle-Adjusting Neural Radiance Fields, Lin et al., ICCV 2021 | bibtex
    Self-Calibrating Neural Radiance Fields, Park et al., ICCV 2021 | github | bibtex


###  Nerf methods in comparison
<img src="https://user-images.githubusercontent.com/74843139/141678579-c914e43a-b5f7-48a8-b1ea-bd3e35b8e871.png" width=300>
<img src="https://user-images.githubusercontent.com/74843139/141678596-380bfa7e-495f-43e3-86d4-ec545014d368.png" width=300>
<img src="https://user-images.githubusercontent.com/74843139/141678625-f08b60c2-0c8f-4a57-a460-4faf7a3470ca.png" width=300>

<small><i>Advances in Neural Rendering, https://arxiv.org/abs/2111.05849</i></small>
 <small><i>Source: Advances in Neural Rendering, https://www.neuralrender.com/</i></small>
 
  ###### Combining LIDAR and radiance fields
https://urban-radiance-fields.github.io/


 ##### Deformable/Animation 
* https://github.com/albertpumarola/D-NeRF
* https://github.com/hustvl/TiNeuVox
![image](https://user-images.githubusercontent.com/74843139/171968957-2f07797e-94f1-4fc2-a6c2-ac821229113a.png)


  ##### Open problems / research topics
* Faster Inference and Rendering
* Faster Training
* View Synthesis for Dynamic Scenes/ Video
* [Deformable](#deformable)/Animation 
* Editing / Editable NeRFs
* Generalization
  https://factorize-a-city.github.io/weather.html
* [Unconstrained Images](#unconstraint)
* Compositionality
* Object Category Modeling
* [Multi-scale and multi-resolution](#multiscale)
* Model Reconstruction
* [Labelling](#labelling) and Depth Estimation

  

 
<img src="https://user-images.githubusercontent.com/74843139/137584064-9dc8bd13-8c82-48b2-9733-bc72f8cf11cc.png" width=500><img src="https://user-images.githubusercontent.com/74843139/137584284-dd443eb8-82c3-4628-a518-ab133c5d8a69.png" width=500>
 
<small><i>Source:</i></small>
 
https://github.com/3a1b2c3/seeingSpace/wiki/Related-fields-(Photogrametry,-LIDAR,-SLAM-etc)
https://github.com/3a1b2c3/seeingSpace/wiki/Important-concepts
https://github.com/3a1b2c3/seeingSpace/wiki/Recommended-resources-and-reading

# Conclusion
 Over the past year (2020), we’ve learned how to make the rendering process differentiable, and turn it into a deep learning module. This sparks the imagination, because the deep learning motto is: “If it’s differentiable, we can learn through it”. If we know how to differentially go from 3D to 2D, it means we can use deep learning and backpropagation to go back from 2D to 3D as well.
 
With neural rendering we no longer need to physically model the scene and simulate the light transport, as this knowledge is now stored implicitly inside the weights of a neural network. The compute required to render an image is also no longer tied to the complexity of the scene (the number of objects, lights, and materials), but rather the size of the neural network. 
                                                                                                                
Neural rendering has already enabled applications that were **previously intractable**, such as rendering
of digital avatars without any manual modeling. Neural rendering could have a profound impact in making complex
photo and video editing tasks accessible to a much broader audience. 
 
This is no longer a neural network that is predicting physics. This is physics (or optics) plugged on top of a neural network inside a PyTorch engine. We have now a differentiable simulation of the real world (harnessing the power of computer graphics) on top of a neural representation of it.

https://towardsdatascience.com/three-grand-challenges-in-machine-learning-771e1440eafc Vincent Vanhoucke, Distinguished Scientist at Google
This is why I call the grand challenge for perception the Inverse Video Game problem: predict not only a static scene but its functional semantics and possible futures. You should be able to take a video, run it through your computer vision model, and get a representation of a scene you can not only parse, but can roll forward in time to generate plausible future behaviors, from any viewpoint, like a video game engine would. It would respect the physics (a ball shot at a goal would follow its normal trajectory), semantics (a table would be movable, a door could be opened), and agents in the scene (people, cars would have reasonable NPC behaviors).


A lot of computer vision and graphics algorithms can be defined in a closed form solution, which therefore allows for optimizations.

Neural computing is very computationally expensive in part because (by design) it can’t be reduced to a closed form solution in the same way.
Many of such closed-form contain infinite integral that are impossible to solve. We then use approximations (like Monte Carlo Markov Chain) but they take a long time to converge. It is really worth it to use a neural network to at list prototype and find the right settings before computing the final version.
 
<img src="https://user-images.githubusercontent.com/74843139/137446172-b1f57e66-fed8-4e9a-bba0-6ff0e686e54a.png" width=500>
 
<small><i>Source: https://medium.com/@hurmh92/autonomous-driving-slam-and-3d-mapping-robot-e3cca3c52e95</i></small>

https://arxiv.org/pdf/2203.01414.pdf ICARUS: A Specialized Architecture for Neural Radiance FieldRendering