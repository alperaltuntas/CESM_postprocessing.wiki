Note: Before running your case, make sure to turn on the short term archiver:
```
./xmlchange DOUT_S=TRUE
```

### Step 0. 
Install CESM_postprocessing (MOM6 branch) as follows:

- First, clone the following repository:
```
git clone https://github.com/alperaltuntas/CESM_postprocessing.git
```
- Now, build the tool as follows: (make sure you are working with Python 2!)
```
cd CESM_postprocessing
./create_python_env -machine cheyenne
```
### Step 1. 

Add the directory to the diagnostics tool as an environment variable on cheyenne as follows: 
(Change ```[path-to-CESM_postprocessing]``` in the following commands to the actual path of your CESM_postprocessing copy)

- For tcsh users, add the following lines in your .tcshrc:
    ```
    setenv POSTPROCESS_PATH [path-to-CESM_postprocessing]
    setenv POSTPROCESS_PATH_GEYSER /glade/p/cesm/postprocessing_dav/
    alias cesm_pp_activate 'source $POSTPROCESS_PATH/cesm-env2/bin/activate.csh'
    ```
    then, source the file as follows:
    ```
     source .tcshrc
    ```
- For bash or ksh users, add the following lines in your .bash_profile:
    ```
    export POSTPROCESS_PATH=[path-to-CESM_postprocessing]
    export POSTPROCESS_PATH_GEYSER=/glade/p/cesm/postprocessing_dav/
    alias cesm_pp_activate='. $POSTPROCESS_PATH/cesm-env2/bin/activate'
    ```
    then, source the file as follows:
    ```
    source ~/.bash_profile
    ```


**Note:** Step 0 and 1 are needed only once.
See cheyenne quickstart guide for additional information: https://github.com/NCAR/CESM_postprocessing/wiki/cheyenne-and-DAV-quick-start-guide 	

### Step 2. 
Each time before running the tool, activate the CESM_postprocessing virtualenv:

    cesm_pp_activate

You may deactivate the virtual environment using the following command when you are done generating the diagnostics:

    deactivate

### Step 3. 
Create a postprocessing instance for a CESM case using the create_postprocess script. The create_postprocess script will place the postprocessing configuration files (XML files) to be edited by the user, job submission scripts, and other useful scripts within the given path. The path may either be the actual caseroot, or alternatively, another directory (in case you do not have permissions to write into the caseroot). Note that the path you provide when executing create_postprocess must be an absolute path! 

    create_postprocess --caseroot [fully-qualified-path-to-caseroot]

Note: If you specify the actual CESM caseroot as your postrocessing caseroot at this step, all of the postprocessing-related configuration files will be placed in ```postprocess/``` directory within the caseroot.
### Step 4. 

CD into the directory you provided when executing create_postprocess. Within the directory, you will see a number of XML files and job submission scripts. These files include parameters to configure the diagnostics tool. Each parameter in these files is preceded by its description and valid values. For ocean diagnostics, the following two XML files are to be edited:

1. **env_postprocess.xml:** This is the main configuration file. It includes some general parameters such as case name and archive directory. Change the values of the following parameters in env_postprocess.xml file:

    ```CASE```: make sure that this parameter is set to your case name (not the whole caseroot path, but just the name of the case).

    ```DOUT_S_ROOT```: set the value of this parameter to the short term archive directory of the case. You may obtain this directory by running .```/xmlquery DOUT_S_ROOT``` command in the caseroot.

    ```OCN_GRID```: set this to your ocn grid name. Examples are ```gx1v7``` (1-degree), ```tx0.1v3``` (high-res), etc. For MOM6, this should be set to ```tx0.66v1```

    ```ICE_GRID:```: this should be the same as ```OCN_GRID```.

    ```ICE_NX```: If you plan to run ice diagnostics, set this to 540 (for MOM6, tx0.66v1 grid)

    ```ICE_NY```: If you plan to run ice diagnostics, set this to 458 (for MOM6, tx0.66v1 grid)

    ```GLOBAL_WEBHOST:``` If you plan to post your diagnostics online, set this to ```burnt.cgd.ucar.edu```

    ```GLOBAL_WEBLOGIN:``` If you plan to post your diagnostics online, set this to your NCAR username.

    ```GLOBAL_REMOTE_WEBDIR:``` If you plan to post your diagnostics online (and make available to external users), set this to 
```/project/diagnostics/external/MOM/$CASE/```

    **Note:** You may find an example ```env_postprocess.xml``` for a MOM6 run at ```/glade/work/altuntas/cesm.diags/c.c2b6.CNYF.T62_t061.long_run.002/env_postprocess.xml```

    **Note** for CASEROOT: Do not change CASEROOT value even if you have not created the postprocessing instance within the actual caseroot.

    **Note** for DOUT_S_ROOT: This is the directory where CESM places the log files and component history files. If you have copied these files from another location or another machine, make sure that the new DOUT_S_ROOT directory on cheyenne retains the original file structure, e.g:


    ```
    DOUT_S_ROOT
    ├── atm
    │   └── hist
    ├── cpl
    │   └── hist
    ├── ice
    │   └── hist
    ├── logs
    │   ├── cpl.log.*
    │   ├── ocn.log.*
    │   ├── …
    ├── ocn
    │   ├── hist
    │   │   ├── *.pop.h.*
    │   │   ├── *.pop.dv.*
    ...
    ```


