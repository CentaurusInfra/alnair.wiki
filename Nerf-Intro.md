## Original Paper
NeRF: Representing Scenes as Neural Radiance Fields for View Synthesis 

neural network inputs: object location (x,y,z) + viewing direction (camera location)

neural network outputs: color (r,g,b) + density (some object or not)

Training could take 1-2 days on 1 V100, use thousands of image of a scene. 

Train one neural network for one scene. You can ask view from any directions after model is ready. 

Model size is not big (X MB), smaller than traditional 3D mesh model size, or raw images together

Reference video: https://www.youtube.com/watch?v=CRlN-cYFxTk

## Extensions

Dynamic Neural Radiance Fields for Monocular 4D Facial Avatar Reconstruction

https://github.com/yenchenlin/awesome-NeRF