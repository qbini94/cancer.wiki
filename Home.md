## Hello!
This wiki briefly explains how to use provided codes to run cancer simulations (as described in our work). Before we start, you should become familiar with:
* basic Python (see, for instance, http://cs231n.github.io/python-numpy-tutorial/),
* FEniCS and ParaView (see free tutorial https://fenicsproject.org/tutorial/).
* Particle Swarm Optimization package in Python (see https://pythonhosted.org/pyswarm/)

## How to obtain necessary blood vessels data?
In our computations, we exploit BrainWeb anatomical atlas. To use it:
1. Go to [BrainWeb](http://brainweb.bic.mni.mcgill.ca/brainweb/anatomic_normal_20.html)'s anatomical models of 20 normal brains. 
2. Select subject number (we picked no. 4).
3. Click "Download" next to Vessels category. You will be moved to next page.
4. Here, you should see features of your data like [here](cancer/pictures_wiki/minc_data.png). They are not relevant now, however they are important for formating your pictures in the future. BrainWeb data consists of voxels (small boxes) and each of these voxels is assigned to one category (for example, Vessels, Skull, ...). 
5. Then, choose raw byte (unsigned) as file format and your favourite compression type.
6. Click "Start download!".