2. **env_diags_ocn.xml:** This file includes ocean-specific parameters for the diagnostics tool. Typically, you only need to edit the following parameter values:

    ```OCN_COMP```: set this to ```POP``` or ```MOM```.

    ```OCNDIAG_TAVGDIR```: This is the directory that the averaging tool will place the time history averages, climatology files, and other auxiliary files that it generates. Make sure to provide a directory that you have permissions to write. By default, this directory should be under ```DOUT_S_ROOT/ocn/proc/climo*```.

    ```OCNDIAG_WORKDIR```: This is the directory that the ocean postprocessing tool will place the png files (plots) and HTML files, and other auxiliary files that it generates. Make sure to provide a directory that you have permissions to write. By default, this directory should be under ```DOUT_S_ROOT/ocn/proc/diag_work*```.

    ```OCNDIAG_netcdf_format```: For high-res runs, set this parameter to ```netcdfLarge```

    ```OCNDIAG_MODEL_VS_OBS```: To generate comparison plots against observations, set this parameter to ```TRUE```. Currently, for MOM6 diagnostics, this is the only available diagnostics option.
 
    ```OCNDIAG_MODEL_VS_CONTROL```: To generate comparison plots against another CESM case, set this parameter to ```TRUE```. Note that you will have to edit the parameters beginning with OCNDIAG_CNTRL* to configure the control case options, starting at line 344. Currently, for MOM6 diagnostics, this is unavailable.

    ```OCNDIAG_MODEL_TIMESERIES```: Set this parameter to TRUE to generate timeseries plots. Currently, for MOM6 diagnostics, this is unavailable.

    ```OCNDIAG_VERTICAL```: Number of vertical ocn levels. For MOM6, set this to 34.

    ```OCNDIAG_FLUXOBSDIR_CPL7```: For MOM6, change this as ```$OCNDIAG_OBSROOTPATH/fluxes/Data/a.b27.03_tx0.66v1```

    ```OCNDIAG_FLUXOBSFILE_CPL7```: For MOM6, change this as ```a.b27.03.mean.1984-2006_tx0.66v1.nc```

    ```OCNDIAG_YEAR0```: Model start year for diagnostics

    ```OCNDIAG_YEAR1```: Model end year for diagnostics

    ```OCNDIAG_PYAVG_MODELCASE_VARLIST```: variable list for pyAverager. For MOM6, change this as: ```""temp,salt,u,v,SSH,MLD_003,MLD_0125,KPP_OBLdepth,SSV,SSU,speed,ustar,hfds,rsntds,sfdsi,hfsnthermds,rlntds,hfsso,evs,precip,prsn,friver,taux,tauy,rhoinsitu"```

    ```OCNDIAG_TSERIES_YEAR0```: Model start year for timeseries diagnostics

    ```OCNDIAG_TSERIES_YEAR1```: Model start year for timeseries diagnostics

    - For MOM6, some of the diagnostics are not available yet. Set the following parameters to ```FALSE```, in order to exclude the corresponding unavailable diagnostics.: ```OCNDIAG_MVO_PM_FLD3DZA```, ```OCNDIAG_MVO_PM_MOC```, ```OCNDIAG_MVO_PM_WBC```, ```OCNDIAG_MVO_PM_SEAS```, ```OCNDIAG_MVO_PM_PASSIVEZ```, ```OCNDIAG_MVO_PM_VELISOPZ```, ```OCNDIAG_MVO_PM_KAPPAZ```, ```OCNDIAG_MVO_PM_VECV```, ```OCNDIAG_MVO_PM_BASINAVGTS```, ```OCNDIAG_MVO_PM_REGIONALTS```, ```OCNDIAG_MOMTS_PM_GA```


    **Note:** You may find an example ```env_diags_ocn.xml``` file for a MOM6 run at ```/glade/work/altuntas/cesm.diags/c.c2b6.CNYF.T62_t061.long_run.002/env_diags_ocn.xml```

### Step 5. 

After having finished editing the xml files, run the ocn_averages tool to generate time history averages, climatologies, etc.. 

- For MOM6, before running the ocn_averages tool, copy ocean_geometry.nc file to ```$DOUT_S_ROOT/ocn/hist/```

- Then, run the following command to submit the ocn_averages job:

      qsub ocn_averages

- Once the ocn_averages job begins, you may check the progress of the averager by viewing the log file in logs/ directory.

**Note:** if it is a high-resolution case, or if it is a long run (200 years or more), open ocn_averages job submission file and reduce the number of task per node so as to increase the available memory for each task. To do so, edit the following line:

    #PBS -l select=4:ncpus=18:mpiprocs=18

and reduce ncpus and mpiprocs. For example:

    #PBS -l select=4:ncpus=4:mpiprocs=4

### Step 6. 
- Once the averager generates all the necessary files, run the ocn_diagnostics job to generate the plots and HTML files:

      qsub ocn_diagnostics

- You may check the progress of the diagnostics tool by viewing the log file in logs/ directory.

### Step 7. 
- Once the tool successfully completes generating ocean diagnostics, you may view them using Firefox. The web pages and png files will be placed in ```OCNDIAG_WORKDIR``` directory.

- To get the path to the main diagnostics page that has just been created, open the latest file in ```web_dirs/``` directory. CD into ```OCNDIAG_WORKDIR``` directory and run the following command:

      firefox index.html

  Note: Make sure to provide -Y flag when running the ssh command to connect to cheyenne. Otherwise, graphics applications like firefox won’t work.

### Step 8.
After the diagnostics are generated, and if you have permissions, you can post the diagnostics online by running the following script:

    ./copy_html



	
