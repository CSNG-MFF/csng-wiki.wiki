## Mozaik

Refer to the [Mozaik publication](https://pubmed.ncbi.nlm.nih.gov/24368902/) for an overview of the Mozaik simulation framework, and the  [Mozaik README](https://github.com/CSNG-MFF/mozaik) for installation and how to run Mozaik experiments locally on your computer. 

If you wish to run experiments on the wintermute cluster, follow the steps and best practices described in the [Wintermute guide](https://github.com/CSNG-MFF/csng-wiki/wiki/Wintermute-guide). Once logged in, you'll need to install Mozaik into a virtual environment as described in the Mozaik README.

## LSV1M model

To run experiments, you'll need a V1 model. The code for the [first version of the V1 model used in our group](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1012342) is accessible [here](https://github.com/CSNG-MFF/mozaik-models). To try this model, clone this repository, and move into the LSV1M directory.

In this directory, all model parameters are stored in the `param` directory. The root parameter file in this directory is `param/defaults`. It refers to other files in the directory, forming a JSON-like tree structure.

The `run.py` file is used to load the model, experiments, and run the simulations.

The `model.py` file contains the model class that loads the model parameters from the root file of the parameter directory `param/defaults`, and creates the model instance.  

The `experiments.py` file contains the default suite of experiments used in the publication of this model: spontaneous activity (no input), fullfield drifting sinusoidal gratings and an experiment simulating the visual exploration of a natural image.

## Experiments and stimuli

With Mozaik simulations, our general goal is to model how the visual cortex responds to various visual inputs (natural images, sinusoidal gratings, etc.). To do controlled experiments, we create short videos that we show to the model, record its response, and compare this response to experimental data. We call these short videos **stimuli**, and group them into **experiments**.

### Stimuli
Stimuli are simple, usually short videos that we show to the model. They can range from being as simple as a blank screen to showing natural images or videos, moving gratings, etc. The brain’s responses vary slightly each time, even with the same input — there’s always a bit of natural unpredictability. As such, usually we show the same stimulus multiple times, for multiple **trials**, and average or otherwise summarize the result.

### Experiments
Experiments are stimuli grouped together in batches that makes sense to analyse. For example, one often used experiment, `MeasureOrientationTuningFullfield` creates drifting sinusoidal gratings of various orientations (see below), and presents each oriented grating for multiple trials.

![drifting_gratings](https://github.com/user-attachments/assets/faa6d59a-16f8-45f8-9de0-085d68203ac4)

## Running experiments through Slurm
To run the model through Slurm (which we use to schedule jobs on the cluster), you'll need to first set `[PATH_TO_ENV]` to the path to your mozaik virtual environment in `run_parameter_search.py`. It will most likely look something like this: `/home/username/virt_env/mozaik/bin/activate`.

Then, run:

`python run_parameter_search.py run.py nest param/defaults`

You can see the jobs currently running on the cluster with `squeue`, summarized info about jobs with `sinfo`, and cancel your jobs with `scancel job_id` (e.g. `scancel 237444`). Naturally, you can only cancel your own jobs. 

The script `run_parameter_search` has several useful options for setting up the Slurm job to run the experiment. I mostly only change the job name, and the `--exclude` parameter, where you can specify where your job should not run. If you know you'll be running a job that takes a long time (4h+), please schedule it such that you'll leave a node or so empty, unless it's the evening or the weekend.

## Modifying the experiments

You can modify the basic runscript in `run.py`, and the experiment parameters in `experiments.py`.

## Changing model parameters 

If you'll need to, you can change the model parameters dynamically in the `run_model_slurm.py` file. As an example, you can do:
```
CombinationParameterSearch(
    SlurmSequentialBackend(
        num_threads=16,
        num_mpi=1,
        path_to_mozaik_env="/home/rozsa/virt_env/mozaik/bin/activate",
        slurm_options=slurm_options,
    ),  
    {   
        'pynn_seed': [520,1024,2240],
    },
).run_parameter_search()
```

Then the model will run 3x in parallel with the same experiment, but with different random seeds. To access nested parameters, use this notation: `'sheets.l4_cortex_exc.params.cell.params.tau_m': [8,9]`

# Viewing experiment results
## Results folder
The results are stored in folder with following the naming format:

```
datetime[parameter_dir_name]CombinationParamSearch{parameter_names_and_values}/
modelname_ParameterSearch_____paramname1:paramvalue_paramname2:paramvalue
```

For example: 
```
20230131-135335[param.defaults]CombinationParamSearch{trial:[1]}/
SelfSustainedPushPull_ParameterSearch_____trial:1
```

## Run log

The log file of the run is stored in the main result folder under the name `slurm_jobid.out`:

`20230131-135335[param.defaults]CombinationParamSearch{trial:[1]}/slurm_237566.out`

This will contain all logging messages from the run, as well as any errors that happened during it. If your run is successful, your log file should contain a message similar to this towards its end:

```
0    Stimulus 1/1 finished. Memory usage: 12825MB
0    Experiment 1/1 finished
0    Total simulation run time: 118s
0    Simulator run time: 73s (62%) 
0    Mozaik run time: 44s (37%) 
```

## Loading and analyzing simulation data - getting started

After running the experiments in the `LSV1M` directory, follow the steps of the jupyter notebook [here](https://github.com/CSNG-MFF/csng-wiki/blob/main/Mozaik_basic_analysis.ipynb) to load and visualize the saved experimental data.