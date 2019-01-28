### Step 1. 

Add the directory to the diagnostics tool as an environment variable on stampede2 as follows: 
(Change ```[path-to-CESM_postprocessing]``` in the following commands to the actual path of your CESM_postprocessing copy)

- For tcsh users, add the following lines in your .tcshrc:
    ```
    setenv POSTPROCESS_PATH /work/05743/altuntas/stampede2/CESM_postprocessing
    setenv POSTPROCESS_PATH_GEYSER /work/05743/altuntas/stampede2/CESM_postprocessing
    alias cesm_pp_activate 'source $POSTPROCESS_PATH/cesm-env2/bin/activate.csh'
    ```
    then, source the file as follows:
    ```
     source .tcshrc
    ```
- For bash or ksh users, add the following lines in your .bashrc (or .bash_profile):
    ```
    export POSTPROCESS_PATH='/work/05743/altuntas/stampede2/CESM_postprocessing'
    export POSTPROCESS_PATH_GEYSER='/work/05743/altuntas/stampede2/CESM_postprocessing'
    alias cesm_pp_activate='. $POSTPROCESS_PATH/cesm-env2/bin/activate'
    ```
    then, source the file as follows:
    ```
    source ~/.bashrc
    ```


**Note:** Step 1 is needed only once.

### Step 2. 
Each time before running the tool, activate the CESM_postprocessing virtualenv:

    cesm_pp_activate

You may deactivate the virtual environment using the following command when you are done generating the diagnostics:

    deactivate

### Step 3. 
Create a postprocessing instance for a CESM case using the create_postprocess script. The create_postprocess script will place the postprocessing configuration files (XML files) to be edited by the user, job submission scripts, and other useful scripts within the given path. The path may either be the actual caseroot, or alternatively, another directory (in case you do not have permissions to write into the caseroot). Note that the path you provide when executing create_postprocess must be an absolute path! 

    create_postprocess --caseroot [fully-qualified-path-to-caseroot]

### Step 4. 

CD into the directory you provided when executing create_postprocess. Within the directory, you will see a number of XML files and job submission scripts. These files include parameters to configure the diagnostics tool. Each parameter in these files is preceded by its description and valid values. For ocean diagnostics, the following two XML files are to be edited:

1. **env_postprocess.xml:** This is the main configuration file. It includes some general parameters such as case name and archive directory. Change the values of the following parameters in env_postprocess.xml file:

    ```CASE```: make sure that this parameter is set to your case name (not the whole caseroot path, but just the name of the case).

    ```DOUT_S_ROOT```: set the value of this parameter to the short term archive directory of the case. You may obtain this directory by running .```/xmlquery DOUT_S_ROOT``` command in the caseroot.

    ```OCN_GRID```: set this to your ocn grid name. Examples are ```gx1v7``` (1-degree), ```tx0.1v2``` (high-res), etc.

    ```ICE_GRID:```: this should be the same as ```OCN_GRID```.

    ```ICE_NX```: For high-res runs, this should be 3600.

    ```ICE_NY```: For high-res runs, this should be 2400.

    ```GENERATE_ILAMB```: Set this to ```"FALSE"```

    **Note** for CASEROOT: Do not change CASEROOT value even if you have not created the postprocessing instance within the actual caseroot.

    **Note:** You may find an example ```env_postprocess.xml``` file on stampede2 at ```/work/05743/altuntas/stampede2/cesm.diags/B.E.13B1850C5.ne120_t12.04.sehires31/env_postprocess.xml```


