# Creating a diagnostics case:

## Step:0 - Install a local copy of asaptools
**Note:** This step is needed only the first time you run the tool.

    module purge
    module load Python/2.7.15-foss-2018b
    cd ~
    git clone https://github.com/NCAR/ASAPPyTools
    cd /ihesp/altuntas/CESM_postprocessing_cdf5/cesm-env2/bin
    . activate
    cd ~/ASAPPyTools
    python setup.py install --user

## Step:1 - Activate cesm virtual environment

    module load Python/2.7.15-foss-2018b
    export POSTPROCESS_PATH=/ihesp/altuntas/CESM_postprocessing_cdf/
    alias cesm_pp_activate='. $POSTPROCESS_PATH/cesm-env2/bin/activate'
    cesm_pp_activate

## Step:2 - Create your postprocessing instance

    create_postprocess -case [your-case-directory]


# Ocean Diagnostics:

## Step:1 - Edit env_postprocess.xml and env_diags_ocn.xml files
*see the files in the following directory as an example:*

    /scratch/user/altuntas/g.e20.G.TL319_t13.control.001_contd

## Step:2 - Generate average files
### Step:2.1:
*Enter your project id in ocn_averages file by replacing "None" in the following line with your project id:*

    #BSUB -P None

**Note:** depending on the duration of the simulation, you may also need to increase the wallclock time.

### Step:2.2 - Submit the job:

    bsub < ocn_averages

### Step:2.3
Check the latest log file to see if averaging was completed successfully: [your-case-directory]/logs/

## Step:3 - Generate the diagnostics
### Step:3.1:
*Enter your project id in ocn_diagnostics file by replacing "None" in the following line with your project id:*

    #BSUB -P None

### Step:3.2 - Submit the job:

    bsub < ocn_diagnostics