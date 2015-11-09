# Pethesilea Pipeline Example
## MeerKAT Simulation 

The user interacts with Penthesilea via a Python interface called *otrera*. Its best to do this tutorial in an ipython terminal.

## I/O data management
Before we start the pipeline we need to decide on the I/O flow of the pipeline. For this example


Import the Pipeline class from *otrera*

```
from otrera import Pipeline
```

Now define the I/O flow

INPUT is where is where we store all **custom input data** required by the pipeline. In this particular case I have an NVSS sky model placed in this folder.
```
INPUT = "input"
```

OUTPUT is where all the output will be dumped
```
OUTPUT = "output"
```

DATA is where the native input data is stored (this will always be at Penthesilea/data)

```
DATA = "../data"
```

MSDIR is where Penthesilea will dump all MSs, and/or will expect to find MSs. 
```
MSDIR = "msdir"
```

Each component of the pipeline requires a configuration file. For this pipeline we will create an empty MS (simms), simulate visibilities into it (simulator), and then image the MS. Below are template configurations for these components. All of these templates are stored in `Penthesilea/data/configs`.

```
CONFIGS = "../data/configs"
```

and we set them here

```
simms_template = "simms_params.json"
simulator_template = "simulator_params.json"
imager_template = "imager_params.json"
```

Now we create an MS variable. This is the name of MS that will be created and use in the simulation

```
MS = "meerkat_simulation_example.ms"
```

We will also need a sky model. This is the model that we'll simulate (This is the NVSS sky model mentioned earlier)
```
LSM = "nvss1deg.lsm.html" 
```


We are now ready to start writing the pipeline. First, we create a Pipeline instance, and setup the I/O flow

```
pipeline = Pipeline("Simulation Example", CONFIGS, data=DATA, ms_dir=MSDIR)
```

* **Step 1**:  Create an empty MS
We always start from the template config
```
simms_dict = pipeline.readJson(simms_template)
```
Then update the parameters we need to update for our purposes. ** You should have a look at all the configuration files to get an idea of what is available**
```
simms_dict["msname"] = MS
simms_dict["synthesis"] = 2
```
Now that we have configure this step, we add into the pipeline.
```
pipeline.add("ares/simms", "simms_example", simms_dict, input=INPUT,
              output=OUTPUT, label="Creating MS")
```

* **Step 2**: Simulate visibilities into the MS
Same drill as before
```
simulator_dict = pipeline.readJson(simulator_template)
simulator_dict["msname"] = MS
simulator_dict["skymodel"] = LSM
pipeline.add("ares/simulator", "simulator_example", simulator_dict, input=INPUT, output=OUTPUT, label="Simulating visibilities")
```

* **Step 3**: Image the MS
Now that we've created our MS and simulated our sky into it, we can image image it. 

```
imager_dict = pipeline.readJson(imager_template)
```

To make things a bit more interesting, let image it with three different uv-weighting (Briggs, robust=-2 (eqv. uniform), 0, 2(eqv. natural))


```
imager_dict["weight"] = "briggs"
briggs_robust = 2,0,-2
prefix = imager_dict["imageprefix"]
```
Then add an imaging " step" for each uv-weighting 

```
for i, robust in enumerate(briggs_robust):
    imager_dict["msname"] = MS
    imager_dict["robust"] = robust
    imager_dict["imagename"] = "%s_robust-%d"%(prefix, i)
    pipeline.add("ares/imager", "imager_example_%d"%i, imager_dict, input=INPUT, output=OUTPUT,
                 label="Imaging MS, robust=%f"%robust)
```

Now that we've defined our pipeline, we are set to go!

```
pipeline.run()
```



> Written with [StackEdit](https://stackedit.io/).