2. **env_diags_ocn.xml:** This file includes ocean-specific parameters for the diagnostics tool. Typically, you only need to edit the following parameter values:

    ```OCNDIAG_TAVGDIR```: This is the directory that the averaging tool will place the time history averages, climatology files, and other auxiliary files that it generates. Make sure to provide a directory that you have permissions to write. By default, this directory should be under ```DOUT_S_ROOT/ocn/proc/climo*```.

    ```OCNDIAG_WORKDIR```: This is the directory that the ocean postprocessing tool will place the png files (plots) and HTML files, and other auxiliary files that it generates. Make sure to provide a directory that you have permissions to write. By default, this directory should be under ```DOUT_S_ROOT/ocn/proc/diag_work*```.

    ```OCNDIAG_netcdf_format```: For high-res runs, set this parameter to ```netcdfLarge```

    ```OCNDIAG_MODEL_VS_OBS```: To generate comparison plots against observations, set this parameter to ```TRUE```. 
 
    ```OCNDIAG_MODEL_VS_CONTROL```: Set this to ```FALSE``` Note: ON STAMPEDE2, model vs control plots NOT supported/tested yet.

    ```OCNDIAG_MODEL_TIMESERIES```: Set this parameter to TRUE to generate timeseries plots.

    ```OCNDIAG_VERTICAL```: For high-res runs (tx0.1v2), set this to ```62```

    ```OCNDIAG_FLUXOBSDIR_CPL7```:  For high-res runs (tx0.1v2), set this to ```"$OCNDIAG_OBSROOTPATH/fluxes/Data/a.b27.03"```

    ```OCNDIAG_FLUXOBSFILE_CPL7```: For high-res runs (tx0.1v2), set this to ```""a.e13.AIAF.T62_t12.001.cpl.ha.1982-2007.nc"```

    ```OCNDIAG_YEAR0```: Model start year for diagnostics

    ```OCNDIAG_YEAR1```: Model end year for diagnostics

    ```OCNDIAG_PYAVG_MODELCASE_VARLIST```: variable list for pyAverager. For high-res runs on stampede2, set this to: ```"TEMP,SALT,PD,UVEL,VVEL,WVEL,IAGE,TAUX,TAUY,SSH,HMXL,HBLT,SFWF,PREC_F,MELT_F,MELTH_F,SHF,SENH_F,SNOW_F,SALT_F,EVAP_F,ROFF_F,LWUP_F,LWDN_F"```

    ```OCNDIAG_TSERIES_YEAR0```: Model start year for timeseries diagnostics

    ```OCNDIAG_TSERIES_YEAR1```: Model start year for timeseries diagnostics

    ```OCNDIAG_CPLLOGFILEPATH```: For CESM 1.3 runs, set this to: ```"$DOUT_S_ROOT/cpl/logs"```

    ```OCNDIAG_OCNLOGFILEPATH```: For CESM 1.3 runs, set this to: ```"$DOUT_S_ROOT/ocn/logs"```

    - For high-res runs on stampede2, some of the diagnostics are not available (because variables were not outputted and/or libraries are not working properly). Set the following parameters to ```FALSE```, in order to exclude the corresponding unavailable diagnostics.: ```OCNDIAG_MVO_PM_FLD3DZA```, ```OCNDIAG_MVO_PM_MOC```, ```OCNDIAG_MVO_PM_MLD```, ```OCNDIAG_MVO_PM_VELISOPZ```, ```OCNDIAG_MVO_PM_KAPPAZ```, ```OCNDIAG_MTS_PM_YPOPLOG```, ```OCNDIAG_MTS_PM_MOCANN```, ```OCNDIAG_MTS_PM_MOCMON```, 

    **Note:** You may find an example ```env_diags_ocn.xml``` file for a MOM6 run at ```/glade/work/altuntas/cesm.diags/c.c2b6.CNYF.T62_t061.long_run.002/env_diags_ocn.xml```

### Step 5. 

After having finished editing the xml files, open ocn_averages file and enter your project number. To do so change the following line in that file (line 16):

       #SBATCH -A None

Replace ```None``` in the above line with your project code. Then, submit the job script as follows:

      sbatch ocn_averages

- This will generate generate time history averages, climatologies, etc. Once the ocn_averages job begins, you may check the progress of the averager by viewing the log file in logs/ directory.

### Step 6. 
- Once the averager generates all the necessary files, similarly edit ocn_diagnostics job submission file. Change the following line in ocn_diagnostics (line 16):

       #SBATCH -A None

Replace ```None``` in the above line with your project code. Then, submit the job script as follows:

      sbatch ocn_diagnostics

- You may check the progress of the diagnostics tool by viewing the log file in logs/ directory.

### Step 7. 
- Once the tool successfully completes generating ocean diagnostics, you may view them using Firefox. The web pages and png files will be placed in ```OCNDIAG_WORKDIR``` directory.

- To get the path to the main diagnostics page that has just been created, open the latest file in ```web_dirs/``` directory. CD into ```OCNDIAG_WORKDIR``` directory and run the following command:

      firefox index.html

  Note: Make sure to provide -Y flag when running the ssh command to connect to stampede2. Otherwise, graphics applications like firefox won’t work.

	
