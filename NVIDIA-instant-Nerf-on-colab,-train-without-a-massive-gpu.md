Because my graphics card is a bit too old to train locally I am working on a google colab setup for NVIDIA Instant Nerf, so you can try before buying a new one...

###  NVIDIA Instant Nerf for the rest of us
https://github.com/NVlabs/instant-ngp
is probably the first commercial Nerf application out there

Reduces this cost with a versatile
new input encoding that permits the use of a smaller network without sacrificing
quality, thus significantly reducing the number of floating point
and memory access operations: a small neural network is augmented by a
multiresolution hash table of trainable feature vectors whose values are optimized
through stochastic gradient descent.


NVIDIA Instant Nerf for the rest of us

https://github.com/NVlabs/instant-ngp is probably the first commercial Nerf application out there

Reduces this cost with a versatile new input encoding that permits the use of a smaller network without sacrificing quality, thus significantly reducing the number of floating point and memory access operations: a small neural network is augmented by a multiresolution hash table of trainable feature vectors whose values are optimized through stochastic gradient descent.
Colab

It needs an NVIDIA card with 8 GB memory but its possible torun on https://colab.research.google.com/drive/10TgQ4gyVejlHiinrmm5XOvQQmgVziK3i?usp=sharing https://github.com/NVlabs/instant-ngp/discussions/147

--scene data/nerf/fox --mode nerf --screenshot_spp 4 --marching_cubes_res 64 --gui https://github.com/NVlabs/instant-ngp/blob/master/docs/nerf_dataset_tips.md

**Note:** NVIDIA instant Nerf uses a **commercial license**, please check it [here](https://github.com/NVlabs/instant-ngp)



## TLDR the theory

### Colab 
It needs an NVIDIA card with 8 GB memory but its possible torun on 
https://colab.research.google.com/drive/10TgQ4gyVejlHiinrmm5XOvQQmgVziK3i?usp=sharing
https://github.com/NVlabs/instant-ngp/discussions/147

* Get the notebook https://github.com/3a1b2c3/seeingSpace/blob/main/instantNerf/instant_ngp.ipynb
Inspired by and modified from here https://github.com/NVlabs/instant-ngp/discussions/147

The provided Fox example trained in a bit over half an hour, so you loose some "instant":
Training: 100% 99995/100000 [37:44<00:00, 44.16step/s, loss=0.000291]
https://github.com/NVlabs/instant-ngp/raw/master/docs/assets_readme/fox.gif

I am adding step by step instructions in the next days