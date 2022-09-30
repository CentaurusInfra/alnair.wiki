## Original Paper
NeRF stands for Neural Radiance Fields and it was first introduced by  "NeRF: Representing Scenes as Neural Radiance Fields for View Synthesis" in the ECCV 2020 and it received an honorable mention for best paper and has a huge impact in the computer vision field.

## Introduction

### Task: 
NeRF is a view synthesis algorithm. It learns from a set of 2D views of a scene to conduct novel view synthesis (i.e., generating new views).

### Key Idea:  
NeRF is an implicit neural representation approach. Specifically, NeRF is inspired by an optics concept called radiance fields/light fields and NeRF learns a radiance field function approximator (i.e., a neural network) of a 3D scene. After training, people can query an arbitrary view direction of this 3D scene from the neural network and get the corresponding rendering result.

## Why NeRF
NeRF has several nice properties.

<!---
- **Novel view synthesis:** NeRF not only saves the existing limited views from training data but is also able to synthesize new views never seen before.
--->
- **High-resolution 3D rendering:** Thanks to the concept of radiance fileds, NeRF is able to build a continuous representation of the scene which allows for very thin and complex structures, and thus provides better renderings than previously-dominant approach of learning a discretized voxel representations.

- **3D scene compression:** Compared with previously-dominant approach of training deep convolutional networks, the original NeRF is implemented with a fully connected neural network with few layers  (5-10 MB), which is much smaller than traditional 3D mesh model size, or even raw images. As a result, NeRF can be considered as a promising technique to compress 3D data.

## NeRF Architecture
A radiance field function $f_\theta(\mathbf{p}, \mathbf{d})$ is approximated by a neural network which  takes an 5D input $(\mathbf{x}, \mathbf{d})$, where  $\mathbf{x} = (x, y, z)$ is a 3D location of a pixel and $\mathbf{d} = (\theta, \phi)$ is a 2D camera direction. The nenural network predicts a 4D output $(\mathbf{c}, \mathbf{\sigma})$, where  $\mathbf{c}$  is a 3D RGB color vector and  $\mathbf{\sigma}$ is a density scalar (i.e., the probability density that there is an object at this location). The output later can be used to build a 2D image pixel by using the classic volume rendering techniques.




### Optimization
In order to achieve state-of-the-art rendering quality, the authors used the following two improvements:

- Positional encoding: fitting image contains high frequency variation better

- Hierarchical volume sampling: increasing rendering efficiency

### Video Explanination

A good youtube video explanination can be found at https://www.youtube.com/watch?v=CRlN-cYFxTk.





## NeRF Implementation


### Dataset
In order to train a NeRF model for a scene, you need to prepare images of a same scene from different viewing directions. You can also find dataset used in the original paper at https://drive.google.com/drive/folders/128yBriW1IG_3NJ5Rp7APSTZsJqdJdfc1

### Implementation

Official Tensorflow Implementation: https://github.com/bmild/nerf

Pytorch NeRF Implementation: https://github.com/yenchenlin/nerf-pytorch

Pytorch Lighting Implemetation: https://github.com/kwea123/nerf_pl

Simiplifed NeRF (Tiny-NeRF) Implementation: https://github.com/krrish94/nerf-pytorch



## Limitation
The limiations of NeRF are summaried below.

- Each NeRF model can only respent a scene. Therefore, you need to train a model for every scene. You can not re-use the model you trained from another scene to a new scene.

- Even the NeRF model size is mall, training is relatively slow. It could take 1-2 days on one V100 and use thousands of image of a scene.

- Rendering is time-consuming since we need to sample many 3D points during rendering and run NeRF model for every sample point. Therefore, it is hard to use NeRF to conduct real-time rendering.




## Extensions

- Dynamic Neural Radiance Fields for Monocular 4D Facial Avatar Reconstruction

- https://github.com/yenchenlin/awesome-NeRF