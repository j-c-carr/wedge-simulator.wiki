# Coeval Simulator Workflow

The essential functionality of the `coeval-simulator` folder is to generate coeval boxes using `21cmfast` and subsequently remove the wedge modes, using a procedure based on [Gagnon-Hartman et al., 2021](https://ui.adsabs.harvard.edu/abs/2021MNRAS.504.4716G/abstract). The wrapper function for this is `make_coeval_dset`, found in `main.py`. The important steps of the `make_coeval_dset` function are outlined below.

#### 1. *Specify parameters in config file.* 

All of the parameters used to generate `21cmfast` coeval boxes are specified in the YAML file that is passed to the python script when executing the program. For example (from the `coeval-simulator/in/config.yml` file), is,
```
---
# MUST have HII_DIM, BOX_LEN, and random_seed parameters
ic_kwargs:
    user_params: {HII_DIM: 128, BOX_LEN: 128}
    random_seed: 42242
redshifts: [8.0, 8.5, 9.0]
```
#### 2. *Generate coeval boxes* using `CoevalManager.generate_coeval_boxes`, ran from `main.py`. 

With the configuration parameters, the code will create a `p21c.InitialConditions` object, and then use that to generate coeval boxes at different redshifts. Only the brightness temperature boxes stored for later use. **IMPORTANT: brightness temperature boxes are transposed so that the line of sight is along axis 0**.

#### 3. *Remove the wedge modes* using `FourierManager.remove_wedge`, ran from `main.py`. 

Once the coeval boxes are generated, their wedge modes are removed in fourier space. This is done in the `FourierManager.remove_wedge` function. First the smooth foregrounds are removed using `coeval_bar`, and then the wedge-shaped region is removed using `coeval_sweep`. The angle of the wedge in cylindrical $k$-space is calculated according to [Liu et al., 2014](https://journals.aps.org/prd/abstract/10.1103/PhysRevD.90.023018), and is a function of redshift.

#### 4. Save everything to an `h5py` file.

Lastly, the original coeval boxes (technically just brightness temperature boxes) and their wedge-removed counterparts are saved to an `h5py` file (the name/location of which is specified by the user when they run the python script) in the `make_coeval_dset` function (found in `main.py`). It also saves the corresponding redshift of each box as well as the `p21c.InitialConditions` parameters that were used to generate the boxes. 

If everything was successful, the final output should look something like:
```
----------

h5py file created at /home/jccarr/scratch/datasets/z7-8.5_HII-DIM-128_BOX_LEN-128_test.h5
Contents:
	'original_boxes', shape: (3, 128, 128, 128)
	'redshifts', shape: (3,)
	'wedge_filtered_boxes', shape: (3, 128, 128, 128)
p21cmFAST params: {'random_seed': 42242, 'user_params': {'BOX_LEN': 128, 'HII_DIM': 128}}

----------
```