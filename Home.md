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
4. Here, you should see features of your data like [here](https://github.com/qbini94/cancer/blob/master/pictures_wiki/minc_data.png?raw=true). They are not relevant now, however they are important for formating your pictures in the future. BrainWeb data consists of voxels (small boxes) and each of these voxels is assigned to one category (for example, Vessels, Skull, ...). The most important features are **length** and **step**: **step** tells you the length of the voxel edge in particular direction [mm] and **length** describes how many steps are in particular direction. So, corresponding picture to our example has dimension 18.1 cm x 21.7 cm x 18.1 cm.
5. Now, choose raw byte (unsigned) as file format and your favourite compression type.
6. Click "Start download!".
7. (...) - conversion ...

## How to visualize data and (if necessary) choose smaller segment?
(...)

## How to prepare data for FEniCS computation?
It's time to use converted file in FEniCS. We define blood vessels as CellFunction, i.e. it is 1 if blood vessel is in that cell or 0 otherwise. To prepare this definition in FEniCS-specific way:
1. Open **vessel_function.py**.
2. Determine size of your mesh (default: 20 x 20 x 20) - lines 15-17.
3. Fill in name of your converted file (line 63) and run the code.

From now on, you have to put the resulting file in all directories you want to use for further computations.

## How to fit parameters (fit no. 1)?
We provide example (**food3D_fit.py**) which allows to fit parameters in fit no. 1 for three type of blood vessels. In general:
1. You need files from last step (f_r.txt, f_b.txt, f_g.txt), put them in the directory you use for computation.
2. Decide what is the mesh size you want to use for PDE discretization (default: nx = 20, ny = 20, nz = 20).
3. Decide which points should be used for optimization (examples are in lines 120 - 134).
4. You can also decide about time of simulation in days (default **T** = 90 days), number of steps in time (default **num_steps** = 180), constraints on parameters (see line 143).
5. During PSO iterations, file results.txt will be generated to save result of each individual iteration. This is helpful to see what happens if PSO iterations do not converge.

## How to fit parameters (fit no. 2)?
The procedure is similar to the previous one. Open our exemplary file **cell3D_fit.py**. Then,
1. Fill in values of parameters from fit no. 1 (lines 24 - 28).
2. Fill in data points: time (in days) and volumes (in ml). **Warning**: make sure that data points correspond to time discretization of the PDE. For instance, measurement in t = 281.3 days will be neglected if time step is 0.5 day! If that's the case, try to approximate your time points.
3. Again, you are free to choose time of simulation **T**, initial position of cancer **sr** and constraints on desired parameters (see line 193).
4. During PSO iterations, file results.txt will be generated to save result of each individual iteration (quadratic cost as well as volumes of tumour in each time point). This is helpful to see what happens if PSO iterations do not converge.

## How to run simulations with fitted parameters?
Use file **simulate.py**. It's built in the same manner as **food3D_fit.py** and **cell3D_fit.py**. Fill in all values of parameters obtained in the previous step and run the file. The code should generate 3D plots for each time point which may be watched in ParaView. Enjoy!