- [Nerf Rendering Basics](#nerf-rendering-basics)
  * [Depth](#depth)
- [Web rendering](#web-rendering)
  * [PlenOctrees For Real-time Rendering of Neural Radiance Fields](#plenoctrees-for-real-time-rendering-of-neural-radiance-fields)
  * [MobileNeRF: Exploiting the Polygon Rasterization Pipeline](#mobilenerf--exploiting-the-polygon-rasterization-pipeline)
  * [Compression](#compression)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


## Nerf Rendering Basics
<img src="https://user-images.githubusercontent.com/74843139/205427473-b393a6be-ba2e-4c2e-b8e3-79f914b0ba7b.png" width=500>
<img src="https://user-images.githubusercontent.com/74843139/205427850-cc82ee27-99fc-4cd1-a463-f11390d9636d.png" width=500>
In NeRF we take advantage of a hierarchical sampling scheme that first uses a uniform sampler and is followed by a PDF sampler.

The uniform sampler distributes samples evenly between a predefined distance range from the camera. These are then used to compute an initial render of the scene. The renderer optionally produces weights for each sample that correlate with how important each sample was to the final renderer.

The PDF sampler uses these weights to generate a new set of samples that are biased to regions of higher weight. In practice, these regions are near the surface of the object.


For all sampling, we use Stratified samples during optimization and unmodified samples during inference.

* Source https://docs.nerf.studio/en/latest/nerfology/model_components/visualize_samplers.html

### Depth
* https://malteprinzler.github.io/projects/diner/diner.html
 
<img src="https://user-images.githubusercontent.com/74843139/204990474-027f8583-9021-4a96-9d65-f374e5f77c1c.png" width=500>

## Web rendering 

https://www.youtube.com/watch?v=nRCOsBHt97E
### PlenOctrees For Real-time Rendering of Neural Radiance Fields
* https://alexyu.net/plenoctrees/

### MobileNeRF: Exploiting the Polygon Rasterization Pipeline
for Efficient Neural Field Rendering on Mobile Architectures
* https://mobile-nerf.github.io/

<img src="https://user-images.githubusercontent.com/74843139/205428954-042fe84e-01be-47b5-96de-a962d0cb12ef.png" width=500>

### Compression
https://github.com/AlgoHunt/VQRF