### Step 1. 

Add the directory to the diagnostics tool as an environment variable as follows:

- For tcsh users, add the following lines in your .tcshrc:
    ```
    setenv POSTPROCESS_PATH /glade/p/cesm/postprocessing
    alias cesm_pp_activate 'source $POSTPROCESS_PATH/cesm-env2/bin/activate.csh'
    ```
    then, source the file as follows:
    ```
     source .tcshrc
    ```
- For bash or ksh users, add the following lines in your .bashrc (or .bash_profile):
    ```
    export POSTPROCESS_PATH=/glade/p/cesm/postprocessing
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


2. **env_diags_ocn.xml:** This file includes ocean-specific parameters for the diagnostics tool. Typically, you only need to edit the following parameter values:

    ```OCNDIAG_TAVGDIR```: This is the directory that the averaging tool will place the time history averages, climatology files, and other auxiliary files that it generates. Make sure to provide a directory that you have permissions to write. By default, this directory should be under ```DOUT_S_ROOT/ocn/proc/climo*```.

    ```OCNDIAG_WORKDIR```: This is the directory that the ocean postprocessing tool will place the png files (plots) and HTML files, and other auxiliary files that it generates. Make sure to provide a directory that you have permissions to write. By default, this directory should be under ```DOUT_S_ROOT/ocn/proc/diag_work*```.

    ```OCNDIAG_netcdf_format```: For high-res runs, set this parameter to ```netcdfLarge```

    ```OCNDIAG_MODEL_VS_OBS```: To generate comparison plots against observations, set this parameter to ```TRUE```. 
 
    ```OCNDIAG_MODEL_VS_CONTROL```: To generate comparison plots against an existing case, set this parameter to ```TRUE```. You then need to update all XML variables starting with "OCNDIAG_CNTRL*" accordingly.

    ```OCNDIAG_MODEL_TIMESERIES```: Set this parameter to TRUE to generate timeseries plots.

    ```OCNDIAG_VERTICAL```: For high-res runs (tx0.1v2), set this to ```62```

    ```OCNDIAG_FLUXOBSDIR_CPL7```:  For high-res runs (tx0.1v2), set this to ```"$OCNDIAG_OBSROOTPATH/fluxes/Data_hires/a.e13.AIAF.T62_t12.001"```

    ```OCNDIAG_FLUXOBSFILE_CPL7```: For high-res runs (tx0.1v2), set this to ```"a.e13.AIAF.T62_t12.001.cpl.ha.1982-2007.nc"```

    ```OCNDIAG_YEAR0```: Model start year for diagnostics

    ```OCNDIAG_YEAR1```: Model end year for diagnostics

    ```OCNDIAG_TSERIES_YEAR0```: Model start year for timeseries diagnostics

    ```OCNDIAG_TSERIES_YEAR1```: Model start year for timeseries diagnostics

    ```OCNDIAG_CPLLOGFILEPATH```: For CESM 1.3 runs, set this to: ```"$DOUT_S_ROOT/cpl/logs"```

    ```OCNDIAG_OCNLOGFILEPATH```: For CESM 1.3 runs, set this to: ```"$DOUT_S_ROOT/ocn/logs"```

### Step 5. 

After having finished editing the xml files, submit the ocn averager job script as follows:

      qsub ocn_averages

- The above job will generate time history averages, climatologies, etc. Once the ocn_averages job begins, you may check the progress of the averager by viewing the log file in logs/ directory.

### Step 6. 
- Once the averager generates all the necessary files, submit the ocn_diagnostics job as follows:

      qsub ocn_diagnostics

- You may check the progress of the diagnostics tool by viewing the log file in logs/ directory.

### Step 7. 
- Once the tool successfully completes generating ocean diagnostics, you may view them using Firefox. The web pages and png files will be placed in ```OCNDIAG_WORKDIR``` directory defined in env_diags_ocn.xml file.

- CD into ```OCNDIAG_WORKDIR``` directory and run the following command:

      firefox index.html

	
